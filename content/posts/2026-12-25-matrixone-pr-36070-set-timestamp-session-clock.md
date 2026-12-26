---
title: "SET TIMESTAMP 冻结 NOW 之后：PR #36070 复盘"
date: 2026-12-25
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "SET TIMESTAMP", "Session Clock", "MySQL 兼容性"]
description: "PR #36070 将会话 timestamp 覆盖、微秒精度和单语句时钟带入 4.2-dev，并处理存储过程与 proxy 迁移；批准所审 head、最终 head CI 和 4.2-dev QA 必须分别核对。"
---

[issue #28599](https://github.com/matrixorigin/matrixone/issues/28599) 的复现不依赖特殊表结构：会话时间 zone 固定后，给一个本不存在的系统变量赋值，再观察时间函数。

```sql
SET SESSION time_zone = '+00:00';
SET SESSION timestamp = 1704067200.123456;
SELECT NOW(6), CURRENT_TIMESTAMP(6), UTC_TIMESTAMP(6), UNIX_TIMESTAMP();
-- 预期前三个时间值为 2024-01-01 00:00:00.123456，
-- UNIX_TIMESTAMP() 为整秒 1704067200；SYSDATE() 仍取真实时钟。
SET SESSION timestamp = 0;
```

旧 `4.2-dev` 在读取或设置 `@@session.timestamp` 时直接报系统变量不存在。[PR #36070](https://github.com/matrixorigin/matrixone/pull/36070) 于 2026-12-25T08:09:41Z 合入 `4.2-dev`，backport main 的 [#28932](https://github.com/matrixorigin/matrixone/pull/28932) 与微秒转换修复 [#31052](https://github.com/matrixorigin/matrixone/pull/31052)，最终 diff 为 14 个文件。

## 根因不只是一个缺失的变量定义

只注册变量只能让 `SET` 不再报错，还会留下三条故障链：把秒值乘成纳秒时，二进制浮点误差会吞掉最后 1 微秒；多 RHS 的 `SET`/`DO` 如果反复取墙钟，同一语句会看见不同时间；已经缓存的 prepared plan 或嵌套 `CALL` 若沿用旧 `proc.Base.UnixTime`，改过一次 `timestamp` 后仍可能返回旧值。

最终实现把 `timestamp` 注册为 default `0` 的动态 session-only `DOUBLE`，值域为 `[0, MaxInt64/1e9]`，拒绝 `SET GLOBAL`、`@@GLOBAL.timestamp`、负数及 NaN/Inf，并把 `-0.0` 归一为 `+0.0`。`baseBindVar` 对 `@@timestamp` 和 `@@SESSION.timestamp` 绑定 `FLOAT64`，因此 `FLOOR(@@timestamp)` 不必先经过科学计数法字符串转换。

## 最终时钟机制同时管精度与语句边界

`sessionTimestampToUnixNano` 分离整数秒和小数秒，小数部分按 nearest-even 转成微秒后再组合，不做一次整个 epoch 的浮点乘法，也不把微秒进位成额外一秒。非零覆盖值进入 `proc.Base.UnixTime`，供 `NOW`、`CURRENT_TIMESTAMP`、`UTC_TIMESTAMP`、无参 `UNIX_TIMESTAMP()` 及自动 `DEFAULT/ON UPDATE CURRENT_TIMESTAMP` 使用；`SYSDATE()` 仍走墙钟，设置 `0` 或 `DEFAULT` 则恢复墙钟。

`ExecCtx.statementUnixTime` 与 `latchUnoverriddenStatementUnixTime` 为未覆盖时钟的语句保存一次快照。`setVariableOverlay` 又能读取本轮暂存的 `timestamp`，所以 `SET timestamp = 0, @a = @@timestamp, @b = UNIX_TIMESTAMP()` 这类 staged reset 不会在 RHS 之间偷偷刷新时间。文本协议、SQL `PREPARE`、binary `PREPARE`、存储过程内多 RHS `SET/DO` 和嵌套 `CALL` 都复用这套边界，并用 defer 恢复调用者状态。

proxy 迁移没有新增 protobuf：活动覆盖值以 `mo:mig:ts:v1\x00` 前缀写入 `migrationSnapshot`，旧目标无法识别时 fail closed；快照接管状态后跳过陈旧 `SET timestamp` journal replay。没有快照时，不能重放的 `@@session.timestamp` 表达式也会被拒绝。这里的“支持迁移”是源码与作者测试范围，不是本文做过 live proxy 切换。

## 评审发生在多轮合并之后，且没有 inline 讨论

PR 的 6 个提交中只有首个是功能提交，其余 5 个都是合并 `4.2-dev` 的提交。作者在 [冲突处理记录](https://github.com/matrixorigin/matrixone/pull/36070#issuecomment-8052206342) 中说明，`464072ae87` 同时保留 #35996 的 `preparedCountChangedRows` 与本 PR 的 `statementUnixTime`；更早的合并还处理过 session isolation 与 `@@warning_count` 绑定冲突。这些合并后的测试均为作者自测。

唯一的[正式批准](https://github.com/matrixorigin/matrixone/pull/36070#pullrequestreview-6505622093)用离线算术确认 `1704067200.999999` 保留最后 1 微秒、最大输入不会使有符号纳秒溢出，并明确没有做 native 或 live proxy 迁移。其正文审查的是 `464072ae87`，GitHub review 记录的 `commit_id` 却是最终 `853446e17a`；最终 head 是在审查对象之后又一次 merge 产生的，不能写成“批准评审完整复核了最终 head”。本 PR review comments 为 0，不能虚构逐行 Request Changes 过程。

## 自测、CI 与 QA 的边界

PR body 记录作者完成 focused `-race -count=5`，完整 `pkg/frontend -race` 的 2,064 个 top-level 与 3,133 个 subtest 通过；embedded MySQL-wire 普通及 race 各跑 3 轮，覆盖 prepared、嵌套过程、自动时间列和并发会话；修改可执行行覆盖为 226/226。批准评审引用的 [Required job 159977372993](https://github.com/matrixorigin/matrixone/actions/runs/51702188821/job/159977372993) 确实在 `464072ae87` 的第 3 次 attempt 成功，但这不是最终 head 的结果。

最终 `853446e17a` 的 [MatrixOne ALL CI](https://github.com/matrixorigin/matrixone/actions/runs/51752123772) 整体 cancelled，`CI Required` 为 failure，Shared Build、Ubuntu UT、arm64 SCA 和两组 coverage cancelled，两个升级兼容性任务 skipped；Iceberg 与 MongoDB connector run 成功不能替代这些缺口。

#28599 已有一组针对 main #28932 的独立 SQL 验证，但不能外推成本次 `4.2-dev` backport 验收。本次核对见到的 4.2-dev 记录是合并后的 [QA handoff](https://github.com/matrixorigin/matrixone/issues/34155#issuecomment-8061133225)，不是独立 QA 通过回执；本文也没有 native 实跑、性能或真实 proxy 迁移结论。

## 这次留下的检查项

- 同时断言变量值域、`NOW(6)` 微秒、`UNIX_TIMESTAMP()` 整秒和 `SYSDATE()` 墙钟，不能只验证 `SET TIMESTAMP` 不再报错。
- 对多 RHS、staged reset、两类 PREPARE、嵌套 CALL 和 proxy migration 分别检查语句快照与状态恢复，不能用单次 `SELECT NOW()` 代签。
- 将作者自测、评审离线算术、精确 head 的 CI 和分支对应的独立 QA 分开归档；merge 后的新 head、cancelled/failure 与 skipped 不得省略。
