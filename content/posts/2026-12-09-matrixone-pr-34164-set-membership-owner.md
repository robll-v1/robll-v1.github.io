---
title: "两个 CN 各算了一遍，INTERSECT ALL 就从 2 行变成 4 行：PR #34164 复盘"
date: 2026-12-09
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Distributed SQL", "Query Execution", "Correctness"]
description: "4.2-dev 上 EXCEPT 和 INTERSECT 的结果在多 CN 场景下重复。问题不在 hash 表本身，而在编译器把同一个集合操作交给了多个独立 owner。"
---

在一个两 CN 的回归里，`EXCEPT` 应该返回 1 行却返回了 2 行，`INTERSECT` 也重复了结果，`INTERSECT ALL` 更明显：预期 2 行，实际 4 行。

我没有先改 hash 表。每个 membership scope 使用的是自己的私有表，单看并发访问并不能解释这种整齐翻倍的行数。真正的问题出现在编译器构造执行图的阶段：它创建了多个独立 membership owner，同时把左右两边的完整数据都广播给了它们。

[PR #34164](https://github.com/matrixorigin/matrixone/pull/34164) 把全局集合判断收回到一个 owner，但保留了上游扫描和聚合的并行度。

## 一个最小例子就能解释根因

我用这组数据看 `INTERSECT ALL`：

```text
左表：7, 7, 7
右表：7, 7
```

正确结果应该是两行 `7`，因为 multiset intersection 取左右两边较小的出现次数。

如果有两个独立 worker，而它们都拿到了完整的左右输入，那么每个 worker 都会算出两行。把两个 worker 的输出拼起来，自然就是四行。

`EXCEPT` 和普通 `INTERSECT` 也受同一个问题影响，只是表现成 distinct row 被重复输出。每个私有 hash table 的局部结果都正确，错误在于执行图没有规定谁对全局集合结果负责。

源码里的 `Compile.compileMinusAndIntersect` 在非 single-scope 分支按 `Stats.Dop` 创建多个 scope，又没有做按 key 划分的全局归并。也就是说，这不是“并行计算后再汇总”的设计，而是“并行计算同一个全集后直接拼接”。

## 修复时只串行化必须全局判断的那一步

我没有把整个 plan 改成单线程，而是把 membership 阶段单独收束：

```text
并行 left scopes  ──> merge ─┐
                              ├─> 一个 membership owner
并行 right scopes ──> merge ─┘
```

`gatherSetMembershipInputs` 为两个输入分别建立 merge scope，再广播到同一个 owner。上游扫描和聚合仍然可以并行，只有必须基于全集做判断的集合操作收束到一处。

原来的 `hashKey` 仍然保留，#33969 对 canonical key 的投影和裁剪不受影响。dispatch 的修改只是拆出可复用的 broadcast helper，没有改变其他 shuffle 调用方的语义。

排查时还发现原来的 analyze control 连续设置了两次 left sender。新实现按左右输入分别设置，顺带修正了这个观测问题。

## 验证不仅看 SQL 结果，也看执行图

我加了两层回归。编译图测试检查对称输入、非对称输入、shuffle 标记、canonical key 和 single-scope 分支，确保最终只有一个 membership owner，并检查 mpool 注册没有泄漏。

PR 记录中，这组测试在 `-race -count=10` 下跑了 10 次，每次 8 个 subtests 都通过。

另一层是嵌入式两 CN SQL 测试。它先确认两个 CN 都处于 Working，并检查确实发生了 peer scan，再验证 `EXCEPT`、`INTERSECT`、`INTERSECT ALL`、NULL key、空右表，以及 AP/TP 模式下的 prepared re-execution。

修复前的控制运行复现了 2、2、4 行；修复后分别是 1、1、2 行。PR 记录为 9/9 个场景通过，同时通过 compile 包和相关 operator/pipeline 包的测试。

这次修改只针对 `4.2-dev`。`main` 已经通过早前的改动保持了单 owner 语义。另一个 remote-only 双子节点 set operator 的 codec 问题在 base revision 上也能复现，没有混入这个 PR。

还有一个需要如实保留的结果：最终 Required CI 的记录不是全绿，技术 approval 依据的是聚焦测试和代码复核，不能写成“最终 CI 全部通过”。

## 下次排查多 CN 结果异常，我会先查这三项

- 先用小数据判断是结果重复、丢失还是乱序，再检查是否存在多个全局语义 owner，而不是先怀疑 hash 表。
- 同时验证执行图和 SQL 结果。只看输出，很容易漏掉其他输入拓扑下的同类问题。
- 收束全局判断时保留上游并行度，并覆盖 NULL、空输入和 prepared 重跑，避免修复基数问题时引入计划生命周期问题。

最终实现见 [`6f9ca7a`](https://github.com/matrixorigin/matrixone/commit/6f9ca7af83f4eff5e4e40800003fcb2ca7ecebff)，相关原始问题见 [issue #34097](https://github.com/matrixorigin/matrixone/issues/34097)。
