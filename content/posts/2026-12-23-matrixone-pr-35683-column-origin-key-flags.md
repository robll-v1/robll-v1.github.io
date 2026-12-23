---
title: "查询没有行，客户端仍在读表结构：PR #35683 的结果列元数据复盘"
date: 2026-12-23
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "ColumnDefinition41", "Result Metadata", "PHP Compatibility"]
description: "PR #35683 修复 MULTIPLE_KEY、BINARY 和 ENUM/SET 来源元数据，沿计划投影追踪物理列，并在评审后把未解决的 VIEW origin 语义排除在错误断言之外。"
---

`WHERE 1=0` 的查询一行也不返回，PHP 仍能从结果集读出索引、字符集和物理列来源。ORM 的 schema introspection、表单生成和类型映射都依赖这些字段，所以“没有数据”不能证明元数据路径没被执行。

[issue #34327](https://github.com/matrixorigin/matrixone/issues/34327) 创建含 `INT UNSIGNED` 普通索引、`VARBINARY` 和 `ENUM` 的表，再用表别名与列别名做空结果查询。MySQL 8.0.46 的三个关键 masked flags 分别是：

```text
number_alias：40  = UNSIGNED | MULTIPLE_KEY
binary_alias：128 = BINARY
enum_alias：384   = BINARY | ENUM
```

main 当时丢掉 `MULTIPLE_KEY`，ENUM 还丢失 `BINARY` 和物理表/列来源；`4.2-dev` 另有把 alias 写进 `org_table/org_name` 的差异。

[PR #35683](https://github.com/matrixorigin/matrixone/pull/35683) 修的是 main 的 planner 到 `ColumnDefinition41` 链路。值本身没有错，客户端看到的“这列从哪里来、有什么键和类型属性”却错了。

## 三类缺失对应三层原因

第一，plan 的 `ColDef` 没有独立的 `multiple_key`，前端自然无法编码 `MULTIPLE_KEY_FLAG=0x0008`。第二，来源追踪主要识别直接 `Expr_Col`，ENUM/SET 的透明输出表达式和投影/JOIN 重映射可能让追踪提前停止。第三，binary collation 只设置 charset，没有像 MySQL 那样设置 `BINARY_FLAG`。

最终 proto 以 additive field `ColDef.multiple_key=26` 携带状态，并补入 DeepCopy 与 frontend flag 编码。它只是结果发布元数据，不改变存储层索引定义。

来源解析新增 `resultColumnDirectColRef`，只穿透透明输出表达式，继续沿 projection、sink scan 和 JOIN 找物理列；算术、聚合、DISTINCT 等计算表达式仍不继承键标志，避免把“由索引列算出”误报成“本身就是索引列”。

别名分为两层：`table/name` 保留查询可见的表别名和列别名，`org_table/org_name` 保留物理表与原列。直接表和 self-join 都沿这条规则生成文本与 prepared metadata。

协议测试没有停在 planner 字段：它逐字节比较 COM_QUERY 的 `makeColumnDefinition41Payload`、`MakeColumnDefData` 缓存和 `SendPrepareResponse` 包，再解析 name、org_name、table、org_table 与完整 flags，防止三条发布路径各自漂移。

protobuf 侧也用 descriptor diff 限定变更面。作者报告双重生成结果一致，解码后的 descriptor 只新增 `optional bool ColDef.multiple_key=26`，没有把大批量生成代码误当成额外协议改动。

## 键标志不能互相覆盖，也不能只看剪枝后的列

PRIMARY、UNIQUE、MULTIPLE 在 MySQL 元数据中不是互斥枚举。同一列可以既属于 PRIMARY，又作为另一个非唯一索引的首列；最终代码遍历索引并独立 OR 标志，因此保留 `PRI|MUL`、`UNI|MUL` 这类组合，同时排除 `__mo_cpkey_col`、`__mo_fake_pk_col` 等内部键。

没有显式用户 PRIMARY KEY 时，MySQL 还会选择符合条件的 UNIQUE index 作为 metadata primary。实现按声明顺序寻找完整长度、所有键列 NOT NULL、非隐藏的 UNIQUE 候选，接受 STORED generated part，拒绝 VIRTUAL 和部分前缀。

这里最容易漏的是 scan column pruning：只查询复合 UNIQUE 的第二列时，剪枝后可能看不到第一列，进而误判候选资格。修复在优化前从完整 TableDef 选出候选，把索引名写入 plan-owned clone 的私有 property，再让投影、视图、JOIN、DeepCopy 和 protobuf round-trip 携带它；共享 catalog 定义不被原地修改。

前缀长度也按真实容量判断。字符前缀按字符、二进制前缀按字节；TEXT 还要结合 collation 的 max bytes 检查精确容量，不能用简单乘法把部分索引伪装成完整索引。

## BINARY_FLAG 同时影响 MySQL 协议和 Parquet 导出

前端现在对 `BinaryBytes`、`LegacyBin`、`BinPadSpace`、`UCA900Bin` 等 binary collation 设置 `BINARY_FLAG`。因此 `utf8mb4_bin` 的 ENUM 能同时得到 charset 46 与 `BINARY|ENUM`，VARBINARY 则仍是 binary charset 63 的原始字节语义。

这个协议修正会碰到已有 Parquet 分类：导出器过去用 `BINARY_FLAG` 判断是否输出 UTF-8 String。如果直接沿用新 flag，binary-collated text 会被误当 raw bytes。

最终 `parquetEffectiveFlag` 只在非 0、非 63 charset 上为 Parquet 清掉该位：`utf8mb4_bin` 文本仍导出为带 UTF-8 logical type 的 String，真正 BINARY/VARBINARY/BLOB 保持 BYTE_ARRAY。wire metadata 与导出 schema 因而不是一套 flag 机械复用。

## 评审拦住的是“把错误 VIEW 语义写成永久测试”

初版新增的 view-join 测试期望 `table=mk_special, org_table=mk_special`，也就是 VIEW 展开后暴露底层物理表。评审对照 MySQL 8.0.46 指出，那里应保留 view alias 和 view name；物理表 key-flag 推导正确，不代表可见 origin 也正确。

作者没有在这个 PR 里顺带重写既有 VIEW 展开，而是做 test-only 修正：新增 direct self-join，完整断言 alias、物理 origin 和 flags；VIEW case 只保留 key/type flags、列名与 text/prepared packet 一致性，不再断言那个与 MySQL 相反的 table origin。

这意味着一般 VIEW origin 兼容仍是明确未覆盖项，而不是已经修复。批准评审接受的是范围收窄后的直接表修复，并确认同步 main 前后的相关生产补丁一致。

## 验证数字不能跨分支、跨版本挪用

PR body 记录作者对 planner、frontend 和 protobuf 做 `-race -count=5`，合计 24,100 passes，非生成生产 diff 的可执行变更行覆盖 135/135，并做了双重 protobuf regeneration 与 descriptor diff。评审修正后另有 2,550 个中间版本 race passes，两者不能混写成同一次最终运行。

批准评审独立做了源码、diff 和离线 flag/charset 检查，复现 40/128/384、JOIN ENUM/SET 组合与 Parquet 分类；没有独立运行 MatrixOne、MySQL 或 PHP。

issue 后续 QA 只报告 `4.2-dev` 上 PHP 8.4.28 的 MySQLi/PDO 普通查询和预处理三轮通过，并明确没有独立复测 main。该结果不能冒充这个 main PR 的客户端验收；main 最终 head 的 CI 也曾取消，证据边界需要保留。

## 这次留下的检查项

- 结果元数据测试使用空结果同时检查 alias、物理 origin、charset、完整 16-bit flags，并覆盖 COM_QUERY 与 COM_STMT_PREPARE。
- 键标志按多个索引独立组合，覆盖复合键剪枝、候选 UNIQUE、内部隐藏键、生成列和精确前缀容量；计算表达式不得继承来源键标志。
- 修改共享 flag 后检查 Parquet 等下游消费者，并把未解决的 VIEW origin、跨分支 PHP 验收与已验证的直接表语义分开记录。
