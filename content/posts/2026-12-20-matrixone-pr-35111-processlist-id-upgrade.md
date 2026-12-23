---
title: "PROCESSLIST 加上 ID 还不够：PR #35111 的视图升级证据复盘"
date: 2026-12-20
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "PROCESSLIST", "Catalog Upgrade", "MySQL Compatibility"]
description: "PR #35111 为 information_schema.PROCESSLIST 追加数值 ID，保留历史视图 DDL，并以 4.0.10/3 的逐租户升级和 stopped-upgrade 证据修复已有实例。"
---

PHP 管理和监控工具常用下面的查询确认当前连接、数据库与正在执行的 SQL：

```sql
SELECT ID, DB, INFO
FROM INFORMATION_SCHEMA.PROCESSLIST
WHERE ID = CONNECTION_ID();
```

[Issue #34348](https://github.com/matrixorigin/matrixone/issues/34348) 记录了 MySQL 8.0.46 返回当前会话一行，而 MatrixOne 的 `4.2-dev` 与 main 都直接失败。原因不是 `CONNECTION_ID()` 不稳定，也不是账号无权读取进程信息，而是视图里根本没有名为 `ID` 的列。

[PR #35111](https://github.com/matrixorigin/matrixone/pull/35111) 是 main 上的 forward-port。最终修复只有一条 select expression 那么显眼，真正需要谨慎的是：新实例要看到新视图，已有租户也必须升级，而且不能改写旧升级步骤依赖的历史 DDL。

## 根因是公开视图 schema 缺少标准别名

底层 `PROCESSLIST()` 已经提供数值 `conn_id`，会话的 `CONNECTION_ID()` 也来自同一个 connection ID。缺的是 information schema 投影中的 MySQL 标准名称，所以修复不需要新增进程扫描或另存一份连接状态。

最终新增 `InformationSchemaProcesslistWithIDDDL`，在原十九列末尾追加：

```sql
conn_id AS ID
```

因此 `ID` 是第二十列，`DATA_TYPE = int`；原有 `conn_id` 与其他列的位置不变。按列名查询得到标准入口，按既有 ordinal 读取旧列的客户端也不会因为把新列插到中间而整体错位。

当前 sysview 列表改用带 ID 的 DDL，而原来的 `InformationSchemaProcesslistDDL` 被明确保留为历史 v1.2.0 定义。若直接修改这个共享字符串，旧版本升级步骤会在未声明 schema 变化的情况下得到另一条 DDL，升级证据便不再可重放。

## 不要把相邻兼容性一起算进修复

原始 issue 特别区分了 `SHOW PROCESSLIST` 与 `INFORMATION_SCHEMA.PROCESSLIST`：前者由 #31357 单独跟踪，本 PR 改的是后者。KILL QUERY 的错误码同样属于另一条兼容问题。

因此，自查查询返回一行只能证明这张视图的 ID 投影与连接匹配，不能顺带宣称 SHOW 输出、KILL 语义或其他 monitoring surface 都已对齐 MySQL。

## 已有实例必须沿 catalog 版本到达新定义

只改 bootstrap 初始化列表，对已经建好的租户没有作用。最终在 `v4_0_10` 的 `HandleTenantUpgrade` 中增加 `InformationSchemaViewUpgradeEntry("PROCESSLIST", ...)`，对每个租户执行视图刷新。

这个 PR 初稿使用 `4.0.10/2`，但并行的 #35110 已占用同一 offset。最终 rebase 后推进到 `4.0.10/3`，并同步升级文档和路由测试：offset 2 仍对应 descending index metadata，offset 3 才是当前 PROCESSLIST 定义，already-current 状态也从 2 改为 3。

这里容易把“offset 只是加一”当成机械改动。版本号、处理函数和租户 READY 记录共同构成持久化迁移契约；旧版本的一次 stopped-upgrade 结果，不能自动证明新 offset 的完整路径。

## 评审演变从列定义转向精确迁移回执

早期评审认可 `conn_id AS ID` 和追加末尾的设计，同时建议把 issue 的自查查询加入 BVT，而不只检查列数。另一个明确事项就是与 #35110 协调 offset。

后续评审随后 Request Changes，但不是因为又发现了视图代码缺陷。候选版本已经变为 `4.0.10/3`，此前关联 PR 的 stopped-upgrade 只证明了 `4.0.10/2`；当前 fixture 使用 memory executor，升级 CI job 又处于 skipped，缺少最终版本对上的真实证据。

作者随后在 [PR 的升级记录](https://github.com/matrixorigin/matrixone/pull/35111#issuecomment-7870264901) 中补齐精确回执：

- 用 official v4.2.9 `6c05e42f9f` 在同一独立数据目录播种，初始 catalog 为 `4.0.6/5`；
- 预先创建非 sys 租户 `t_proc`，确认旧视图十九列，查询 `ID` 返回 `20301`；
- 停止旧版本后，用候选 `bcd9d2f430` 打开同一目录，到达 `4.0.10/3 READY`；
- sys 与既有 `t_proc` 均看到第二十列 `ID`，`WHERE ID = CONNECTION_ID()` 各返回自己的数值 ID 和恰好一行；
- 两次 clean restart 后结果仍保持，升级步骤与 tenant READY 记录也已检查。

这次运行是作者执行的，不是评审独立复跑。最终批准也只针对这项迁移证据补验，Exact Required CI 继续沿用同一候选上的绿色结果。

## 单测、升级和 PHP 验收各自证明不同范围

PR body 报告相关 sysview/v4_0_10 race 测试 111 个 passes，以及 bootstrap 定向路由、失败重试等测试 22 个 passes。diff 中的单元测试验证历史 DDL 不含新别名、新 DDL 恰好追加它，并检查逐租户 handler 会刷新 PROCESSLIST；BVT result 只把列数从 19 改为 20，不能单独替代原始自查查询。

合并后的 issue 验收记录由测试者在 final main、双 CN、PHP 8.4.28 PDO/mysqlnd 上补测：原查询与 native prepare 在两个 CN 各三轮均只返回当前会话，绑定不匹配 ID 返回空集。这是后续独立 QA，不应倒写成 PR 评审或本文运行。

该 QA 没有重复 main 的已有租户 stopped-upgrade；这部分仍是上述作者回执。升级文档也明确不把 intermediate development versions、mixed-version operation 和 downgrade 纳入同一份保证。

## 这次留下的检查项

- 修 information schema 兼容性时，同时核对底层字段来源、公开列名、类型、列顺序和真实客户端查询，不能只比较列数。
- 新视图定义与历史 DDL 分开保存，并让 catalog offset、逐租户 handler、路由测试和文档指向同一个最终版本。
- stopped-upgrade 必须固定旧发布二进制、最终候选、同一数据目录、已有租户、READY 与 restart；旧 offset 或新目录结果不能替代这份证据。
