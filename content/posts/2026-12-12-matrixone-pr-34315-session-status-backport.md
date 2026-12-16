---
title: "登录 OK 已经对了，为什么缓存满后还是一直新建连接：PR #34315 复盘"
date: 2026-12-12
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "MySQL Protocol", "Proxy", "Connection Cache"]
description: "把 main 的登录状态修复 backport 到 4.2-dev，真正的难点不是改状态位，而是在缺少既有 cache 分层时保持登录包与借出会话一致，并让满缓存中的正常连接也能获得复用机会。"
---

`main` 的 #34179 已经修过登录 OK 中的 `AUTOCOMMIT`、SQL mode 和事务状态位。把同一修复 backport 到 `4.2-dev`，看起来应该只是搬几处 frontend 和 Proxy 代码。

但 `4.2-dev` 没有 `main` 上已经存在的 `COM_CHANGE_USER`、wire reset 分层和 checkout 时的 `RefreshSessionAuth`。如果把这些前置功能一起搬进来，一个状态位 backport 就会演变成更大的协议改造。

[PR #34315](https://github.com/matrixorigin/matrixone/pull/34315) 最后改的是两件相互独立的事：借出缓存连接时返回与真实 CN 会话一致的 OK，以及保证缓存已满时，持续出现的正常连接不会被永久挡在复用门外。前文 [#34179 的排查](https://robll-v1.github.io/posts/2026-12-10-matrixone-pr-34179-session-status/) 不再重复，这篇只记录 `4.2-dev` 新增的分支契约。

## 缓存连接不能重放旧 OK，也不必照搬 main 的刷新层

frontend 先从克隆的账户默认变量初始化新的 `TxnHandler`，让 autocommit 变量、事务选项和 wire flag 来自同一份输入。认证结束时统一通过 `WriteOK` 生成响应，叠加 `NO_BACKSLASH_ESCAPES`，并保持 `IN_TRANS=0`。

Proxy cache 这边则复用 checkout 时本来就要执行的 `SET CONNECTION ID`。该内部语句在 `autocommit=0` 下也不能替客户端开启事务；如果连接已经处于活动事务中，仍然拒绝。

CN 对这条内部语句返回的新 OK 会先经过严格检查：响应序号、包长度、是否确为 OK，以及缓冲区里是否还有未读尾随字节。Proxy 再按当前客户端握手阶段重新封装序号，plaintext 和 TLS 分别处理，而不是把第一次登录保存的旧包直接重放。

```text
借出缓存 CN 连接
  → SET CONNECTION ID
  → 校验 CN 当前会话产生的 OK
  → 按本次客户端握手序号重新封装
  → 客户端看到的登录 OK == 实际借出的 CN 会话状态
```

这条路径复用了已有的内部响应，不需要再增加一次状态查询。它还保留了 `4.2-dev` 与 `main` 不同的语义：缓存在 publication 时会恢复内置默认值，因此 warm borrow 应该匹配重置后的 CN 会话，而不是无条件套用账户后来修改的默认值。

真实抓包中的区别如下：

| 场景 | 登录 OK / 用户 SQL 前 PING |
| --- | --- |
| 默认配置下，新建 CN 或 Proxy 连接 | `0x0812` |
| 修改全局 autocommit 和 SQL mode 后，新建连接 | `0x0a10` |
| 修改默认值后，借出已重置的缓存连接 | 两者均为 `0x0812`，且 `IN_TRANS=0` |

第三行不是旧状态残留，也不是漏用账户新默认值，而是客户端收到的状态终于与实际借到的连接一致。这个边界正是不能机械照抄 `main` checkout refresh 实现的原因。

## 登录包修好后，满缓存仍可能让正常客户端一直冷启动

第一轮协议修复后，评审在容量边界发现了另一个问题。

不同类型客户端可能协商不同的 capability，例如 `CLIENT_DEPRECATE_EOF`。兼容性检查会阻止不合能力的连接被复用，这是正确的；但如果 bucket 已满，健康的旧条目不释放，新类型连接又在 return 时被拒绝，那么这类客户端每次都只能新建后端连接。

```text
新 capability profile 正常到来
  → 旧连接不兼容，不能借用
  → 新建 CN 连接并完成请求
  → 缓存放不下，return 再次被拒绝
  → 下一次仍然只能新建
```

后续几轮评审继续压缩这个缺口：只记录连续出现还不够，正常客户端往往与其他 profile 交错连接；只保留短期历史也不够，维护任务可能在下一次普通重连之前就清掉它的需求记录。

最终采用的是有明确边界的需求历史，而不是无限保留连接：

- 历史只保存 key，不保存 socket；
- 最多保留 `N` 个 recent keys 和 `floor(N/2)` 个 older keys，`N` 取 64 与总连接上限中的较大值；
- 首次符合条件的 cold return 可以跨五次 maintenance sweep，第六次过期；
- distinct-key churn 仍可能让历史更早被淘汰，因此这不是对所有工作负载的复用保证。

最终回归用两个健康占用槽和虚拟时钟验证：第二次连接跨五次 tick 后仍能替换最老 idle entry 并成功 checkout；穿插的一次性连接则不会挤掉原有条目。兼容隔离和容量上限都保留，但正常重复需求不再永远没有机会进入缓存。

## 验证同时看真实 socket 和饱和 turnover

真实 `4.2-dev` Proxy/CN 验证使用 PHP 8.4.28 / mysqlnd，直连与 Proxy 的 `PROTO-R06` 都从失败变为通过。缓存借出场景中，cache hit 从 1 增至 2，而后端 handshake 次数保持为 2，说明复用的是已有物理 CN socket；登录 OK 与用户 SQL 前的 `COM_PING` 状态一致。

饱和测试则使用确定性的两槽 fixture，而不是把普通 cache hit 当成容量证明。最终四项聚焦测试在 race detector 下重复 100 次通过，完整 proxy package 也通过 `-race -vet=all`。

这些真实 Proxy/CN 和 turnover 结果属于作者验证记录。最终评审明确说明自己没有独立重跑，只检查了源码；最终 head 的 Required CI 另行通过。普通登录命中的证据也不能代替满缓存、维护周期和一次性连接对照。

原始问题跟踪在 [issue #34150](https://github.com/matrixorigin/matrixone/issues/34150)。

## 这次留下的检查项

- backport 协议修复时先比较分支已有的前置能力，并确认缓存 reset 后的真实会话语义，不能只按提交数量判断改动是否很小。
- 缓存登录要同时检查物理 socket 是否复用、OK 与首个 PING 是否一致，以及 plaintext/TLS 的响应序号和尾随字节。
- 容量测试要覆盖交错需求、跨 maintenance 的再次连接和一次性对照；普通 cache hit 无法证明满缓存仍能取得进展。
