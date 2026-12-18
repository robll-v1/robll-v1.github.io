---
title: "DECIMAL(1,0) 为什么能存进 1101：PR #34720 的宽度与 catalog 兼容复盘"
date: 2026-12-18
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "DECIMAL", "Type Conversion", "Upgrade Compatibility"]
description: "PR #34720 修复整数写入 DECIMAL 时跳过宽度校验的问题，并处理缩放前符号翻转、查询 coercion、旧 catalog 表达式、COPY/CLONE/restore 和版本化升级。"
---

在 strict SQL mode 下，`DECIMAL(1,0)` 本应只接受 `-9` 到 `9` 的整数，但 4.2.9 上却出现了三种输入三种结果：

```sql
CREATE TABLE direct_decimal (i DECIMAL(1,0));
INSERT INTO direct_decimal VALUES (1101);   -- 错误地成功
INSERT INTO direct_decimal VALUES ('1102'); -- 20301
INSERT INTO direct_decimal VALUES (1103.0); -- 20301
```

问题也不只发生在直接 INSERT。把含有 `1101`、`-1102` 的 INT 列通过 `ALTER TABLE ... ALGORITHM=COPY` 改成 `DECIMAL(1,0)` 后，四位数仍然保留，换 CN、重启集群后还能读到，随后整数 INSERT 又能写入 `1103`。

这说明不是 strict mode 没开，而是 signed/unsigned integer、HEXNUM、BIT 等来源走到了一条跳过声明精度检查的转换路径。

[PR #34720](https://github.com/matrixorigin/matrixone/pull/34720) 从 main #30639 backport 核心修复，并合入 `-10^p` 边界修复。最终 83 个文件的改动远超一次 cast 检查，因为旧 catalog 中已经持久化的 CHECK、DEFAULT、generated expression 和派生索引，也必须一起考虑。

## 第一层修复：赋值转换必须检查声明宽度

对整数输入 `v` 和 `DECIMAL(p,s)`，在缩放到目标 scale 前，整数的 magnitude 必须小于：

```text
10^(p-s)
```

`DECIMAL(1,0)` 的 integer digits 是 1，所以 `1101` 应在转换前直接拒绝，而不是等值已经写入后再看显示成几位。

最终代码用 `integerDecimalLimit` 计算这个边界，并由 `exceedsIntegerDecimalLimit` 同时处理 signed、unsigned 和 `math.MinInt64` 的 magnitude。DECIMAL64/128/256 都执行 pre-scale check；signed carrier 还会拒绝跨越符号位的输入。`Scale`、`Parse64`、`ParseDecimal64` 等底层溢出也要干净返回错误，不能依赖最终 bit pattern 猜原值。

这里还要保留不同 SQL 上下文的既有语义：

- strict assignment 对越界值报错，失败的 INSERT 不写行，失败的 narrowing COPY ALTER 保留原 schema 和 rows；
- explicit CAST 保留原有 clamping 行为，不能全部改成 strict assignment；
- binder 合成的 `width <= 0` 零宽度 cast 不属于声明列宽，原有 SELECT-context 行为不变。

## 评审反例：先缩放，宽度检查可能看到另一个数

初版修复仍然把部分精度判断放在 scaling 之后。评审给出的 `DECIMAL(18,1)` 反例非常具体：

```text
输入 integer：1844674407370955161
乘以 scale 10：18446744073709551610 = 2^64 - 6
```

乘法本身没有报告 unsigned overflow，但 `Decimal64` 使用 `uint64` 存储，bit 63 又参与符号解释。这个乘积随后可能被看成 coefficient `-6`，宽度检查接受它，最终得到 `-0.6`；对应负输入则可能变成 `+0.6`。

所以“乘法没报错”不代表转换安全，“缩放后的 coefficient 很小”更不能证明原输入在声明范围内。必须在 scale 之前检查原整数 magnitude，并在 carrier sign-bit crossing 发生前拒绝。

最终评审独立核对了 **29,296 个 arithmetic boundary cases**，没有发现模型不一致。这是独立的算术验证，不等于独立运行了 MatrixOne 数据库。

## 第二层修复：查询 coercion 不能都按列赋值处理

整数与 DECIMAL 在 comparison、arithmetic、`BETWEEN`、`IN`、`GREATEST`/`LEAST`、`COALESCE`、`CASE` 中相遇时，binder 会合成目标类型。若合成 DECIMAL 无法容纳完整整数 domain，就需要 widening；能够放入目标宽度的常量则仍可按值 narrowing，保留原有计划形态。

`BIT(n)` 也不能按字节数或内部整数宽度粗略估算，而是通过 `IntegerDecimalDigits` 计算准确十进制位数。对于 `DECIMAL256(76, maxScale)`，只有 BIT 的宽上界可能超过 76 位时，也不能顺手丢掉其他分支保留下来的 precision/scale。

同时，`checkNoNeedCast` 不再把越界常量重写到狭窄 DECIMAL 列 domain。否则 cast 层已经修好了，planner 仍可能提前把错误值解释成合法常量。

这组改动的目的在于：写入路径严格拒绝，不等于普通查询也一律报错或一律扩到最大宽度。

## 第三层修复：旧 catalog 里的表达式和派生键不会自动消失

只限制新写入，无法处理旧版本已经保存的表达式绑定和物化结果。此次通过 copy-on-write 的 `MigrateLegacyCatalogTableDef`，自底向上修复 legacy persisted：

- CHECK；
- DEFAULT 和 ON UPDATE；
- STORED / VIRTUAL generated expressions。

共享的 engine `TableDef` 不被原地修改，显式 CAST 也不会被当成多余表达式剥掉。对已经 fold 成 coefficient 的 DECIMAL default，default-applying write path 直接验证存储值，避免重新 bind 后改变旧定义。

catalog `v4_0_6` 推进到 offset 9，由 per-tenant、可恢复的 `reconcileGeneratedDecimals` 做 bound-tree preflight，检测并修复漂移的 generated/unique keys。需要变更物化值时才走 repair-only COPY，并保持 unchanged FK-referenced keys；read-only CCPR replica 跳过并记录 warning。

升级也不是擅自猜测并改写所有越界业务数据。迁移文档明确保留了 pre-upgrade remediation 边界：same-type COPY 可以保留历史 coefficient，甚至保留越界 folded default；后续 INSERT 真正应用该 default 时会返回 `20301`，需要用户把历史值和定义修成预期范围内的值，而不是让升级器随便选一个数替换。

## COPY、CLONE、restore 为什么也进入同一个 PR

这些路径都会重建或重新绑定 TableDef，如果各走一套简化逻辑，就容易把刚修好的表达式再次写坏，或绕开必要的约束检查。

这次同步处理了几个兼容面：

- ALTER COPY 从 source-proven origin SQL 重绑 generated dependencies，保留 parser 验证过的 identifier quoting、v4.2.9 DUMP schema hash 和 INPLACE 列位置；
- table/database restore 与 historical clone 校验 outgoing live-parent FK，失败时以 `1452` 原子回滚，并保留调用方 `foreign_key_checks`；cyclic historical database clone 与 live autocommit clone 分开处理；
- DATA BRANCH 统一 planner-owned endpoint schema，query-publication restore 能跨 repaired COPY successor 重新绑定 subscriber。

这些改动不是为了扩大功能，而是为了让“修复后的 schema 与数据语义”在不同重建入口中保持一致。

## 验证需要同时固定运行时、发布版本和最终评审边界

作者的大规模运行证据固定在产品提交 `0faacde75d090623f6d5279ee2d5a56b18fb9088`：

| 验证项 | 作者报告结果 |
| --- | --- |
| Full Go unit | 29/29 test-bearing packages，7,229 top-level + 14,831 subtests，0 failures |
| Targeted race | 29/29 packages，1,698 top-level + 3,883 subtests，0 failures、0 races |
| `decimal_integer_width` BVT | 同一实例两次 331/331 |
| `row_constructor` BVT | 同一实例两次 174/174 |
| `generated_column` BVT | 同一实例两次 346/346 |
| query publication suites | table restore 137/137、decimal filter 162/162 |

BVT 在运行前、两次之间和运行后均检查 schema residue 为 0，error files 为 0 B，并生成 byte-exact results。

升级证据有两条：official v4.2.9 的 `4.0.6/5` stopped datadir 升到 `/9`，以及同版本 `4.0.6/8` 升到 `/9`。前者验证 generated-decimal key repair（示例 `0.01 → 1.00`）、obsolete secondary index removal、live QUERY/TABLE subscribers、clean restart、DUMP schema hash 和 historical clone/restore FK rollback；后者验证连续两次 offset-8 snapshot restore、query-publication rebinding 和修复后的 `1.00` index lookup。

fixture provenance 也做了补充：development fixture 中的 75 个 expression protobuf，与 official v4.2.9 实际创建 70 张表后从 catalog 读出的字节逐一相同，覆盖 12 DEFAULT、41 GENERATED、22 CHECK。这样升级测试不再只是“相信开发分支构造的旧格式”。

最终技术评审对应后续 `8b281fef`，确认 pre-scale overflow check 和 offset-9 repair 路径保留，exact Required CI 与 targeted proxy/multi-CN BVT 通过。评审没有独立运行数据库或升级，两个 CI upgrade jobs 均为 skipped，因此 stopped-release replay 仍是作者证据；本文也不据此推导 latency 改善。

原始问题见 [issue #34559](https://github.com/matrixorigin/matrixone/issues/34559)。

## 这次留下的检查项

- DECIMAL 整数赋值要在 scale 前检查 magnitude，并单独覆盖 signed carrier、unsigned extremes、MinInt 和精确 `-10^p` 边界。
- 区分 strict assignment、explicit CAST 与 planner-synthesized coercion，不能用一套规则替换所有上下文。
- 修改表达式绑定后，沿 catalog、generated key、COPY、clone、snapshot/PITR、DATA BRANCH 和 publication restore 检查持久化消费者。
- 升级证据同时固定 released artifact、真实 expression bytes、旧/新 catalog offset、restart 与控制路径；历史越界数据的 remediation 不应伪装成自动修复。
