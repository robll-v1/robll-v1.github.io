---
title: "SHOW INDEX 把普通列名塞进 Expression，ORM 为什么就误判了：PR #34261 复盘"
date: 2026-12-10
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "MySQL Compatibility", "Query Planner", "Metadata"]
description: "普通索引列的 Expression 应该返回 SQL NULL，MatrixOne 却重复返回列名。修复虽然只改一行内部 SQL，却必须分清普通列、前缀索引、生成列和函数索引。"
---

执行 `SHOW INDEX FROM t_idx` 时，普通索引列的 `Expression` 返回了 `v`、`id`，而不是 SQL `NULL`。

这不只是展示格式不同。Doctrine、Laravel 和 migration diff 工具会用 `Expression IS NOT NULL` 判断索引是否为函数索引。普通列被填上列名后，客户端就可能把普通索引误分类，生成错误的 schema diff。

[PR #34261](https://github.com/matrixorigin/matrixone/pull/34261) 的生产代码只改了一行内部 SQL。真正需要分清的是：哪些索引部分应保留表达式，哪些必须返回 `NULL`，以及大量预期结果文件的变化是否都有解释。

## 一个混合索引就能看清错误

最小复现是：

```sql
CREATE TABLE t_idx (
  id INT PRIMARY KEY,
  v VARCHAR(20),
  KEY ix(v(8), id)
);
SHOW INDEX FROM t_idx;
```

普通列、主键列和前缀索引列都应该同时给出实际列名和 SQL `NULL` 表达式。错误与正确结果的对比如下：

```text
索引部分       Column_name   错误的 Expression   正确的 Expression
PRIMARY: id    id            id                  NULL
ix: v(8)       v             v                   NULL
ix: id         id            id                  NULL
```

MySQL 8.0 的规则是：只有函数索引部分才由 `Expression` 返回解码后的表达式，此时 `Column_name` 为 `NULL`。例如函数索引中的 `lower(v)` 应出现在 `Expression`，而不是把普通列名再复制一次。因此，不能把所有生成列都当成函数索引，也不能因为列带前缀长度就继续返回列名。

## 一行修改改变了规划结果的哪个分支

MatrixOne 的 planner（规划器）会把 `SHOW INDEX` 转成一条内部查询。顺着这条路径，我在 `buildShowIndex` 中看到：

```sql
if(hidden_generated,
   mo_show_visible_bin(attr_generated, 5),
   idx.column_name) as Expression
```

`hidden_generated` 表示该索引部分是否由隐藏生成列承载。真正的函数索引走第一个分支，解码并返回表达式；普通索引走 false 分支，却错误地把 `column_name` 又放进了 `Expression`。旁边的注释其实已经写明普通索引应该返回 `NULL`，实现与注释不一致。

修复前后的规划分支可以直接画成：

```text
修改前
  SHOW INDEX → 是否隐藏生成列？
                 是 → 解码表达式 → Expression
                 否 → 复制列名   → Expression（错误）

修改后
  SHOW INDEX → 是否隐藏生成列？
                 是 → 解码表达式 → Expression
                 否 → SQL NULL   → Expression
```

具体修改只是把 false 分支改为：

```sql
if(hidden_generated,
   mo_show_visible_bin(attr_generated, 5),
   NULL) as Expression
```

这样，普通列、前缀索引和可见生成列都返回 SQL `NULL`；真正由隐藏生成列承载的函数索引仍返回解码表达式。由于三个命令共享这条规划路径，行为同时作用于 `SHOW INDEX`、`SHOW KEYS` 和 `SHOW INDEXES`，不需要分别修三份逻辑。

## 两条直接证据

第一项是真实结果和结果类型检查。除了确认普通列的 `Expression IS NULL`，还检查结果列仍为 `VARCHAR`，并且 `NotNullable=false`。独立 MySQL 客户端探测覆盖混合索引、该谓词本身、SQL prepared execution，并与 `information_schema.statistics` 对照。这些检查区分了 SQL `NULL`、空字符串和一个仍声明为非空的伪 NULL 列，而不是只验证规划器生成的 SQL 文本。

第二项是预期结果变化与既有失败的对照。大量 BVT result 文件从列名改为 `NULL`，索引元数据脚本在同一实例连续检查两轮。扩展结果中的 optimistic transaction 脚本仍没有全绿，但干净 baseline 和修复版本失败的是同样的 42 条语句，失败处的索引结果行数也一致；其中 `Expression` 从列名变成 `NULL` 正是本次预期变化。因此，既不能写成“扩展检查全部通过”，也不能把这些已有失败算成本次回归。

合入目标是 `main`，不能把结论自动扩展到其他发布分支。原始问题见 [issue #34153](https://github.com/matrixorigin/matrixone/issues/34153)。

## 工程检查

- 索引元数据兼容性测试至少区分普通列、前缀索引、可见生成列和函数索引，并逐列核对 `Column_name` 与 `Expression`。
- 明确区分 SQL `NULL`、空字符串和结果列是否可空，再用客户端谓词与 `information_schema` 交叉验证。
- 大批量更新预期结果时，对剩余失败跑同版本 baseline 对照，逐条判断是预期输出变化还是已有失败。
