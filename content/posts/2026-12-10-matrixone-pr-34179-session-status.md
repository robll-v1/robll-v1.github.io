---
title: "登录已经成功了，状态位为什么还是旧的：PR #34179 复盘"
date: 2026-12-10
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "MySQL Protocol", "Proxy", "Correctness"]
description: "PHP 客户端在登录完成时拿到了错误的自动提交和 SQL 模式状态。直连计算节点之外，还必须验证代理缓存连接会返回新的会话状态。"
---

PHP 的 `PROTO-R06` 暴露了一个协议问题：MySQL 登录已经成功，客户端收到的 authentication OK 却没有设置 `SERVER_STATUS_AUTOCOMMIT`。继续修改账户级 `autocommit` 或 `sql_mode` 后，复用缓存连接时还可能收到上一次的旧状态。

这里的状态位是 OK 或 EOF 包里的一组标志，客户端据此判断连接是否自动提交、是否处于事务中，以及是否启用了某些 SQL 模式。它们不是仅供服务端内部使用的变量，而是登录结果的一部分。

我先查直连 CN 的登录路径。CN 是 MatrixOne 的计算节点。这条路径上，最后的 OK 包把状态写死成了 `0`。但只改这里还不够：实际客户端还会经过 Proxy cache，也就是 Proxy 保存并复用已登录后端连接的缓存。

[PR #34179](https://github.com/matrixorigin/matrixone/pull/34179) 最终同时修复了直连和缓存复用两条路径。

## 错误包和正确包差在哪里

用两次账户配置就能看出问题：

```text
第一次：账户默认 autocommit=ON
  错误：登录 OK 的 status=0，AUTOCOMMIT 未设置
  正确：AUTOCOMMIT=1，IN_TRANS=0

第二次：账户改为 autocommit=OFF，并启用 NO_BACKSLASH_ESCAPES
  错误：缓存命中后重放第一次的旧 OK
  正确：返回新状态，AUTOCOMMIT=0，NO_BACKSLASH_ESCAPES=1，IN_TRANS=0
```

第二个场景说明，问题不是“少设置一个常量”这么简单。只要 Proxy 重放旧包，直连路径修得再正确，缓存客户端仍会看到旧状态。

## 直连路径：让变量和协议状态来自同一份输入

新建 Session 时会克隆全局和账户级系统变量，但 `@@session.autocommit` 的值与 `TxnHandler` 用来生成协议状态的事务选项并不一定同步。

我在初始化阶段从同一份变量快照读取 autocommit；缺省时回退到注册的系统变量默认值，再调用 `TxnHandler.initAutocommit`。认证结束时，原来写死状态的调用改为：

```text
WriteOK(..., txnHandler.GetServerStatus(), ...)
```

这样，变量值、事务选项和返回给客户端的状态位来自同一份输入。同时不能只补上 `AUTOCOMMIT` 和 `NO_BACKSLASH_ESCAPES`：登录刚结束时必须清除 `IN_TRANS`，否则客户端会误以为自己已经在事务中。

## 缓存路径：刷新会话后重新生成 OK

Proxy 原来会保存后端第一次登录的 OK 内容，缓存命中时直接重放。账户默认配置后来发生变化，这个包自然就旧了。

修复后的流程是：

```text
修改前
  命中缓存 → 重放首次登录的旧 OK → 客户端看到旧状态

修改后
  命中缓存 → RefreshSessionAuth → 内部 SET CONNECTION ID
           → 取得当前会话的 seq-1 OK → 按本次握手序列号重新封装
```

这里没有手工拼一个新包，而是取当前会话真实产生的 OK，再适配客户端当前的握手或 auth-switch 序列号。内部语句还必须满足几个约束：

- 只允许一个 OK 或 ERR 响应；错误序列、异常包和缓冲区残留都要拒绝。
- `autocommit=0` 时，不能为了执行内部语句而开启客户端事务。
- 如果 CN 已恢复客户端请求的数据库，就不能再无条件补一次旧式 `USE <db>`。
- `INFORMATION_SCHEMA` 和 `MySQL` 等系统库名，在不同登录与重认证路径上统一做大小写归一化。

任何一项不满足，缓存后端连接都会被关闭，不会留给下一个客户端继续使用。

## 两条直接证据

第一轮的包级测试和直连 PHP 验证通过后，评审仍要求验证真实缓存路径：模拟后端的响应不能证明真实 Proxy 在协议边界上的行为。我随后用真实 Proxy + CN 做了三次登录，这是第一项证据：

1. 第一次保持默认配置；第二次关闭 `autocommit` 并启用 `NO_BACKSLASH_ESCAPES`；第三次恢复默认。
2. 三次都命中同一个缓存后端。Proxy cache hit 从 0 增至 3，而成功的 CN handshake 始终只有 1 次，排除了“实际新建了连接”的可能。
3. 登录 OK 和发送任何用户 SQL 前的 `COM_PING`，状态依次为 `0x0812 → 0x0a10 → 0x0812`。第二次与直连 CN 的新建连接一致。
4. 登录和空闲 PING 时都没有 `IN_TRANS`；直到后续 `SELECT` 的结束包才出现。这排除了内部修复语句意外打开事务的情况。真实路径记录见 [PR 评论](https://github.com/matrixorigin/matrixone/pull/34179#issuecomment-7580168211)。

第二项证据是 PHP 8.4.28/mysqlnd 的 Wave-1 定向验证，13/13 通过。但同一版本较完整的 PHP 套件仍有 90 PASS / 20 FAIL / 3 SKIP，其余失败属于其他兼容性问题，不能据此宣称 MatrixOne 已全面兼容 PHP。

验证结论也不能从 `main` 自动扩展到 `4.2-dev`。审计时的 `4.2-dev@80c6e35` 仍能观察到缺陷路径，且没有找到等价 backport；除非把问题明确限定为 `main`，开发分支仍需要手动 backport 和重新验证。

## 工程检查

- 修改登录状态时，分别检查直连、Proxy 新连接和 Proxy 缓存命中，不能用一条路径代替另外两条。
- 对比缓存命中前后的协议状态位，并用 handshake 次数和 socket 复用证明命中的确实是缓存连接。
- 在任何用户 SQL 前发送 `COM_PING`，确认内部语句没有意外打开事务；同时单独核对目标发布分支是否包含修复。
