---
title: "NOWAIT 报错之后，之前的 INSERT 必须还在：PR #36148 复盘"
date: 2026-12-25
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "FOR UPDATE NOWAIT", "锁服务", "事务回滚"]
description: "PR #36148 在不改 proto 和生成语法文件的约束下实现 FOR UPDATE/SHARE NOWAIT、3572 与语句级回滚，并用整批预检避免部分加锁；最终 head CI 成功不等于升级或独立 QA 已完成。"
---

`NOWAIT` 的验收不能只看冲突时是否快速报错。真正容易丢数据的是下面这个顺序：会话 1 先锁住 `id=1`，会话 2 在同一显式事务里已经写入一行，再碰这把锁。

```sql
-- session 1
BEGIN;
SELECT id FROM t WHERE id = 1 FOR UPDATE;

-- session 2
BEGIN;
INSERT INTO t VALUES (2, 20);
SELECT id FROM t WHERE id = 1 FOR UPDATE NOWAIT;
-- 预期 ERROR 3572 (HY000)，不等待 session 1 释放锁
SELECT id, v FROM t WHERE id = 2;
-- 前一语句的 (2, 20) 必须仍对本事务可见
COMMIT;
```

旧 `4.2-dev` 没有同时交付非阻塞冲突语义、MySQL `3572/HY000` 和“只回滚当前语句”。[PR #36148](https://github.com/matrixorigin/matrixone/pull/36148) 于 2026-12-25T14:15:51Z 合入 `4.2-dev`，对应 tracker #34155 的 `SQL-T02`；最终 diff 为 24 个文件。与 main 的 #30183/#30272 不同，这次不能升级 MORPC，也不能新增 protobuf 字段。

## 根因是错误码、计划准入和锁原子性缺了同一份契约

只让 lexer 认识 `NOWAIT`，再把普通锁冲突改名成 3572，会产生两个更危险的结果：错误可能触发整个事务回滚，抹掉此前的 `INSERT`；多行请求也可能在碰到后面的冲突行之前，已经把前面的行锁或共享锁升级留在事务里。

最终新增内部 `moerr.ErrLockNowait = 20714`，映射 MySQL `ER_LOCK_NOWAIT = 3572`、`HY000`。它被排除在 `errCodeRollbackWholeTxn` 之外，默认会话策略走 `RollbackLastStatement`，所以当前锁定读失败而此前的写入及有效锁继续属于事务。死锁、fencing 等原有事务级错误不能借此降级成语句错误。

lexer 采用上下文识别，只在 `FOR UPDATE/SHARE` 后把未加引号的 `NOWAIT` 当作修饰符；`mysql_sql.y`、`mysql_sql.go`、proto、生成 pb 和 MORPC 均不在 diff 中，普通 `nowait` 标识符不被全局提升为关键字。

## 最终机制是单代、整批、精确行 FastFail

`Compile` 入口的 `validateNonBlockingLockPlan` 在 metadata pre-lock 和 scope 调度前 fail closed：非悲观事务、`disableLock`、`LockSkipped`、多目标或多 `LOCK_OP`、粗粒度/表锁的非精确目标都拒绝。单目标执行固定在事务 coordinator，`Mcpu = 1`，`remoterun.go` 禁止把这种锁操作序列化到远端执行；retry compile 继续传播 `disableLock`，不能绕开准入。

单个 execution generation 内，`LockOp` 先收集候选行，受 `MaxLockRowCount` 限制，再以一次 `WaitPolicy_FastFail + ExactRows` 请求提交。local owner 的 `validateFastFailRowsLocked` 在 `l.mu` 下预检完整批次，之后才能发布 grant 或 upgrade。因此第二行冲突不会让第一行先拿到新锁，多 holder 的共享锁也不会被提前升级。

覆盖共享 range 的 sole-holder exclusive point 请求直接以 `ErrNotSupported` 拒绝，避免隐式做 range-wide promotion；兼容的多 reader 与足够的自有锁重入仍允许。remote 路径只清理路由，不记录被拒绝行。异步回调使用 `exactRows`、`proxyShared` 和 forwarding 请求的快照，避免池化 `*pb.Request` 被复用后闭包读到另一份请求。

这里的原子性有明确边界：只保证本次 generation 不留下部分授予。更早语句、catalog `lockMeta` 或先前 RC snapshot-refresh attempt 已取得的锁仍由事务持有到 `COMMIT/ROLLBACK`，补丁没有引入逐行 unlock RPC；候选行溢出是 `ErrNotSupported`，不能伪装成普通冲突 3572。

## 真实评审只有一次批准，但核对对象与自测 head 不同

PR 只有两个提交：功能提交 `1c67fbda2d` 与合并 `4.2-dev` 后得到的最终 head `93d7e6840f`。PR body 的完整测试账本声明基于 `1c67fbda2d`；[正式批准](https://github.com/matrixorigin/matrixone/pull/36148#pullrequestreview-6508346784) 则明确审查最终 `93d7e6840f`，并指出作者的 embedded/race 证据属于更早 head。

评审用独立可执行离线控制区分了“顺序加锁”和“整批预检”，覆盖后续行冲突、过早共享锁升级、排队 writer 与 overflow，也检查了兼容共享获取和 exclusive 重入；它没有独立运行 native MatrixOne。PR 的 inline review comments 为 0，也没有可据实改写成多轮 Request Changes 的记录。

## 验证结果不能把 skipped 和 QA pending 抹掉

作者报告 9 个并发测试的 adaptive race 共 665 次 stress 加 9 次 measure，完整 8 包 `-race -count=1` 为 19,595 passed、4 个既有 skip；embedded `TestForUpdateNowait` 普通与 race 各 18 次通过。修改可执行行覆盖为 405/434（93.32%）。这些是作者结果，不是本文或批准评审的 native 复跑。

最终 head 的 [MatrixOne ALL CI](https://github.com/matrixorigin/matrixone/actions/runs/51786516189) 整体 success，[CI Required](https://github.com/matrixorigin/matrixone/actions/runs/51786516189/job/160131355123)、Shared Build、Ubuntu UT、arm64 SCA、两组 coverage、proxy compose 与 pessimistic multi-CN BVT 均成功。因此它可以写“最终 head Required CI 通过”，不能写“所有验证均完成”：同一 run 的 Upgrade CI、target/release compatibility 和若干 legacy/optimistic 任务为 skipped。

截至核对，tracker 的 `SQL-T02` 行仍明确写 `independent QA pending`；合并后的 [QA handoff](https://github.com/matrixorigin/matrixone/issues/34155#issuecomment-8068735246) 只是移交，不是独立 QA 回执。本文也没有新的并发实跑、延迟分布或性能结论。

## 这次留下的检查项

- 两个会话分别验证 3572/HY000、非等待返回、前一 INSERT 可见及 COMMIT 后仍存在，不能只测错误码或只测回滚。
- 多行冲突要同时检查零新增 grant、零提前 upgrade、既有共享锁可重入和 overflow fail-closed，并保留 RC retry 与事务持锁边界。
- 作者自测的精确 head、最终 head Required CI、skipped 升级任务和独立 QA 状态分别记录；run 整体 success 也不能替代未执行的范围。
