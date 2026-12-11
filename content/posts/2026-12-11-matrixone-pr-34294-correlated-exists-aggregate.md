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

数据很简单：`outer_t` 是 `1, 2, 3, 4, NULL`，`inner_t` 是 `(1,1), (2,1), (3,1)`。按 SQL 语义，外层 `3` 和 `4` 都应该命中。

我一开始先怀疑 `HAVING` 或 EXISTS 执行器，最后才发现结果在进入 `HAVING` 之前就已经被 planner 改坏了：原来的一个聚合组被拆成了多个小组。

[PR #34294](https://github.com/matrixorigin/matrixone/pull/34294) 修的是这个 correlated-predicate pull-up，而不是给错误结果补一个特殊判断。

## 非等值关联条件为什么不能直接变成 GROUP BY

旧 rewrite 会把 `i.k < o.k` 上拉，同时把 `i.k` 追加到聚合节点的 `GroupBy`。

以外层 `o.k = 3` 为例，原始 SQL 应该在 `g = 1` 这一组里统计两个满足条件的 inner row：

```text
k = 1, 2  →  g = 1 的 COUNT(*) = 2  →  通过 HAVING
```

追加 `k` 后，分组变成：

```text
(g = 1, k = 1)  →  COUNT(*) = 1
(g = 1, k = 2)  →  COUNT(*) = 1
```

两个小组都被 `HAVING COUNT(*) >= 2` 过滤掉。外层 `4` 也一样，只是被拆成了三个 count-1 小组，所以最终结果是 0。

等值关联条件不一定暴露这个问题，因为每个外层值通常只对应一个 inner key。非等值条件，以及不能证明一一对应的等值条件，才会明确破坏原始分组。

同类 pull-up 还会影响没有显式 `GROUP BY` 的隐式聚合：关联过滤提前执行后，空输入本应由聚合产生的一行也可能消失。

## 修复改为按外层参数元组保存聚合域

新的实现不再直接把这组关联条件上拉，而是在 destructive pull-up 之前拦截跨越聚合的 `EXISTS / NOT EXISTS`。

核心思路是为外层参数建立一个 NULL-preserving 的 distinct tuple domain。每个外层参数元组都保留自己的 inner 聚合输入，再按：

```text
original GroupBy + domainKey
```

执行聚合。这样，`g = 1` 仍然是在某个具体 outer tuple 下聚合，而不是被所有匹配的 `k` 值拆散。

domain 与真实 inner rows 通过原始关联谓词连接，float、`NaN`、JSON 和 SQL equality 都按原有语义处理。分布式执行时，各 CN 的 partial aggregate 先按 domainKey 合并，再进入 `HAVING`，避免局部 count 被提前过滤。

隐式聚合还会补齐缺失 outer tuple 的聚合行，覆盖 `COUNT`、`SUM`、`AVG`、`MIN`、`MAX` 和 bit/statistics aggregate。分页则使用 per-tuple `ROW_NUMBER()`，最后通过 MARK join 重新接回 EXISTS witness。

## 没有一刀切重写所有相关子查询

这个修复保留了安全的 exact-equality 和 group-insensitive fast path，也保留 literal `LIMIT 0` 的零行短路，避免执行不可达聚合里的溢出表达式。

对于 `CASE` 等条件分支，已证明的 demand predicate 会传入 grouped EXISTS domain，避免在非需求行上提前求值。无法证明安全的 volatile range HAVING 或表达式 guard，则返回明确的 `20102 NYI`，而不是退回可能产生错误结果的 rewrite。

也有一个范围边界：grouping-safe、demand-free 且带非 allowlist local filter 的查询，例如带显式 `ESCAPE` 的 `VARBINARY LIKE/ILIKE`，仍保留 `4.2-dev` 的 legacy pull-up。这篇文章不把它们写成已经全部切换到了新路径。

## 验证重点放在 HAVING 之前和分布式合并点

基线 `80c6e35897` 返回 0，修复后返回 2，命中的 outer key 是 `3, 4`。

两 CN AP 测试进一步检查了计划执行过程：远端 CN 扫描后产生两份 partial aggregate，coordinator 的 `MergeGroup` 以 **2 行输入、1 行输出**完成合并，然后才进入 `HAVING`。普通和 race 模式都验证了这条路径，避免只证明单机结果正确。

PR 还记录了完整 `pkg/sql/plan` 的 2,088 个测试、包含 TPC-H 的聚焦 race tests、两轮 27-statement embedded BVT（12/12 result sets 与 teardown），以及 go vet、增量 golangci-lint、gofmt 和 diff check。

本 PR 合入 `4.2-dev`，merge commit 为 [`88605d5`](https://github.com/matrixorigin/matrixone/commit/88605d55a8201d267ce11b8e5138b22f184218a4)，对应的 `main` PR 是 #34290。

## 这次留下的检查项

- 审查关联子查询上拉时，先确认原始 `GROUP BY` 和 `HAVING` 是否仍按每个外层参数计算，不要只看 join 后的行数。
- 非等值、重复 outer key、NULL、空输入和隐式聚合要分别测试；等值控制通过不能证明 range predicate 安全。
- 分布式验证要检查 partial aggregate 在 `HAVING` 前完成合并，否则单机正确仍可能掩盖多 CN 错误。

原始复现见 [issue #34001](https://github.com/matrixorigin/matrixone/issues/34001)。
