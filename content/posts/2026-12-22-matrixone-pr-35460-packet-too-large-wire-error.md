---
title: "包确实太大了，为什么客户端收到的不是 MySQL 1153：PR #35460 复盘"
date: 2026-12-22
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "MySQL Protocol", "max_allowed_packet", "Proxy"]
description: "PR #35460 将 frontend 与 proxy handshake 的超限包错误统一为 MySQL 1153/08S01，不改变包大小阈值、正常读取路径和连接数限制的错误优先级。"
---

客户端发送超过 `max_allowed_packet` 的 MySQL packet，MatrixOne 已经拒绝了请求，但返回的是内部错误 `13125/HY000`。MySQL 8.0 对同类故障返回的是：

```text
ERROR 1153 (08S01): Got a packet bigger than 'max_allowed_packet' bytes
```

这不是文字风格差异。PHP mysqli、PDO 和兼容测试会按 errno 与 SQLSTATE 分类处理；`08S01` 属于连接/通信错误，`HY000` 配内部编号则会把一个明确的协议限制伪装成普通服务端故障。

[PR #35460](https://github.com/matrixorigin/matrixone/pull/35460) 修正 `4.2-dev` 的两条入口，让“包太大”从底层缓冲区一直到客户端错误包都保持同一个公开身份。

## 根因在错误出口，不在包大小判断

最终代码没有改变 `max_allowed_packet` 的解析或阈值比较，而是在两个拒绝点替换 MySQL 映射：

- `pkg/frontend/mysql_buffer.go`：直连 frontend 读取到超限 packet 时返回 `moerr.ER_NET_PACKET_TOO_LARGE`；
- `pkg/proxy/client_conn.go`：Proxy handshake 阶段遇到同类超限，也返回同一个 1153/08S01，而不是保留内部错误。

这样直连和经 Proxy 的客户端看到的是同一类 MySQL 错误，不需要针对部署拓扑分别捕获 MatrixOne 私有编号。

`max_allowed_packet` 在 `4.2-dev` 本来就支持 GLOBAL 和 SESSION 的 `ScopeBoth`。本 PR 没有新增 SESSION scope，也没有把“变量可设置”扩大成所有协议行为都已兼容。

## 错误码变化不能改变阈值和连接管理

批准评审特别核对了几条不变量：

- 严格的大小阈值不变，不能因为换错误类型而多放过一个边界包；
- 正常 packet 的读取和错误传播路径保持原样；
- Proxy 连接数限制仍有原来的优先级，连接过多继续返回 `1040/08004`，不会被误映射成 1153；
- 只有 oversized-packet rejection 进入新映射，其他网络或握手错误不共享这个出口。

因此，测试不能只构造一次超大输入看字符串，还要保留正常读取与 connection-limit 控制组。

## 验证覆盖 wire 观察点，但不替代真实 PHP

frontend、proxy 和 connection-limit 测试都更新为检查公开 errno 与 SQLSTATE，避免只验证内部 `moerr` 常量。这样才能证明转换最终到达客户端协议，而不是错误树里新增了一个未被序列化的映射。

作者在 HEAD `1546dddefd` 上报告，frontend 与 proxy focused `-race -count=5` 共 30 个 top-level tests 和 75 个 subtests 通过，0 failure/skip/race；vet、固定版本 lint、err-check、格式及 diff 检查也通过。这些是作者报告的结果。

最终批准评审独立检查源码、离线 error-map 与阈值控制，确认 Exact Required CI 通过，但没有独立运行 Go、PHP 或 MatrixOne。本文因此不把这次修改写成已经完成目标 PHP 驱动与 Proxy 全链路实测，也不把相关 SESSION 兼容问题一并关闭。

## 这次留下的检查项

- 协议错误回归同时检查 errno、SQLSTATE 和最终 wire packet，不能只比较内部错误文本。
- 超限包分别覆盖 frontend 与 Proxy handshake，并保留阈值边界、正常读取和连接数限制控制组。
- 区分变量作用域、包大小判断和错误映射三个修复面；作者测试、评审离线检查和真实客户端验收分别记录。
