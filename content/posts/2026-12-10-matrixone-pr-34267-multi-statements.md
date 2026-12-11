---
title: "CLIENT_MULTI_STATEMENTS 都关了，为什么两条 SQL 还是一起执行了：PR #34267 复盘"
date: 2026-12-10
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "MySQL Protocol", "Proxy", "Correctness"]
description: "连接没有协商 CLIENT_MULTI_STATEMENTS，MatrixOne 却仍执行分号分隔的多条 SQL。修复不只是加一个长度判断，还涉及 SQL mode 包装、COM_SET_OPTION 和 Proxy 连接复用。"
---

在一条没有协商 `CLIENT_MULTI_STATEMENTS` 的 MySQL 连接上发送：

```sql
SELECT 311; SELECT 312
```

MatrixOne 仍然执行了两条语句，并返回两个结果集。MySQL 8.0 的行为则是在任何一条语句执行前返回 `1064 / 42000`。

我一开始把修复想得很简单：在 `doComQuery` 里判断语句数量，大于 1 且能力位没开就报错。继续往下跟代码后，我发现这个判断只能盖住普通路径，SQL mode 包装、`COM_SET_OPTION` 和 Proxy 缓存连接都可能绕过它。

[PR #34267](https://github.com/matrixorigin/matrixone/pull/34267) 最后修改的不只是 `COM_QUERY` 的一个分支，而是这条连接选项从前端到 Proxy 的完整生命周期。

## 为什么只在解析后数语句还不够

普通路径确实可以在 parser 返回语句列表后检查 `len(cws) > 1`。但前端还有一条 SQL mode staging 路径：为了让后续语句使用新的 SQL mode，它可能先把请求包装起来，此时第一个 wrapper 本身看不出原始请求里还有几条语句。

如果只检查普通路径，带 SQL mode 切换的多语句请求就可能先执行一部分，再暴露问题。这不符合“执行任何语句前拒绝”的要求。

最后抽出的检查函数只处理顶层外部 `COM_QUERY`，内部 SQL 和派生 SQL 继续走自己的入口：

```go
if !isTopLevelClientStatement(...) || ses.GetIsInternal() ||
    capability&CLIENT_MULTI_STATEMENTS != 0 {
    return nil
}
return moerr.NewParseError(ctx,
    "multiple statements are disabled for this connection")
```

它在两个位置调用：SQL mode staging 分支，以及完整 parser 已经得到语句列表之后。这样既能识别被 wrapper 隐藏的批量请求，也不会误伤 prepared statement 或内部执行路径。

这个提前返回还带来一个资源问题。原来释放 `cws` 的 defer 注册在检查之后，如果提前报错，已经解析出的计算工作区可能来不及释放。最终把 defer 移到检查之前，再执行拒绝逻辑；同时重置 statement diagnostics 和 `sentRows`，避免错误响应混入上一条语句的状态。

## `COM_SET_OPTION` 原来只处理了关闭，没有真正处理开启

继续看运行时切换，我发现旧实现里：

```text
case 0: 注释掉设置 CLIENT_MULTI_STATEMENTS，什么也不做
case 1: 清除 CLIENT_MULTI_STATEMENTS
```

也就是说，连接可以通过 `COM_SET_OPTION` 关闭多语句，却不能按协议再打开。现在两个分支分别设置和清除该 bit，并统一写回 capability。

响应处理也要一起改。未启用 `CLIENT_DEPRECATE_EOF` 时，`COM_SET_OPTION` 的 EOF 响应需要携带正确的扩展状态；Proxy 则把仅含一个字节、没有事务状态的 EOF 识别为该请求的结束，不能继续等一个不存在的结果集，也不能从这个包里猜事务状态。

这些修改看起来琐碎，但少了任何一处，客户端都可能看到“设置已经生效，响应却没收完”的诡异行为。

## Proxy 复用连接时，当前选项和登录选项不是一回事

排查到这里还剩两个问题：连接迁移和缓存复用。

目标 CN 的迁移握手只能重放原始登录能力。如果客户端后来通过 `COM_SET_OPTION` 改过运行时选项，直接迁移就会丢失差异。因此，当前 runtime bit 与登录时保存的 `loginMultiStatements` 不一致时，连接继续留在原 CN，不执行这次迁移。

Proxy cache 的方向相反。物理连接准备给下一个客户端使用时，不能保留上一位用户修改过的选项，所以在非 wire-reset 的缓存重置路径上恢复登录时的 multi-statements bit。这里的依据是 cache key 已包含登录能力，而不是给所有 reset 一律恢复初始值。

我把这两段逻辑单独写出来，是因为它们处理的是相反方向：迁移要保留当前状态，缓存复用要清除上一个客户端的运行时状态。

## 验证覆盖了协议行为，不只覆盖函数返回值

PR 记录的验证包括 frontend 和 proxy 包测试、`-vet=all`、race detector，以及原生 MySQL 客户端集成测试。测试覆盖两种握手设置、拒绝发生在会话状态改变之前、prepared statement、结果集边界，以及 `OFF → ON → OFF` 和重新连接。

独立客户端还分别直连服务、通过两 CN Proxy 执行相同探测，避免只在 stub 上证明协议正确。

受影响的 11 个 CPU BVT case 在同一实例上做了两轮结果比较，每轮通过 1,362 个检查并保留 78 个既有 skip；增量 golangci-lint 也通过。六组 CUDA fixture 仍需要 CUDA runner，不能写成已经执行。

这次合入目标是 `main`，merge commit 为 [`5dbcb69`](https://github.com/matrixorigin/matrixone/commit/5dbcb69cf955c90d0292c29bcd010898e9db41ae)。我没有把它写成其他发布分支也已经修复。

## 这次留下的检查项

- 检查协议能力位时，把“拒绝发生在任何副作用之前”写成测试，不要只验证最后返回了错误码。
- 为 SQL mode wrapper、prepared statement 和内部 SQL 分别保留用例，避免一个顶层长度判断误伤或漏放路径。
- 修改 `COM_SET_OPTION` 后，同时验证 Proxy 响应结束、连接迁移和缓存复用；运行时状态与登录状态不能混为一份。

原始复现见 [issue #34147](https://github.com/matrixorigin/matrixone/issues/34147)。
