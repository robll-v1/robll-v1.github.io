---
title: "并发 CN 负载下，DOP 不是越大越快：PR #35827 复盘"
date: 2026-12-24
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "DOP", "Concurrency", "Vector Index"]
description: "PR #35827 为隐式单 CN AP 查询引入按活跃查询数分配的 DOP 预算，保留显式 max_dop 与多 CN 路径，并用混合负载和 IVF 对照记录收益与回退。"
---

[issue #35402](https://github.com/matrixorigin/matrixone/issues/35402) 的 nightly 观察很反直觉：PRE mixed P95 从历史中位数 5.821 秒变成 12.379 秒，增加 112.7%，QPS 却从 5.03 升到 7.81。P50 也升高，而 standalone nqft 没有同样回退。

这组 TKE 数据来自 1 TP + 2 AP CN 的 nightly，不是隔离 bisect。历史样本本身已有两次超过 11 秒，请求构成变化也可能掩盖单类延迟，所以不能据此宣布某个提交就是首次坏点。

[PR #35827](https://github.com/matrixorigin/matrixone/pull/35827) 给出的是另一个可控制的资源模型：在 16 核单 CN 上同时运行 5 条 qvec 与 5 条 nqft，隐式 `ExecTypeAP_ONECN` qvec 各自按 `ncpu=16` 编译 build-side scan，最多形成 `5×16=80` 条 CPU-bound pipeline，即 5 倍超订。这个模型解释了实验中的 CPU 争抢，但不能单独证明原 TKE nightly 只有这一个根因。

## 最终机制：每个 CN 记活跃数，每个查询有自己的预算

CN service 注册一个 lock-free `QueryConcurrencyTracker`，用 atomic counter 记录已 admission 的本地查询。只有 `ExecTypeAP_ONECN` 且 `qry.MaxDop<=0` 的隐式查询获取 slot；预算是 `ceil(ncpu/active)`，夹在 `[1,ncpu]`，而 `active<=1` 返回 0，继续走原始单查询路径。

物理 `c.ncpu` 不再被临时改写。新的 `effectiveNCPU()` 只把 query budget 传给 `CalcQueryDOP`、本地 fanout、partition owner、recursive CTE worker、Sirius reader 与 local index-search reader；scheduler 也只缩私有 local worker copy，不改变物理 placement 或节点身份。

context 中的 generation marker 让 nested internal SQL 和同代 retry 借用仍存活的本地 slot，避免重复计数；跨 CN、过期 marker 不借用。`dopReleased.Swap(true)` 选出唯一清理者，在 compile error、panic、Run、Release、Reset、pool reuse 与 Sirius decline 等出口释放 owner slot。

边界同样重要：TP、`ExecTypeAP_MULTICN`、显式 `max_dop=1` 或更大值、无 CN runtime 的调用都不参加自适应。这里不是全集群公平调度器，只是 CN-local、admission 时可见并发下的并行度预算。

## 评审演变：实现通过之后，还缺直接受影响路径的证据

早期评审核对 tracker、释放协议与 120 种离线 completion order，没有独立 native benchmark。随后质量复核发现 local IVF index-search readers 也改用 effective CPU：16 核 5 个活跃查询时五个对象可由 5 readers 变 4，16 个活跃时可变 1，因此仅有 ANLI 数据不够覆盖索引验收。

这次 request changes 明确是“证据缺口”，不是已证实的性能回退。作者没有改代码，而是补上 wiki_all 1M IVF PRE 的同机 base/head 对照、recall 与 unaffected controls，批准评审才关闭缺口。最终评审仍只做源码比较和离线算术，没有独立重跑 benchmark。

## 实测收益是有条件的，不能写成普遍加速

作者在 16-thread Linux/x86_64、相同快照、交替 A/B 与 B/A、5 秒预热和 30 秒 steady window 下报告 151,225 次完成、0 error。PRE mixed 5+5 中，qvec QPS `157.03→163.20`（+3.9%）、P95 `41.15→38.69ms`（-6.0%）；nqft QPS `124.17→140.63`（+13.3%）、P95 `53.99→47.33ms`（-12.3%）。这些是作者实测，不是评审复测。

同一份作者数据里，idle qvec 1T QPS -1.7%、P95 -2.3%；live EXPLAIN 在 16 核 idle 时因只有 15 blocks 显示 `dop=15`，5 查询重叠时变 `ceil(16/5)=4`，drain 后恢复 15，显式 `max_dop=2` 始终为 2。DOP 生命周期有直接观测，CPU 超订减少则是机制与预算的推断，不应混成 profile 结论。

补做的 wiki_all 对照覆盖 26 个 timed arms、26,000 次查询，filtered PRE recall@10 均为 0.8694，未出现失败查询或 filter-failing row。可是吞吐并非全绿：One-CN 5T 两轮 QPS 分别 -12.9%/-10.7%，8T 为 +17.4%，16T 为 -7.9%，并记录单臂 p99 `38.32→161.26ms` 的尾延迟。

这些窗口只有约 1.2–1.6 秒，宿主机还有 `wa=12–21%` 的背景 I/O；未走自适应的 AP_MULTICN stock control 也在 -26.4% 到 +34.7% 间波动。因此不能把每个差值都归因于 patch。5 readers 变 4 带来的 work-unit granularity 是作者记录的设计权衡解释，不是独立测出的普遍规律。

Required CI 在所审版本通过；TKE fallback job 的 47,439 查询 0 error 只提供稳定性证据，因为它部署了 3 个 TP CN，不是原始 1 CN A/B。原 nightly 的 P95 预算仍需部署级复验，本次 gh 核对时 issue 仍为 OPEN。

## 还未被这些数字覆盖的边界

作者在 wiki_all 62-entry-block 场景另记录了以下 live reader 变化，同样是作者观测而非评审复测：

| 场景 | Base readers | Head readers |
|---|---:|---:|
| idle 1T，隐式 DOP | 5 | 5 |
| 隐式 5T | 5 | 4；不足 5 条重叠时可为 5 |
| 隐式 16T | 5 | 1–2 |
| 7 条隐式背景下显式 `max_dop=2` | 2 | 2 |
| 负载 drain 后 | 5 | 5 |

预算在 admission/compilation 根据当时活跃数计算，不是执行期间持续反馈的控制回路；并发在稍后增加或减少，不能据此假定已运行 pipeline 会动态重配。

`active>ncpu` 时预算仍至少为 1，所以它是降超订机制，不是全局硬并发上限或排队系统。

其他 CN 的活跃查询也不进入本地 counter，集群级公平性和原 TKE 拓扑下的收益仍未由这组单 CN 数据证明。

## 这次留下的检查项

- DOP 测试同时观察 admission 时 active、实际 scan/readers、显式 max_dop、AP_MULTICN、nested SQL、retry 与 drain 后恢复，不能只看一条查询的峰值 QPS。
- 并发 benchmark 固定快照、缓存、顺序和时间窗，分别报告各类请求 P50/P95/P99、错误与 recall；stock control 的噪声和负收益不得隐藏。
- tracker 清理必须覆盖所有 terminal path 和 pool reuse；作者性能数据、评审离线算术、CI 与原 TKE 部署验收分别署名。
