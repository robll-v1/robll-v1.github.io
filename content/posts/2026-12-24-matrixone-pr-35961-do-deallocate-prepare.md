---
title: "DO 要执行却不该有结果集，释放后的 EXECUTE 又该报什么：PR #35961 复盘"
date: 2026-12-24
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "DO", "Prepared Statement", "MySQL Compatibility"]
description: "PR #35961 补齐 MySQL DO 的无结果表达式执行、预处理与用户变量语义，并把 DEALLOCATE PREPARE 后的 EXECUTE 统一为 HY000/1243。"
---

[issue #34347](https://github.com/matrixorigin/matrixone/issues/34347) 把两个 PHP 兼容性故障放在同一条会话里：

```sql
DO @x := 1 + 1;
SELECT @x;

SET @n = 4;
PREPARE s FROM 'SELECT ? * 2 AS n';
EXECUTE s USING @n;
DEALLOCATE PREPARE s;
EXECUTE s USING @n;
```

MySQL 8.0.46 中，DO 不返回结果集但 `@x=2`，第一次 EXECUTE 返回 8；handler 释放后再执行则报 `HY000/1243`。旧 MatrixOne main 与 4.2-dev 分别在第一处报 `42000/1064`，最后一处报内部 `HY000/20400`。

[PR #35961](https://github.com/matrixorigin/matrixone/pull/35961) 是 main 的 standalone split，不再携带 Draft 中的其他兼容性修改。两个表面无关的问题最终都落在“SQL 文本如何进入执行器，以及客户端看到什么协议语义”上。

## DO 复用 SELECT 求值，但不能把 SELECT 结果发给客户端

最终 grammar 把 `DO expr [, expr]...` 和 `@var := expr` 写成独立 `DoExpr`。`do_param_start` 在进入表达式前记录 lexer `paramIndex`，结束后用差值判断是否有 parameter marker，避免反射扫描 AST；DO 也进入 prepareable statement 与 plan metadata 路径。

`executeDo` 按列表顺序逐项求值。非 prepared 语句一旦出现 marker，就在任何赋值前拒绝；普通表达式通过 discard responder 丢弃行，assignment 则写入用户变量。多个表达式中后续失败不会抹掉前面已经完成的赋值，评审专门核对了这一顺序语义。

底层标量求值复用派生 SELECT，但保存并恢复 database、compiler wrapper、process SessionInfo 和 SQL select limit。prepared DO 使用创建时的 parser SQL mode、默认库与 remap 信息，覆盖直接 SQL、字符串或变量来源的 PREPARE、binary protocol 和存储过程上下文。

用户变量不是把 `DO @x:=...` 原文塞进 proxy replay history，而是保存已求值的 typed value、binary flag 与 runtime string domain。连接迁移时只迁移可表示的值；无法忠实表示 preparation context 的情况不假装支持。最终 diff 没有修改 `pkg/proxy`。

## 1243 只改 SQL EXECUTE 的对外诊断

内部 `GetPrepareStmt` 仍保留原 lookup contract。新增的 `getSQLExecutePreparedStmt` 只在 handler 不存在且内部错误为 `ErrInvalidState` 时，转换成 `moerr.NewUnknownStmtHandler(..., "EXECUTE")`，对应 MySQL `HY000/1243`，handler 名统一小写。

因此 DEALLOCATE 后执行和从未创建的 `missing_handler` 走同一外部诊断，其他内部预处理查找不被一律改写。同名 handler 之后还能重新 PREPARE，异常不应把连接留在不可用状态。

本次没有多轮代码 blocker：批准评审主要把作者列出的语法、执行与迁移范围逐项对回最终源码，并独立核对 12 个既有 result 文件中的 21 处诊断替换，确认只改错误码而保留原 handler 名。不能为了写成“评审演变”而虚构不存在的 request changes。

## 作者自测、评审核对和最终 QA 是三份证据

PR body 记录作者在精确初始提交上完成 goyacc 双生成，shift/reduce 与 reduce/reduce 均为 0/0；相关 parser、plan、frontend、integration prepared diagnostics、embed 与 isolated 测试在 race/count 组合下共 12,084 次通过。vet、lint 和 err-check 也由作者报告通过，这些不是评审独立重跑。

批准评审没有执行 MatrixOne 或 PHP，所审 head 的 Required CI 通过。合并交接时，最终一次 Required/coverage 因 cancelled 失败，记录明确指出这不是功能断言失败；最终 head 与已审版本的相关 DO/EXECUTE patch 做源码等价核对，四个后续差异属于无关 SQL UDF 修改。

更早的独立 QA 只覆盖 4.2-dev #34356：2026-12-14 在两个本地 CN 各跑三轮，6/6 通过，但当时明确保留 main 验收，不能用这张回执提前关闭 issue。其记录为：

```text
DO columns=0  @x=2  initial EXECUTE=8
EXECUTE after DEALLOCATE=HY000/1243
reused handler=7  native prepared SELECT=10
```

合并后的独立 QA 才完成 issue 关闭条件：在包含本修复的 main `d7b73f87aa` 与 4.2-dev `3df1c4343b` 上分别启动真实单 CN，用 PHP 8.4.28 PDO/mysqlnd 跑同一脚本。两边 DO 的 `columnCount()=0`、`@x=2`，正常 EXECUTE 为 8，释放后和未知 handler 都是 `HY000/1243`。

QA 还验证同名 handler 重建返回 10，PDO native prepare 返回 12、emulated prepare 返回 14，并逐条断言 SQLSTATE 与 vendor errno。MOTR workflow 的 sql-main 与 sql-42 均成功；对应 MOTR #517 当时尚未合入，且本轮不是多 CN 验收。它没有覆盖所有存储过程、迁移故障组合，也没有性能测量。

## 这次留下的检查项

- DO 同时检查顺序赋值、无结果集、后续表达式失败、未绑定 marker、prepared SQL mode 与连接恢复，不能只验证 `SELECT @x` 最后有值。
- 预处理诊断分别覆盖正常执行、DEALLOCATE、未知 handler、同名重建和 native/emulated 协议，严格断言 `HY000` 与 1243。
- parser 再生成、作者 race、评审离线结果文件核对、PR CI 和真实 PHP QA 分开归档；后续取消的 CI 与功能失败不得互相替代。
