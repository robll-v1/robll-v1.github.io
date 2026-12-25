---
title: "TRUNCATE 的 4.560 为什么该变成 4.56：PR #36055 复盘"
date: 2026-12-25
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "DECIMAL", "结果元数据", "MySQL 兼容性"]
description: "PR #36055 推导 ROUND、TRUNCATE、CEIL 与 FLOOR 的 DECIMAL 结果精度和小数位，并经两轮阻塞评审补齐进位域与单次除法；最终 head 的 CI 和独立 QA 仍不能写成验收通过。"
---

[issue #34155](https://github.com/matrixorigin/matrixone/issues/34155) 的 `P7-NUM-01` 留有一个很容易被数值相等掩盖的复现：`TRUNCATE` 的数值没有变化，结果列却仍带着输入的小数位。

```sql
SELECT TRUNCATE(4.567, 2) AS result1;
-- 旧 BVT 期望：4.560
-- 新 BVT 期望：4.56
```

这里修的是 `DECIMAL(M,D)` 元数据及其执行域，不是把 4.560 改成了另一个数值。[PR #36055](https://github.com/matrixorigin/matrixone/pull/36055) 将 main [#28625](https://github.com/matrixorigin/matrixone/pull/28625) 的结果推导和 #31034 的保守进位保护 backport 到 `4.2-dev`，于 2026-12-25T06:50:49Z 合并。

## 根因是类型推导残缺，不只是多显示一个零

旧 binder 的特殊分支把 `round`、`ceil`、`ceiling`、`floor` 与 decimal 判断写在一个 `|| ... &&` 表达式里。由于 `&&` 优先，decimal guard 实际只约束 `floor`；`truncate` 又完全不在分支内。digits 只直接识别 `I64Val`，Boolean、字符串及折叠表达式无法给出精确常量位置，未指定输入宽度时还可能伪造过窄的 `DECIMAL(1,0)` 或 `DECIMAL(2,0)`。

因此，文本结果、CTAS、严格收窄写入和 wire metadata 可能看到不同的类型后果；只比较数值是否相等，覆盖不到这条故障链。

## 最终机制让元数据域与执行域一致

`refineDecimalRoundingReturnType` 在 overload 隐式转换之后重新推导结果：保留 Decimal64、Decimal128、Decimal256 的物理类型与原 overload ID，按常量 digits 处理正、零、负及极端位置；`TRUNCATE` 不增加进位位，`ROUND`、`CEIL`、`FLOOR` 则保留必要进位空间。未知运行时 digits 走保守路径，`input.Width <= 0` 归一到物理 decimal family 的可用上限。

Boolean digits 复用已有 `(decimal, int64)` overload 并保留隐式 cast，没有新增 overload ID。常量表达式解析会跳过不可达的 `CASE`、`IF`、`COALESCE` 分支；prepared 中依赖 SQL mode 的时间转换不提前冻结。这些是最终源码机制，不等于本文做过升级或 prepared native 验收。

执行侧把三类 decimal 的 12 个入口收敛到共享的精确 Decimal256 rounding helper，并检查广告 `(dstWidth,dstScale)` 是否真的能容纳结果。最终 `Div256TruncQuoRem` 一次取得商和余数，跳过高位零 limb 时仍传播非零余数，避免为求余再重复做一次长除法。

## 两轮阻塞评审改变了补丁

第一轮在 `95fd4c3` 指出：`ROUND(DECIMAL(38,2), FALSE)` 遇到 36 个 9 加 `.99` 会产生 39 位系数，嵌套 `TRUNCATE(...,0)` 却可能只声明 36 位。作者在 `a2bb293` 补齐常量 Boolean/表达式解析和运行时 representability 检查，并加入 37 位进位与 36 位非进位控制。

第二轮在 `a2bb293` 指出共享 kernel 分别调用 `Div256Trunc` 与 `Mod256`，相同长除法做了两次。评审用离线整数重建得到最大 `DECIMAL(65,30)` 示例为 117 次对 234 次迭代，这证明重复工作，不是 SQL 延迟实测。`d063307` 改为单次商余数计算后，第三轮评审批准；GitHub inline review comments 为 0，不能另写讨论演变。

## 作者自测、离线评审、CI 与 QA 各有边界

最终 PR body 报告作者完成 focused `-race` 920 次、两个完整包 `-race` 15,689 次、embedded wire 普通与 race 各 192 次，以及 29/29 JDBC 核对；后续作者回复又报告 `d063307` 累计 16,738 次 full-race 通过和相对上一版 38.6–49.8% 的 benchmark 时间下降。它们全部是作者结果，不是本文或批准评审的 native 重跑、性能复测。

批准评审明确只做了固定源码检查与离线精确整数控制，没有 native MatrixOne 或目标分支性能测量。其引用的 [Required job 159929968814](https://github.com/matrixorigin/matrixone/actions/runs/51724227059/job/159929968814) 确实在 `d063307` 成功；但最终 head 是三次合入 `4.2-dev` 后的 `404ae48`，两者不能混写。

最终 head 的 [CI Required job 159957091895](https://github.com/matrixorigin/matrixone/actions/runs/51742059487/job/159957091895) 为 failure，所属 run 为 cancelled；Shared Build、Ubuntu UT、arm64 SCA 和两组 coverage 均 cancelled，升级检查 skipped。Mergify 还记录手动合并时 Required 条件未满足，因此不存在可声称的“最终 head CI 全绿”或升级验收。

最终 diff 共 16 个文件，其中 `.result` 为 6 个，包含 PR body 未计入的 `func_math_ceil.result`；这里以最终 diff 为准。关联 issue 仍 open，tracker 仍写 post-merge QA pending，合并后的 handoff 也是作者发布，未找到独立 QA 回执。

## 这次留下的检查项

- 同时断言数值、`DECIMAL(M,D)`、CTAS/严格写入和 wire 观察面，并覆盖 Boolean、字符串、条件表达式、prepared 与极端正负 digits。
- 对最大精度进位和相邻非进位做成对控制；商余数优化既核对算术等价，也把离线迭代计数与真实性能测量分开记录。
- 将作者自测、评审离线核对、每个 head 的 CI 与独立 QA 分别归档；遇到 cancelled、failed、skipped 或 head 变化，不作最终验收外推。
