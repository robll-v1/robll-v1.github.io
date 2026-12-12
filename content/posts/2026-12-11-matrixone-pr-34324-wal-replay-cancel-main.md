---
title: "同一个 WAL 取消死锁，main 为什么不能照抄 4.2-dev：PR #34324 复盘"
date: 2026-12-11
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "WAL", "Recovery", "Cancellation"]
description: "main 的 WAL Replay 取消问题与 4.2-dev 相同，但同步屏障不同。PR #34324 在 entry 成功入队后才更新等待目标，并让 Append 和 Truncate 都受成功 replay 的准入约束。"
---

在 `main` 上取消多条目 WAL Replay，两 entry 的 EOF 场景，以及 22、50 entry 填满 `applyC` 的场景，都能复现死锁。`applyC` 是生产者把日志条目交给应用消费者的队列，容量为 20。

看到 [PR #34324](https://github.com/matrixorigin/matrixone/pull/34324) 时，我先对照了 `4.2-dev` 的 #34326。两个版本的病因相同：消费者收到取消后直接退出，生产者或完成屏障因此永远等不到结果。但同步屏障的实现不同，补丁不能机械照抄。

## 等待目标必须在 entry 真正入队后才能更新

`lastScheduled` 记录最后一个需要等待完成的 entry。EOF 或 DSN 缺口处，Replay 会等它完成。DSN 是日志条目的序列号。

旧代码却先执行 `scheduled = e`，再发送 `applyC <- e`。如果发送被阻塞，或者取消发生在发送之前，`lastScheduled` 可能指向一个从未进入队列的 entry。这个 entry 不会被消费者处理，等待自然不会结束。

```text
修复前：
  先更新 lastScheduled → 再发送 entry
                        ├─ 发送阻塞：生产者无法退出
                        └─ 发送取消：等待目标从未入队，WaitDone 永久等待

修复后：
  select { 发送 entry / 接收取消 }
    ├─ 未发送或 decode 失败：生产者完成并释放 entry
    └─ 发送成功：才更新 lastScheduled
```

这一步把“等待谁”和“谁已经接管 entry”重新对齐。等待目标一定已经交给消费者，不会落在一个无人处理的对象上。

## 取消后仍要把已入队的 entry 处理完

只修发送时机仍然不够。消费者如果在取消后立即退出，队列里已有的 entry 依然无人完成和释放。

`main` 的修复让消费者继续接收，直到生产者关闭 `applyC`。所有权按下面的规则处理：

- 未发送或 decode 失败的 entry，由生产者完成并释放一次；
- 已经开始应用回调的 entry，保留正常计数、水位和完成语义；
- 队列里尚未开始的 entry，用取消原因完成并释放一次。

这几条路径不能混成一句“所有 entry 都返回取消”。已经开始的工作有既定副作用和统计口径，尚未开始的工作才直接以取消结束。

应用回调 panic 时，子 context 会被取消，活动工作和队列工作继续结算，成功回调 `onReplayDone` 不再发布，最后仍在调用方 goroutine 上重新 panic。

## main 保留了现有等待屏障，没有照搬 4.2-dev 的配套改动

`main` 仍然使用 `lastScheduled.WaitDone()`，但更新时机已经改成发送成功之后。`Replay` 的 defer 统一关闭 `applyC`，等待消费者退出。

这与 #34326 的处理重点不同：`4.2-dev` 还需要处理 `GroupError` 对完成屏障的影响，并为 record 内部完成信号和 RPC 超时来源增加配套逻辑。#34324 没有修改 `clientpool`，也没有把等待屏障换成另一套实现。

所以，这篇复盘不把两个分支的修改面混写。相同的取消死锁，在 `main` 上首先通过“成功入队后再记录等待目标”修复；`4.2-dev` 的额外问题则留在[那篇复盘](https://robll-v1.github.io/posts/2026-12-11-matrixone-pr-34326-wal-replay-cancel/)里。

## 失败 replay 必须同时挡住 Append 和 Truncate

取消和 panic 之外，还有一个独立风险：write-mode replay 失败后，实例仍可能进入可写状态。后续操作如果继续使用未初始化的 DSN 状态，就可能重新使用 DSN 1。

`main` 的写准入现在同时要求：replay 已完成、处于 write mode，并且结果错误为空。除了 `Append`，`Truncate` 也增加了同一检查；不满足时返回 `ErrNeedReplayForWrite`。

```text
修复前：取消 / 失败 / panic → 仍可能开放 Append、Truncate → DSN 1 可能复用
修复后：发布一次 replay 结果
        ├─ err != nil：Append、Truncate 都拒绝
        └─ write mode 且成功：才允许继续
```

DB 侧的 panic 收尾也会先排空并等待应用事务日志的 worker 退出，再发布失败并重新 panic，避免把异常路径误报成成功恢复。

## 两条关键证据

- 基线 `151cc70815` 上，两 entry EOF 和 22/50 entry 填满 `applyC` 的取消场景都复现了死锁。随后用确定性的 channel/synctest 回归反复覆盖这些边界，验证 Replay 能返回取消错误并完成 entry 清理。
- panic 回归覆盖队列排空和 worker 退出，确认异常路径不会发布成功结果。这里的证据仍不等于完整的 TN 重启故障演练。

原始问题见 [issue #34293](https://github.com/matrixorigin/matrixone/issues/34293)。

## 这次留下的检查项

- 等待目标只能在 entry 成功移交后更新，不能先记录再发送。
- 分别验证未发送、已入队未开始、已经开始回调的 entry，确认完成原因和释放次数都正确。
- 失败 replay 后同时检查 `Append` 和 `Truncate`，并确认不会重新使用 DSN 1。
