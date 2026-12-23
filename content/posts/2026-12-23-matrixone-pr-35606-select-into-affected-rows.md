---
title: "变量已经赋值，affected_rows 为什么还是 0：PR #35606 复盘"
date: 2026-12-23
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "SELECT INTO", "MySQL Protocol", "Affected Rows"]
description: "PR #35606 将 SELECT ... INTO @var 的实际捕获行数发布到前台与后台 RunResult，修正 OK packet、mysqli/PDO 和 ROW_COUNT 的计数，并以文本客户端证据完成评审闭环。"
---

`SELECT ... INTO @var` 的变量读回完全正确，不代表语句的协议结果也正确。[issue #34618](https://github.com/matrixorigin/matrixone/issues/34618) 中，MatrixOne 能返回 `@t=19.50`，PHP 的 `mysqli->affected_rows` 却是 0；MySQL 8.0 对单行捕获报告 1。

原始复现很直接：

```sql
CREATE TABLE p13_orders(id INT PRIMARY KEY, total DECIMAL(8,2));
INSERT INTO p13_orders VALUES(1,19.50);
SELECT total INTO @t FROM p13_orders WHERE id=1;
SELECT @t;
```

最后一行能读出 `19.50`，说明查询、collector 和变量赋值都已执行。问题只发生在“捕获了几行”没有进入 OK packet 和 `ROW_COUNT()` 所依赖的结果状态。

[PR #35606](https://github.com/matrixorigin/matrixone/pull/35606) 只改前台、后台 status statement 两条执行路径及其单元测试，没有改 SELECT 的执行计划或用户变量表达式。

## 根因：engine 的行数不是 SELECT INTO 的捕获行数

这类语句走 `executeStatusStmt` / `executeStatusStmtInBack`。`runner.Run(0)` 返回 `execCtx.runResult`，但真正执行 `INTO @var` 语义的是 `execCtx.selectInto` collector：它收集行、检查列数与行数，再通过 `apply` 写用户变量。

旧代码完成 `apply` 后，没有把 `selectInto.rowCount` 写回 `runResult.AffectRows`。后续 `respStatus` 和 `recordLastAffectedRows` 只能看到 engine 留下的值，通常就是 0。

因此变量值与 affected rows 可以各自“合理”却不一致：变量来自 collector，OK packet 来自另一个没有同步的计数器。

## 最终发布顺序：先清零，成功赋值后再发布

最终代码在 INTO 路径先把 `runResult.AffectRows` 清为 0，避免空结果或失败时泄漏 engine 的旧计数；如果 runner 成功但返回 nil RunResult，则补建空对象，防止后续发布时解引用 nil。

只有 `selectInto.apply` 成功返回后，才执行：

```go
execCtx.runResult.AffectRows = execCtx.selectInto.rowCount
```

于是一行捕获发布 1，空结果发布 0。空结果仍保留原用户变量值和既有 warning；多行或 apply 出错在成功发布之前返回，计数保持 0。

runner 直接失败且返回非 nil result 时，也清掉 INTO 路径的 AffectRows。非 INTO 的后台 runner error 则保留原计数，避免把修复扩大成所有语句的错误语义变更。

后台 `executeStatusStmtInBack` 镜像同样顺序，因为存储过程和内部执行也读取这份状态；只修前台会让 `ROW_COUNT()` 在不同调用入口继续分叉。

## 评审没有让内部计数器测试代替协议证据

新增单测覆盖前台与后台的一行、空结果、nil RunResult、runner error 和 apply error，并专门给 engine result 预置 `AffectRows=9` 或 1，验证最终值来自 collector 而不是旧 engine 数字。

第一次评审认可代码逻辑，却 Request Changes：这些是内部 collector/RunResult 断言，现有变量与 `ROW_COUNT` BVT 也没有直接读取这条语句的 OK packet affected_rows。对于协议可见修复，还缺一个匹配构建的文本客户端回执。

作者随后在 exact HEAD `7720f0e075` 构建独立 mo-service，用 PHP 8.6 的 MySQLi 与 PDO 文本协议执行同一组 SQL。作者记录的结果为：

```text
一行：mysqli affected_rows=1，PDO=1，@v=42，ROW_COUNT()=1
空结果：两者 affected_rows=0，@v 仍为 42，ROW_COUNT()=0
字面量 SELECT 99 INTO @v：affected_rows=1，@v=99，ROW_COUNT()=1
```

这份回执补齐了评审要求的协议观察点。后续批准评审核对三个变更文件与已审版本 blob 相同，确认中间 merge 没改相关路径，并明确 PHP 运行属于作者、自己没有独立原生运行，也不对 prepared protocol 作结论。

PR body 另记录作者运行 `go test -race -count=5 -run 'Test.*SelectInto'`，75/75 通过。这与上面的 PHP 文本协议证据互补，不能互相替代。

## 空结果、多行和预处理边界不能混成一个“已修复”

空结果不是把变量写 NULL：现有行为是保留旧值，报告 0 行，并保留 warning。多行仍报 too many rows，不能为了得到 affected_rows=1 而截断结果。

issue 后续 QA 报告在 `4.2-dev` 用 PHP 8.4.28/MySQLi/PDO 做了三轮对照：单行计数 1、空结果计数 0 且 warning_count=1、多行返回 `42000/1172` 且 `ROW_COUNT()=-1`。但 QA 明确说没有独立复测 main，所以这条记录不能冒充本 PR 所在 main 分支的验收。

预处理/parser 支持缺口仍由 #24500 跟踪。本 PR 的批准证据限定在文本协议，不应扩展成所有 prepared `SELECT INTO` 都已支持或计数一致。

## 这次留下的检查项

- 对 SELECT INTO 分别验证变量值、OK packet affected_rows、warning_count 和 ROW_COUNT，不能用赋值成功替代协议断言。
- 计数只在 collector 成功 apply 后发布，覆盖空结果、多行、runner/apply error、nil result 和前台/后台入口，并清除陈旧 engine 计数。
- 协议修复要有目标文本客户端回执；prepared parser、多行诊断和未实测分支继续作为独立边界跟踪。
