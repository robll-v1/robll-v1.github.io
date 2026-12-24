---
title: "共享锁明明还没释放，UPDATE 为什么已经提交：PR #35241 复盘"
date: 2026-12-24
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "FOR SHARE", "Lock Service", "Proxy"]
description: "PR #35241 打通 FOR SHARE 的 SQL 与锁服务路径，修复共享到排他的升级、Proxy 直发与缓存 grant 台账，并关闭 handoff 后迟到 reader 阻塞后续升级的最后一个窗口。"
---

两个会话分别执行下面的操作时，`4.2-dev` 原本不会等待：

```sql
-- A：BEGIN; SELECT v FROM p8_lease WHERE id=1 FOR SHARE;
-- B：BEGIN; SELECT v FROM p8_lease WHERE id=1 FOR SHARE;
-- B：UPDATE p8_lease SET v=v+1 WHERE id=1;
```

MySQL 8.0 和 MatrixOne main 都会让 B 的 UPDATE 等 A commit/rollback；当时的 `4.2-dev` 却立即修改成功。[issue #34449](https://github.com/matrixorigin/matrixone/issues/34449) 证明共享读在 SQL 层没有形成正确的互斥，[issue #35106](https://github.com/matrixorigin/matrixone/issues/35106) 又列出锁升级、Proxy 混合路由与 handoff 的所有权问题。

[PR #35241](https://github.com/matrixorigin/matrixone/pull/35241) 不是只给 `FOR SHARE` 加一个锁标记。它同时修改本地锁表、Proxy grant 台账、SQL locking-read 传播和 reuse checker，最后经过多轮评审才关闭共享升级的时序窗口。

## 共享升级不能自死锁，也不能吞掉排队者

本地锁表需要区分“同一个 holder 从 S 升 X”和“另一个新 writer 到来”。sole holder 升级不能被自己的 S 卡住；存在其他 shared reader 时，又必须等它们释放，而不是直接授予 X。

最终实现让 promoting holder 等待竞争读者，由最后一个 promoter 唤醒后续路径，并在 retry、cancel、多行从 offset 0 重试和 owner handoff 中保留 queued writers。普通行上的 SQL `lockop` 也会唤醒排在 exclusive holder 后面的 shared readers，避免锁服务已释放、SQL 执行层仍沉睡。

`FOR SHARE` / `LOCK IN SHARE MODE` 的意图沿 plan、compile、remote pipeline 和 lockop 传播。三个 additive protobuf 字段分别是 `lock.Result.SharedRow=12`、`pipeline.LockTarget.for_share=15`、`plan.LockTarget.for_share=20`，与 v4.2.9 和 main 的编号核对无冲突。`NOWAIT`、`SKIP LOCKED` 和 `OF t` 仍明确报 1064，不随本次修复变成已支持。

## Proxy 要同时记住缓存 grant 与直发 grant

Proxy 为共享点锁做缓存合并不是简单省一次 RPC。只有已经确认的 `SharedRow` 才能合并；cached-to-owner 的 shared range 不能覆盖已有 exclusive point lock；其他 peer 持有不同 cached key 时，也不能误判当前 sole-holder upgrade。

重试到 owner 的 direct fallback 同样会形成真实 grant。最终代码把 direct 与 cached grants 一起记账，包括 lost-reply 的 direct-route cleanup，避免 unlock 跳过 owner holder，或在 `ReplaceTo` handoff 时把同一 holder 重复写入新旧台账。

另一个配套修复是 reuse checker 的三态跟踪：scope 开启前已经 checkout 的对象属于 `inUseUnchecked`，不能在新 scope 内释放时被误报为 double-free；真正 checked 的泄漏和重复释放仍要被发现。

## 最后一轮评审：handoff 完成后来的 reader 仍可能堵死升级

此前版本已经处理了升级等待中的第三个 reader，最终评审却给出更晚的时序：

1. representative 已通过 direct route 获得 grant，handoff 全部结束；
2. 一个普通 shared reader 此时到来，被 admission 加成 cache-only follower，自己没有 owner grant；
3. representative 随后请求 X，需要 detach 这组缓存读者；
4. 新 follower 没有 direct owner coverage，路径返回 `ErrNotSupported`，SQL 又不会重试。

也就是说，bug 不在 handoff 进行中，而在“handoff 已结束、升级尚未开始”的空窗。

最终修复在 representative 已有 direct owner grant attempt 时关闭新的 cache admission，包括尚未确认的 in-flight 窗口，让迟到 reader 直接到 owner 取得独立覆盖。完全直发且没有 cache-only follower、没有 pending handoff/detach 的 cohort 才可退休；已有缓存读者和 FastFail/cancel 保护仍保留。

批准评审确认新增测试覆盖普通等待与升级、释放、多 reader、timeout、cancel、FastFail 和清理，并独立通过 24 个离线状态模型；评审没有独立运行 native Go、SQL 或性能测试，且指出作者 race 回执对应更早 head，不能混为同一份最终证据。

## 验证要同时看 SQL 等待与内部台账

作者在 PR 中报告完整 lockservice/reuse `-race`、27 个 adaptive stress、10 个包的 focused race，以及两会话 embedded SQL contention；合并后相关 plan/lockservice/reuse race 为 169/169 和 13/13。上述是作者运行结果。

合并后的 QA 在本地双 CN、Proxy 和两个 CN 入口使用 PHP 8.4.28 MySQLi，交换连接方向，分别验证 `FOR SHARE` 与 `LOCK IN SHARE MODE`：两个 reader 能共存，第二个 reader 的 UPDATE 在 400 ms 内不提前完成，A commit/rollback 后 B 完成且只影响一行；两种释放方式合计 12/12。FOR UPDATE 和无关行可写也有控制。

QA 另跑锁升级原生测试 82 项及启用 reuse checker 的 43 项。MOTR 回归脚本已提交，但对应 GitHub Actions 因预算未启动；真实集群也没有逐项注入所有 lost-reply 和 owner migration。因此，这份“通过”覆盖原始锁行为和本地专项，不等于每种 Proxy 故障时序都已完成现场验收。

## 这次留下的检查项

- 共享锁测试同时覆盖 sole-holder upgrade、多 reader、queued writer、commit/rollback、取消和重试，不能只验证两个 SELECT 可以并发。
- Proxy 锁路径分别核对 cached/direct grant、lost reply、handoff 和迟到 reader；SQL 可观察等待正确后，还要检查 owner 与 proxy 台账无孤儿、无重复 holder。
- additive wire 字段、reuse scope 和 unsupported 语法各自保留控制；作者 race、离线状态模型、CI 与真实 PHP/双 CN QA 分开记录。
