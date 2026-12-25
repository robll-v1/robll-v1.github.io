---
title: "VARBINARY 前缀索引报 20101 之后：PR #36083 复盘"
date: 2026-12-25
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Binary Prefix Index", "Index Upgrade", "MySQL 兼容性"]
description: "PR #36083 用字节级提取、bytes_v1 版本标记和重建防线修复二进制前缀索引，并留下真实 v4.2.9 升级回执与最终 head CI 未绿的边界。"
---

[issue #34155 的 live-wire 记录](https://github.com/matrixorigin/matrixone/issues/34155#issuecomment-8044026646) 把 `SQL-D08` 的残留问题缩小到下面的表；最终 embedded 测试也保留了同一复现形状：

```sql
CREATE TABLE t_vb (
  id INT PRIMARY KEY,
  b VARBINARY(40),
  v INT,
  UNIQUE KEY uq_b (b(4))
);
INSERT INTO t_vb VALUES (1, 0x0102030405, 10);
```

当时 `4.2-dev` 在 DML 阶段报 `Error 20101 (HY000): index key type mismatch: logical 70, physical 65`。`VARCHAR/TEXT` 的字符前缀已经可用，不代表二进制类型也能共用这条路径。

[PR #36083](https://github.com/matrixorigin/matrixone/pull/36083) 于 2026-12-25T06:46:06Z 合入 `4.2-dev`，关联 tracker #34155 与 main 上的前缀修复 [#31489](https://github.com/matrixorigin/matrixone/pull/31489)。最终 diff 修改 34 个文件，重点不是绕过一次类型检查，而是统一新索引、存量索引和物理复制所见的键表示。

## 根因是字符 substring 与物理键类型脱节

旧 `makeIndexPartExpr` 对前缀统一绑定 `substring`，再尝试 cast。对 `VARBINARY` 而言，字符串函数的结果域与隐藏索引键期待的 `VARBINARY` 并不一致，于是逻辑类型 70 与物理类型 65 在写索引时相撞；`BINARY/BLOB`、组合索引和隐藏列升级又放大了这条分歧。

最终新增内部函数 `_index_binary_prefix`，直接截取前 N 个原始字节，不做 UTF-8 rune 解码或 padding。`VARBINARY` 保留结果类型，`BINARY/BLOB` 明确生成 `VARBINARY` 键；DDL admission 与运行时都限制 `MaxVarBinaryLen=65535`，直接 SQL、视图、生成列、`CHECK/DEFAULT/PREPARE` 不能调用这个内部入口。

新建或重建索引在 `mo_indexes.algo_params` 写入 `binary_prefix_encoding=bytes_v1`，planner 再用内部负值 transform 选择字节路径。未标记的存量组合、`VARBINARY/BLOB` 索引继续走 legacy `substring`，不兼容的 legacy 单列 `BINARY` schema 则 fail closed；内部标记不会泄漏到 `SHOW CREATE TABLE/SHOW INDEX`。

## COPY、CLONE 与分区必须保留同一种表示

legacy 与 `bytes_v1` 对同一输入可能产生不同唯一键，所以 `ALTER COPY` 不能跨表示直接克隆物理索引或跳过 dedup。重建时若四字节前缀发生碰撞，应拒绝 COPY 且保留原表；删除冲突行后才能完成升级。物理 `CLONE`、snapshot/PITR 和分区新增、截断也逐索引保留 encoding 与隐藏键 OID，而空 `CREATE TABLE ... LIKE` 和整表 `Redefine` 新建 `bytes_v1`。

这轮还出现过真实 CI 回归：`table_clone` 校验要求隐藏索引两端都是 `SystemIndexRel`，却遇到 `mo_catalog` 引导表源端为 `SystemOrdinaryRel`。作者在 [修复记录](https://github.com/matrixorigin/matrixone/pull/36083#issuecomment-8052998617) 中说明，`3421584476` 只对精确的引导 catalog 身份放行源端 `r -> i`，并保留错误 DB、TblId 和目标端 `r` 的负控制。

## 评审从实现认可退回升级证据

[Request Changes](https://github.com/matrixorigin/matrixone/pull/36083#pullrequestreview-6503734850) 针对 `3421584476`：embedded legacy fixture 只是用目标版本建表后删除 marker，不能证明真实 v4.2.9 已写入的物理键可维护。评审离线核对了两条四 rune 键在四字节提取下碰撞、第四字节不同则保持区分，但明确没有独立运行 native SQL。

作者随后提交 [stopped-upgrade 回执](https://github.com/matrixorigin/matrixone/pull/36083#issuecomment-8056716893)：用固定哈希的 v4.2.9 与候选二进制打开同一持久目录，报告 109/109 assertions，覆盖 legacy 查询和 DML、COPY 碰撞拒绝且原表不变、删冲突后升级到 `bytes_v1`。这是作者实跑，不是评审复跑。

[批准评审](https://github.com/matrixorigin/matrixone/pull/36083#pullrequestreview-6504947776) 只作 same-head 证据跟进，不是一次新的完整审查或 native 验收。更重要的是，批准对应的 `3421584476` 之后又有两个 merge commit，PR 最终 head 变为 `c4a6cd6d5be34acb068000e5116c8a3953a2c59f`，二者不能混称。

## 验证数字与最终边界必须分开写

PR body 记录作者自测：六包 focused `-race -count=5` 为 755/755，完整 `-race` 为 18,059/18,059；embedded MySQL-wire 在 `-count=3` 与 `-race -count=3` 下各 48/48，并报告 551/576 modified executable line coverage 及静态检查通过。这些均是作者结果，本文没有 native 实跑或性能测试。

CI 也要按 head 分开：`3421584476` 的 [Required job](https://github.com/matrixorigin/matrixone/actions/runs/51706918944/job/159873036314) 成功；最终 head 的 [ALL CI run](https://github.com/matrixorigin/matrixone/actions/runs/51741467991) 整体为 cancelled，六个 job cancelled，`CI Required` 为 failure，Upgrade CI 仍为 skipped，因此不能宣称最终 head 全绿或升级验收完成。

截至核对时，#34155 只有合并后的 [QA handoff](https://github.com/matrixorigin/matrixone/issues/34155#issuecomment-8059204765)，未见独立 QA 回执；也没有生产性能、全版本升级矩阵或最终 head 的原生复验。合并状态不能替代这些证据。

## 这次留下的检查项

- 二进制前缀必须同时核对字节语义、隐藏键 OID、宽度上限和内部函数准入，不能用字符 `substring` 的通过结果代签。
- legacy 与 `bytes_v1` 要用真实发布物在同一数据目录做 stopped-upgrade，并验证 COPY 碰撞失败时原表、行和元数据完全不变。
- 作者自测、评审离线控制、精确 head 的 CI 与独立 QA 分别归档；后续 merge commit、取消、失败或 skipped 都必须原样保留。
