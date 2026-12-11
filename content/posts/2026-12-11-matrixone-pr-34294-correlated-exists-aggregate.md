---
title: "一个 < 把聚合组拆散后，HAVING 为什么把结果算成 0：PR #34294 复盘"
date: 2026-12-11
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Query Planner", "Correlated Subquery", "Distributed SQL"]
description: "关联 EXISTS 中的非等值条件被上拉到聚合上方时，inner key 被追加进 GROUP BY，原始分组在 HAVING 前被拆细。PR #34294 用 outer tuple domain 保留每个外层参数下的真实聚合语义。"
---

下面这条关联 `EXISTS`，MySQL 返回 **2**，`4.2-dev` 却返回 **0**：

```sql
SELECT COUNT(*)
FROM outer_t o
WHERE EXISTS (
  SELECT MAX(k)
  FROM inner_t i
  WHERE i.k < o.k
  GROUP BY i.g
  HAVING COUNT(*) >= 2
);
```

数据只有几行：`outer_t(k)` 是 `1, 2, 3, 4, NULL`，`inner_t(k, g)` 是 `(1,1), (2,1), (3,1)`。按 SQL 语义，外层 `3` 和 `4` 都应该命中。

我一开始先怀疑 `HAVING` 或 EXISTS 执行器。继续往下看才发现，结果在进入 `HAVING` 之前就已经被 planner（查询规划器）改坏了：原来的一个聚合组被拆成了多个小组。

[PR #34294](https://github.com/matrixorigin/matrixone/pull/34294) 修的是关联谓词上拉，而不是给错误结果补一个特殊判断。

## 外层键 3 的两行匹配，怎样变成两个失败组

旧 rewrite（子查询改写）会把 `i.k < o.k` 上拉，同时把 `i.k` 追加到聚合节点的 `GroupBy`。这个改动看似只是提前过滤，实际上改了分组键。

外层 `o.k = 3` 时，`i.k < 3` 恰好匹配 inner key `1, 2`，两行都属于 `g = 1`：

```text
外层键   匹配的 inner k   原始 SQL 的分组                 旧 rewrite 的分组
3        1, 2             (g=1): COUNT=2，通过 HAVING     (g=1,k=1): COUNT=1，失败
                                                         (g=1,k=2): COUNT=1，失败
4        1, 2, 3          (g=1): COUNT=3，通过 HAVING     三个 COUNT=1 小组，全部失败
```

外层 `2` 只有一行匹配，原本就不能通过 `COUNT(*) >= 2`；`1` 和 `NULL` 也没有可命中的组。因此，正确结果是 outer key `3, 4` 共两行，旧计划却把两个本可通过的组都拆成 count 1，最终返回 0。

等值关联条件不一定暴露这个问题，因为每个外层值通常只对应一个 inner key。非等值条件，以及不能证明一一对应的等值条件，会破坏这种假设。

同类上拉还会影响没有显式 `GROUP BY` 的隐式聚合：关联过滤提前执行后，空输入本应由聚合产生的一行也可能消失。

## 新计划按外层参数保存聚合范围

新的实现不再直接上拉这组关联条件，而是在 destructive pull-up（会破坏原分组的谓词上拉）之前，拦截跨越聚合的 `EXISTS / NOT EXISTS`。

它先建立 outer tuple domain（外层元组域：外层参数值的去重集合，保留 NULL），并用 `domainKey` 标识每个外层参数元组。domain 与真实 inner rows 仍按原始关联谓词连接；float、`NaN`、JSON 和 SQL equality 都保持原有语义。聚合键变为：

```text
original GroupBy + domainKey
```

这样，`g = 1` 是在某个具体 outer tuple 下聚合，而不是被所有匹配的 `k` 值拆散。最后通过 MARK join（标记连接：把是否存在匹配作为标记接回外层，而不是复制数据行）重新接回 EXISTS witness（存在性证据）。

省略其他节点后，两种逻辑计划的核心区别是：

```text
修复前：
  HAVING: COUNT(*) >= 2
    Aggregate: MAX(k), COUNT(*)
      GROUP BY: g, k                 ← 为提前过滤追加 k
      Input: 已按 k < outer.k 过滤

修复后：
  MARK join: 按 domainKey 接回 EXISTS 标记
    Domain: 去重的 outer.k，保留 NULL
    HAVING: COUNT(*) >= 2
      Aggregate: MAX(k), COUNT(*)
        GROUP BY: g, domainKey
        Join: inner.k < domain.outer.k
```

分布式执行时，各 CN（计算节点）的 partial aggregate（局部聚合：每个节点先计算自己那部分数据的中间结果）先按 `domainKey` 合并，再进入 `HAVING`，避免局部 count 被提前过滤。

隐式聚合还会补齐缺失 outer tuple 的聚合行，覆盖 `COUNT`、`SUM`、`AVG`、`MIN`、`MAX`，以及位运算和统计聚合。分页使用每个外层元组内的 `ROW_NUMBER()`，避免一个外层参数的分页影响另一个参数。

## 没有一刀切重写所有相关子查询

修复保留了已证明安全的精确等值路径，以及不受分组方式影响的快速路径。literal `LIMIT 0`（写死的零行限制）仍会直接短路，避免执行不可达聚合里的溢出表达式。

对于 `CASE` 等条件分支，已证明的 demand predicate（需求谓词：标明哪些行确实需要执行子查询的条件）会传入按组处理的 EXISTS domain，避免在不需要的行上提前求值。无法证明安全的 volatile range `HAVING`（含易变表达式的范围条件）或表达式 guard（保护表达式），则返回明确的 `20102 NYI`（尚未实现），而不是退回可能算错结果的改写。

范围边界也仍然存在：grouping-safe（分组安全：已证明改写不改变原分组、隐式聚合和空输入语义）、没有额外需求谓词、却带有不在允许列表内的本地过滤条件的查询，仍保留 `4.2-dev` 的旧上拉路径。例如带显式 `ESCAPE` 的 `VARBINARY LIKE/ILIKE`，并没有全部切到新路径。

## 验证看分组发生在哪里、局部结果在哪里合并

- 基线 `80c6e35897` 返回 0，修复后返回 2，命中的 outer key 是 `3, 4`。这直接对应上面的 count-1 错分组与正确分组。
- 两 CN AP 测试检查了执行过程：远端 CN 扫描后产生两份局部聚合，coordinator（协调节点）的 `MergeGroup` 以 **2 行输入、1 行输出**完成合并，然后才进入 `HAVING`。普通和 race 模式都走过这条路径，不只验证单机结果。

本 PR 合入 `4.2-dev`，对应的 `main` PR 是 [#34290](https://github.com/matrixorigin/matrixone/pull/34290)。

原始复现见 [issue #34001](https://github.com/matrixorigin/matrixone/issues/34001)。

## 这次留下的检查项

- 审查关联子查询上拉时，先核对原始 `GROUP BY` 和 `HAVING` 是否仍按每个外层参数计算，不要只看 join 后的行数。
- 分别测试非等值、重复 outer key、NULL、空输入和隐式聚合；等值控制用例通过，不能证明范围谓词安全。
- 分布式验证要确认局部聚合在 `HAVING` 前完成合并，否则单机正确仍可能掩盖多 CN 错误。
