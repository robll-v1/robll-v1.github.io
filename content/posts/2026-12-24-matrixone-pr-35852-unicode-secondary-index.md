---
title: "WordPress 建表被拦之后，隐藏索引键又撞了：PR #35852 复盘"
date: 2026-12-24
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Unicode Index", "Secondary Index", "WordPress"]
description: "PR #35852 放行 Unicode 唯一索引与普通 B-tree 二级索引共存，统一 V1 物理键和 DML 投影，并在评审后补回前缀主键的完整行身份。"
---

WordPress 的 `wp_options` 并不只有一种索引：`option_name` 是唯一键，`autoload` 又有一个普通二级键。[issue #34272](https://github.com/matrixorigin/matrixone/issues/34272) 给出的核心 DDL 可以缩成：

```sql
CREATE TABLE c_wp_20_options (
  option_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  option_name VARCHAR(191) NOT NULL DEFAULT '',
  option_value LONGTEXT NOT NULL,
  autoload VARCHAR(20) NOT NULL DEFAULT 'yes',
  PRIMARY KEY (option_id),
  UNIQUE KEY option_name (option_name),
  KEY autoload (autoload)
) DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

MySQL 8.0.46 接受这张表；MatrixOne `main@15fb9ff185` 却返回 `HY000/20105`，明确拒绝 native Unicode unique index 与 secondary index 组合。随后查询只能得到表不存在的 1146，WordPress `dbDelta()` 的建表提示并不能掩盖这个失败。

[PR #35852](https://github.com/matrixorigin/matrixone/pull/35852) 是 main 上的独立移植。它不是简单删除 DDL 防线，而是把新放行的索引形状接入物理序列化、全部 DML 和隐藏表 rowid 布局；最后一轮评审还抓出了一个会造成不同 base row 共用隐藏键的新反例。

## 放行的是有边界的 V1 混合索引

最终 admission 要求持久表具有版本化 Unicode 唯一索引，新增共存者只能是内置普通 B-tree 二级索引及其 `__mo_index_secondary_*` 物理关系。fulltext、vector、master 等算法，临时表、外部表以及未覆盖的 V1 `ALTER TABLE ADD/DROP INDEX` 仍留在防线外，没有 protobuf wire 变更。

多列非唯一 V1 索引改用 `physical_serial_full` 保存物理键，保留 NULL component，让隐藏表能表示每一行；可空上界查询仍保留 SQL residual，不能把物理编码比较误当完整 SQL 谓词。已有 V1 unique key 继续使用原路径，legacy `KeyFormat=0` 的元数据也不随新逻辑改写。

INSERT、UPDATE、DELETE、REPLACE、ODKU 和 FK 维护统一处理定长 `BINARY` 前缀，再把物化键放在 `PRE_INSERT_SK` 期待的尾随 `T_Rowid` 之前。这里真正困难的是所有 writer 对同一布局达成一致，而不是单独让 CREATE TABLE 返回成功。

## 评审反例：主键出现在索引里，不等于保留了完整主键

早期版本已经能跑 WordPress 形状的表，评审却给出另一种新放行的 DDL：

```sql
CREATE TABLE t (
  id BINARY(4) PRIMARY KEY,
  u VARCHAR(20) COLLATE utf8mb4_unicode_ci UNIQUE,
  n INT,
  KEY k (id(2), n)
);
INSERT INTO t VALUES ('ABCD','Alpha',1), ('ABEF','Beta',1);
```

旧 builder 只按列名判断“主键已在 Parts 中”，于是 `id(2)` 也会阻止完整主键后缀追加。两行的前缀都是 `AB`，`n` 又相同，评审用固定 packer 的离线 Python 模型得到同一个隐藏键 `46014142003A1501`；作者随后在未修改的评审版本上确认了这一序列化碰撞。评审没有独立执行原生 DELETE，因此“模型证明键冲突”和“原生 mutation 的现场后果”不能混写。

最终修复在出现截断主键列时追加 `catalog.CreateAlias(pkeyName)`，即使逻辑 Parts 已有 `id(2)`，仍保留完整 `id`。alias 后缀在 INSERT、查询、删除、backfill、rename 等路径中豁免原列的 prefix metadata；单列 `KEY(id(2))`、前导或尾随主键前缀也都进入回归。

## 验证与仍未关闭的兼容性边界

PR body 记录作者自测：`pkg/pb/plan` race 1,905 次、`pkg/sql/plan` race 5,145 次、embedded SQL integration 27 次，另有 vet、lint 与 err-check。碰撞修订后的作者评论另报 2,470 次 focused race/embedded 通过；这些数字对应各自提交，不应拼成一次最终 head 实跑。

批准评审独立跑了离线 packer 模型：90 组 sibling-retention 与 12 组 composite-PK identity 控制通过，并核对所审版本的 Required CI；后续同步未改 22 个 PR 文件。评审明确没有独立运行 native SQL，upgrade CI 被跳过，也没有吞吐测试。

独立 QA 的证据来自更早合入的 `4.2-dev` #34764，而不是这个 main PR。PHP 8.4.28 实测确认 WordPress DDL 已能建表，但 `test` 与 `TEST` 没有触发唯一键冲突，因此该轮结论是不通过，后续转入 #35438。完整 WordPress 未启动，main 上同版本 PHP 验收也不能由 4.2-dev 回执替代。

## 这次留下的检查项

- 混合索引验收不仅建表，还要直接检查隐藏键、尾随 rowid、NULL residual，以及 INSERT/UPDATE/DELETE/REPLACE/ODKU/FK 后 sibling entry 是否保留。
- 二级索引包含主键前缀时，必须验证完整主键身份仍进入物理键；离线碰撞模型、作者 embedded SQL 与评审原生运行分别标注。
- legacy/V1 unique、unsupported algorithm、ALTER 和 upgrade 各自保留负控制；4.2-dev QA、main CI 与跨分支 PHP 验收不得互相代签。
