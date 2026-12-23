---
title: "事务明明显示 READ ONLY，INSERT 为什么还能提交：PR #35126 复盘"
date: 2026-12-19
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Transaction", "READ ONLY", "Query Plan"]
description: "PR #35126 在 4.2-dev 上将事务 READ ONLY 落到实处：以 bound plan 的写入节点、锁目标和序列函数为准拦截，并补齐 prepared EXECUTE、CALL、AND CHAIN 与 session migration。"
---

原始 issue 给出的故障不是错误码不兼容，而是保护根本没有生效：

```sql
SET SESSION transaction READ ONLY;
SELECT @@transaction_read_only;  -- 1
BEGIN;
INSERT INTO ro VALUES (2, 2);    -- Query OK
COMMIT;                          -- 行真正持久化
```

`START TRANSACTION READ ONLY` 下的 UPDATE、DELETE、TRUNCATE、DDL 也能成功。Connector/J 的 `Connection.setReadOnly(true)` 正会使用这类语句，因此“变量显示只读、数据却可写”比直接返回不支持更危险。

[PR #35126](https://github.com/matrixorigin/matrixone/pull/35126) 在 `4.2-dev` 上补齐 access mode 和执行门禁。核心不是再遍历一份 AST，而是在名称解析完成后检查 bound `*plan.Plan`，让别名、CTE、derived table、prepared EXECUTE 和嵌套 CALL 使用同一份真实写入目标。

## 根因：模式被记录，却没有语句消费者

issue 的白盒追踪已经指出两条断链：`START TRANSACTION READ ONLY` 能形成 `TransationBegin_READ_ONLY`，但除了赋值处没有消费者；`SET SESSION` 路径只保存 session sysvar，`isReadOnlyTxnOp` 等逻辑用于事务 bookkeeping，并不拒绝写语句。

所以只补一个 `if variable == 1` 仍不够。直接 SQL、准备后执行、存储过程内部 SQL 和 frontend 自处理命令入口不同，UPDATE 的目标还可能藏在别名与多表计划中。若每一处各写一套 AST 名称推断，很容易在某条间接路径漏判，或把同名的临时表与持久表混为一谈。

## 最终门禁读取 bound plan 中已经解析的事实

`TxnHandler` 现在保存当前事务的 `txnReadOnly`，并同步 MySQL wire 所需的 `SERVER_STATUS_IN_TRANS_READONLY`。普通编译在 `checkTransactionPlan` 中执行检查；compile retry 也重新检查，prepared EXECUTE 则对保存的 `PrepareStmt` 和实际准备计划在执行时检查，而不是 PREPARE 时误伤一个未来可能在 READ WRITE 事务里运行的语句。

`readOnlyPlanWrites` 检查的是 planner 已经决定的语义：

- `Node_INSERT`、`Node_DELETE`、`Node_MULTI_UPDATE` 的 resolved `TableDef`，覆盖 INSERT/UPDATE/DELETE/REPLACE、ON DUPLICATE 和 MERGE 等 lowering；
- `LockTargets` 中的 exclusive lock，持久表 `FOR UPDATE` 被拒绝，shared locking read 不被误当成写；
- 通过 `compile.NodeHasFunction` 查找 resolved `NEXTVAL` / `SETVAL`，包括计划表达式和 ON DUPLICATE 内部表达式；
- `planChangesCatalog` 与 frontend `guardReadOnlyCommand` 接住 DDL、DCL 及其它没有普通 query plan 的持久状态修改。

临时表豁免也依据 `TableDef.IsTemporary`，不看 SQL 里凑巧用了什么别名。隐藏索引表本身不带这个标记时，还会反查它是否属于同一计划中的临时 base table；临时表的 exclusive lock 也按 table ID 对照。这样，允许的临时表 DML 不会为了绕过检查而把持久表写开放。

嵌套 CALL 将调用方只读状态传入 procedure back session，动态 PREPARE/EXECUTE 到内层仍会被拦截。`DO`、SET 标量求值合成的内部 SELECT 也有明确标记，避免内部执行包装让序列 mutation 或实际事务消费规则失真。EXPLAIN 只描述计划，不执行其中的写入或序列修改，仍可作为诊断入口。

## access mode 本身也有状态机，不只是一个布尔变量

这次同时补齐了几种会互相覆盖的模式：

- 显式 `START TRANSACTION READ ONLY / READ WRITE` 覆盖 session default；`tx_read_only` 统一 canonicalize 到 `transaction_read_only`，SESSION 与 GLOBAL 分开处理；
- 不带 SESSION/GLOBAL 的 `SET TRANSACTION` 是下一事务的一次性模式，活动事务中再修改返回 `1568 / 25001`；
- pending 模式不能被 `SELECT 1`、DO 或 SET 求值所用的临时 session workspace 提前吃掉，只有计划真正访问表、锁或相关函数时才消费；
- `COMMIT / ROLLBACK AND CHAIN` 继承刚结束事务的读写模式，而不是重新猜 session default；后继事务创建失败时走回滚清理，不能留下半个 active 状态。

真正的写违规返回 MySQL 兼容的 `1792 / 25006`。这是一层语句准入保护，不应被描述成新实现的存储引擎只读快照或隔离级别。

## 评审演变：迁移兼容不该靠第二套 snapshot 格式

初版为 READ ONLY 增加独立的 `readOnlyMigrationSnapshot` envelope；遇到旧 peer 时先尝试新解码，失败后再走另一套解码。评审要求修改，理由不是功能缺失，而是同一 session 状态出现了两个格式所有者，旧 peer 还需要每次经历一次预期失败的 decode。

后续提交删除这层 envelope，把 `AccessMode` 直接放入既有 `migrationSnapshot`，导出和导入都只解码一次。待消费的 one-shot access mode 仍拒绝 transfer；不支持该状态的 peer 也不能在 READ ONLY 默认值下静默迁移。

导入时，SET journal 不再重放已经消费的一次性模式，最后从 snapshot 恢复求值后的 session default。回归分别把 READ ONLY 迁到 READ WRITE 目标、把 READ WRITE 迁到 READ ONLY 目标，检查两个变量别名以及目标 session 下一次 BEGIN 的实际模式。`pkg/proxy/` 没有 diff，但这不等于做过真实 proxy 切换。

## 验证很强，实机迁移仍是单独边界

作者在 PR 中报告：3 个包的 focused `-race -count=5` 共 170 项通过；6 个包的完整 `-race -count=1` 共 7,943 项通过、2 个既有 skip，另有 parser 双重生成一致性、vet、lint 和 err-check。embedded/BVT 覆盖直接 DML、临时表、别名、CTE、锁、序列、文本与二进制 EXECUTE、嵌套 CALL、AND CHAIN 和全局默认值。

最终批准评审确认单一 migration format 与双向恢复已落实，并记录对应 Exact Required CI 通过；但它只独立检查源码，没有运行 native tests 或 live proxy migration。本文因此不把作者测试数写成独立复跑，也不据此声称所有分支、所有未来 plan node 或代理滚动迁移已获验收。

原始复现见 [issue #30909](https://github.com/matrixorigin/matrixone/issues/30909)。

## 这次留下的检查项

- 写保护应对照 bound plan 的 DML target、exclusive lock、catalog change 和副作用函数，并覆盖 EXECUTE、嵌套 CALL 与 compile retry，不能只匹配顶层 AST 类型。
- 为 READ ONLY 做兼容测试时，同时验证持久表拒绝、临时表豁免、shared read、序列修改、一次性模式消费和 AND CHAIN 继承，并检查真实提交结果。
- session migration 只保留一种格式所有者；分别验证默认值双向恢复、pending 状态拒绝、旧 peer 拒绝和真实代理迁移，不能用 snapshot 单测替代最后一步。
