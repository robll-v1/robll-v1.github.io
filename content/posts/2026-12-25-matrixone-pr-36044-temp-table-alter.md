---
title: "临时表 ALTER 真正难的是改哪张表：PR #36044 复盘"
date: 2026-12-25
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "TEMPORARY TABLE", "ALTER TABLE", "Session"]
description: "PR #36044 放开 4.2-dev 临时表列、索引和重命名 ALTER，以物理表 ID 和会话映射隔离同名永久表，并在评审后堵住跨库 RENAME 与 prepared 重验证缺口。"
---

[issue #28303](https://github.com/matrixorigin/matrixone/issues/28303) 报告的并不是所有临时表 DDL 都不可用。建表、读写、回滚、CTAS、建索引以及 `ALTER TABLE ... ADD INDEX` 已能工作，但下面五类操作稳定返回 NYI：

```sql
CREATE TEMPORARY TABLE tmp_add(id INT PRIMARY KEY, v INT);
ALTER TABLE tmp_add ADD COLUMN extra INT DEFAULT 7;
-- alter table for temporary table is not yet implemented
```

同样受限的还有 DROP/MODIFY COLUMN、RENAME COLUMN 和 RENAME TO。[PR #36044](https://github.com/matrixorigin/matrixone/pull/36044) 将 main 的 #28324 适配到 `4.2-dev`，难点不是删除 planner 的一条拒绝，而是 ALTER 的 copy/in-place、内部 SQL 和 session alias 必须始终指向同一张物理临时表。

## 逻辑名、物理名和同名永久表要分开

临时表可以对当前会话遮蔽同名永久表。最终 planner 深拷贝待修改的 `TableDef`，compile 再通过 session mapping 解析物理名，并以 `TblId` 校验准备计划与当前 relation 一致；陈旧计划在加锁或改元数据前触发 definition-changed retry，不能顺手操作新查到的永久表。

COPY ALTER 使用独立的临时物理名，内部 DROP 明确写成 `DROP TEMPORARY TABLE`。选定的 plan 在修改执行选项前 clone，避免 replan 共享对象被污染；永久表的数据分支 lineage、发布和 FOREIGN KEY 转移逻辑不为临时表误跑。

RENAME COLUMN 仍按 table ID 更新 `mo_catalog.mo_indexes`，包括可见 primary key 元数据，所以 `SHOW INDEX` 不会保留旧列名。临时 FOREIGN KEY、partition 和跨数据库 rename 仍被拒绝，本次不是“所有 ALTER 均已支持”。

最终白名单还覆盖 ADD/DROP PRIMARY KEY、CHECK、AUTO_INCREMENT 以及列的 ADD/DROP/MODIFY/CHANGE；ALGORITHM/LOCK 只是后续仍需解析的提示，不支持的 option 不会被静默忽略。

COPY 的内部临时物理名使用独立 UUID 前缀，不在已达 SQL 标识符长度上限的逻辑 alias 后直接追加后缀，避免内部名字先被截断再发生映射错乱。

## RENAME TO 还是一笔事务内的双向映射变更

session 同时保存 alias→physical 与 physical→alias。最终 `RenameTempTable` 原子更新两个方向，并按事务记录逆操作；多次重命名在 abort 时倒序恢复，disconnect 再统一清理。COPY 路径先成功发布 alias，再提交 auto-increment allocator 的 restore history，避免重命名失败后无法正确恢复分配器状态。

这些回滚动作仍受分支既有的 savepoint 跨 DDL 限制约束，不能读成“任意 DDL savepoint 都已获得完整支持”。

## 最后一轮评审：限定数据库名曾被静默丢弃

早期版本接受下面的语法，却只保留目标 `ObjectName`：

```sql
CREATE TEMPORARY TABLE a.t (id INT);
ALTER TABLE a.t RENAME TO b.u;
```

INPLACE 与 COPY 都可能在 `a` 中检查冲突并发布 `a.u`，于是跨库目标被悄悄改写，还可能遮蔽无关永久表。评审用源码追踪和独立 destination-mapping 离线模型发现问题，没有声称在原生 SQL 上复现。

最终两种算法都在变更前验证 destination schema。大小写折叠相同还不够，还要比较 database identity；未限定或同库重命名保留，明确不同库拒绝。带限定目标的 prepared RENAME 每次 EXECUTE 都重新做 catalog 校验，覆盖 PREPARE 后才出现另一个数据库的情况。

批准评审核对了同库、跨库、case-fold alias 和 prepared 控制，并确认逆序恢复与清理路径。它同样明确：独立证据是源码和可执行离线模型，不是 native SQL 复跑。

## 作者测试、CI 与旧 issue QA 不可合并叙述

PR body 报告作者 focused race 235 次、三个完整包 race 17,218 次、embedded wire 18 次通过，另有静态检查和修改行覆盖统计。这些数字属于作者自测。

批准评审记录其核对 head 的 [Required CI job](https://github.com/matrixorigin/matrixone/actions/runs/51662651260/job/159735039408) 通过，但评审者未独立运行 MatrixOne。#28303 里虽有 main 上经 Proxy、CN1、CN2 的独立 QA 结论，那是较早 main 修复的验收，不能替代这次 `4.2-dev` 最终 diff 的独立 QA。

本次未见回填后的跨版本升级、完整 savepoint DDL 矩阵或独立双 CN/Proxy 验收；测试中的故障注入也不等于所有 copy ALTER 中途崩溃恢复都已覆盖。

## 这次留下的检查项

- 每个 ALTER 同时断言临时结果、同名永久表不变、另一会话不可见，并核对物理 table ID 与索引元数据。
- RENAME 覆盖同库、跨库、大小写折叠、组合 ADD COLUMN、PREPARE 后 catalog 变化，以及事务 abort 的逆序 alias 恢复。
- 明确保留 FOREIGN KEY、partition、跨库 rename 和既有 savepoint 限制；作者测试、离线评审、Required CI 与独立 main/backport QA 分开记录。
