---
title: "TRUNCATE PARTITION 后为什么连数据库都删不掉：PR #36043 复盘"
date: 2026-12-25
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Partition", "TRUNCATE", "DDL"]
description: "PR #36043 在分区截断重建内部表时保留 FeatureFlag 与 ParentTableID，组合分区归属和 publication lineage 调整，修复 DROP DATABASE 的孤儿子表清理。"
---

一个分区截断操作，旧实现却能让整个数据库无法删除：

```sql
CREATE DATABASE pd6;
USE pd6;
CREATE TABLE p1(id INT, v INT) PARTITION BY RANGE(id) (
  PARTITION p0 VALUES LESS THAN (10),
  PARTITION p1 VALUES LESS THAN (20)
);
ALTER TABLE p1 TRUNCATE PARTITION p0;
DROP DATABASE pd6; -- ERROR 1146: no such table pd6.%!%p0%!%p1
```

[issue #31915](https://github.com/matrixorigin/matrixone/issues/31915) 在 `main` 上记录 RANGE 与 HASH 都可复现；截断后内部表仍有 catalog 行、rel_id 已变化，反复 DROP DATABASE 仍失败，先 DROP TABLE 才能绕开。

[PR #36043](https://github.com/matrixorigin/matrixone/pull/36043) 修复 `4.2-dev` 的重建元数据路径，并关联 [#34155](https://github.com/matrixorigin/matrixone/issues/34155)。

## 根因是内部表重建成了一张“普通表”

`ALTER TABLE ... TRUNCATE PARTITION` 通过 `Scope.TruncateTable` 删除并重建分区对应的内部表。旧内部 CREATE 没有完整传递 `TableExtra`，导致 `features.Partition`、`ParentTableID` 丢失。

失去这些标记后，分区子表不再被识别为父表拥有的 child relation，甚至可能出现在 `SHOW TABLES` 或 information_schema 的普通表视图中。

DROP DATABASE 因而会把子表当成独立表再删一次，与 partitionservice 的归属清理形成重复路径，最终以 1146 失败。表面是删库问题，真正损坏发生在更早的截断重建阶段。

## 最终机制组合三类 metadata 调整

最终 diff 在 `buildTruncateTableExtraAdjuster` 中按顺序组合回调：源分区非空时恢复 `FeatureFlag |= features.Partition`，并按源值保留 `ParentTableID`；已有 `c.adjustTableExtraFunc` 继续传递，让当前 partition owner 提供权威父表身份。

若启用了 query publication 保护，还会追加 truncate-origin table/version/logical ID，不能因为修复分区标志就丢掉 publication lineage。任一 adjuster 返回错误时立即停止，不继续发布不完整元数据。

`DropDatabase` 的 extra flag 读取改为 nil-safe，并继续跳过 partition/index child relation 的独立删除。索引表原有 metadata 初始化路径不被分区回调覆盖。

这项修复防止新截断产生错误元数据，不会自动修复历史遗留的孤儿 catalog 行。

## 提交演变与最终评审

提交链只有一项功能提交及多次分支合并，正式 reviews 只有最终 APPROVED，行内 review comments 为空；不能写成存在多轮行内返修。

批准评审独立检查源码并运行离线 composition model，覆盖重复替换、源 parent 与继承 parent 不同、缺少源 flag、普通 publication-only 表和 adjuster 失败。

模型确认当前 owner 的权威 parent 与原始 publication lineage 都能保留。评审没有独立运行 native SQL 或 concurrent DDL，离线模型不能替代真实 DDL 竞争验收。

## 验证要看 catalog、事务和清理，而非只看 DROP 成功

PR body 报告作者在精确 head 上完成 140 个 focused race passes、2,250 个 compile/partitionservice package passes 和 30 个 embedded SQL passes，合计 2,420，零失败、跳过和 race。

embedded 用例覆盖重复截断、catalog 元数据、保留行、显式事务 commit/rollback、secondary/unique index、跨连接清理，以及 `SHOW TABLES` 与 information_schema 的可见性；这些仍是作者自测。

我直接核到 [CI Required 159536521664](https://github.com/matrixorigin/matrixone/actions/runs/51600739300/job/159536521664) 为 `success`，head 为 `dc635b82`。CI 不是独立 QA。

issue 的 QA 范围评论确认最终源码等价并明确“云环境未独立实跑”；此前独立复测只证明 `main` 的 HASH 场景在修复前仍失败，而且当时错误码为 1051，不是本 PR 的 `4.2-dev` 验收。原 issue 的 main parity 仍开放，concurrent DDL 与历史孤儿修复也未覆盖。

## 这次留下的检查项

- RANGE/HASH 都执行重复 truncate → drop，逐次检查 FeatureFlag、ParentTableID、rel_id、SHOW TABLES 与 information_schema，不能只断言最后一条 SQL 成功。
- 覆盖事务提交/回滚、普通表、publication lineage、索引表、跨连接清理和 adjuster 错误；另补 concurrent DDL，避免回调串扰或重复删除。
- 历史孤儿单独制定修复与验收；作者 2,420 项、评审离线模型、精确 head CI、修复前独立复现和最终独立 QA 严格分栏。
