---
title: "HASH 分区从 4 扩到 6，难的不是语法而是旧行和自增 ID：PR #35228 复盘"
date: 2026-12-22
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Partition", "AUTO_INCREMENT", "DDL"]
description: "PR #35228 为 HASH/KEY 表实现 ADD/COALESCE PARTITION，通过事务性重分区迁移旧行，并在多轮评审后补上复合分区键路由与跨 CN 自增水位保护。"
---

`ALTER TABLE ... ADD PARTITION PARTITIONS 2` 在 MySQL 中可以把 HASH 分区从 4 个扩到 6 个，MatrixOne 当时却直接在第二个 `PARTITIONS` 附近报 `1064`。同一 issue 里，HASH 表执行 `DROP PARTITION p0` 又返回内部 `20105`，而不是 MySQL 的 `1512/HY000`。

[issue #34361](https://github.com/matrixorigin/matrixone/issues/34361) 的最小复现只有三条 SQL：

```sql
CREATE TABLE p5_ph(id INT) PARTITION BY HASH(id) PARTITIONS 4;
ALTER TABLE p5_ph ADD PARTITION PARTITIONS 2;
ALTER TABLE p5_ph DROP PARTITION p0;
```

[PR #35228](https://github.com/matrixorigin/matrixone/pull/35228) 在 `4.2-dev` 上支持 HASH、LINEAR HASH、KEY、LINEAR KEY 的 ADD/COALESCE。最终改动远超 grammar，因为分区数一变，旧行的路由也会变，不能把新分区简单追加到 catalog 就结束。

## 最终机制：生成新分区定义，再事务性重建

parser 新增 `ADD PARTITION PARTITIONS N` 与 `COALESCE PARTITION N` 两条产生式。planner 从持久化 CREATE 读取当前定义，只允许 HASH/KEY 家族走 count resize，并检查零增量、最终分区数、8192 上限和重名。

两个方向都转换为 `RedefinePartitionTables`：ADD 增加目标数量，COALESCE 减少数量；`COALESCE 0` 返回 1515，`ADD 0` 返回 1514，试图移除全部分区返回 1508，HASH/KEY 上的 DROP PARTITION 则映射到 1512。

存储层在同一事务里创建临时替代表、复制并重分布旧行、重建索引，再删除源表并重命名替代表。这样保留的是逻辑表和分区名，物理 table ID 可以改变；代价是全表复制、逐列 `MAX` 和索引重建，不能把它描述成轻量元数据操作。

重建还要保留 `CLUSTER BY`、catalog 可见性、CHECK、DEFAULT 和 generated expression。旧 `rel_createsql` 中不能重新解析的 generated 片段，通过 skeleton 与已绑定的 catalog 声明恢复，而不是用重新猜测的表达式替换。

## 复合表达式暴露了“只带第一列”的隐含假设

`HASH(ABS(a)+ABS(b))` 需要两个输入列。旧路径却有多处只取表达式中的第一列，或假定输入 batch 的槽位恰好等于表列序号；分区数变化后，这些假设会在 DML、剪枝和远程执行中放大。

最终 `PartitionColumnPositions` 按首次出现顺序收集所有去重后的列 ordinal。DELETE、UPDATE、PartitionMultiUpdate 和 remote pipeline 共用显式槽位映射；改变分区键的 UPDATE 同时保留旧、新路由镜像。

剪枝只对可求值的常量分区谓词折叠，不支持或有歧义的输入保留候选分区。锁刷新也只在单列分区键时启用单槽快捷路径，复合键必须检查全部分区，不能用第一列代表整行路由。

## 四轮评审都追的是 AUTO_INCREMENT 的真实已发水位

第一轮指出：替代表获得新 allocator，源 allocator 随后被删。即使复制了全部现存行，也无法知道已经删除的最大 ID；空表更明显，resize 后可能重新发出历史 ID。

作者随后携带源 offset，却又引出第二轮反例：新表会预留 10,000 个 ID，空 TINYINT 表若把“预留终点”当成“已发水位”并 clamp 到 127，第一次自增就会得到越界的 128。

第三轮把问题推进到跨 CN：本 CN 可以回收自己未使用的连续后缀，却看不到另一 CN 的 cache。第四轮又发现，第二 CN 即使只做过 `SHOW TABLE STATUS`，也会有 warm cache；只回收本地一段，仍不能证明另一 CN 的预留未使用。

最终方案把“预留”和“实际签发”分开：cache 只在成功 `applyAutoValues` 后更新 `hasIssued/lastIssued`，元数据查询、预取和其他 CN 的 reservation 都不能推进它。只有 offset 为 0，或回收后的 residual 等于本地可信 `lastIssued`，才标记为 authoritative。

redefine 同时读取事务内与最新 committed 的 allocator offset，并结合现存 `MAX(col)`。遇到无法证明来源、且会把窄整数推到类型上限的残余 reservation，就在创建临时表或删除源表之前拒绝；成功路径才事务性设置替代表 offset，失败路径清理 reset。

## 语法、锁和两种 resize 方向需要分别验收

BVT 不只检查 ADD 后的数量，还覆盖 COALESCE 缩容、行列值与 SHOW CREATE；作者报告在同一嵌入实例连续两轮执行 97/97，并确认两轮后的数据库和表残留均为 0。

锁路径另有 12/12 的 wait/retry/cancel 检查，以及 legacy generated-column 的物理 CREATE replay。源表在替换前需要 DDL 锁，若发生 schema 冲突则重新构建计划，避免按过期定义拷贝和替换。

parser 的验证也不能只看 SQL 示例：作者用 Makefile goyacc 连跑两次，生成文件 byte-identical，`y.output` 中 shift/reduce 与 reduce/reduce conflict 都为 0。

错误码按操作区分：对不支持的分区类型使用 COALESCE 返回 1509，对 HASH/KEY 使用 DROP 返回 1512；这些映射与真正执行重分区是不同测试面。

截至本次查阅，#34361 仍为 OPEN。PR 合并和转测评论不能替代 issue 要求的双分支验收，尤其不能把 `4.2-dev` 的 BVT 结果直接记成 main 结果。

## 验证证据与保守边界要分开读

PR body 记录作者在候选 `82c0a4e31e` 上做 focused race、owner-package race、嵌入 CN 与两轮 97/97 BVT；后续评论又补充真实双 CN、冷/暖 cache、删除最大 ID 和窄类型反例。批准评审针对更晚的 `56c765370f`，确认 Exact Required、指定 x86 测试和 multi-CN Proxy BVT 144/144，并做了七个离线算术控制。

评审没有独立运行原生多 CN 或吞吐测试，本文也没有复跑这些用例。最终实现对无法判定水位的窄类型选择 fail closed，所以某些看似可继续的 resize 会被保守拒绝；这不是所有跨 CN 场景都无条件成功的承诺。

该 PR 只合入 `4.2-dev`，issue 的 main 对齐与 QA 关闭条件仍未由这次合并完成。性能上也要把全表重建和 allocator 对账计入 DDL 成本。

## 这次留下的检查项

- 改变 HASH/KEY 分区数时，同时验证旧行重分布、索引、约束、generated expression、复合键 DML 和远程路由，不能只检查分区数量。
- 自增连续性以“实际签发高水位”为准，覆盖删除最大 ID、空表、未用预留、冷/暖 cache、跨 CN 和失败回滚。
- 对无法证明的 allocator 状态在替换源表前失败，并明确保守拒绝、物理 ID 变化和全表复制成本。
