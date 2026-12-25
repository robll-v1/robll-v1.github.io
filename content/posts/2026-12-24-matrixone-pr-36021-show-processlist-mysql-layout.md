---
title: "SHOW PROCESSLIST 的第一列为什么必须是数字：PR #36021 复盘"
date: 2026-12-24
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "SHOW PROCESSLIST", "MySQL 兼容性", "Session"]
description: "PR #36021 将 SHOW PROCESSLIST 改为 MySQL 八列布局，贯通 RPC 格式选择、连接命令状态与 Unicode 截断，同时保留旧 processlist 视图和运维边界。"
---

运维脚本通常把 `SHOW PROCESSLIST` 的第一列直接交给 `KILL`。旧实现却返回内部表函数的 19 列布局：

```text
node_id(UUID) | conn_id(数字) | session_id(UUID) | account | user | ...
```

[issue #31357](https://github.com/matrixorigin/matrixone/issues/31357) 的复现中，真正的连接 ID 在第二列，第一列却是节点 UUID；按位置解析的工具因此可能拿到无法用于 `KILL` 的值，用户名也不直观。

[PR #36021](https://github.com/matrixorigin/matrixone/pull/36021) 在 `4.2-dev` 上把 `SHOW [FULL] PROCESSLIST` 改为 MySQL 的 `Id、User、Host、db、Command、Time、State、Info` 八列，同时保留内部丰富视图。这也是 [#34155](https://github.com/matrixorigin/matrixone/issues/34155) 的兼容性切片。

## 根因不是少一个别名，而是 SQL 直接暴露了内部 schema

旧 planner 将语句重写为 `select * from processlist()`，于是内部 `status.Session` 的字段顺序自然变成客户端协议。只调整显示别名无法同时解决数字 `Id`、可取消连接、空闲状态和全文长度。

最终实现显式投影八列，`Id` 使用 `BIGINT`，`Time` 使用 `INT`；`db`、空闲 `Info` 与没有阶段插桩的 `State` 可以为 `NULL`。普通 `SHOW` 的 `Info` 保留前 100 个 Unicode 字符，`FULL` 不截断，不能按 100 个字节硬切 UTF-8。

`processlist()` 表函数、`information_schema.processlist` 和 Proxy 查询仍走旧布局，避免为了兼容 SHOW 而破坏已有内部消费者。

## RPC 默认值必须保护旧调用方

最终 diff 在 `ShowProcessListRequest` 增加 `Format = 3`，枚举值依次为 `LegacyProcessList = 0`、`MySQLProcessList = 1`、`MySQLFullProcessList = 2`。零值仍表示旧格式，旧调用方不写字段时不会突然收到八列快照。

Session 在命令开始和结束时维护加锁状态：执行中报告真实命令与开始时间，结束后转为 `Sleep` 并重新计算空闲时长。派生内部语句不能覆盖外层客户端 SQL；没有客户端连接、`ConnID == 0` 的后台会话不会混入可被 `KILL` 的 MySQL 视图。

时间差被限制在非负 `int32` 范围内，连接 ID 则从 `uint32` 安全扩展到 `int64`。这些细节决定了“列名对了”是否真的等于协议可用。

## 提交演变与最终评审

提交链只有一项功能提交及后续分支合并，正式 reviews 只有最终 APPROVED，行内 review comments 为空；没有可据以编写的多轮评审争论。

批准评审把核对重点放在 planner 与 executor 的八列一致性、租户过滤、连接复用和旧 RPC 格式，并独立做了两个离线边界控制：第 100 个字符可以是完整 supplementary Unicode 字符，`FULL` 仍保留第 101 个字符；最大 `uint32` 连接号转换后仍为 `4294967295`。

这些是评审的源码检查与离线计算，不是评审独立启动 MatrixOne 的 SQL 验收。

## 验证证据要按来源拆开

PR body 报告作者在 11 个相关包执行 `-race -count=5`，得到 120 个 top-level 与 180 个 subtest 通过；embedded wire 回归重复三次，记录 6 个 top-level 与 12 个 subtest 通过。静态检查和既有 BVT fixture 扫描也属于作者报告。

我通过 GitHub Actions API 核到 [CI Required 159425032778](https://github.com/matrixorigin/matrixone/actions/runs/51567793238/job/159425032778) 为 `success`，其 head 是评审的 `68540a75`；这不是独立 QA。

## 尚未覆盖的验收边界

[issue 的 QA 范围核对](https://github.com/matrixorigin/matrixone/issues/31357#issuecomment-8035357998) 明确写着没有独立 native SQL/PHP 验收，不能把作者 embedded wire 测试改名为外部 QA。

该评论还记录 merge 阶段 [run 51596273290](https://github.com/matrixorigin/matrixone/actions/runs/51596273290) 被取消，不能包装成合并提交再次通过 CI。

原 issue 的 `main` 复现仍未闭环；本次合入只证明 `4.2-dev` 的指定切片。

混合版本滚动运行未验证，零值 RPC 的兼容推断不能替代真实滚动升级。

完整 PROCESS 权限对等也不在本次范围，八列布局一致不表示每个用户的可见行权限已完全对齐。

评审只从源码判断新增状态同步有界，没有独立进行高并发性能测量。

## 这次留下的检查项

- 用真实客户端同时核对八列名称、顺序、类型与 `CONNECTION_ID()`，再验证 `KILL [QUERY]`、取消后的连接复用、租户隔离和后台会话过滤。
- 普通与 FULL 分别覆盖 ASCII、多字节及第 100/101 字符边界，另查 Sleep、空 db、NULL Info/State 和派生语句不污染外层 SQL。
- 旧表函数与 information_schema 保留控制；作者 race、评审离线边界、精确 head 的 CI 和独立 PHP/双 CN QA 分开记账。
