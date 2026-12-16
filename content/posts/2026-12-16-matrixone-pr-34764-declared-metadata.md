---
title: "结果值对了，元数据也可能还是错的：PR #34764 的 9 项兼容修复复盘"
date: 2026-12-16
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "MySQL Compatibility", "Metadata", "Upgrade Compatibility"]
description: "PR #34764 合入 9 个 PHP/MySQL 兼容修复。真正贯穿结果列 flags、EXPLAIN JSON、无符号算术和 information_schema 的主线，是声明信息与来源关系不能在计划变换、session 切换和版本升级中丢失。"
---

查询返回了正确的行，并不代表客户端拿到了正确的结果。

ORM 可能看不到主键和自增标记；外连接 nullable side 可能仍被标成 `NOT_NULL`；`EXPLAIN FORMAT=JSON` 里可能缺少 `possible_keys`；一个包含 `c_varchar(12)` 前缀 key part 的复合索引，在 `SHOW INDEX` 里却每个 key part 都显示 `SUB_PART = NULL`。

[PR #34764](https://github.com/matrixorigin/matrixone/pull/34764) 是 PHP 8.4 / MySQL 8.0 兼容总单 [issue #34155](https://github.com/matrixorigin/matrixone/issues/34155) 的 Batch 5，在 `4.2-dev` 上按 9 个独立 commit 合入。diff 涉及 86 个文件，其中包含生成的 parser；真正值得复盘的不是行数，而是**声明信息和列来源关系怎样穿过计划重写、session 状态与 catalog 升级**。

## 9 个修复分别补哪一层

| Issue | 对外行为 |
| --- | --- |
| #25122、#26780 | 结果列补全 `PRI_KEY_FLAG`、`UNIQUE_KEY_FLAG`、`NOT_NULL_FLAG`、`AUTO_INCREMENT_FLAG`，并追踪跨 plan node 的列来源。 |
| #34349 | 不带显式 MatrixOne 列清单的 `ANALYZE TABLE` 返回 MySQL 标准 `Table` / `Op` / `Msg_type` / `Msg_text` 四列；`ANALYZE TABLE t(cols)` 保留旧输出。 |
| #34371 | `SHOW CREATE DATABASE` 从持久化 `CreateSql` 保留声明的 charset/collation，包括 `utf8mb4_0900_ai_ci` 和 `utf8mb3 → utf8` 规范化。 |
| #28134、#28157 | `NO_UNSIGNED_SUBTRACTION` 在 bind 时选择 signed `int64` 减法，并扩展 Decimal128 range validation；`sql_mode` 变化使相关 plan cache / prepared statement 失效。 |
| #28581、#28704 | mixed signed/unsigned 的 `+`、`-`、`*` 保留 `BIGINT UNSIGNED` domain，overload 2 与 main 对齐，并检查 overflow `1690`。 |
| #28301、#28435 | backport `EXPLAIN FORMAT=JSON` grammar、option validation、`EXPLAIN` 列元数据和 deterministic JSON serialization。 |
| #34337 | 填充 MySQL `query_block` 的 table/nested_loop、access_type、possible_keys 和 key，同时让 `SHOW TABLE STATUS` 返回声明的 table collation。 |
| #34272 | 增加 WordPress `wp_options` embedded-cluster regression，覆盖 utf8mb4 unique/secondary index、重复键 `1062`、`FORCE INDEX` 和 secondary-index UPDATE。 |
| #31489 | backport prefix index `SUB_PART` 与 declared `COLUMNS` / `STATISTICS` metadata，冻结历史 view DDL，通过版本化升级替换旧视图。 |

这些修复仍按 dual-branch 流程跟踪：相关 issue 不因为 `4.2-dev` 合入就直接关闭，还要等 main parity 和适用的独立 PHP 8.4 QA。

## 结果列 flags 不能只看当前 Projection 的位置

`NOT_NULL_FLAG` 或 key flag 错在简单 `SELECT` 上很容易发现，但真正困难的是列经过 `TABLE_SCAN`、`PROJECT`、`SORT`、`FILTER`、`JOIN` 后，如何知道它还对应哪张表的哪一列。

这次 backport 了 `ColDef.unique`，wire tag 21 与 main 对齐，并沿 remapped local slots 追踪 result-column provenance。这里不能把一个 node 的 slot index 直接当成另一个 node 的全局身份：局部位置可以复用，一旦只按下标拼接，就可能把某列的 key/nullability 贴到另一列上。

外连接还有一层语义变化。base column 即使声明为 `NOT NULL`，到了 null-extended side，结果表达式仍然可以出现 NULL，因此必须清掉这个结果级 `NOT_NULL` 结论。表定义没有变化，变化的是当前查询对列的可空性的观察。

WordPress 回归则从另一端补了实际语义：`utf8mb4_unicode_ci` 下的 `UNIQUE KEY` 和 secondary `KEY` 能创建，重复值返回 `1062`，`FORCE INDEX` 可用，经过 secondary index 的 UPDATE 也正常。metadata 测试和执行测试不能互相替代：驱动看到正确 flags，不等于索引真的能拒绝重复键，反之亦然。

## EXPLAIN JSON 不是把内部 Node 树直接序列化

MySQL 客户端期待的是 `query_block`、`table`、`nested_loop` 等结构，以及 `table_name`、`access_type`、`possible_keys`、`key` 这些有执行含义的字段。只输出 MatrixOne 内部 Node 名称，即使合法 JSON，也不算兼容。

这次实现为 index metadata 补了几条容易断掉的路径：

- `Node_INDEX` back-lookup 要折叠成客户端可理解的 table access 信息；
- `JOIN.OnList` 经历 slot remap 后仍能追溯 possible key 和实际 key；
- `Node_SINK` / `Node_SINK_SCAN` 不能把同一份信息重复展开；
- JSON serialization 保持 deterministic，`EXPLAIN` 结果列元数据长度设为 `MaxUint32`。

所以测试不能只检查“返回了一段 JSON”。还要核对同一计划经过多次 remap 和 sink 后，客户端看到的 table、key 与 nested_loop 是否仍然对应原查询。

## 无符号算术同时受 SQL mode 和 operand domain 约束

Batch 5 里有两组看似相近、实际上不同层面的算术修复。

`NO_UNSIGNED_SUBTRACTION` 是 session SQL mode 对减法结果 domain 的影响：启用后，unsigned subtraction 在 bind 时选择 `MINUS` overload 3，返回 signed `int64`，并做 widened Decimal128 range validation。由于选择发生在 bind 阶段，修改 `sql_mode` 后不能继续复用旧 plan cache 或 prepared plan，否则 session 显示的新 mode 与实际执行的 overload 会不一致。

另一组是 mixed signed/unsigned arithmetic。`+`、`-`、`*` 的 overload 2 与 main 对齐，保留 `BIGINT UNSIGNED` domain，并对溢出返回 `1690`，不能为了方便统一转 signed 而改变结果范围。

这两组修复放在一起看，边界更清楚：一个关注 **session mode 是否改变绑定**，另一个关注 **操作数 domain 是否被保留**。只在当前 session 重新 prepare 一条 SQL，覆盖不到缓存失效；只测普通 signed 算术，也覆盖不到 unsigned overflow。

## declared metadata 不能从内部存储宽度反推

`information_schema.COLUMNS` 和 `STATISTICS` 要表达的是 SQL 声明，而不是内部 Varlena slot 或序列化 payload 的物理长度。

本次新增的 `MO_INDEX_SUB_PART` 使用与 main 对齐的 overload 623，从 index params 中读取每个 key part 保留的前缀长度：前缀部分报告字符数，完整列索引报告 SQL NULL。`INTERNAL_NUMERIC_SCALE` 增加双参数 overload，使 declared column metadata 能沿同一套视图逻辑计算。

ENUM/SET 也不能统一按普通字符串宽度处理：

- ENUM 的 character maximum length 是最长 member 的字符数；
- SET 是所有 member 字符数加上分隔逗号；
- octet length 再从字符长度计算，不能直接拿 catalog payload 字节数代替。

我在此前 review 中指出的 framed ENUM 边界也在这里收口。初版 `internalDeclaredLabelCharLength` 直接对 label payload 做 `strings.Split(..., ",")`，这对普通 legacy 编码看似有效，但 framed encoding 中的 member 可以包含逗号，frame 本身也不是 CSV 文本，最终会把 `CHARACTER_MAXIMUM_LENGTH` 算错。

最终函数接收完整 `types.Type`，通过 `types.DecodeEnumMembers` 按 `EnumEncoding` 解码 framed 或 legacy payload；畸形 framed 输入返回错误，而不是继续报一个看似合理的长度。回归覆盖了带逗号 member、多字节 member、空 member、仅一个空 member，以及 malformed payload fail-closed。

## mock replay 幂等，不等于 released catalog 已验证

正式评审最后唯一 blocker 是升级证据。此次改动把 reachable v4.2.9 catalog 路径从 `4.0.6/5` 推进到 `/8`，并替换持久化 tenant `STATISTICS` 和 `COLUMNS` 视图。mock replay 能证明重复执行不会报错，却不能证明旧版本真实写出的 prefix index、ENUM/SET 和行数据经过替换后仍被正确解释。

作者随后用 official v4.2.9，source commit `6c05e42f9f660a207077b050b8ec285ccf3f8103`，在 stopped data directory 上验证到产品提交 `2553557e248f77fa6bb07f624546d819c640b1c6`。

旧版本先创建 sys 表和普通 tenant `acc_v429` 表，包含复合 prefix index、单列 prefix index、unique composite prefix、非 prefix composite index，以及 CHAR、VARCHAR、BINARY、TEXT、DECIMAL、DATETIME(3)、ENUM、SET 等列。baseline 中所有 `SUB_PART` 都为 NULL，ENUM/SET 的 character length 也为 NULL。

升级后，关键结果变成：

```text
idx_comp_prefix / c_varchar   SUB_PART = 12
idx_comp_prefix / tag         SUB_PART = NULL
uk_prefix       / c_char      SUB_PART = 4
uk_prefix       / id          SUB_PART = NULL
ENUM('a','bb','ccc')          CHAR_MAX_LEN = 3，CHAR_OCTET_LEN = 12
SET('x','yy','zzz')           CHAR_MAX_LEN = 8，CHAR_OCTET_LEN = 32
```

sys 与已有 tenant 均从 `4.0.6/5` 升到 `/8`，没有 upgrade error，旧行数据仍可读。作者又创建两组同 DDL 控制：升级 tenant 内的新 schema，以及全新 tenant。旧表、新 schema 控制和新 tenant 控制的 `STATISTICS`、`COLUMNS` diff 均为零。

最后再次干净停止并重开同一数据目录，bootstrap 保持 `/8`，没有重复 DDL/view replay 失败；重启前后及控制组之间的查询结果仍为零差异。这条证据同时覆盖了“旧对象被修正”“新对象没有另一套结果”和“重启不会再次破坏视图”。

## 验证边界和检查项

PR 报告全部 12 个 touched packages 的 unfiltered CGo `-race -count=1` 通过、0 races，CGo `go vet`、gofmt 和 diff whitespace 检查通过，Required CI 为绿色。最终评审核对了源码、release tag 和升级报告，但明确说明**没有独立执行数据库升级**，因此 stopped-upgrade/reopen 仍属于 author-run evidence。

这次留下的检查项是：

- 结果列元数据要沿 plan graph 追踪来源，不能只看局部 slot index；外连接还要重新判断结果级 nullability。
- SQL mode 影响 bind-time overload 时，必须同时处理 plan cache 和 prepared invalidation；mixed signed/unsigned domain 与溢出单独验证。
- `information_schema` 按声明语义计算，prefix part 与完整 key part、字符长度与 octet 长度、framed 与 legacy labels 都要分别覆盖。
- 替换持久化视图时，用 official release 的 stopped datadir 做升级和重开，并加入新 schema、新 tenant 控制，不能只依赖 mock idempotence。
