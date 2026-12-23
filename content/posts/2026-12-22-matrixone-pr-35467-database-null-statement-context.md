---
title: "空串不是 NULL：DATABASE() 修复为何还要刷新语句上下文"
date: 2026-12-22
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "MySQL Compatibility", "DATABASE()", "Session"]
description: "PR #35467 让未选择数据库时的 DATABASE()/SCHEMA() 返回 SQL NULL，并在评审发现多语句 USE 读取旧快照后，补上逐语句的数据库上下文刷新。"
---

4.2-dev 的 PHP 兼容性复测中，直连 CN 和经过 Proxy 都出现了一个看似很小、实际上会改变表达式语义的结果：

```sql
SELECT DATABASE(), DATABASE() IS NULL;
```

未选择默认数据库时，MatrixOne 返回空串和 `0`，MySQL 8.0 返回 `NULL` 和 `1`。这不是结果集如何显示空值的问题：`IFNULL`、`COALESCE`、`CONCAT`、`LENGTH` 以及 CTAS 的列是否可空，都会据此走出不同结果。

该现象记录在 [issue #35438](https://github.com/matrixorigin/matrixone/issues/35438) 的第 4 项，原始认证问题 #34150 被复用跟踪。[PR #35467](https://github.com/matrixorigin/matrixone/pull/35467) 将 main 上 #30919 的修复 backport 到 4.2-dev，但评审又发现：只改 builtin 的返回值，会在同一个多语句请求里的 `USE` 之后制造新的错误。

## 空数据库名必须写成真正的 NULL

原实现逐行追加数据库名字节，并始终把 null 标记设为 `false`：

```go
// 修复前
rs.AppendBytes(functionUtil.QuickStrToBytes(db), false)
```

最终代码先在当前执行上下文中取数据库名，再根据是否为空设置 NULL 标记：

```go
// 修复后
db := proc.GetSessionInfo().GetDatabase()
isNull := len(db) == 0
rs.AppendBytes(functionUtil.QuickStrToBytes(db), isNull)
```

因此，未选择数据库或当前数据库被删除后，正确的最小对照是：

```text
DATABASE()  SCHEMA()  DATABASE() IS NULL  SCHEMA() IS NULL
NULL        NULL      1                   1
```

重新 `USE` 一个存在的数据库后，两个函数返回库名，两个谓词都返回 `0`。

运行时返回 NULL 还不够。`DATABASE()` 没有输入参数，原来的通用推断可能把这种零参数函数当成非空；最终 `DeduceNotNullable` 对 `DATABASE` 明确返回 `false`，`SCHEMA()` 作为别名走同一逻辑。这样，planner 不再向后续表达式和 CTAS 提供错误的非空保证。

回归用例同时固定了几种容易混淆的推断：`CONCAT('db=', DATABASE())` 可空，`IFNULL(DATABASE(), 'none')` 非空，而 `COALESCE(SCHEMA(), NULL)` 仍可空。CTAS 生成的 `d`、`s` 两列在 `information_schema.columns` 中都必须是 `IS_NULLABLE=YES`。

## 评审反例：USE 已生效，builtin 却读到旧快照

初版修复只改了函数求值和 nullability。评审给出的反例是，从没有默认库的会话发送一个多语句请求：

```sql
USE d;
SELECT DATABASE() IS NULL, SCHEMA() IS NULL;
```

两个结果都应为 `0`。原分支虽然会把空串显示成非 NULL，但至少 `USE` 后还能看到库名；初版则仍从旧的空快照求值，把两个谓词都变成 `1`。

原因是 `doComQuery` 建立执行数据库后复用 process，`USE` 会更新 session 和 compiler，而逐语句刷新 `SessionInfo` 的函数没有同步 `Database`。换句话说，builtin 本身读对了字段，但这个字段已经不是当前语句的权威状态。

最终修复只在 `refreshStatementScopedSessionInfo` 中补上一项：

```go
proc.Base.SessionInfo.Database = ses.GetDatabaseName()
```

它发生在规划或执行之前，因此同一请求中的首次选库、切换到另一个库、删除当前库，以及跨请求的状态变化，都以 session 中的当前值为准。真正需要修的是语句边界，而不是给 `DATABASE()` 再加一套特殊缓存。

这条评审意见来自源码追踪和六组离线状态转换，评审明确说明当时没有运行原生 SQL，不能把它写成现场复现。

## 最关键的不是一次 SELECT，而是状态变化之后再看

最终回归把验证放在数据库状态发生变化的边界上：

- 使用启用 `multiStatements` 的真实连接，覆盖无库开始、同请求 `USE`、同请求切库、`DROP DATABASE` 清除当前库，以及分请求执行的对照；
- prepared statement 在选库时准备，删库后再次执行应得到 NULL，重新选库后再执行应得到新库名；
- 无默认库时执行 CTAS，既检查存入的 `d`、`s` 为 NULL，也检查两列的可空元数据；
- `IFNULL`、`COALESCE`、`CONCAT` 和 `LENGTH` 检查 NULL 是否参与普通表达式传播，而不是只在客户端显示成 `null`。

作者在 `33df72343e` 上报告了 frontend、function 和 embed 的 focused race tests，以及 frontend/function 的完整 race 运行通过。最终评审确认 Required CI 和命名的 multi-CN BVT 通过，其中该 no-default-database fixture 记录为 20/20；评审另做了离线状态转换对照，但没有独立运行原生 SQL 或 PHP/PDO，也没有验收文中另外提到的 Proxy cache、握手路径。#35438 中该项仍待复测，因此本文不把合并前的转测结果当作修复后的独立客户端验收。

## 这次留下的检查项

- 对 session 状态函数同时检查返回值、`IS NULL`、嵌套表达式和 CTAS 元数据，不能只改客户端显示。
- 修改 planner 的 nullability 时，保留 `IFNULL` 等确实能建立非空保证的路径，避免把所有相关列一刀切改成可空或非空。
- 回归必须覆盖同请求 `USE`、切库、删库、prepared reuse 和分请求对照；评审或离线转换测试不能替代原始直连、Proxy 与目标客户端验收。
