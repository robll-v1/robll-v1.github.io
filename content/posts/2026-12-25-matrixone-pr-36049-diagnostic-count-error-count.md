---
title: "SHOW WARNINGS 有记录，为什么计数接口仍会让客户端出错：PR #36049 复盘"
date: 2026-12-25
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "SHOW COUNT", "error_count", "MySQL 协议"]
description: "PR #36049 回移 SHOW COUNT(*) WARNINGS/ERRORS 与只读 @@error_count，区分诊断总数和保留条数，并修复失败诊断语句及无符号结果保存的边界。"
---

[issue #28682](https://github.com/matrixorigin/matrixone/issues/28682) 中，普通 `SHOW WARNINGS` 已能看到 GROUP_CONCAT 的 1260 记录，但客户端想只取数量时却走不通：

```sql
SHOW COUNT(*) WARNINGS;  -- 旧结果：parser error 1064
SHOW COUNT(*) ERRORS;    -- 旧结果：parser error 1064
SELECT @@error_count;    -- 旧结果：20101，变量不存在
```

这不是“没有诊断”，而是缺少 MySQL 的计数入口。[PR #36049](https://github.com/matrixorigin/matrixone/pull/36049) 在此前 `@@warning_count` 工作的基础上，把两个 `SHOW COUNT(*)` 与只读 session `@@error_count` 回移到 `4.2-dev`。

## 根因不只是 parser 少两个分支

AST 没有 count 形态，binder 也不知道诊断计数的固定无符号类型；更深处的问题是把“保留多少条消息”和“发生过多少个 condition”混为一谈。`max_error_count=0` 可以不保留消息，却不能把已经发生的错误计数抹掉。

作者还给出两个基线反例：非法 `SHOW ... LIMIT` 反复失败会累积陈旧计数；开启 `save_query_result` 后，无符号 `SHOW COUNT(*)` 结果会在保存路径发生 `uint64 -> int64` 类型断言 panic。只加语法无法覆盖这两条链。

## 最终实现分别处理计数、生命周期和结果保存

grammar 为 WARNINGS/ERRORS 增加 `Count`，普通形式保留并真正应用 `LIMIT`。count 形式返回列名 `@@session.warning_count` 或 `@@session.error_count`，类型是 unsigned LONGLONG；count 形式不接受 LIMIT，普通 SHOW 则先过滤 Error，再执行 offset/row-count。

`conditionCount()` 以饱和加法汇总 warning/note 与 error，`errorTotal` 单独记错误。语句重置时保存 previous totals，因此 `@@warning_count`、`@@error_count` 读取上一语句的计数；即使 retention 为零，SHOW 列表为空也不会把计数归零。binder 将两个变量固定为 `uint64`，prepared 与 procedure scope 各读自己的诊断域。

最终 embedded 回归用下面的顺序区分两个计数，注释是预期值而非本文重跑结果：

```sql
CREATE TABLE IF NOT EXISTS src (n INT);  -- 已存在，产生 Note
SHOW COUNT(*) WARNINGS;                  -- 1
SHOW COUNT(*) ERRORS;                    -- 0
CREATE TABLE src (n INT);                -- 错误 1050
SHOW COUNT(*) ERRORS;                    -- 1
SHOW COUNT(*) WARNINGS;                  -- 1，Error 也计入 condition 总数
```

成功的诊断语句保留上一诊断区；失败的顶层客户端 `SHOW WARNINGS/SHOW ERRORS` 则清掉旧记录，让 ERR packet 记录本次失败。重复非法 LIMIT 因而不是错误越攒越多，内部、migration、derived 和 procedure scope 不套用这条顶层规则。

结果保存按 column 的 signedness 选择 `uint8/16/32/64` 或对应有符号类型，共用一个带类型检查的 generic append；类型不符返回错误并清理部分 batch，不再靠会 panic 的断言。`result_scan(last_query_id())` 因而能读回保存的计数。

## 评审演变：只有批准，没有虚构的阻塞轮次

本 PR 没有 changes-requested review，也没有 inline review comment。正式批准评审通过源码和离线控制核对混合 condition、零 retention、LIMIT 前过滤、失败替换、SELECT reset 与无符号饱和，确认计数读取不需要复制全部消息。

评审同时指出，作者 race/wire 回执对应较早修订；Required CI 在其核对的具体 pins 上通过，但评审没有独立运行 native MatrixOne 或重跑完整套件。这一限定不能因为最终合并而省略。

## 验证数字与旧 issue QA 的边界

PR body 报告作者 focused race **450** 次通过、full-package race **15,899** 次通过（另有 4 个既有 skip），embedded MySQL wire 三轮共 **105** 次通过；覆盖 27 次重复非法 SHOW LIMIT、SQL/binary prepared、procedure、零 retention 和保存后 result_scan。修改行覆盖率与静态检查也都是作者报告，不是评审重测。

issue 中较早的独立 QA 在 main 上对计数接口做过 71/71、连续三轮验证，但早于这次 `4.2-dev` 回移，更未覆盖这里的无符号保存与失败诊断修订，不能转记为最终 head 的独立 QA。未找到最终 head 的独立 native 验收。

测试还明确保留了两个边界：SQL `PREPARE` 的 SHOW COUNT 形式仍返回 1295，`@@GLOBAL.error_count` 仍因 session-only 被拒绝；离线无符号饱和控制也不等于现场制造了 `2^64` 个诊断。

## 这次留下的检查项

- warning/error 计数分别覆盖零、一、混合 condition 和 `max_error_count=0`，同时断言保留消息数、总数及上一语句生命周期，不能用 `len(records)` 代替计数。
- 普通 SHOW 先过滤再 LIMIT；失败诊断语句验证“替换而非累积”，成功 SHOW、SELECT reset、prepared 与 procedure scope 保留各自控制。
- 对 unsigned 全宽度和保存后 result_scan 做回归，检查错误路径内存清理；作者测试、评审离线控制、具体 CI pins 与独立 native QA 分开记录。
