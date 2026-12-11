---
title: "一个错误码不对，PDO 为什么就不回退了：PR #34180 复盘"
date: 2026-12-11
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "MySQL Protocol", "Prepared Statements", "PHP"]
description: "不支持的 prepared statement 应该返回 1295/HY000，MatrixOne 却返回 20101 或 1064。错误码不仅让 PHP 驱动失去回退机会，还可能破坏已有 warning 和活动事务。"
---

PHP PDO 在 `ATTR_EMULATE_PREPARES=false` 时执行 `SHOW WARNINGS`，MatrixOne 曾返回：

```text
SQLSTATE[HY000]: General error: 20101 internal error: statement: 'show warnings'
```

我一开始以为，把 `20101` 改成 MySQL 的 `1295` 就够了。继续看 PHP 驱动才发现，错误码在这里是控制流信号：`pdo_mysql` 只把 `1295 / ER_UNSUPPORTED_PS` 识别为 PDO fallback（PDO 回退：原生 prepare 不受支持时，驱动自动改用文本 `COM_QUERY` 重试）。收到 `20101`，它直接抛异常，不再尝试文本查询。

[PR #34180](https://github.com/matrixorigin/matrixone/pull/34180) 修的不只是一个 errno，还包括两种 prepare 入口的统一判断、上一条语句的诊断信息、活动事务，以及失败后的资源清理。

## 根因是 prepare 的能力边界散落在不同路径

`SHOW WARNINGS` 和 `SHOW ERRORS` 由 frontend（客户端协议层）直接处理，不经过普通的 plan builder（执行计划构建器）。二进制 `COM_STMT_PREPARE` 走到这里时，最终落入通用的 internal error。其他不支持的语句又可能返回 `1064` 或别的错误。

客户端因此无法区分两件事：这条语句根本不能用 prepare 执行，还是服务器内部发生了故障。

这次新增的 `ErrUnsupportedPS` 在 MatrixOne 内部使用 `20355`，映射到 MySQL 协议时是：

```text
errno     = 1295
SQLSTATE  = HY000
message   = This command is not supported in the prepared statement protocol yet
```

新增的 `CheckPrepareStatement` 让 SQL `PREPARE` 和二进制 `COM_STMT_PREPARE` 共用同一套准入判断。frontend 直接处理的语句、utility statement（会话或服务维护语句）、`BEGIN`、`COMMIT`、`ROLLBACK`、`LOCK/UNLOCK TABLES` 等命令，在不支持 prepare 时都返回 `1295`。

这个改动没有把所有“不支持”都归成一类。`LOAD some_ext` 和 `CREATE EXTENSION` 仍返回功能级的 `20105`，`LOAD DATA INFILE` 不受影响。存储程序块 `BEGIN SELECT 1; END` 通过可处理空值的 `StmtKind()` 检查返回 `1064 / 42000`，不再触发 panic。

## 一个重复键，就能看出回退和状态保留的区别

假设 `t.id` 是主键，表里已经有 `1`。在显式事务中再插入一次：

```sql
BEGIN;
INSERT IGNORE INTO t VALUES (1);  -- 留下 duplicate-key warning 1062
SHOW WARNINGS;                    -- 应该读到上一条的 1062
```

修复前后的客户端路径不同：

```text
修复前：
  INSERT IGNORE → 留下 1062
  原生 prepare SHOW WARNINGS → 20101
  PDO → 直接抛异常，不回退

修复后：
  INSERT IGNORE → 留下 1062
  原生 prepare SHOW WARNINGS → 1295
  PDO → 改用 COM_QUERY 重试 → 读到 1062 → 原事务仍可 COMMIT
```

只在最后替换错误码仍然不够。如果不支持的语句先进入正常执行，失败时可能覆盖 diagnostics（会话里保存 warning 和 error 的诊断区）；`COMMIT` 或 `ROLLBACK` 的失败路径也不应顺手破坏仍在使用的显式事务。

因此，不支持的二进制 prepare 现在在 workspace admission（工作区准入：语句进入当前事务工作区执行前的检查）之前就被拒绝。已有 warning、error 和活动事务都保持不动。

资源清理也统一由 `abortRegisteredPrepareStmt` 负责。响应写出或 commit 失败时，只撤销本次注册的 prepare handle（服务端语句句柄），并关闭对应的 `Compile`（编译资源），避免误删旧句柄，也避免授权拒绝时重复释放。`statement_info` 的 parse-error 统计仍按 `1295/20105` 归类，同时把 `sentRows` 归零；真正的语法错误仍返回 `1064`。

## 验证看客户端是否恢复，而不只看 errno

PR 保留了两类直接证据：

- 使用 PHP 8.4.28 / mysqlnd 连接真实服务，`php-mo-compat` 的 `SQL-Q03` 从 FAIL 变为 PASS。PDO 原生 prepare `SHOW WARNINGS` 确实触发 `1295` 回退，随后读到保留的 `1062` warning，并提交尚未结束的事务。
- `mysqli::prepare()` 对 `SHOW WARNINGS`、`SHOW ERRORS`、`FLUSH PRIVILEGES`、`COMMIT`、`ROLLBACK`、`LOCK TABLES` 都严格返回 `HY000/1295`；SQL `PREPARE` 与二进制入口一致。extension 语句仍返回 `20105`，复合块仍是 `1064`，且不再 panic。

原始问题见 [issue #34148](https://github.com/matrixorigin/matrixone/issues/34148)。

## 这次留下的检查项

- 用真实 PDO 原生 prepare 验证回退控制流，不能只比较服务端返回的错误码。
- 制造一条已有 warning，并保持事务未结束，再拒绝下一条 prepare；检查 warning、error、事务和语句句柄是否各归其位。
- 同时检查 SQL `PREPARE` 与 `COM_STMT_PREPARE`，并确认功能不支持、语法错误和 prepare 不支持仍返回各自的错误类别。
