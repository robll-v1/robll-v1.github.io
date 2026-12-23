---
title: "DECIMAL 数值是对的，Superset 为什么仍然报错：PR #35114 复盘"
date: 2026-12-19
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "DECIMAL", "MySQL Protocol", "Prepared Statements"]
description: "PR #35114 将 DECIMAL 结果列的 wire type 从 legacy 0 统一为 NEWDECIMAL 246，贯通文本、prepared 与缓存元数据，同时保持数值编码、精度、scale 和入参处理不变。"
---

一条标量 DECIMAL 查询返回了正确数值，PyMySQL 的 `cursor.description` 却暴露了另一个差异：

```text
MatrixOne：('metric_value', 0,   ..., 26, 26, 6, False)
MySQL：    ('metric_value', 246, ..., 26, 26, 6, False)
```

0 是 legacy `MYSQL_TYPE_DECIMAL`，246 是 MySQL 8 使用的 `MYSQL_TYPE_NEWDECIMAL`。[issue #30283](https://github.com/matrixorigin/matrixone/issues/30283) 中，Superset/PyMySQL 根据 type 0 进入另一个 Decimal mutator 路径，尝试修改不可变 tuple，最终报 `'tuple' object does not support item assignment`。

这里不应把客户端行为本身写成正确；MatrixOne 的 legacy metadata 选择触发了这条客户端缺陷路径。返回现代 MySQL 元数据既改善协议兼容，也避开该路径。

[PR #35114](https://github.com/matrixorigin/matrixone/pull/35114) 将 main 的修复 backport 到 `4.2-dev`，只修改结果列元数据的类型字节。

## 根因是 outgoing type byte，不是 DECIMAL 运算或存储

decimal64、decimal128、decimal256 的结果都可能在 frontend 被映射成 `MYSQL_TYPE_DECIMAL`。数值 precision、scale 和实际编码都正确，所以普通命令行查询很难暴露问题；只有读取 column definition 的驱动和 ORM 才能稳定复现。

最终代码把 outgoing DECIMAL column type byte 归一为 `MYSQL_TYPE_NEWDECIMAL (246)`。fresh prepare 与 cached prepared metadata 复用同一个 serializer，避免第一次 EXECUTE 类型为 246、缓存命中后又退回 0。

修改范围保持狭窄：

- precision、scale、flags 和 packet layout 不变；
- binary row 中的 DECIMAL 值编码不变；
- incoming DECIMAL 参数处理不变；
- 额外比较发生在每个元数据字段，不是每一行数据。

因此，这项修复不是 DECIMAL 数值算法或存储格式升级。

## 文本、预处理与缓存必须共享同一观察点

新增 wire regression 不只调用一个 Go helper，还覆盖 ColumnDefinition、普通 SQL plan、PREPARE、缓存元数据和 binary result packet。这样才能证明类型修正穿过了实际发布路径。

正向控制同时检查数值和元数据，例如 `DECIMAL(24,6)` 的 `1.123456` 保持 scale，NULL、聚合和不同宽度不被改变。非法 DECIMAL 定义仍按原规则报错，错误后同一连接继续执行 CAST，仍应返回 type 246 和正确值。

Data Branch DIFF 已能同时接受 type 0 与 246，那是另一条历史修复链；本 PR 不应借修改普通 SELECT 元数据去改写其兼容输入逻辑。

## main 的驱动证据不能替代 4.2-dev 实测

作者在 PR 中报告 frontend focused `-race -count=5` 共 290 个 top-level tests 和 1,425 个 subtests 通过，静态检查通过。批准评审核对固定源码和 patch，确认 Exact Required CI 通过；评审明确说明，main 的 driver 证据只能佐证相同生产改动，不是新的 `4.2-dev` PHP/mysqlnd 运行。

issue 后续 QA 在 main 用 PyMySQL 检查普通 SELECT、宽度/符号/NULL、聚合和 SQL PREPARE/EXECUTE，type 都为 246，数值和 scale 保持，非法精度后连接可复用。这份记录与本次 backport 是不同分支的证据，不能合并写成“4.2-dev 已完成真实驱动验收”。

## 这次留下的检查项

- DECIMAL 回归同时断言 numeric value、precision/scale、wire type 和 flags，不能用结果文本正确代替元数据正确。
- 普通查询、fresh prepare、缓存 prepare 和 binary row 分层验证，确保只改 column definition，不改值编码或入参。
- 区分客户端缺陷、服务端协议差异和其他 Data Branch 修复；main 驱动证据不能替代目标分支实测。
