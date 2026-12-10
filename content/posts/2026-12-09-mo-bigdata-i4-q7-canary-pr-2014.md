---
title: "一次调度猜想如何变成默认关闭的 Canary：PR #2014 复盘"
date: 2026-12-09
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Performance", "CI/CD", "A/B Testing"]
description: "Big Data 10Y 的 I4 是否能提前与 Q7 并行？从 43–54 分钟的历史估算开始，到最后一个默认关闭、证据不足就失败的 A/B 实验。"
---

四条 `Big Data 10Y` 历史记录里，I3 已经跑完，Q7 还在执行，I4 却继续等着。最短的空档是 46m56s，最长超过一小时。

当时看到这个时间线，我的第一反应是 DAG 里有一段可以省掉的等待。I4 依赖 I3 的输出，Q7 操作的是另一组表。让 I4 只等 I3、与 Q7 并行，纸面上每晚能省 43–54 分钟。

再往下查，我没有直接改定时任务。表不相交只能说明没有明显的表级写冲突，CPU、内存和存储仍然共享。更麻烦的是，普通的 `case_ids=I3,I4,Q7` 选定用例即使变绿，也不能证明 I4 和 Q7 真的重叠执行过。

[PR #2014](https://github.com/matrixorigin/mo-nightly-regression/pull/2014) 最后落地的是一个默认关闭的 A/B 实验，而不是一次调度切换。

## 历史时间线能说明什么

我先把四次同时包含 I3、Q7、I4、Q9 的运行列在一起。时间来自 GitHub Actions jobs API。

| Run | I3 结束到 Q7 结束 | Q9 结束到 I4 结束 | 估算可省时间 |
| --- | ---: | ---: | ---: |
| `47536912734`，attempt 2 | 1h03m53s | 52m04s | 52m04s |
| `47667709844` | 1h06m26s | 54m17s | 54m17s |
| `47366445464` | 1h11m37s | 43m14s | 43m14s |
| `47027091600` | 46m56s | 48m45s | 46m56s |

估算取两个空档中较小的那个。I4 提前后，I2 和 I7 仍然要等 Q9，所以不能直接把 I3 到 Q7 的整段间隔算成收益。

这里还有一个没有验证过的假设：I4 与 Q7 并行后，耗时不变。历史监控反而提醒我要谨慎。三个 CN 的内存上限都是 55 GiB，I3/Q7 阶段的峰值为 32.90–39.78 GiB，I4 单独运行时也有 34.04–40.72 GiB。一次 `main` 运行在 Q6 阶段到过 41.42 GiB。

这些不是 I4/Q7 并行时的测量值，不能拿来证明安全，也不能拿来证明会 OOM。它们只能说明“资源应该够用”这个方向不值得继续猜，必须实测。

## 我没有改原 DAG，而是加了一条实验路径

默认路径仍然是：

```text
I3 ──> Q7 ──> I4
```

手动打开 canary 后才变成：

```text
I3 ──> I4，同时 Q7 继续执行
```

`workflow_dispatch` 新增三个参数。`canary_i4_after_i3` 控制实验 DAG，`i4_control_timing` 在原 DAG 上记录控制组计时，`i4_baseline_completion_us` 用来传入控制组基线并计算差值。参数组合不合法时，在创建环境之前就失败。

A/B 计时也没有采用 job 的启动和结束时间。job 里还有 checkout、artifact 和环境操作，不能代表 SQL 执行窗口。最后使用的是 `system.statement_info` 中的服务端时间：

```text
i4_completion_after_i3_us
  = 最后一条 I4 SQL 的 response_at - 最后一条 I3 SQL 的 response_at
```

实验值减控制值如果为负，说明相对于 I3，I4 完成得更早。这个指标不等于整个 workflow 的墙钟收益。

## Review 找出了三个“看起来是 PASS”的问题

初版已经有 canary DAG 和 overlap witness，但评审用几个小夹具就把绿色报告打破了。

第一个是 54 GiB / 55 GiB 的 CN 内存样本。没有重启，也没有 OOM，原实现却照样 `PASS`，因为它只记录使用量，没有和每个 Pod 自己的 limit 比较。后来改成逐 CN 检查，使用率必须严格小于 80%。刚好 80% 也失败，缺少 limit 或有效样本同样失败。

第二个问题出在控制组。用户明确要求记录控制组计时，但选定计划缺少 I3、I4、Q7，或者报告里缺少 statement timing 时，旧逻辑仍可能成功，只是没有 `i4_completion_after_i3_us`。这种“请求了测量却没拿到结果”的情况现在会 `ABORT`，并在 plan resolution 阶段提前拒绝错误选择。

第三个问题更隐蔽。为了证明调度确实发生，我只看 I4 第一条 SQL 与 Q7 的交集，这个判断本身没错。但资源检查也用了同一个窗口。I4 后面还有 `SELECT COUNT(*)`，如果 Q7 仍在执行，第二条语句期间的内存峰值就可能被漏掉。

最后把两个窗口分开：第一条 SQL 的交集只负责证明并行开始；内存和 Pod 健康检查覆盖所有实际的 I4/Q7 SQL 交集，语句之间的空闲间隔不算。评审构造的“第二条语句内存尖峰”现在会失败，而只出现在空闲间隔的尖峰不会被误计入。

## 目前能确认和不能确认的结果

PR 初版记录了 850 个测试通过、4 个 fixture skip，以及 workflow 和 test-control 检查。后续修复又补了负例，最终评审在 `test_case_selection.py` 上记录了 44 passed、6 skipped。这些都是当时的离线验证记录，不是我在写这篇文章时重新跑出的结果。

所以，这个 PR 交付的是实验手段：服务端 SQL 计时、正向重叠证明、CN/TN 资源证据、重启和 OOM 检查，以及证据不足就失败的报告。它还不能证明并行后真的更快。

W13 规划里曾把原始模型折算成每周约 5.8 集群小时，但这个数字仍然假设 I4 耗时不变。配对的 TKE 控制组与实验组运行、实测时间差，以及是否修改默认定时 DAG，都留在 [issue #2006](https://github.com/matrixorigin/mo-nightly-regression/issues/2006) 后续处理。

## 下次再做调度优化，我会先检查这三项

- 用 SQL 执行区间证明并行，不要拿 DAG 连线或选定用例的绿色状态代替重叠证据。
- 至少加入“没有 OOM 但内存余量不足”和“请求了计时却没有结果”两个负例，它们都曾经让报告误报成功。
- 分开并行证明窗口和资源检查窗口，并确保两组实验使用相同的 MatrixOne、资产和 harness 版本。

最终实现见 [`cf288b19`](https://github.com/matrixorigin/mo-nightly-regression/commit/cf288b19cf25c91c3e20f0a5d198aa9a1ef4e640)。在配对实测出来之前，我仍然会保持 canary 默认关闭。
