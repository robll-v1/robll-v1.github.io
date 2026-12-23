---
title: "都叫 zlib，为什么 MySQL 解不开 MatrixOne 的 COMPRESS：PR #35143 复盘"
date: 2026-12-20
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "COMPRESS", "zlib", "Upgrade Compatibility"]
description: "PR #35143 将 COMPRESS/UNCOMPRESS 对齐 MySQL 的四字节长度前缀与 zlib framing，同时保留旧 raw-DEFLATE 数据读取，并补上生成列绑定与跨 Go 工具链升级维护边界。"
---

`COMPRESS` 最初在 MatrixOne 中直接报“不支持”。[issue #23021](https://github.com/matrixorigin/matrixone/issues/23021) 只是要求补齐这个 MySQL 函数；main 的 #27965 随后发现，早期实现即使声称使用 zlib，实际写的却是 raw DEFLATE。

这会造成几种同时存在的问题：MatrixOne 输出不能被 MySQL 直接解码，MySQL 压缩值也读不进来；空输入和尾部空格行为不同；`UNCOMPRESS` 返回 VARCHAR 还可能破坏任意二进制内容；不可信的长度前缀甚至可能诱导过大的内存分配。

[PR #35143](https://github.com/matrixorigin/matrixone/pull/35143) 将 main 的修复 backport 到 `4.2-dev`，并继续保留旧 MatrixOne raw-DEFLATE 数据的读取能力。难点不只是换一个压缩库调用，而是跨版本数据、函数 overload 和生成列索引都要一起处理。

## MySQL framing 不只是“压缩后的字节”

最终实现写入 MySQL 约定格式：

```text
4 字节 little-endian 原始长度 + zlib stream
```

同时处理空输入、trailing-space 的 `.` marker、长度掩码与 `MaxBlobLen` 上限。压缩和解压输出都按实际产生量扩容，不能仅凭输入里的声明长度一次性分配巨大 buffer。

`UNCOMPRESS` 返回 BLOB，并同时接受两种输入：新的 MySQL zlib frame 和历史 MatrixOne raw-DEFLATE payload。这个“read both”让升级后的新二进制能读旧数据，但不反向承诺旧二进制能读懂新写入的 zlib 值；非法或超限输入返回 NULL。

三个相关函数 `COMPRESS`、`UNCOMPRESS`、`UNCOMPRESSED_LENGTH` 使用 fid 387、388、389。最终注册只保留 slots 0..3，将 `4.2-dev` 独有的 4..7 置零，从而与 main 共用同一组 12 个 overload ID，避免停止升级后同一个持久化函数 ID 指向另一种签名。

## 批量执行要复用 codec，也要限制缓存保有量

新实现按 vector 复用 `zlib.Writer`、resetter、bounded output buffer 和 32 KiB copy scratch。输出 buffer 的保留量封顶 1 MiB，避免一次超大文档让整个执行进程长期持有大块内存。

作者 benchmark 报告，8,192 行 COMPRESS 的内存与分配次数接近基线，UNCOMPRESS raw 路径也保持稳定。这些数字证明的是指定 benchmark 的资源开销，不是压缩比或所有数据形态下的吞吐保证。

## 跨 Go 工具链字节不同，生成列和索引不能只假设语义相同

两个版本都使用 Go 标准库 `compress/zlib`，解码结果可以一致，压缩后的具体 bytes 却可能不同。PR 给出的例子是 `COMPRESS('Hello')` 在 Go 1.26.4 下为 21 字节、Go 1.27.1 下为 22 字节。

如果 STORED/VIRTUAL generated column 或 UNIQUE/secondary index 直接派生自 `COMPRESS()`，这个差异就可能改变索引键。升级文档和脚本因此要求流量恢复前重算派生值、检查 CHECK/conflict，并重建相关索引，而不是只验证 `UNCOMPRESS` 能读回原字符串。

## 评审反例：重建索引并不会自动重绑 CHAR_LENGTH

最终评审还抓到一种更隐蔽的旧绑定：

```sql
n AS (CHAR_LENGTH(UNCOMPRESS(payload))) STORED
```

released 定义中的 `UNCOMPRESS` 返回 VARCHAR，所以 `CHAR_LENGTH` 绑定的是“按字符计数”的 overload；新定义返回 BLOB 后，fresh bind 会选择“按字节计数”的 overload。

仅执行 UPDATE 和 index rebuild 会沿用已保存的函数 ID，不会自动改成新绑定。于是压缩一个 `é` 后，升级表可能继续得到字符数 1，新表却得到字节数 2；ASCII 检查或 `OCTET_LENGTH` 控制都掩盖不了这个差异。

最终方案把升级契约写清楚：要保留 released character-count 语义，就保留旧绑定并验证；要采用目标 byte-count 语义，就必须显式重定义生成列，再重建索引。新增 stopped-upgrade 控制用多字节值区分 retained、rebound 和 fresh 三种定义，并检查后续写入、索引与全表读取、restart。

## 验证与范围边界

作者在 exact HEAD 上报告 focused `-race -count=5` 共 160 项通过，完整 function 包 race 共 5,286 项通过；另做四阶段 stopped upgrade，覆盖 Go 1.26.4 → 1.27.1 → 1.26.4、生成列重建、重复键拒绝和解码检查。这些是作者运行结果。

最终批准评审核对了 retained/rebound/fresh 的升级契约和 fixture，并确认 Exact Required CI 通过；评审没有独立执行 stopped upgrade。main 后来增加的 bounded VARBINARY 推断和 malformed-input warnings 不在这次 backport 范围，也不能随函数补齐一起宣称。

## 这次留下的检查项

- 压缩格式兼容同时验证 length prefix、zlib/raw-DEFLATE、空输入、尾部空格、二进制、非法流和输出上限，不能只比较解压后的 ASCII。
- 跨版本函数变更固定 overload ID，并分别验证旧数据可读、新版本写入和旧版本不能消费新格式的方向性。
- 对派生生成列和索引检查真实 bound expression；需要新语义时显式重定义，不能让“重建索引”冒充“重新绑定”。
