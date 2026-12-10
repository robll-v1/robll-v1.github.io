---
title: "登录已经成功了，状态位为什么还是旧的：PR #34179 复盘"
date: 2026-12-10
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "MySQL Protocol", "Proxy", "Correctness"]
description: "PHP 客户端在登录完成时拿到了错误的 autocommit 和 sql_mode 状态位。直连 CN 的修复之外，还必须证明 Proxy 缓存连接会返回新的会话状态。"
---

PHP 的 `PROTO-R06` 暴露了一个很细的协议问题：MySQL 登录已经成功，客户端拿到的 authentication OK 里却没有正确的 `SERVER_STATUS_AUTOCOMMIT`。继续改账户级 `autocommit` 或 `sql_mode` 后，Proxy 缓存连接还可能返回上一次的旧状态。

当时看到这个问题，我先查了直连 CN 的登录路径，发现最后的 OK packet 把 server status 写死成了 `0`。但改完这一处并不能结束，因为实际客户端还有一条经过 Proxy `conn-cache` 的路径。

[PR #34179](https://github.com/matrixorigin/matrixone/pull/34179) 最终同时修了这两条路径，并用真实 Proxy + CN 的缓存重连验证了状态位。

## 直连路径：变量有了，运行时状态却没同步

新建 Session 时会克隆全局和账户级系统变量。问题是，`@@session.autocommit` 看到的值和 `TxnHandler` 里用于 wire status 的状态并不一定同步。

我先在初始化阶段从同一份变量快照里读出 autocommit，缺省时回退到注册的系统变量默认值，再调用 `TxnHandler.initAutocommit`。这样变量值、事务选项和状态位来自同一份输入。

直连认证结束时，原来那句写死状态的调用改成了：

```text
WriteOK(..., txnHandler.GetServerStatus(), ...)
```

这里还不能只设置 `AUTOCOMMIT` 和 `NO_BACKSLASH_ESCAPES`。`IN_TRANS` 在登录刚结束时必须保持清除，否则客户端会以为自己在事务里。

## Proxy 缓存路径：不能重放第一次登录的 OK

接着看 Proxy，我发现它在缓存命中时会保存并重放后端第一次登录的 OK payload。账户默认配置后来发生变化时，这个包自然就是旧的。

最后的做法不是手工拼一个新包，而是在缓存后端完成 `RefreshSessionAuth` 后，执行内部的 `SET CONNECTION ID`，取回当前会话产生的 seq-1 OK，再按客户端当前握手或 auth-switch 的序列号重新封装。

这个内部语句还必须满足几个条件：

- 只允许一个 OK 或 ERR 响应，错误序列、异常包和缓冲区残留都要拒绝；
- `autocommit=0` 时不能为了执行内部语句而开启客户端事务；
- 如果 CN 已经恢复了请求的 database，就不能再无条件补一次旧式 `USE <db>`；
- `INFORMATION_SCHEMA` 和 `MySQL` 这类系统库名在不同登录与重认证路径上统一大小写归一化。

任何一项不满足，缓存后端都会被关闭，而不是交给下一个客户端继续使用。

## 评审没有接受“单测和直连都过了”

第一轮的 package tests 和直连 PHP 验证都通过后，评审仍要求补一张真实缓存路径的收据。理由很直接：stub backend 的响应不能证明公网协议边界上的真实 Proxy 行为。

我随后用真实 Proxy + CN 做了三组登录。第一次保持默认配置，第二次把 `autocommit` 关掉并启用 `NO_BACKSLASH_ESCAPES`，第三次恢复默认值。三次都命中了同一个缓存后端。

监控里的 Proxy cache hit 从 0 增加到 3，而成功的 CN handshake 一直只有 1 次。这排除了“其实只是新建了连接”的可能。

登录 OK 和发送任何用户 SQL 前的 `COM_PING` 状态依次是：

```text
0x0812 → 0x0a10 → 0x0812
```

第二次登录与直接连接 CN 的新建连接一致。`IN_TRANS` 在登录和空闲 PING 时都未设置，直到后续 `SELECT` 结束包才出现。这个额外检查很重要，否则可能修好了 autocommit 位，却漏掉内部语句开启事务的问题。

## 验证范围不能放大

PR 记录了 Proxy 和 frontend 的 race tests、Go vet、真实协议探测，以及 PHP 8.4.28/mysqlnd 的 Wave-1 **13/13 PASS**。后续审计把 merge commit `15fb9ff` 上的结果标为 **`main` 的 ACCEPT (PASS)**。

这不代表 `4.2-dev` 也已经修好。审计时的 `4.2-dev@80c6e35` 仍能观察到缺陷路径，而且没有找到等价 backport。除非明确把 issue 限定为 `main`，后续仍需要手动 backport 并在开发分支重新验证。

这也不代表 MatrixOne 已全面兼容 PHP。同一 merge commit 上较完整的 PHP 套件快照是 **90 PASS / 20 FAIL / 3 SKIP**，其余失败属于其他兼容性问题。PR #34179 只负责登录状态位和缓存会话恢复这条链路。

## 这次留下的检查项

- 修改登录状态时，同时覆盖直连、Proxy 新连接和 Proxy 缓存命中，不要只测最方便的一条路径。
- 对比缓存命中前后的 wire flags，并用 handshake 次数和 socket 复用证明它真的是缓存连接。
- 在任何用户 SQL 前发一次 `COM_PING`，确认内部修复没有意外打开事务；主分支通过后，还要单独检查目标发布分支是否需要 backport。

最终实现见 [`3ab6c6d`](https://github.com/matrixorigin/matrixone/commit/3ab6c6ddb4e876c407da245e882d1214aa27b81d)，真实 Proxy + CN 验证记录见 [PR 评论](https://github.com/matrixorigin/matrixone/pull/34179#issuecomment-7580168211)。
