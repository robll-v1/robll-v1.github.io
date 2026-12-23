---
title: "BIT 字面量能取长度，为什么 BIT 列却报类型错误：PR #35130 复盘"
date: 2026-12-19
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "BIT", "LENGTH", "Function Overload"]
description: "PR #35130 为 LENGTH 与 CHAR_LENGTH 家族注册原生 BIT overload，按 BIT(M) 的声明宽度 ceil(M/8) 返回字节数，保留 NULL、前导零和跨分支 overload 布局。"
---

下面两条 SQL 在旧实现中并不等价：

```sql
SELECT LENGTH(b'101');  -- 1
SELECT LENGTH(b) FROM bt2;  -- ERROR 20203: bad value [BIT]
```

`bt2.b` 是 `BIT(8)`。同一列上的 `HEX`、`b+0` 都能执行，MySQL 对 LENGTH、OCTET_LENGTH 和 CHAR_LENGTH 也都返回 1。[issue #31183](https://github.com/matrixorigin/matrixone/issues/31183) 说明，BIT 字面量经过的转换路径没有覆盖 typed BIT column。

这会让通用的 `MAX(LENGTH(col))`、数据画像和 ORM 元数据查询在包含 BIT 列时直接失败，而不是得到一个可处理的数值。

[PR #35130](https://github.com/matrixorigin/matrixone/pull/35130) 为 `4.2-dev` 补入 main 的原生 BIT overload。它不是在函数入口增加一个无条件 CAST，而是让函数类型系统直接识别 BIT 的声明元数据。

## 返回值取决于声明宽度，不取决于当前数值大小

`BIT(M)` 的存储字节宽度是：

```text
ceil(M / 8)
```

所以 BIT(1)、BIT(8)、BIT(9)、BIT(16)、BIT(64) 分别返回 1、1、2、2、8。无论当前值是 0、1 还是最大值，声明宽度都不变；前导零也不能被当作“没有意义的字节”删掉。

最终 `LengthBit` 从列的类型元数据计算这个固定宽度，按 vector 计算一次并复用 NULL-aware 执行。它不需要把 BIT 展开成可读文本、分配 binary string，或对位模式做 UTF-8 解码。

这也解释了为什么 LENGTH 与 CHAR_LENGTH 家族在这条路径上得到相同的字节数：处理的是 BIT 的二进制存储宽度，不是字符序列中的 Unicode code point 数。

## 用原生 overload 修复，同时保持跨分支函数身份

最终注册为 `types.T_bit` 增加：

- `LENGTH` / `OCTET_LENGTH`：overloadId 4；
- `LENGTH_UTF8` / `CHAR_LENGTH` / `CHARACTER_LENGTH`：overloadId 6。

槽位与 main 的精确布局一致，避免 `4.2-dev` 和 main 对同一个持久化函数 ID 产生不同解释。修复只针对 LENGTH 家族，没有新增一条全局 BIT→string 转换规则，因此不能外推为所有字符串函数或 CAST 行为都已改变。

## 验证必须覆盖零值、NULL 和声明边界

作者在 PR 中报告 `Length|Bit` focused `-race -count=5` 共 340 个 top-level tests 和 1,255 个 subtests 通过，静态检查通过。批准评审独立追踪类型元数据并建模全部 64 个合法宽度，确认 Exact Required CI 通过；评审没有独立运行 SQL、PHP 或升级。

issue 中的后续 QA 在 main 上验证 BIT(1/8/9/16/64) 的零值、非零值、NULL、最大值、literal、普通字符串及 SUM/MAX 聚合，并在三个服务端入口重复执行。那份记录证明 main 的先前修复，不能替代本次 `4.2-dev` backport 的独立实跑；QA 也明确没有把结论扩展到全部 BIT 字符串转换。

## 这次留下的检查项

- BIT 长度测试同时覆盖字面量与 typed column、声明宽度、零值、前导零、NULL 和最大值，不能只测 BIT(8) 的全 1。
- 原生 overload 保持函数 ID 与跨分支布局，并避免引入全局 coercion 或不必要的逐行分配。
- LENGTH 家族修复不等于完整 BIT 转换矩阵；聚合、普通字符串和未覆盖函数应分别保留控制与边界。
