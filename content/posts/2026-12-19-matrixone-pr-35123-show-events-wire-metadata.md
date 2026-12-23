---
title: "SHOW EVENTS 没有行，为什么客户端仍然报错：PR #35123 的元数据复盘"
date: 2026-12-19
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "SHOW EVENTS", "MySQL Protocol", "Metadata Compatibility"]
description: "PR #35123 让不支持 Event Scheduler 的 MatrixOne 仍返回 MySQL 兼容的 SHOW EVENTS 十五列元数据，并从 planner 一直验证到 COM_QUERY wire flags。"
---

一个空结果集也可能有完全错误的 schema。原始 issue 在空数据库执行：

```sql
SHOW EVENTS;
```

MatrixOne 返回零行，这本身符合“尚未支持 Event Scheduler”的现状；但 PDO 看到的是唯一一列、名为 `1` 的占位元数据。MySQL 8.0 同样返回零行，却提供 15 个有名列。

```php
$stmt = $pdo->query('SHOW EVENTS');
for ($i = 0; $i < $stmt->columnCount(); $i++) {
    $cols[] = $stmt->getColumnMeta($i)['name'];
}
```

因此，`columnCount()`、逐列 `getColumnMeta()` 以及依赖它们的 phpMyAdmin、Adminer、Doctrine/DBAL  introspection 都会在取到任何行之前失败或生成错误模型。

[PR #35123](https://github.com/matrixorigin/matrixone/pull/35123) 是 main 侧修复。目标不是顺便实现事件调度，而是让“不支持功能时的空响应”仍遵守 MySQL 元数据契约。

## 根因是空结果兜底把占位表达式暴露给了客户端

`buildShowTarget` 对未专门处理的 SHOW 类型统一使用：

```sql
SELECT 1 WHERE 0
```

`WHERE 0` 只保证没有数据行，并不会抹掉 select list 的结果定义。于是表达式 `1` 成为唯一结果列，列名也自然变成 `1`。问题不在 PDO，也不需要先造出一条假事件才能发现；planner 的结果列已经决定了客户端会收到什么。

`SHOW TRIGGERS`、`SHOW PROCEDURE STATUS` 和 `SHOW FUNCTION STATUS` 在 issue 的同一轮测试中已有正常多列元数据，说明不能把整个 SHOW 家族都归入同一个修复，更不能修改通用兜底后声称其他语句也获得兼容。

## 最终修复：投影 catalog 的十五列，仍然一行不返回

最终代码增加 `tree.ShowEvents` 分支，从 `information_schema.events` 选择并显式别名：

```sql
SELECT EVENT_SCHEMA AS `Db`, EVENT_NAME AS `Name`, DEFINER AS `Definer`,
       TIME_ZONE AS `Time zone`, EVENT_TYPE AS `Type`, EXECUTE_AT AS `Execute at`,
       INTERVAL_VALUE AS `Interval value`, INTERVAL_FIELD AS `Interval field`,
       STARTS AS `Starts`, ENDS AS `Ends`, STATUS AS `Status`,
       ORIGINATOR AS `Originator`, CHARACTER_SET_CLIENT AS `character_set_client`,
       COLLATION_CONNECTION AS `collation_connection`,
       DATABASE_COLLATION AS `Database Collation`
FROM information_schema.events WHERE 0;
```

与手写十五个 untyped 常量相比，直接投影 catalog 列可以继承既有 `TableDef` 类型。`WHERE 0` 保留空结果，也没有引入读取或调度真实事件的新能力。

列名和顺序只是第一层兼容。最终 frontend 测试还固定了几个容易在 wire 转换中丢失的属性：

- `Originator` 是 `MYSQL_TYPE_LONG`，并带 `UNSIGNED_FLAG`；
- `Execute at`、`Starts`、`Ends` 是 DATETIME；
- `Interval field` 使用 `MYSQL_TYPE_STRING`，并保留 `ENUM_FLAG`；
- 其余字符串列的名称、顺序、协议类型和最小显示宽度逐列检查。

这说明修复对象不是结果文本，而是从 plan expression 到 MySQL column definition packet 的完整元数据链。

## 测试怎样避免“planner 对了，线上包仍错”

planner 回归分别执行 `SHOW EVENTS`、`SHOW EVENTS FROM tpch` 和 `SHOW EVENTS IN tpch`，逐项比较 15 个结果列名。它覆盖语法变体，但还不能证明前端序列化没有改坏 flags。

`TestShowEventsWireMetadata` 因而继续调用 `colDef2MysqlColumn` 和 `makeColumnDefinition41Payload`，再把 COM_QUERY 的 column definition payload 解析回来，检查名称、类型、宽度和 unsigned/enum flags。测试不是只比较 Go 中间结构，也不是只运行一条 SQL 看零行。

三个 `statement_query_type` golden 文件同步从单列 `1` 改为十五列表头，覆盖不同语句上下文。其它 unsupported SHOW 的占位输出保持不变，修改范围仍限 `ShowEvents`。

## 评审没有多轮返工，但验收边界写得很清楚

本 PR 的提交演变主要是功能提交后同步 main，没有出现另一次“请求修改后修代码”的往返。最终批准评审独立对照了 issue #34360 的 15 列顺序和 golden 输出，确认 `WHERE 0`、Event Scheduler 不支持及其它 SHOW fallback 均未被扩大解释；评审也明确没有独立运行 MatrixOne 或 PHP。

作者在 PR 中报告两组 `-race`：专项命令跨 planner、frontend 共 25 项通过，较宽的 planner `TestShow` 命令共 178 项通过，另有 vet、lint、格式与 err-check。批准评审记录其对应 Exact Required CI 通过，这些是不同来源的证据，不应合并成“评审实跑全部测试”。

合并后的 issue QA 才补上真实客户端验收：QA 在 main 与 `4.2-dev` 的双 CN 环境使用 PHP 8.4.28 PDO/mysqlnd，切换模拟和原生预处理，确认两分支均为零行、15 列且列名顺序正确；其它三个 SHOW 控制项也保持多列。该 QA 未重新启动 MySQL 对比所有底层 flags，也没有验证事件调度执行。

原始复现见 [issue #34360](https://github.com/matrixorigin/matrixone/issues/34360)。

## 这次留下的检查项

- 验证空结果兼容性时同时断言 `columnCount`、列名、顺序、wire type 和 flags；`fetchAll()` 为空证明不了元数据正确。
- 不支持的功能可以保留空结果，但不要复用会泄漏占位表达式的通用 `SELECT 1 WHERE 0`；复用 catalog 类型并固定 schema。
- 将 planner、协议序列化、真实 PHP 客户端和 MySQL 全 flags 对照分开记录，同时明确“元数据兼容”不等于“Event Scheduler 已实现”。
