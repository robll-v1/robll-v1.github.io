---
title: "默认值明明还是 draft，为什么 Doctrine 总认为表变了：PR #35122 复盘"
date: 2026-12-19
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Doctrine DBAL", "COLUMN_DEFAULT", "MySQL Compatibility"]
description: "PR #35122 修正显式 COLLATE 字符串默认值在 COLUMN_DEFAULT 与 SHOW COLUMNS 中的解码，同时保留复合表达式、SQL NULL 与既有 catalog 语义。"
---

Doctrine DBAL 做一次看似无损的 schema round-trip：读出表定义、删表、按读出的定义重建，再比较前后结构。理论上比较结果应为空，MatrixOne 上却始终存在一项默认值差异。

第一次内省时，字符串列的默认值是 `draft`；重建后却变成：

```text
('draft') collate utf8mb4_general_ci
```

这不是用户把默认值改成了另一段表达式，而是 `information_schema.COLUMNS.COLUMN_DEFAULT` 把持久化格式化后的 SQL 片段直接交给了客户端。[issue #34336](https://github.com/matrixorigin/matrixone/issues/34336) 将其记录为 Doctrine DBAL 4 的 phantom default diff。[PR #35122](https://github.com/matrixorigin/matrixone/pull/35122) 把 `4.2-dev` 上 #34356 的对应修复 forward-port 到 main。

## 问题不在默认值求值，而在元数据解码

`columnDefaultValue` 读取的是 `plan.Default.OriginString`。这段文本由持久化 formatter 生成，可能保留外层括号和显式 `COLLATE`，所以不能只假设它永远是首尾各一个单引号的普通字符串。

旧实现虽然调用了 MySQL lexer，但只接受一种形态：扫描到一个 `STRING`，并且扫描位置正好等于整段文本长度。一旦后面还有 `) COLLATE ...`，就退回原始文本，最终让 DBAL 把整段定义当作默认值。

因此，同一份逻辑默认值有两种表示：

```text
数据库实际默认值：draft
旧元数据输出：   ('draft') collate utf8mb4_general_ci
```

修复目标是让元数据读取恢复这个字面量的值，不是重新执行默认表达式，更不是改写 catalog 中已经保存的定义。

## 最终解码器只接受完整的字面量结构

最终代码仍然使用 MySQL scanner，并沿用 `OriginString` 自己的转义规则，避免读取方的 SQL mode 改变持久化文本的解释。它只识别两类完整输入：

```sql
'draft'
('draft') COLLATE utf8mb4_general_ci
```

扫描过程依次验证可选的左括号、字符串字面量、右括号、`COLLATE` 和 collation 名称，并要求最后没有剩余 token。collation 名称可以是普通标识符、引用标识符、字符串或 `BINARY`。

一旦结构不完整或其实是复合表达式，就返回原文。例如不能只因为文本以 `('draft')` 开头，就把后续运算或函数一并吃掉。这样，修复不会把默认值元数据读取扩张成一个不完整的 SQL 求值器。

几个边界也保持在原来的层次：

- 空字符串解码后仍是确定的非 NULL 默认值，不能与“没有默认值”的 SQL NULL 混淆；
- 既有 DECIMAL、BIT 等专用格式化路径仍优先于字符串解码；
- 非字面量表达式保留原始文本，不改变默认值的存储或执行语义；
- 这次修改同时服务于 `COLUMN_DEFAULT` 和 `SHOW COLUMNS`，因为它们共享这条元数据解码路径。

## 测试通过不等于 DBAL 闭环已经完成

作者在 PR 中报告，目标单测 `-race -count=5` 共 150 个 top-level/subtest 通过，较宽的 `ColumnDefault|MoShowVisibleBin` 运行共 189 个通过；`go vet`、固定版本 `golangci-lint`、`make err-check`、格式及 diff 检查也通过。这些是作者报告的测试结果。

最终批准评审核对了固定提交 `60e203c669` 的源码和测试，确认 Exact Required CI、Ubuntu x86 UT 与 pessimistic multi-CN BVT 通过；评审没有独立运行 SQL 或 Doctrine DBAL，并明确保留双分支 PHP round-trip 验收。

后续 QA 更说明了这个边界。测试者在 `4.2-dev` 上确认 `SHOW COLUMNS` 和 `COLUMN_DEFAULT` 都返回 `draft`，但完整 DBAL 流程最初又被缺失的 `information_schema.COLLATION_CHARACTER_SET_APPLICABILITY` 阻断。该依赖后来由 #34303 合入，复测记录则归入 #35438：默认值已经正确，但 DBAL 内省长度和重建仍有其他差异。原 issue 最后按重复跟踪关闭，不能据此宣称整个 Doctrine schema round-trip 已全面通过；main 的独立 PHP/DBAL 验收也没有在这条评审证据中完成。

## 这次留下的检查项

- 元数据接口返回的是逻辑值还是持久化 SQL 片段，要有明确边界；ORM 往返比较会把两者差异放大成无限 schema diff。
- 解码完整字面量时同时覆盖括号、COLLATE、转义、空字符串和不完整输入，复合表达式必须失败关闭并保留原文。
- 单点 `COLUMN_DEFAULT` 修复不能替代真实客户端闭环；双分支、依赖视图、第二次内省和 `compareTables` 都需要独立证据。
