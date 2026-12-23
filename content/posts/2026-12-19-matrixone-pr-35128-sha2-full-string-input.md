---
title: "SHA2 返回了合法摘要，为什么完整性校验仍然失败：PR #35128 复盘"
date: 2026-12-19
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "SHA2", "LONGTEXT", "Function Overload"]
description: "PR #35128 修正 SHA2 在类型匹配阶段把 TEXT/BLOB 窄化为 65535 字节 VARCHAR 的问题，使哈希覆盖完整输入，并保持摘要长度参数、NULL 和错误语义不变。"
---

一个 160,000 字节的 `LONGTEXT` 值，存储长度读出来是完整的，`SHA2(payload, 256)` 却与 `SHA2(LEFT(payload, 65535), 256)` 完全相同。

[issue #28103](https://github.com/matrixorigin/matrixone/issues/28103) 给出了两个不同的 SHA-256：

```text
SHA2(payload, 256)              = 前 65,535 字节的摘要
独立计算全部 160,000 字节的摘要 = 另一个值
```

即使 `CAST(payload AS TEXT)` 保留了 160,000 字节，SHA2 结果仍然是前缀摘要。存储没有截断，客户端读取也没有截断，丢失发生在函数求值入口。

[PR #35128](https://github.com/matrixorigin/matrixone/pull/35128) 将 main 的修复适配到 `4.2-dev`。它不改变 SHA-256 算法，而是让完整字节序列真正到达同一个哈希执行器。

## 根因是 overload 匹配先做了有界 VARCHAR 转换

字符串输入在进入 SHA2 前被类型匹配规则向 VARCHAR 靠拢，而 VARCHAR 的 65,535 字节上限把 LONGTEXT、TEXT 和 BLOB 的长值截短。执行器随后忠实地哈希了它收到的全部 bytes，所以结果格式完全正常，只是输入已经少了一截。

这解释了为什么原始 digest 与 `LEFT(payload, 65535)` 完全一致，也解释了为什么 `OCTET_LENGTH`、原始读取和 CAST TEXT 长度都不能证明哈希输入完整。

对持久化 JSON、manifest、WAL payload 或大包内容做完整性校验时，这种错误尤其危险：两个只在 65,535 字节之后不同的值，会被计算出同一个摘要。

## 最终修复让 matcher 保留原始字符串域

新增 `sha2TypeMatch` 不再把 TEXT/BLOB 强制窄化为有界 VARCHAR，而是保留原输入类型及其完整 bytes。第二个参数声明的 digest size 仍独立转换和校验，不因第一参数保留原域而改变。

哈希仍由原执行器负责，NULL、非法 digest size 和既有错误行为也留在原处。最终改动没有新增 per-row 状态，更没有为长值另写一套 SHA2 算法；修的是进入执行器前的类型选择。

因此，测试必须至少区分三个边界：65,535 字节、65,536 字节，以及远大于边界的 LONGTEXT。只测短字符串无法覆盖这次修复，单看 digest 是 64 个十六进制字符也不能证明内容正确。

## 验证用完整值与前缀值做双重对照

作者在 PR 中报告 `Sha2|SHA2` focused `-race -count=5` 共 20 个 top-level tests 和 45 个 subtests 通过，另有 vet、lint、err-check、格式和 diff 检查。这些是作者运行结果。

批准评审独立做算术验证，比较完整 65,536 字节输入与共同 65,535 字节前缀的期望哈希，并确认 Exact Required CI 通过；评审没有独立启动 MatrixOne，也没有测量延迟。本文因此只把修复结论限定为输入完整性与既有执行语义，不外推性能或原环境客户端验收。

## 这次留下的检查项

- 哈希回归同时计算完整输入与公共前缀的摘要，覆盖 65,535/65,536 边界、LONGTEXT、TEXT 和 BLOB。
- 修改类型匹配时分别验证第一参数完整性和第二参数 digest-size 转换、NULL 与非法值，避免扩大执行器语义变化。
- 存储长度、CAST 长度和 digest 是不同观察点；输出格式合法不能证明输入未被截断。
