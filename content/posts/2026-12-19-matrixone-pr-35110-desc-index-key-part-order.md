---
title: "DESC 索引为什么总被报告成 ASC：PR #35110 的元数据保存与升级复盘"
date: 2026-12-19
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Descending Index", "information_schema", "Catalog Upgrade"]
description: "PR #35110 将 DESC key part 方向保存进索引元数据，贯通 STATISTICS、SHOW INDEX、SHOW CREATE、ALTER COPY 与 checkpoint dump，并通过 catalog 视图升级保留旧索引的默认语义。"
---

原始 issue 的最小差异只有一行：表上声明了

```sql
KEY idx_amount (amount DESC)
```

随后查询 `information_schema.STATISTICS`，MySQL 8.0 对该 key part 返回 `COLLATION='D'`，MatrixOne 却返回 `'A'`。同一张表的 PRIMARY 和普通 UNIQUE key part 都仍是正确的 `'A'`，所以问题很容易被“其它行看起来一致”掩盖。

Doctrine DBAL 等 schema introspection 工具会用这个字段重建索引方向。报告错了，后续生成的是错误的 reverse-engineered DDL、schema diff 和 migration plan，不只是 SHOW 输出不好看。

[PR #35110](https://github.com/matrixorigin/matrixone/pull/35110) 是 main 侧修复。最终改动远不止把查询里的 `'A'` 改成条件表达式：如果 CREATE 时根本没有保存方向，查询层没有任何可靠信息可恢复它。

## 根因在写入元数据时，而不是只在 STATISTICS 投影

修复前，`SHOW INDEX` 直接把 `Collation` 写成常量 `'A'`，`information_schema.STATISTICS` 也沿用固定升序表示。更上游的 secondary index `IndexDef` 保存了 parts、prefix length 和算法参数，却没有保存每个逻辑 key part 声明的 ASC/DESC。

物理索引仍按升序存储，optimizer 也不读取这个声明方向。因此不能从实际 key bytes、排序结果或隐藏 primary-key suffix 反推原 SQL 的 DESC；一旦 CREATE 丢掉它，旧索引就是真的缺少信息。

## 最终方案：按需保存 key_part_order，缺字段就是 legacy ASC

`AddIndexKeyPartOrderToParams` 为每个声明的逻辑 key part 生成一个方向字符，写入 `IndexAlgoParams.key_part_order`：

```text
(a DESC, b ASC, c)       → DAA
(b ASC, c DESC) UNIQUE   → AD
(b)                      → 不写 key_part_order
```

只有至少一个 DESC 才新增字段。全 ASC 索引和旧版本已经保存的索引继续保持原 bytes 与默认 `'A'`，避免为了兼容修复制造全量元数据变化。隐式追加的 primary-key alias 不属于用户声明的 key parts，不占这个字符串的位置。

普通 secondary index 与 UNIQUE index 都在构建 `IndexDef` 时保存方向；spatial 分支不套用这项逻辑。这里保存的是逻辑声明，不是给存储层新增降序物理布局。

## 同一个表达式服务 STATISTICS 与 SHOW INDEX

最终新增的 `IndexCollationExpr` 从 `algo_params` 取出 `key_part_order`，以 `ordinal_position` 为起点检查对应后缀是否从 `D` 开始：是则返回 `D`，否则返回 `A`。缺失、较短或旧元数据都自然落到 `A`。

`information_schema.STATISTICS` 采用 `InformationSchemaStatisticsIndexOrderDDL`，`SHOW INDEX` 复用同一个表达式，避免两个入口各自实现一套 ordinal 规则。历史 `InformationSchemaStatisticsDDL` 和 `InformationSchemaStatisticsPrefixSubPartDDL` 常量仍保留，用于识别旧二进制持久化的视图定义，而不是被改名后失去历史参照。

表达式还固定了 bootstrap 可准入的函数签名：显式使用 signed BIGINT 参数做 SUBSTRING，避免新视图在 protocol authoring floor 建立前，因隐式 coercion 或较新的函数元数据要求而无法创建。

## SHOW CREATE、ALTER COPY、checkpoint 都必须保留同一条方向向量

只修查询视图仍会在下一次重建时再次丢信息。最终 diff 同时处理了几个持久化消费者：

- `SHOW CREATE TABLE` 按逻辑 ordinal 在对应 column 或 expression key part 后输出 `DESC`，并与已有 prefix length 共存；
- ALTER 删除列时，`dropIndexColumnPart` 同步删除 part、方向字符和 prefix metadata，跳过隐式 alias，防止剩余 key part 的方向错位；
- ALTER COPY 重建测试覆盖 `DROP a, CHANGE b a`，确认幸存部分的 `D` 和 prefix `(3)` 在临时表定义及重放 DDL 中保持一致；
- checkpointtool 的两条 catalog 来源都渲染方向，并补上 prefix round-trip；测试把生成 DDL 再交给 parser，确认还原后的 `key_part_order` 与原来相同。

这些路径解释了为什么一个 `COLLATION` 字段的修复会触及 planner、catalog、upgrade 和工具代码：每个重建入口都可能成为下一次信息丢失点。

## 视图升级只刷新解释规则，不能凭空修复旧 DESC

`v4_0_10` 的 tenant upgrade 在原有 Hive catalogs 工作之外增加 STATISTICS 视图刷新，`VersionOffset` 从 `1` 推进到 `2`，升级文档同步到 `4.0.10/2`。重试时两项升级都按 definition check 保持幂等，recovery 测试也更新已发布路由与 offset。

但视图刷新只改变“怎样读已有元数据”。旧索引如果从未保存方向，升级后仍必须报告 `A`；不能根据用户当初可能写过 DESC 就猜一个 `D` 写回。真正可验证的升级契约是：legacy ordinary/RTREE/FULLTEXT/IVFFLAT 保持 `A`，新版本创建的 DESC 索引在重试和 reopen 后为 `D`。

## 评审肯定了边界，也留下了非阻塞提醒

一位批准评审特别确认：只在 DESC 时写新字段、SHOW CREATE 使用 allowlist 渲染、drop column 对齐方向与 prefix，以及只有持久化 STATISTICS 视图需要 upgrade；SHOW INDEX 是每次查询生成，不需要另一份迁移。

非阻塞提醒同样重要：`SHOW INDEX.Index_params` 现在会暴露 `{"key_part_order":"D"}` 这项内部元数据；方向仍不改变物理排序，planner 也不能据此省掉 `ORDER BY ... DESC` 的 sort。另有伴生 PR 争用同一 catalog offset，合并时需要 reconcile，不能把当前 diff 的 `/2` 推成永久不变的最终分支状态。

后续技术批准确认 ALTER COPY、checkpoint reconstruction、ordinal realignment、implicit PK suffix 与 legacy default 均在 diff 中有对应控制，并记录其对应 Exact Required CI 通过；该评审只做独立源码检查，没有独立运行 race 或 stopped upgrade。

## 验证结果要按作者、评审和后续 QA 分开读

作者在 PR 中报告：catalog/sysview/upgrade/checkpointtool 的 `-race` 共 480 项通过，bootstrap 专项 22 项通过，planner 相关命令 2,279 项通过、1 个既有 skip。PR body 还报告一次 `v4.2.9 → 4.0.10/2` stopped upgrade，在 sys 与 non-sys 两个租户确认 legacy 为 `A`、新 DESC 为 `D`，并覆盖 retry/reopen；这是作者证据，不是批准评审的独立复跑。

issue 中的后续 QA 对 `4.2-dev` 做了真实 PHP/mysqlnd 检查，确认混合 `(a DESC,b ASC)` 按 `D/A` 返回、旧索引保持 `A`，同时记录 `SET SESSION information_schema_stats_expiry=0` 仍报 `20101`。不过最后一次 QA 明确只测了 `4.2-dev`，没有给这篇 main PR 补上独立 main 运行证据；其它完整元数据差异也不能随 `COLLATION` 修复一起宣告关闭。

原始复现见 [issue #34281](https://github.com/matrixorigin/matrixone/issues/34281)。

## 这次留下的检查项

- 为索引增加声明元数据时，逐 key part 对齐 ordinal、direction、prefix 和隐式 PK suffix，并用混合 ASC/DESC、表达式索引与 drop/change column 做 round-trip。
- 沿 CREATE、STATISTICS、SHOW INDEX、SHOW CREATE、ALTER COPY 和 checkpoint reconstruction 验证同一信息；缺字段默认保持 legacy，不要猜测并回填旧索引。
- catalog upgrade 固定版本、offset、幂等 retry、reopen 和 sys/non-sys 租户，同时明确逻辑 DESC 不代表物理降序或 optimizer 已消费该信息。
