---
title: "一个错误码不对，PDO 为什么就不回退了：PR #34180 复盘"
date: 2026-12-11
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "MySQL Protocol", "Prepared Statements", "PHP"]
description: "不支持的 prepared statement 应该返回 1295/HY000，MatrixOne 却返回 20101 或 1064。错误码不仅让 PHP 驱动失去回退机会，还可能破坏已有 warning 和活动事务。"
---

PHP PDO 在 `ATTR_EMULATE_PREPARES=false` 时执行 `SHOW WARNINGS`，MatrixOne 返回的是：

```text
SQLSTATE[HY000]: General error: 20101 internal error: statement: 'show warnings'
```

我一开始以为只要把 `20101` 改成 MySQL 的 `1295` 就够了。继续看 PHP 驱动行为后，才发现这个错误码不是展示细节：`pdo_mysql` 只把 `1295 / ER_UNSUPPORTED_PS` 当成“服务端不支持 prepare”，随后自动回退到文本 `COM_QUERY`。返回 `20101`，驱动就直接抛异常，不再回退。

[PR #34180](https://github.com/matrixorigin/matrixone/pull/34180) 因此修的不只是一个 errno，还包括 SQL 与二进制 prepare 的统一边界、旧诊断信息、活动事务和 prepare 资源清理。

## 根因是 prepare 能力边界散落在不同执行路径

`SHOW WARNINGS` 和 `SHOW ERRORS` 在 frontend 里 self-handle，并不会进入普通 plan builder。二进制 `COM_STMT_PREPARE` 走到这里时，最终落入一个通用 internal error。

其他不支持的语句又各自返回 `1064` 或别的错误。于是，MySQL 客户端无法区分“这条语句本来就不支持 prepare”和“服务器内部出了故障”。

最终新增的 `ErrUnsupportedPS` 在 MatrixOne 内部使用 `20355`，对 MySQL wire 映射为：

```text
errno     = 1295
SQLSTATE  = HY000
message   = This command is not supported in the prepared statement protocol yet
```

同时新增 `CheckPrepareStatement`，让 SQL `PREPARE` 和二进制 `COM_STMT_PREPARE` 共用同一套准入判断。frontend/utility statement、`BEGIN`、`COMMIT`、`ROLLBACK`、`LOCK/UNLOCK TABLES` 等不支持 prepare 的命令统一返回 `1295`。

这个边界没有把所有“不支持”都改成 `1295`。`LOAD some_ext` 和 `CREATE EXTENSION` 仍保持功能级 `20105`，`LOAD DATA INFILE` 也不受影响。存储程序块 `BEGIN SELECT 1; END` 则通过 nil-safe 的 `StmtKind()` 检查返回 `1064 / 42000`，不再触发 panic。

## 提前拒绝，才能保住上一条语句的 warning 和当前事务

如果让不支持的 prepare 继续走正常执行，再在最后报错，可能已经改变 session 状态。最典型的是：

```sql
INSERT IGNORE ...  -- 留下 duplicate-key warning 1062
SHOW WARNINGS      -- 客户端想读取上一条 warning
```

prepare 失败如果覆盖了 diagnostics，客户端即使回退成功，也读不到原来的 `1062`。事务路径更敏感，`COMMIT` 或 `ROLLBACK` 被拒绝时不应该顺手回滚一个仍在使用的显式事务。

所以，不支持的二进制 prepare 现在在 workspace admission 之前就被拒绝。已有 warning、error 和活动事务保持不动。

资源清理也统一到 `abortRegisteredPrepareStmt`：响应写入或 commit 失败时，只移除本次新注册的 prepare handle，并关闭对应 `Compile`，避免误删旧 handle 或在授权拒绝时 double close。`statement_info` 的 parse-error 统计保留 `1295/20105` 的类型，同时把 `sentRows` 归零，真正的语法错误仍保持 `1064`。

## 验证重点是驱动是否真的恢复，而不是只比较错误码

PR 使用 PHP 8.4.28 / mysqlnd 做了真实服务验证：

- `php-mo-compat` 的 `SQL-Q03` 从 FAIL 变为 PASS，周围用例合计 **13/13 PASS**；
- `mysqli::prepare()` 对 `SHOW WARNINGS`、`SHOW ERRORS`、`FLUSH PRIVILEGES`、`COMMIT`、`ROLLBACK`、`LOCK TABLES` 都严格返回 `HY000/1295`；
- `INSERT IGNORE` 留下的 `1062` warning 仍可读取，活动事务也仍能提交；
- PDO 原生 prepare `SHOW WARNINGS` 会触发 `1295` 回退，随后读到保留的 warning，并提交 pending transaction。

SQL `PREPARE` 对同类命令返回一致的 `1295`；复合块保持 `1064` 且不再 panic，extension 语句在两种 prepare 传输上都保持 `20105`。

BVT 中，`unsupported_extension` 为 **37/37 × 2**，`flush_privileges` 为 **80/80 × 2**，均确认清理完成。相关 owning package 的 race tests、聚焦 integration race tests、go vet、gofmt 和 diff check 也通过。

本 PR 合入 `main`，merge commit 为 [`1043eca`](https://github.com/matrixorigin/matrixone/commit/1043eca74f08162b86ee5d6abd973479f505c003)。

## 这次留下的检查项

- 协议兼容性修复要验证客户端的控制流。某些错误码是驱动回退信号，不只是用户看到的错误文本。
- 提前拒绝不支持的 prepare 时，同时检查上一条 warning、error 和活动事务是否原样保留。
- SQL `PREPARE` 与 `COM_STMT_PREPARE` 必须共用准入边界，并覆盖清理、重复 handle 和统计记账，避免只修一条传输路径。

原始问题见 [issue #34148](https://github.com/matrixorigin/matrixone/issues/34148)。
