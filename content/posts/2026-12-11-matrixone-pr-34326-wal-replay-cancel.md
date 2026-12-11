---
title: "取消 Replay 后，WAL 为什么卡在 applyC 和 WaitDone：PR #34326 复盘"
date: 2026-12-11
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "WAL", "Recovery", "Cancellation"]
description: "4.2-dev 的 WAL Replay 在多条目记录取消时可能永久阻塞。根因不只是 channel 已满，还包括 entry 所有权、完成屏障和失败 replay 后的写入准入。"
---

在 `4.2-dev` 上取消一次多条目 WAL Replay（预写日志回放），两条 entry（日志条目）的记录在 20 次实验里有 11 次超过 250ms 没有返回；20、21、22、50 条 entry 的记录则全部复现了阻塞。

我一开始以为只是 `applyC`（回放生产者向应用消费者传递 entry 的队列）满了，生产者卡在发送端。但两条 entry 也会卡住，说明问题不止一个。继续对堆栈后，一个现场阻塞在 `applyC <- e`，另一个阻塞在 `lastScheduled.WaitDone()`。

[PR #34326](https://github.com/matrixorigin/matrixone/pull/34326) 修的是这两条路径背后的同一套生命周期：取消后，entry 由谁完成、由谁释放，以及失败的 replay 能不能继续接受写入。

## 消费者退出后，生产者和队列里的 entry 都没有着落

原来的 `streamApplying` 收到 `ctx.Done()` 就直接退出，不再读取 `applyC`。生产者却仍可能执行不带取消分支的发送：

```go
applyC <- e
```

`applyC` 容量是 20。条目较多时，消费者退出后，生产者会永远卡在发送端。只有两条 entry 时，发送可能都结束了，但队列里还有 entry 没有调用完成和释放，EOF 或 DSN（这里指日志条目的序列号）缺口处的完成屏障就会一直等最后一个 entry。

所以，只给发送端补一个 `select ctx.Done()` 并不能解决问题。即使生产者能退出，已经入队的 entry 仍然没人完成，`WaitDone()` 还是不会返回。

`4.2-dev` 上还有一个额外障碍：`Entry.WaitDone()` 会走 `WaitForGroupError`。如果把未释放的 `GroupError`（一组条目共享的错误状态）作为取消原因传进同步屏障，等待本身也可能被卡住。

修复前的两条阻塞路径可以这样看：

```text
生产者                              消费者
  applyC <- e ────────────────────→ 收到 ctx.Done 后直接退出
  │                                  └─ 已入队 entry 无人完成、释放
  ├─ 条目填满容量 20：发送端永久阻塞
  └─ 只有两条 entry：发送可能结束
       EOF / DSN 缺口 → lastScheduled.WaitDone() 永久等待
```

## 修复先写清 entry 的唯一所有者

新的 entry walk（逐条读取日志的循环）在每次 decode 前检查取消，发送时同时等待 channel 和取消信号。没有成功移交的 entry，以及 decode 失败的 entry，都由生产者完成并释放一次。

`applyC` 的关闭由可防 panic 的 `sync.OnceFunc` 管理，也就是多条结束路径共用一个只执行一次的关闭函数，避免正常结束、取消和 panic 重复 close。

消费者不再看到取消就立即离开，而是继续 drain（排空：把队列里已经移交的 entry 处理完），直到生产者关闭 `applyC`。每个已经接管的 entry 都按同样顺序处理：

```text
DoneWithErr(err) 一次
Entry.Free() 一次
```

已经开始的 apply handler（应用回调）仍保留原来的 `onApplied` 和计数语义。EOF 处等待 worker join（汇合：等待应用 worker 全部退出）；DSN 缺口改用 record 内部的 apply-completion channel（单条记录的应用完成信号），不再依赖那个可能被 `GroupError` 卡住的公开 `WaitDone()`。

修复后的所有权和结束顺序是：

```text
生产者：decode 前检查取消 → select { 发送 entry / 接收取消 }
  未移交或 decode 失败 → 生产者自己完成并释放
  遍历结束 → 通过 OnceFunc 关闭 applyC

消费者：取消后继续 drain → 每个已接管 entry 完成并释放一次
  EOF → join 应用 worker
  DSN 缺口 → 等 record 内部的应用完成信号
```

producer 或 apply callback panic 时，子 context 会被取消，队列继续排空，成功状态不会发布。普通 panic 和 `GODEBUG=panicnil=1` 都已覆盖；最后仍在调用方 goroutine 上重新 panic，而不是把异常吞成一次成功 replay。

## 失败 replay 后开放写入，会绕过恢复边界

排查取消时，我还发现 write-mode replay 即使取消、失败或 panic，也可能在 DSN 初始化未完成时发布 writable state（可写状态）。后续 `Append` 因此可能从 DSN 1 重新开始，覆盖原有序列语义。

最终把 replay outcome 作为一次性结果发布，再关闭 `ReplayWaitC()`。write admission（写入准入：决定实例能否接受后续 `Append` 的检查）除了要求 replay 已完成且处于 write mode，还必须检查结果错误为空：

```go
return state != nil && state.done && state.err == nil &&
    state.mode == driver.ReplayMode_ReplayForWrite
```

对应的失败与成功路径变为：

```text
修复前：取消 / 失败 / panic → 仍可能发布可写状态 → Append 可能重新使用 DSN 1
修复后：发布一次 {done, err, mode} → 关闭 ReplayWaitC
        err != nil → 拒绝写入
        成功且为 write mode → 初始化 DSN stats → 允许写入
```

DSN stats 只在 `replayer.Replay(ctx)` 成功后初始化。失败 replay 会明确拒绝后续写入，而不是让调用方在未完成恢复的状态上继续追加日志。

相关的 backend read、skip 和 watermark retry 也补了取消检查。每次 RPC attempt 的超时原因使用独立 marker，避免混淆调用方 deadline 和单次尝试超时；retry backoff 同样可以被 caller cancellation 立即打断。

## 验证聚焦可重复的死锁和 panic 边界

- 基线 `eb0583db2b` 上，两 entry EOF 取消和 50 entry 填满 `applyC` 的场景都复现了死锁。PR 增加确定性的 channel/synctest 回归，`TestReplayCancel34293 -race -count=100` 重复覆盖取消边界；这组证据检查了 replayer、driver 和 DB 的取消、排空、join 与写准入逻辑。
- `TestWalReplayPanicJoinsTxnWorker -race -count=20` 和 `GODEBUG=panicnil=1` 下的 panic join 测试，覆盖 worker 汇合、队列清理以及最终重新 panic，避免把 panic 错报为成功。

这些验证不等于完整的 TN 重启故障演练；我没有把范围写到那里。

本 PR 合入 `4.2-dev`，对应的 `main` PR 是 [#34324](https://github.com/matrixorigin/matrixone/pull/34324)。

原始复现和阻塞堆栈见 [issue #34293](https://github.com/matrixorigin/matrixone/issues/34293)。

## 这次留下的检查项

- 取消测试不要只覆盖 channel 已满，还要分别覆盖两条 entry、EOF 和 DSN 缺口屏障，确认两个阻塞点都能结束。
- 每个 entry 必须只有一个完成和释放所有者；生产者未发送、消费者已接管和 decode 失败要分别验证。
- 失败或取消的 write-mode replay 必须拒绝后续写入，并验证不会重新使用 DSN 1。
