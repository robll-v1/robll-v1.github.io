---
title: "SHOW INDEX 把普通列名塞进 Expression，ORM 为什么就误判了：PR #34261 复盘"
date: 2026-12-10
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "MySQL Compatibility", "Query Planner", "Metadata"]
description: "普通索引列的 Expression 应该返回 SQL NULL，MatrixOne 却重复返回列名。PR #34261 只改了一行 SQL，但验证覆盖普通列、前缀索引、生成列和函数索引。"
---

执行 `SHOW INDEX FROM t_idx` 时，普通索引列的 `Expression` 返回了 `v`、`id`，而不是 SQL `NULL`。

单看结果，这似乎只是展示格式不同。但 Doctrine、Laravel 和 migration diff 工具会用 `Expression IS NOT NULL` 判断索引是否为函数索引。普通列被填上列名后，客户端就可能把普通索引误分类，生成错误的 schema diff。

[PR #34261](https://github.com/matrixorigin/matrixone/pull/34261) 的生产代码修改只有一行。真正需要确认的是：哪些索引部分应该保留表达式，哪些必须变成 `NULL`，以及大量 golden result 的变化是否都属于预期。

## 先用混合索引把边界列清楚

最小复现可以这样写：

```sql
CREATE TABLE t_idx (
  id INT PRIMARY KEY,
  v VARCHAR(20),
  KEY ix(v(8), id)
);
SHOW INDEX FROM t_idx;
```

MySQL 8.0 中，主键的 `id`、前缀索引的 `v(8)` 和普通的 `id`，都应该满足：

```text
Column_name = 实际列名
Expression  = SQL NULL
```

只有函数索引部分才应该由 `Expression` 返回解码后的表达式，此时 `Column_name` 反而为 `NULL`。因此，不能简单地把所有生成列都当成函数索引，也不能因为存在前缀就继续返回列名。

## 根因就在 `buildShowIndex` 的 false 分支

我顺着 planner 生成的查询看到：

```sql
if(hidden_generated,
   mo_show_visible_bin(attr_generated, 5),
   idx.column_name) as Expression
```

普通索引部分走了最后一个分支，于是 `Expression` 直接重复了 `column_name`。更直白的是，旁边的注释已经写明普通索引应该返回 `NULL`，实现和注释并不一致。

修复就是把 false 分支改成：

```sql
if(hidden_generated,
   mo_show_visible_bin(attr_generated, 5),
   NULL) as Expression
```

这样，普通列、前缀索引和可见生成列都返回 SQL `NULL`；真正由隐藏生成列承载的函数索引部分仍返回解码表达式。

这个函数是共享 planner 路径，所以行为同时作用于 `SHOW INDEX`、`SHOW KEYS` 和 `SHOW INDEXES`，不需要分别修三份逻辑。

## 一行修改也要验证结果类型

如果只做字符串替换，很容易漏掉结果列的 nullability。新增测试除了检查列名是 `Expression`，还确认结果类型仍为 `VARCHAR`，并且 `NotNullable=false`。

这个检查很重要。客户端要判断的是 SQL `NULL`，不是空字符串，也不是一个仍然声明为非空的伪 NULL 列。

独立 MySQL-client probe 还覆盖了混合索引、`Expression IS NULL` 谓词、SQL prepared execution，并与 `information_schema.statistics` 对照，避免只验证 planner 生成的 SQL 文本。

## Golden 更新很多，但不能全用“符合预期”带过

这次 diff 里大部分是 BVT result 文件，因为普通索引的 `Expression` 都从列名变成了 `NULL`。PR 记录的验证包括：

- planner 包测试、`-vet=all` 和增量 golangci-lint；
- index metadata BVT 在同一实例连续跑两轮，每轮 88 个检查通过，并确认 teardown；
- 四个相关 BVT 脚本共 592 个检查通过；
- 43 个更新过的扩展 BVT case 中，42 个通过，共 8,232 个检查，并保留已有 skip。

剩下一个 optimistic transaction 脚本没有全绿。它在干净 baseline 和修复版本上失败了同样的 42 条语句，失败的索引结果行数也一致；其中 `Expression` 从列名变成 `NULL` 正是本次预期变化。因此，这个 PR 不能写成“扩展 BVT 全部通过”，但也不应把已有失败算成这次回归。

合入目标是 `main`，merge commit 为 [`cda3c742`](https://github.com/matrixorigin/matrixone/commit/cda3c7425a17475ead23ad06d9c12a39450aa096)。

## 这次留下的检查项

- 对索引元数据做兼容性测试时，至少覆盖普通列、前缀索引、可见生成列和函数索引，不能只测一个普通表。
- 明确区分 SQL `NULL`、空字符串和结果列 nullability，并用客户端谓词与 `information_schema` 交叉验证。
- 大批量更新 golden 时，对剩余失败跑同版本 baseline 对照；不要用“结果变化符合预期”替代完整的失败归因。

原始问题见 [issue #34153](https://github.com/matrixorigin/matrixone/issues/34153)。
