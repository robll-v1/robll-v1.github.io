---
title: "自增重置在一端生效，另一端为什么还在发旧号：PR #35779 复盘"
date: 2026-12-24
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "AUTO_INCREMENT", "Allocator", "Cross-CN"]
description: "PR #35779 实现 ALTER TABLE AUTO_INCREMENT=N 的 INPLACE/COPY 语义，以 epoch fencing、事务私有 cache 和 rename 所有权修复跨 CN 重置、号段回收及语句回滚。"
---

在一个 CN 执行 `ALTER TABLE ... AUTO_INCREMENT=N`，并不等于另一个 CN 已经忘了它预取的号段。旧实现中，本地下一次 INSERT 可能使用新值，远端却继续发旧 ID；语句开始时就清缓存，又可能把未提交的重置提前暴露给其他事务，回滚后还丢掉原本可继续使用的 range。

[issue #35105](https://github.com/matrixorigin/matrixone/issues/35105) 将这个问题拆成两条链：#30466 关注显式 reset 的跨 CN 事务性，#34328 关注 ALTER COPY 丢弃未使用预留后缀、下一次 ID 直接跳过整个 allocation step。

[PR #35779](https://github.com/matrixorigin/matrixone/pull/35779) 在 `4.2-dev` 上同时实现 `ALTER TABLE ... AUTO_INCREMENT = N` 的 INPLACE/COPY 和 allocator 所有权管理。它的核心不是设置一个 counter，而是让 catalog、事务和各 CN cache 对“哪一代号段仍然有效”达成一致。

## 显式 N 的边界与快照必须先正确

planner 新增 `alter_auto_increment` action tag 14 和 `new_offset` tag 1，保持与 main 对齐，并避开 #35259 已使用的 tag 15。显式 next value 在转换成内部 predecessor offset 前，就按 signed/unsigned 8、16、32、64 位边界校验，INPLACE 和 COPY 使用同一规则。

`AUTO_INCREMENT=0` 和已经存有合法 max 行的表保持既有语义。standalone INPLACE 在读取 `MAX(id)` 前推进 post-lock RC snapshot barrier，确保 DDL 锁等待期间其他 CN 已提交的写入可见，不能用旧快照把新行 ID 覆盖回去。

COPY 则要区分两种需求：普通 ALTER COPY 尽量保留已签发高水位和连续未用后缀；用户显式写 `AUTO_INCREMENT=N` 时，按 MySQL 的 reset 语义执行，不能把“保留旧值”当成更高优先级。

## epoch fencing 决定哪些 refill 和 cache 已过期

最终实现为表增加 owner serialization 和 epoch/generation fencing。reset 与 catalog 更新在同一事务中推进代际，refill 或手动 ID 的 `UpdateMinValue` 必须检查自己所持 epoch；旧代写入不能因为网络或调度较慢而覆盖新 reset。

未提交状态放在事务私有 cache，而不是提前驱逐全局 cache。commit 才 promote 新代并退休旧代，rollback 则完整丢弃私有重置。committed/private/creator cache 分离，`Close`、`Reload`、`Delete`、`Reset` 先撤回待 promote 项并唤醒 waiter，再 drain `InsertValues`，避免关闭过程中又把旧 range 发布出去。

普通、重复和 case-only rename（`id -> ID`）也要维持同一所有权。多列历史 `mo_increment_columns` 记录按 column ordinal 对齐，临时 cyclic key 和 unique-key 更新按确定顺序完成，不能仅凭改名后的字符串猜 allocator 属于哪一列。

## 语句回滚与事务回滚不是同一个入口

`mo_rollback_txn_on_error=0` 时，单条 ALTER 或 INSERT 失败不会自动结束整个事务。如果只在 transaction close 做清理，失败语句留下的私有 reset、rename 或号段授权仍可能在后续 COMMIT 被发布。

最终代码增加可选 statement-rollback callback registrar，在 workspace rollback 后、`txn.Lock` 外按确定性的 LIFO 顺序执行去重 undo。它恢复此前的名称、epoch、reset、promotion 和 creator 状态，并让失败 INSERT 的 caller-transaction private grants 失效，包括下游 constraint failure，而不只是 allocator 自己返回错误的那一条路径。

这也是 `O(1)` statement creates/deletes 边界存在的意义：回滚一条语句不能顺带撤销事务里更早成功的 DDL。

## 评审把 COPY 问题推进到 rename→INSERT→COPY

第一轮评审指出，同一事务连续两次 COPY 时，第一个 replacement 的 allocator cache 尚未 committed，第二个 COPY 却只读 persisted offset，导致本地新预留无法被正确回收。修复需要识别事务私有的可用后缀，而不是只看全局 committed cache。

后续反例更具体：先设置自增起点，再 `RENAME COLUMN`、INSERT、COPY 修改列类型。作者报告修复前连续 ID 是 `[31,10031]`，正确结果应为 `[31,32]`。根因落在 rename 后 private cache 的所有权与 suffix reclaim 不一致，单纯复制 persisted offset 无法发现当前事务实际持有哪个 range。

最终实现 pin 住当前 rename-private cache，回收只属于执行方、匹配 epoch 的连续未用后缀；外部 CN、旧代或来源不明的 reservation 保守保留。statement rollback 同时恢复 private ownership 与 base supersession，重复 rename、case-only rename、reset-then-COPY 和 duplicate-key failure 都有回归。

批准评审另以 8,192 个离线组合核对普通与 terminal uint64 边界的 suffix oracle，预测修正 owner 的下一个 ID 为 32，而 foreign/stale owner 会得到 10031；评审没有独立 native build，历史 oversized TINYINT 问题 #35875 也明确另案处理。

## 验证必须跨 CN、跨提交边界读真实 ID

PR body 报告 Darwin 与 Linux 上多个包的 race、embedded ALTER/CHECK/partition 回归及静态检查。最终评审确认 Exact Required、指定 Ubuntu UT，以及 Proxy BVT **351/351、303/303**；作者原生 before/after 和评审离线模型分别记录，不能互相替代。

合并后的 QA 在本地双 CN 实测：两端分别执行 reset 31，rename→INSERT→COPY→INSERT 得到 31、32；COPY 显式设置 800 后生成 800。两端都预取后，一端重置为 50001，另一端也生成 50001，不再使用旧号段。事务内重置到 150001 并插入后 rollback，另一端继续得到 50002，而未提交的高值没有发布。

这份 QA 仅验收 `4.2-dev`，没有扩大为 #34328 要求的双分支完成。MOTR 回归已提交但 CI 因预算未启动，main 验证也未由本次合并建立。

## 这次留下的检查项

- 自增 reset 同时检查显式整数边界、post-lock snapshot、跨 CN 旧 epoch、预取 cache 和手动 ID，不能只验证本地下一次 INSERT。
- COPY 与 rename 按真实 owner、事务私有状态和连续未用后缀回收，覆盖连续 ALTER、reset-then-COPY 与 foreign/stale reservation。
- 分别注入语句失败和事务回滚，检查后续 COMMIT 不发布未持久化 range；离线 oracle、作者实跑和双 CN QA 分开保留。
