---
title: "Note 1050 已经存在，为什么 @@warning_count 仍然报错：PR #36009 复盘"
date: 2026-12-24
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "warning_count", "Diagnostics", "MySQL 协议"]
description: "PR #36009 暴露只读会话变量 @@warning_count，在不改变 OK/EOF warning_count 的前提下合并 Notes、Warnings 与 Errors，并处理诊断保留上限和语句生命周期。"
---

重复建表时，`4.2-dev` 其实已经能产生 MySQL Note 1050：

```sql
CREATE TABLE t(id INT);
CREATE TABLE IF NOT EXISTS t(id INT);
SHOW WARNINGS;          -- Note 1050: table already exists
SELECT @@warning_count; -- 旧实现：系统变量不存在
```

也就是说，`SHOW WARNINGS` 与 OK packet 里已经有诊断，客户端常用的 `@@warning_count` 却无法读取。[PR #36009](https://github.com/matrixorigin/matrixone/pull/36009) 修复的是这个暴露与计数缺口，而不是重新发明 Note 1050。

该 PR 关联 [#34155](https://github.com/matrixorigin/matrixone/issues/34155) 的 `P11-CTAS-01` 与 `P11-DIAG-01`，并覆盖普通、TEMPORARY、CTAS 和 LIKE 建表形式。

最终生产 diff 没有改写 CREATE TABLE compiler；它保留既有 Note 1050 产生路径，新增工作集中在前端诊断计数、变量注册和 procedure 读取。

## 根因是三种“数量”不能混为一个计数器

OK/EOF packet 的 warning count 只承载 warnings 与 notes；MySQL 的 `@@warning_count` 则表示上一条语句诊断区的 Notes + Warnings + Errors。直接复用 wire 计数会漏掉错误，直接数保留记录又会漏掉被 `max_error_count` 或 sealed budget 截掉的条件。

最终 `errInfo` 将职责拆开：`total` 继续服务原有 OK/EOF，`errorTotal` 独立累计 errors，`previousTotal` 保存上一语句总数。

`appendErrorDiagnostic` 在 sealed、保留上限等 early return 之前先增加 `errorTotal`。因此记录没有空间保留，不等于错误从未发生；wire 的 warning 数量也不会因 error 被偷偷增加。

语句切换时，`reset()` 以饱和加法快照 `total + errorTotal`，再清空本语句计数。这里必须避免 `uint64` 溢出回绕，而不是事后对已经错误的和再做截断。

## 只读变量还要服从诊断区生命周期

`warning_count` 注册为 session scope、只读、非 dynamic 的无符号变量；`SET SESSION`、`SET GLOBAL` 与 `SELECT @@GLOBAL.warning_count` 不属于本次支持范围。

普通 `Session` 加锁读取 `previousTotal`，后台 procedure 的 `backExec` 则读取调用方已有的 diagnostics，并为空诊断作用域返回零，避免另造一份过程内计数。

`SHOW WARNINGS` 和 `SHOW ERRORS` 保留诊断区，所以查看明细后仍能读取上一语句总数；普通 SELECT 会推进诊断区，旧值不能永久驻留。回归还覆盖 `max_error_count = 0`、`sql_notes = 0`、混合 Note + Error 和 procedure scope。

## 提交演变与最终评审

该 PR 只有一项功能提交和一次分支合并，正式 reviews 只有最终 APPROVED，行内 review comments 为空；不能把最终批准扩写为多轮修改记录。

最终评审将核对重心放在三个容易混淆的边界：保留记录数不等于条件总数，SQL 诊断总数不等于 16 位 wire 上限，饱和加法不等于无符号回绕。

评审独立做了离线算术检查，并源码确认 SHOW 诊断生命周期与 procedure 的 caller-owned diagnostics；没有独立运行 native SQL，也没有要求把更宽的 INSERT IGNORE warning-order 工作塞进本 PR。

## 验证数字必须带来源

PR body 报告作者先做未修改生产代码的 counterfactual：`@@warning_count` 断言失败，而 Note 1050 的 wire 与 `SHOW WARNINGS` 控制通过，说明测试能区分原缺陷和既有能力。

最终 head 上，作者报告 `pkg/frontend` 与 `pkg/sql/compile` 的 125 个 race test events、embedded MySQL wire 的 48 个 events 全部通过；BVT 文本扫描与静态检查是安全审计，不应写成 1,417 个套件都重新实跑。

我直接核到 [CI Required 159450573177](https://github.com/matrixorigin/matrixone/actions/runs/51559230094/job/159450573177) 在 attempt 2 为 `success`，head 为 `4d34442c`。这是 CI 证据，不是独立 QA。

[#34155](https://github.com/matrixorigin/matrixone/issues/34155) 当前将该切片标为 merged、post-merge QA pending；后续批量交接本身也不等于 QA 已执行。本次未见独立 QA 最终实跑回执。

## 这次留下的检查项

- 用同一连接依次检查 Note、Warning、Error、混合条件和空语句控制，区分 `SHOW WARNINGS` 保留诊断与普通 SELECT 推进诊断区。
- 分别断言 SQL 总数、OK/EOF warning count 和实际保留条数，覆盖 sealed、`max_error_count=0`、`sql_notes=0`、饱和加法与只读/全局访问拒绝。
- 普通、TEMPORARY、CTAS、LIKE 和 procedure 都保留零警告控制；作者自测、评审离线算术、CI 与独立 QA 不互相替代。
