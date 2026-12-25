---
title: "多表 UPDATE 找到了四行，为什么只应算改了一行：PR #35964 复盘"
date: 2026-12-24
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Multi-table UPDATE", "CLIENT_FOUND_ROWS", "MySQL Protocol"]
description: "PR #35964 为多表 UPDATE 补上 matched 与 changed 的分别计数，处理重复匹配、重复目标、分区及浮点符号零，并校正 affected_rows 与 OK info。"
---

[issue #34375](https://github.com/matrixorigin/matrixone/issues/34375) 最初暴露的是 OK packet 没有 MySQL info：PHP 8.4.28 mysqli 执行多行 INSERT 或 UPDATE 后，`$m->info` 为 `null`，而 MySQL 8.0.46 会返回 `Records:` 或 `Rows matched:` 信息。

[PR #35964](https://github.com/matrixorigin/matrixone/pull/35964) 进一步处理其中更隐蔽的多表 UPDATE 语义：旧路径绕过 changed-row tracking，即使客户端没有启用 `CLIENT_FOUND_ROWS`，仍按 matched rows 报告 affected rows，导致 `mysqli::$affected_rows`、`PDOStatement::rowCount()`、`ROW_COUNT()` 与 OK packet 的 `Changed:` 不一致。

作者新增的最终 wire 回归可用下面的数据复现核心区别：

```sql
CREATE TABLE a (id INT PRIMARY KEY, b INT, c VARCHAR(5));
CREATE TABLE s (id INT PRIMARY KEY, b INT, c VARCHAR(5));
INSERT INTO a VALUES (1,1,'x'),(2,2,'y'),(3,NULL,NULL),(4,4,'w');
INSERT INTO s VALUES (1,1,'x'),(2,20,'y'),(3,NULL,NULL),(4,4,'w');
UPDATE a JOIN s ON a.id=s.id SET a.b=s.b, a.c=s.c;
```

第一次应匹配 4 行，但只有 `id=2` 的 `b` 从 2 变 20，所以 changed=1；原样再执行一次仍是 matched=4、changed=0。默认 affected_rows 应分别为 1、0，开启 `CLIENT_FOUND_ROWS` 则都为 4，OK info 始终保留 matched 与 changed 两个总数。这是最终回归的期望，不冒称本文独立运行了旧版。

## matched 也不是 join 输出的行数

最终回归把三种容易混淆的基数分开：

- 一个目标行匹配多个 source row 时，先按目标行去重，不能把 raw join cardinality 全算成 matched 或 changed。
- LEFT JOIN 中未匹配的 nullable target 不伪造一行更新；只读 source 与真正 writable target 也分别处理。
- 多目标 UPDATE 的 matched/changed 是各目标计数之和，所以总 matched 可以大于逻辑 join 结果行数，但每个目标只发布一次。

## changed weight 必须放在最终行镜像上

planner 为每个真正可写目标计算 `updateChangeWeight`：比较已经 cast 的 OLD 与 SET 投影，而不是再次执行 SET 表达式，避免 volatile assignment 被求值两次。权重为 0 或 1，在每目标去重、outer join NULL 过滤和 CHECK 之后计数，位置在 writer 向 index/S3 fan-out 之前。

逗号 join 可能夹带只读 source，bindUpdate 因而要找到实际 writable target，不能总拿 `tableDefs[0]`。内部语句、EXPLAIN、`mo_catalog`、`mo_task` 与 RETURNING 保持 matched-count 语义，防止 CDC 或 task lease 的所有权判断被客户端计数规则改变。

weight 是附加在 lock projection 末尾的内部列。`updateunique.Count` 消费后仍转发完整 batch，所以最终增加 trim PROJECT，在 positional writer 前移除该列；同时保留 lock projection，避免列裁剪提前把计数列删掉。

重复目标 self-join 不是只比较最初和最后一行，而是累计每个 accepted alias transition：`10→15→10` 是两次 changed，`10→15→15` 是一次。被过滤或缺失 role 的上次值由 UpdateUnique 保留，不能凭空多算一次。

## 行比较、累加和分区都可能让结果失真

普通类型使用 null-safe equality；CHAR 沿用存储语义处理尾随空格，ENUM、SET、GEOMETRY 先规范化 OLD stored value。FLOAT/DOUBLE 额外经 `serial_full` 比较 IEEE-754 bits，因为 SQL `<=>` 把 `-0.0` 与 `+0.0` 视为相等，而 MySQL 对固定宽度存储记录的符号位变化应计 changed；NULL 语义仍保留。

多目标 UPDATE 每个 target 都有一个 `UpdateCountCtx`。旧 compile 路径用新 atomic 覆盖 `c.updateChanged`，最终改为首次创建、后续 `changed.Add(n)`，不再只保留最后一个目标。Compile 清理时也重置 `clientFoundRows`，避免 pooled reuse 串用上一连接的计数模式。

分区路径给 `PartitionDelete` 实现 `vm.ModificationArgument`，并在每个 partition 调用前清空 `resBat`，避免跨分区 rowid 残留污染 matched rows。外围修订还补多行 `REPLACE VALUES` info、使用未截断的 session warning 总数，并把 `ExplainPhyPlan` 排除在 ClientUpdateCounts 外。

## 评审确认了计数位置，但没有替作者跑原生验收

本次只有 approve，没有可据实描述的 request-changes 轮次。批准评审用离线控制构造 duplicate source match 与 nullable outer target：正确结果为 matched=4、changed=2；直接数 raw join transitions 会错算 changed=3，覆盖第一个 target 又会只剩 1。另用重复目标序列区分两次与一次变化。

PR body 记录作者在 plan、deletion、updateunique、multi_update、compile、frontend 等包做 `-race -count=5`，共 2,020 个通过事件；embedded MySQL wire `-count=3` 报 18 个通过事件，覆盖 JOIN、comma join、binary prepared、两种 client mode、符号零和分区。这些是作者自测。

所审版本 Required CI 通过。评审只检查源码并运行离线 controls，明确没有独立执行 MatrixOne 或 MySQL，也没有性能结论；额外 OLD/NEW 比较是正确性成本，不能据此编造吞吐影响。

截至本次 gh 核对，issue #34375 仍为 OPEN，最新动作只是把 4.2-dev 合并版本交给 QA。没有独立 PHP QA 回执可证明本 PR 的最终 head，main parity 也仍需单独交付和验证；原始 issue 覆盖的所有 INSERT/UPDATE info 场景不能因这个 split 合并就整体关闭。

## 这次留下的检查项

- 多表 UPDATE 同时断言 matched、changed、affected_rows、ROW_COUNT() 与 OK info，覆盖两种 CLIENT_FOUND_ROWS、重复执行、多目标、零匹配和只读 source。
- 重复匹配先去重再比较最终 stored image，覆盖 outer NULL、CHECK、重复 alias、分区、binary prepare、NULL 与 `-0.0/+0.0`，并检查内部计数列不进入 writer。
- 每个 target 只累加一次且 retry/pool reuse 不串计数；作者 race、评审离线控制、Required CI、独立 PHP QA 与 main parity 分开记录。
