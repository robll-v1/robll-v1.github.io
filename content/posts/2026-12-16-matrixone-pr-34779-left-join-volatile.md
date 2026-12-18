---
title: "LEFT JOIN 右表没被读取，为什么 NEXTVAL 还是不能少执行：PR #34779 复盘"
date: 2026-12-16
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Optimizer", "LEFT JOIN", "Sequence"]
description: "主键匹配只能证明 LEFT JOIN 右表最多产生一行，不能证明右子树没有副作用。PR #34779 在消除 JOIN 前检查完整右子树，保留 NEXTVAL、执行错误与确定性路径的优化空间。"
---

一条 `LEFT JOIN` 的右表没有列被最终读取，join key 又是右表主键，优化器是不是就可以直接把整个右子树删掉？

下面这个例子证明不行：

```sql
SELECT CAST(NEXTVAL('s') AS SIGNED) AS n
FROM l
LEFT JOIN (
  SELECT id FROM r WHERE NEXTVAL('s') = '1'
) rr ON l.id = rr.id;
```

默认优化后，执行计划只剩左表 `Table Scan`，查询返回 `n=1`，sequence 也停在 1。只关闭 `removeEffectLessLeftJoins`，同一条 SQL 返回 `n=2`，sequence 状态变成 `(last_seq_num, is_called) = (2, 1)`。

差别来自右 scan filter 中那一次 `NEXTVAL`：它在原查询里应该执行一次，外层 projection 再执行一次。JOIN 被删掉后，第一次求值也一起消失了。

[PR #34779](https://github.com/matrixorigin/matrixone/pull/34779) 修的正是这条路径。问题不在主键唯一性判断，而在于把“行数不受影响”误当成了“执行效果完全不受影响”。

## HashOnPK 只证明 cardinality，不证明 effectless

右表主键匹配能保证每个左行最多匹配一个右行；如果最终结果也不读右列，那么删掉 JOIN 不会改变结果行数。这是 `removeEffectlessLeftJoins` 成立的基础。

但 SQL 执行不只有行数：

- `NEXTVAL` 会推进持久化 sequence 状态；
- volatile expression 可能让同一查询前后的值不同；
- 不存在的 sequence 本应报错；
- 到达 sequence 上限时也本应报错，而不是因子树被删掉变成成功。

此前 #34342 已经在当前 JOIN 的 `OnList` 上检查 volatile function，防止 ON 条件里的副作用被直接删除。但这次 filter 已经被 push down 到右侧 `TABLE_SCAN.FilterList`，当前 JOIN 的 ON 检查看不到它，唯一性证明也继续通过，于是右子树仍被替换成左孩子。

因此，问题不是原 ON guard 写错了，而是它的覆盖范围没有包含优化器后续放置表达式的位置。

## 最终只加五行，但检查对象变成整个右子树

最终修复在用左孩子替换 JOIN 前增加：

```go
if builder.planSubtreeContainsVolatile(node.Children[1], nil) {
    goto END
}
```

这里检查的是完整 right input，而不只是 `OnList`。因此 scan filters、projections、subquery expressions 和 nested joins 中的 volatile expression 都能阻止这次消除。

原有的 ON volatile 检查和 constant diagnostic 检查继续保留。缺失 sequence 的 `1146`、到达 sequence 上限的 `20101`，都不能因为 JOIN 被删掉而消失。

这个修复也没有把所有 LEFT JOIN elimination 一刀切关闭：

- 右侧是 `id > 0` 这类 deterministic filter 时，仍允许消除；
- 只有保留的左侧包含 volatile expression 时，不应阻止优化，因为左子树本来就会继续执行；
- 非主键匹配、右列被引用等原有排除条件不变。

所以真正新增的判断是：**右子树在行数上可被忽略时，其中是否仍有必须发生的求值。**

## 验证结果要同时看值、状态和错误

这条修复只改五行 guard，但回归不能只比较最终返回值。原 issue 已经给出几组很有用的对照：

| 场景 | 错误消除后的结果 | 保留右子树的结果 |
| --- | --- | --- |
| 基本 scan filter | `n=1`，sequence 1 | `n=2`，sequence 2 |
| nested derived table / CTE | `n=1`，sequence 1 | `n=2`，sequence 2 |
| 两次 volatile filter 调用 | 少执行对应调用 | 返回值和 sequence 均走到 3 |
| sequence 到达 MAXVALUE | 错误被隐藏，查询成功 | 返回 `20101` |
| 右 filter 引用不存在的 sequence | 错误被隐藏，查询成功 | 返回 `1146` |

修复后的 SQL regression 同时检查返回值和 `(last_seq_num, is_called)`，避免只验证“现在变成 2”却让 sequence 内部状态仍然不对。

planner 侧的五个 counterexamples 在修复前失败，修复后完整 `pkg/sql/plan` 和 16 个 focused `-race` tests 通过。默认优化与 `removeEffectLessLeftJoins=1` 对照中，基础 reproducer、nested derived tables、CTE、两次 filter 调用和两类错误均一致；deterministic control 的 EXPLAIN 仍确认 JOIN 被消除。

作者在 `3cbc89ad6a` 的同一个 fresh single-CN 进程上运行 `sequence/issue_34755.sql` 两次，均为 **12/12 PASS**。正式评审曾只卡在 teardown 证据：第一次结束后、第二次开始前，以及第二次结束后，独立 MySQL 连接查询 `issue34755` schema count 都为 0，避免 fixture 开头的清理语句掩盖首轮残留。

最终评审对应 `0c65e277`，确认有效 guard 和三个 regression 文件与已验证版本一致，Required CI 通过；评审核对的是源码和 CI，没有独立重跑 SQL，也没有为该 case 单独建立一份 named CI receipt。`go vet` 和 full-repository static checks 则来自作者报告。

原始问题见 [issue #34755](https://github.com/matrixorigin/matrixone/issues/34755)。

## 这次留下的检查项

- 唯一性、匹配率和行数证明只能说明 cardinality，不能自动推出子树没有副作用。
- 消除 plan subtree 前，要沿 pushdown 后的实际位置检查 filter、projection、subquery 和 nested join，而不只看当前 JOIN 的 ON。
- volatile 回归同时验证结果值、持久状态与预期错误，并保留 deterministic elimination 和 left-only volatile 两个正向控制。
