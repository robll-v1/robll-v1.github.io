---
title: "CLIENT_MULTI_STATEMENTS 都关了，为什么两条 SQL 还是一起执行了：PR #34267 复盘"
date: 2026-12-10
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "MySQL Protocol", "Proxy", "Correctness"]
description: "连接没有允许分号分隔的多语句，MatrixOne 却仍执行了整条请求。修复需要覆盖 SQL 模式包装、运行时选项切换和代理连接复用。"
---

在一条没有协商 `CLIENT_MULTI_STATEMENTS` 的 MySQL 连接上发送：

```sql
SELECT 311; SELECT 312
```

`CLIENT_MULTI_STATEMENTS` 是客户端与服务端协商的能力位；未开启时，一个 `COM_QUERY` 不应执行分号分隔的多条语句。MatrixOne 却仍然执行了两条，并返回两个结果集。MySQL 8.0 则会在任何一条语句执行前返回 `1064 / 42000`。

我一开始把修复想得很简单：在 `doComQuery` 里判断语句数量，大于 1 且能力位没开就报错。继续跟代码后发现，这个判断只能盖住普通路径，SQL 模式包装、`COM_SET_OPTION` 和 Proxy 缓存连接都可能绕过它。

[PR #34267](https://github.com/matrixorigin/matrixone/pull/34267) 最终修改的不只是 `COM_QUERY` 的一个分支，而是这个连接选项从前端到 Proxy 的完整生命周期。

## 拒绝必须发生在第一条语句执行前

这个错误的边界很清楚：

```text
修改前
  COM_QUERY → 解析出 SELECT 311、SELECT 312
            → 执行 311 → 返回结果集 → 执行 312 → 返回结果集

修改后
  COM_QUERY → 检查顶层请求和能力位
            → 未开启多语句：返回 1064 / 42000
            → 两条语句都不执行
```

普通路径确实可以在 parser 返回语句列表后检查 `len(cws) > 1`。但前端还有 SQL mode staging（SQL 模式暂存）路径：为了让后续语句使用新的 SQL 模式，它可能先包装请求。此时第一个 wrapper 本身看不出原始请求里还有几条语句。

如果只检查普通路径，带 SQL 模式切换的多语句请求就可能先执行一部分，再暴露问题，违反“执行任何语句前拒绝”的要求。

最后抽出的检查函数只处理顶层外部 `COM_QUERY`；内部 SQL 和由其他语句派生的 SQL 继续走自己的入口：

```go
if !isTopLevelClientStatement(...) || ses.GetIsInternal() ||
    capability&CLIENT_MULTI_STATEMENTS != 0 {
    return nil
}
return moerr.NewParseError(ctx,
    "multiple statements are disabled for this connection")
```

它在两个位置调用：SQL 模式暂存分支，以及完整 parser 已经得到语句列表之后。这样既能识别被 wrapper 隐藏的批量请求，也不会误伤 prepared statement 或内部执行路径。

提前返回还带来一个资源问题。原来释放 `cws` 的 defer 注册在检查之后；如果提前报错，已经解析出的计算工作区可能来不及释放。最终把 defer 移到检查之前，再执行拒绝逻辑，同时重置 statement diagnostics 和 `sentRows`，避免错误响应混入上一条语句的状态。

## COM_SET_OPTION 必须能开，也能关

继续检查运行时切换，我发现旧实现是：

```text
case 0: 注释掉设置 CLIENT_MULTI_STATEMENTS，什么也不做
case 1: 清除 CLIENT_MULTI_STATEMENTS
```

也就是说，连接可以通过 `COM_SET_OPTION` 关闭多语句，却不能按协议再打开。现在两个分支分别设置和清除该位，并统一写回连接能力。

响应处理也要一起改。未启用 `CLIENT_DEPRECATE_EOF` 时，`COM_SET_OPTION` 的 EOF 响应需要携带正确的扩展状态。Proxy 则把仅含一个字节、没有事务状态的 EOF 识别为该请求的结束：不能继续等一个不存在的结果集，也不能从这个包里猜事务状态。否则客户端可能看到“设置已经生效，响应却没收完”。

## 迁移保留当前状态，缓存复用清除旧状态

排查到最后还剩两个方向相反的问题。

第一个是连接迁移。目标 CN 的迁移握手只能重放原始登录能力，CN 是 MatrixOne 的计算节点。如果客户端后来通过 `COM_SET_OPTION` 改过运行时选项，直接迁移就会丢失差异。因此，当前运行时位与登录时保存的 `loginMultiStatements` 不一致时，连接继续留在原 CN，不执行这次迁移。

第二个是 Proxy cache，即 Proxy 把后端物理连接留给下一个客户端复用的缓存。物理连接准备复用时，不能保留上一位用户修改过的选项，所以在非 wire-reset 的缓存重置路径上恢复登录时的 multi-statements 位。这里的依据是 cache key 已包含登录能力，而不是对所有 reset 一律恢复初始值。

迁移要保留当前状态，缓存复用要清除上一个客户端的运行时状态；两处不能用同一条“恢复登录配置”的规则处理。

## 两条直接证据

第一项是原生 MySQL 客户端的协议集成验证，而不是只检查函数返回值。两种握手设置都覆盖拒绝发生在会话状态改变之前，同时检查 prepared statement、结果集边界、`OFF → ON → OFF` 和重新连接。

第二项是独立客户端的路径对照：分别直连服务、通过双 CN Proxy 执行相同探测，避免只在模拟后端上证明协议正确。它确认同一份协议行为在两条真实连接路径上都成立，但不能替代尚未执行的 CUDA fixture。

六组 CUDA fixture 仍需要 CUDA runner，不能写成已经执行。这次合入和验证目标是 `main`，不能据此宣称其他发布分支也已经修复。原始复现见 [issue #34147](https://github.com/matrixorigin/matrixone/issues/34147)。

## 工程检查

- 把“拒绝发生在任何语句副作用之前”写成协议测试，同时核对错误码、结果集数量和会话状态。
- 分别为 SQL 模式包装、prepared statement 和内部 SQL 保留用例，检查顶层判断既没有漏放，也没有误伤。
- 修改 `COM_SET_OPTION` 后，同时检查 Proxy 响应结束、连接迁移和缓存复用，并明确区分运行时状态与登录状态。
