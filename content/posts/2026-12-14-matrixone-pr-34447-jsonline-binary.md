---
title: "Base64 不能靠猜：JSONLINE 二进制往返为什么需要显式标签：PR #34447 复盘"
date: 2026-12-14
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "JSONLINE", "Binary Data", "Compatibility"]
description: "4.2.9 的 JSONLINE 把 00FF 导出成裸 Base64 字符串，默认 LOAD 却存回字符串字节。PR #34447 用显式 $binary 标签修复默认往返，同时处理旧文件、旧 reader、NULL marker 和 Kafka 共享解析路径。"
---

`VARBINARY` 中的两个字节 `00FF`，经 4.2.9 的 JSONLINE 导出后变成：

```json
{"raw":"AP8="}
```

再用默认 loader 读回，存储的却不是 `00FF`，而是字符串 `AP8=` 的四个字节 `4150383D`。一次看似普通的 export/import，数据已经改变。

最直接的补救是把“像 Base64 的字符串”自动解码，但这会误伤合法输入：用户原本存储的就是字面量 `AP8=` 时，它在文件里的表示完全相同。格式里没有足够信息让 reader 猜出 writer 的意图。

[PR #34447](https://github.com/matrixorigin/matrixone/pull/34447) 因此引入显式 `{"$binary":"..."}` 标签，同时保留旧文件的 opt-in 解码，并补上 maintenance branch 特有的旧 reader 迁移问题。

## 新文件用标签表达类型，裸字符串保持字面量

新的 JSONLINE OUTFILE，包括根据 `.jsonl` 后缀推断格式的导出，会把 BINARY、VARBINARY 和 BLOB 写成：

```json
{"raw":{"$binary":"AP8="}}
```

默认 file reader 只对这类 single-key object 做二进制解码，object 和 array 两种 JSONLINE record 都支持。普通字符串 `"AP8="`、`"test"` 仍然是字面量，不能因后缀、长度或解码成功就被当成二进制。

如果目标列是 JSON，这个 tagged object 仍作为 JSON 保留，而不是被目标无关地拆掉。空字节、SQL NULL 和 JSON null 也继续保持区别。

reader 的关键分支可以概括为：

| 文件输入 | 读取结果 |
| --- | --- |
| 默认模式 `"AP8="` | 字面量字符串，不自动 Base64 解码 |
| file binary destination 上的 `{"$binary":"AP8="}` | 字节 `00FF` |
| legacy 模式 `"AP8="` | 只对明确声明的旧 archive 解码为 `00FF` |
| 未打标签的 `"\\N"` | 保留 released SQL NULL 语义 |
| legacy 模式 `"XE4="` 或 tagged `{"$binary":"XE4="}` | 字节 `5C4E`，也就是字面量 `\N`，不是 NULL |

对于已经确认由 v4.2.9 写出的 bare-Base64 archive，LOAD DATA 或 CREATE EXTERNAL TABLE 使用 `'json_binary'='legacy_base64'`，SHOW CREATE TABLE 保留该选项。server 不会重写旧文件或旧表，也不对来源不明的输入批量猜测格式。

## 新 writer 修好了，旧 reader 却可能静默写错

第一轮评审指出的不是候选版本能否自读，而是反向兼容：v4.2.9 reader 不认识 `$binary` 标签，可能把对象文本 `map[$binary:AP8=]` 当成普通内容写入，甚至报告成功。只在两个新版本之间做 round trip，覆盖不到这个维护分支风险。

最终的 [4.2 迁移说明](https://github.com/matrixorigin/matrixone/blob/ea683408ad1c8dffa6220400dbbaa9070fcda9fd/docs/design/jsonline-binary-4.2.md) 把顺序写成 **reader first**：先让所有消费者理解新标签，再切换 feed；仍由 v4.2.9 或 string-only client 消费时，保留单独的字符串输出。

迁移工具对已知 binary field 校验 Base64 payload，再复制成字符串并保留 null。对于有界 BINARY/VARBINARY，也可以用 `TO_BASE64(raw)` projection；wide BLOB 则不能套用这个捷径，应在 v4.2.9 上先读入足够宽的 text，再由 client 解码一次。

验证里专门放了一个 65,539 字节 BLOB：checked file converter 经 v4.2.9 text import 和 client decode 后完整保留，包括最后四个字节；SQL projection 的 negative control 只留下 65,535 字节。converter 还会拒绝 malformed 和 untagged input，避免迁移工具本身再次靠猜。

恢复步骤同样属于文件协议的一部分：保留原文件、writer version 和 schema；失败时丢弃 partial output 或 staging table，从原件重试；切换前比较 row count 和 bytes。这次没有 catalog version 或 data-directory downgrade，但“不需要 catalog 迁移”不等于“不需要数据迁移方案”。

## 共享 parser 里还有两个 P1 边界

### NULL marker 必须先于 legacy Base64 解码

在显式 `legacy_base64` 模式下，初版把未打标签的 `"\\N"` 也送进 Base64 decoder，导致 load 失败。released reader 原本把它解释为 SQL NULL，迁移文档也承诺保留这一语义。

修复把原始 untagged NULL marker 的判断放到 legacy decode 之前。同时必须保留反向对照：`"XE4="` 是字符串 `\N` 的 Base64，无论 bare legacy 还是 tagged 形式，都应得到字节 `5C4E`，不能再次映射成 NULL。

已有的 v4.2.9 archive 测试没有自动覆盖这个问题，因为旧 writer 对 SQL NULL 通常写 JSON null。最终补了 object 和 array record 的 focused regression，专门覆盖这个分支顺序。

### 文件格式标签不能改变 Kafka 既有消息语义

另一个评审发现，Kafka JSONL scan 也调用同一个 JSONLINE parser。已有 `ENGINE=KAFKA` 表可以把 `{"b":{"$binary":42}}` 按旧逻辑读成 `map[$binary:42]` 的文本字节；新 tag 分支如果先于输入来源判断执行，同一条消息就会变成“payload must be a string”错误。

最终把 file binary tag decoding 限定在 file input，Kafka 继续走原有解释，并为 numeric 和 string 两种 `$binary` object 增加 parser regression。这里修的不是“Kafka 也支持新文件协议”，而是确保文件协议演进没有偷偷改变已有 streaming 输入。

## 验证要覆盖真实旧文件，也要说明哪份证据属于哪个 head

作者在本地 Darwin/arm64 上分别构建 published v4.2.9 tag 和候选版本，使用独立数据目录顺序验证。七行数据覆盖三种 binary 类型、零字节、NULL、空字节、字面量 `\N`、ASCII 和 256-byte payload；真实 v4.2.9 archive 通过 legacy option 读回，external table restart 后仍可查询，显式 JSONLINE 和 `.jsonl` 推断两条往返都匹配。

用于有界兼容导出的 string feed 与 released archive 逐字节一致，SHA-256 为 `3b7c6b66ade59b9b7b56108a96cdb3368909715180bfed2c5aabb9dd4d50f506`。把 tagged 文件直接交给 v4.2.9，则实际复现了写入 `map[$binary:AP8=]` 文本的错误，而不只是从源码推断风险。

同一实例的 BVT receipt 为 21/21 两次，运行前、两次之间和运行后都检查了两个 database 与资源文件已经清理。但这份运行属于较早的 `53005b4e93`，早于 NULL-marker 修改，不能写成最终 head 的完整通过证明。

最终评审对应 `b4b43e622c90ee8a149095514ed80fb9148ededd`：exact-head Ubuntu x86 job 报告 `TestJSONLineBinaryRoundTrip` 通过，覆盖 object 和 array；Required CI 通过。评审核对了 NULL 与 Kafka 调用路径，但没有独立重跑，Kafka 单项测试和后续 `4.2-dev` 集成也未由评审独立验证；该 head 的两个 upgrade compatibility jobs 均为 skipped。

原始问题见 [issue #34399](https://github.com/matrixorigin/matrixone/issues/34399)。

## 这次留下的检查项

- 不要根据“能成功 Base64 解码”猜二进制类型；新格式需要显式标签，旧格式通过明确 opt-in 识别，字面量输入保持原样。
- 文件协议修复同时验证新 writer→新 reader、旧文件→新 reader、新文件→旧 reader，并为最后一条给出 reader-first、转换和恢复路径。
- 修改共享 parser 时，沿调用方检查 file、external table、Kafka 等来源语义；NULL marker、编码后的 marker 文本和空字节必须分别测试。
