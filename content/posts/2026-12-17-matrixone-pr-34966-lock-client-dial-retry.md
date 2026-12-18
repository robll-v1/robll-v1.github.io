---
title: "把 5 秒拨号拆成 2+2.8 秒，为什么可能让 Unlock 永远失败：PR #34966 复盘"
date: 2026-12-17
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "LockService", "MORPC", "Timeout"]
description: "PR #34966 为 CN lock client 的首次 TCP dial 留出重试时间，并通过代际级 fallback 避免慢连接在 Unlock 清理路径上反复拿到不够长的两个时间窗。"
---

TKE 的一次 TPCH 1T cleanup 中，AP CN 执行：

```sql
DROP DATABASE IF EXISTS tpch_1000g;
```

最终客户端收到：

```text
init remote connection failed, retry later: dial tcp4 ...:6003: i/o timeout
connect to remote failed: rpc timeout
ERROR 20500 (HY000): rpc timeout
```

日志能确认的是 AP CN 到 TP CN LockService 的 TCP 建连超时，不能直接推出 deadlock、丢包或服务端 accept 过慢中的任何一个根因。两轮查询和 golden checks 已通过，客户端报错本身也不能证明数据库最后是否还存在。

[PR #34966](https://github.com/matrixorigin/matrixone/pull/34966) 没有声称修好 TKE 网络，而是修正 MORPC 冷连接的时间预算：不要让第一次 TCP dial 独占完整 5 秒，导致连一次重试机会都没有。

## 默认 5 秒是总预算，不应天然等于单次 dial 超时

新的 CN lock client backend 建立时，原实现可能把完整 5 秒 connect budget 都耗在第一次 TCP dial 上。等它返回 timeout，总 deadline 也到了，调用方直接得到 `20500`，MORPC 无法尝试第二条连接。

修复只针对 ordinary CN `lock-client` 的 initial connect：在预算能容纳两次尝试时，把第一次 dial 限制为 2 秒，失败后等待 200ms，默认 5 秒预算约剩 2.8 秒给下一次 dial。

```text
原始：single dial 最长 5s → 到期，无重试
现在：first dial 2s → backoff 200ms → next dial 约 2.8s
```

如果第一次快速失败、第二次拨号 1.5 秒成功，模拟时钟下总耗时约 3.7 秒，而原路径会在 5 秒时报错。持续 timeout 仍在每次 backend creation 的 5 秒预算耗尽时返回 `ErrRPCTimeout`，不是无限重试。

这个 cap 有明确边界：

- 只影响 initial connect，已有 backend 的 reconnect 保留原 backoff 和 queued-write handling；
- backend 尚未发布、任何 lock request 尚未发送时进行重试，因此 initial 阶段没有等待中的 write 需要失败通知；
- control、active transaction、validation、keeper client 和 TN allocator 不改拨号策略；
- 显式 per-attempt limit 和整体 deadline 仍然生效。

## 同一 transport 还承载 Unlock，时间窗缩短就不只是首次延迟问题

评审指出的反例很直接：如果冷 replacement connection 持续需要 3–4 秒才能建立，它在原始 5 秒窗口里本可成功，但在新策略下，2 秒和约 2.8 秒两个窗口都不够。

如果这只是第一次 Lock 的延迟取舍，还可以作为已知风险讨论；但 ordinary lock client 同时承载 `Unlock`、`BatchUnlock` 和 `GetBind`。远端事务清理会在同一个 binding 上重试 timeout，每次 replacement backend 都重复相同拆分，就可能始终拿不到一次完整 5 秒机会。

此时影响不再只是“本次调用失败”：closing transaction 必须保留到收到 Unlock acknowledgement，remote binding 也不能提前退休。每次都重建、每次都拆成两个过短窗口，清理就可能无法向前推进。

所以后续修复不能简单把 2 秒改成 3 秒。任何固定拆分都可能存在“原窗口能成功、两个子窗口都不够”的延迟区间，需要给后续恢复一次完整拨号机会。

## 耗尽一次预算后，同一代际取消首次 dial cap

最终方案在 MORPC client 的 `backendGeneration` 中记录 `connectTimedOut`，由 client mutex 保护：

1. backend creation 因 `ErrRPCTimeout` 耗尽预算时，当前 generation 标记 `connectTimedOut=true`，原错误仍返回给所有 coalesced waiters；
2. 同一 client、同一 remote generation 的下一次 creation 传入 `fullDial`，通过 `WithBackendInitialDialTimeout(0)` 取消可选的首次 2 秒上限；
3. backend 成功加入 pool 后清除标记，后续恢复普通策略；generation 更换后也使用新状态；
4. 重复失败保持 fallback，stale creator 不能更新已经替代它的 generation，已有连接不增加新的同步开销。

这样，第一次操作仍可能错过原本会在第 3–4 秒才成功的连接，但后续 Unlock 或 recovery 不会永远困在同样的拆分里。显式 attempt limit 和总 deadline 仍然优先，fallback 不是绕过调用方约束。

配套日志增加 connection phase、attempt number、attempt timeout、elapsed 和 remaining budget；新增 `mo_rpc_backend_connect_attempt_duration_seconds` histogram，把实际 dial 时间与 backoff 分开观察。

## 验证必须覆盖“持续慢”，不能只有“第一次坏、第二次快”

这次验证有两组互补场景：

- **瞬时故障**：第一次 dial timeout，第二次 1.5 秒成功。main 在 5 秒时报错，修复后约 3.7 秒成功；持续 timeout 仍按 5 秒返回 `20500`。
- **持续慢拨号**：在较早的 `af859545` 上，模拟 4 秒 dial 会让连续两次 Unlock 尝试失败。加入 fallback 后，下一次 create 使用单个 5 秒窗口；transaction 和 remote binding 在 acknowledgement 前保持存活，随后正常退休，drain 到达 `ServiceUnLockSucc`。

作者报告 29 个 focused Go tests 在 `-race` 下通过，committed recovery 和 transaction retirement tests 各运行 100 次。另一个 local overlay 把真实 MORPC create path 接到 LockService cleanup，在 3s、4s、4.02s、4.8s 下通过，并在 4s 下重复 100 次。

最终评审确认 source 和 lifecycle blocker 已关闭，但没有独立执行 Go 或 SQL；approve 时当前 Required CI 仍在运行。原始 TKE 网络触发因素仍未定位，验证使用 in-memory tests 和 static analysis，没有运行 live multi-CN SQL 或 TKE workload，因此不能写成生产恢复已经验证。

原始问题见 [issue #34934](https://github.com/matrixorigin/matrixone/issues/34934)。

## 这次留下的检查项

- 把总 deadline 拆成多次尝试时，既要看瞬时失败后的收益，也要看“持续慢但原窗口可成功”的反例。
- 检查同一 transport 上的 Lock、Unlock、BatchUnlock 和恢复任务，不能把首次调用延迟与事务清理能否完成混为一谈。
- fallback 状态绑定 client 和 remote generation，成功发布、失败重试、代际更换和 stale creator 都要验证。
- 上线后分别观察 cold dial latency、最终 timeout 和 unlock latency；短调用 deadline 仍可能先于清理完成。
