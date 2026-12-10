---
title: "同样的向量查询，为什么每次留下的候选行都不一样：PR #34181 复盘"
date: 2026-12-10
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Vector Index", "IVFFlat", "Distributed SQL"]
description: "多 CN 的 IVFFlat POST 查询在分数并列时会随调度顺序留下不同候选行。修复需要让 raw distance 和物理主键贯穿每一个 Top-K 截断点。"
---

同一个 IVFFlat `POST` 查询，在多 CN 上重复执行，返回的候选行集合却可能不同。问题不只是顺序变化，而是有些行这次被保留，下次就被丢掉了。

我先检查了原始 Nightly run-7 artifact，想从里面找出第一次分叉的位置，但 artifact 没保留那些分叉行的 row ID 和 score，无法只靠它还原现场。接下来的定位只能回到执行路径和可控的两 CN 复现。

[PR #34181](https://github.com/matrixorigin/matrixone/pull/34181) 最后确认的根因是：多个有界 Top-K 阶段都只按 distance 排序。分数并列时，谁先到达，谁就可能留下。

## 只修最后的 ORDER BY 没有用

一个简化场景就能说明问题。假设 `K=200`，但有 260 行共享最小 distance。

score-only 的堆必须先淘汰 60 行。如果数据块到达顺序变化，被淘汰的 60 行也会变化。最后再加 `ORDER BY score, pk`，只能整理已经留下的 200 行，无法把提前丢掉的行找回来。

所以我没有只在最终结果层补主键，而是把截断点逐个列出来：

```text
centroid 选择
  → storage Top-K
  → 每个 CN 的候选 Top
  → coordinator MergeTop
  → join 后的最终 Top / LIMIT
```

这些地方必须使用同一个全序，否则总有一个阶段能再次引入不确定性。

## 排序键需要保留 raw score 和物理主键

我最后采用的顺序是：

```text
(raw distance ASC, physical source PK ASC)
```

这里有两个细节不能省。

第一，SQL 最终展示的 score 不一定能代表原始距离。精度转换或投影可能让不同的 raw score 变成相同的可见值，所以规划层和 table function 会在需要时额外携带 `__mo_ivf_raw_score`。

第二，主键必须按物理来源的比较规则处理。二进制 `VARCHAR`、float，以及组合主键的 `__mo_cpkey_col`，都不能用各自不同的本地解释。否则 storage、CN worker 和 coordinator 仍然可能对同一组行给出不同顺序。

CPU centroid 路径也补了相同类型的处理：距离相同的 centroid 按 `centroid_id` 升序，NaN score 在 `K=1`、`K>1` 和 cursor 耗尽时统一跳过。GPU 路径不在本次修改范围内，我没有把它写成已支持。

## storage Top-K 的修改最大，也最容易影响性能

storage reader 现在用一个有界的 `K`-slot typed heap，按 `(vec_dist, source_pk)` 决定候选是否保留。主键只在比较需要时加载，仍然保留原有的延迟物化设计。

同时还处理了几个生命周期细节：appendable read 的列裁剪、空 selection 时跳过 payload I/O，以及 end、rebind、close、error 时的 rank state 清理。生成的 `vecf32_from_base64` / `vecf64_from_base64` probe 在副本上折叠，避免优化 reader 时修改共享的 plan expression。

不能下推 storage 时，搜索 SQL 也会显式带上 entries 的物理主键，避免 fallback 又退回 score-only。

这组改动让不同路径都能使用同一排序键，但也带来了一个真实的性能代价。

## 100% 并列的输入为什么反而慢了 70%

本地端到端 POST SQL 的结果比较平稳：distinct score 的中位耗时从 2.362ms 到 2.342ms，best-score tie plateau 从 1.916ms 到 1.933ms，差异都很小。

block-reader microbenchmark 则不同：

| 输入 | 修改前 | 修改后 |
| --- | ---: | ---: |
| distinct scores | 520,330 ns/op | 538,431 ns/op |
| 100% 同分、PK 降序 | 503,311 ns/op | 859,831 ns/op |

第二组慢了 **70.83%**。我没有把它当成可以忽略的小波动，因为这里正好暴露了旧实现的错误“高效”。

在 PK 降序、所有 distance 相同的输入里，旧 reader 先用先到的一批行填满堆，后面的 block 因为没有更小 distance 而被整块忽略。新实现必须比较物理 PK，所以第二个 block 中更小的 PK 会不断替换当前候选。额外的比较和替换就是正确性需要的成本。

输出仍然受 `K` 限制，变慢不是因为结果集失控，而是因为以前有些正确行根本没有机会进入候选。

## 验证到哪里为止

PR 记录了相关 plan、objectio、reader、IVFFlat、compile 和排序组件的 unit/race tests。嵌入式两 CN 回归强制在两个 CN 上使用 storage Top-K，并检查 rank-260 候选截断和 rank-200 最终结果。

最终评审记录了 Required CI，以及精确选择的两 CN BVT **13/13 和 58/58** 通过。作者提供的性能测量和聚焦 F64 检查没有由评审独立重跑，这里保留原来的证据归属。

后续兼容性审计把 merge commit `80c6e35` 上的结果定为 **CONDITIONAL PASS**。本地 adversarial 和 race 检查已经通过，但原始的 **715,679 行、15 轮、多 CN ANLI TKE** 重放仍未完成，issue 也继续保持开放。冷缓存、GPU centroid 和 worker 分配稳定性同样不在这次验收范围内。

## 这次留下的检查项

- 遇到“有时结果不同”的 Top-K，先列出所有截断点，再检查每个截断点是否使用同一个全序，而不是只修最终排序。
- 并列测试必须比较行身份和结果集合，不能只看排序后的前几行；raw score 与物理主键都要保留。
- 性能报告里保留 100% 同分、PK 降序这类反例，并解释额外工作来自正确候选替换，而不是把旧实现的少做事当成性能优势。

最终实现见 [`0d788d5`](https://github.com/matrixorigin/matrixone/commit/0d788d599a26a970438a9fc6867c7398f3b60662)，原始问题与后续重放要求见 [issue #34122](https://github.com/matrixorigin/matrixone/issues/34122)。
