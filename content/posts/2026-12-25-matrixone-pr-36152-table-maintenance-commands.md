---
title: "维护语句返回 OK，不等于真的重建了表：PR #36152 复盘"
date: 2026-12-25
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "CHECKSUM TABLE", "OPTIMIZE TABLE", "MySQL 兼容性"]
description: "PR #36152 为 4.2-dev 补上 CHECK、OPTIMIZE、REPAIR、CHECKSUM TABLE 的语法、结果集和事务语义；兼容提示不是物理维护回执，最终 head CI 取消，但已有独立 4.2-dev QA 通过证据。"
---

[issue #30418](https://github.com/matrixorigin/matrixone/issues/30418) 在 v4.2.5 上用三条常见维护 SQL 就能复现兼容性断点；同一范围里的 `CHECK TABLE` 则返回 `20105 not supported`。

```sql
CHECK TABLE t;
OPTIMIZE TABLE t;
REPAIR TABLE t;
CHECKSUM TABLE t;
CHECKSUM TABLE t QUICK;
-- 旧行为：CHECK 为 20105，其余语句出现 parser 1064；
-- 目标不是一律打印 OK，而是分别实现状态行、兼容 note 与真实 checksum/NULL。
```

[PR #36152](https://github.com/matrixorigin/matrixone/pull/36152) 于 2026-12-25T18:41:15Z 合入 `4.2-dev`，关联 #30418、重复 issue #31518 与 tracker #34155 的 `P4-OPS-02`。最终 diff 为 24 个文件、19,349 行新增和 14,713 行删除，其中生成的 `mysql_sql.go` 占了绝大部分变更。

## 根因是语法入口与执行分发都不存在

旧语法没有这些 statement 的完整产生式，前端也没有把 AST 转成 MySQL 形状结果集的处理路径。若只把 `OPTIMIZE` 塞给 no-op handler，又会漏掉选项解析、标识符重放、隐式提交、权限、存储过程和 `CHECKSUM` 的事务可见性。

最终 grammar 支持 `CHECK TABLE`、`OPTIMIZE/REPAIR [NO_WRITE_TO_BINLOG|LOCAL] TABLE` 与 `CHECKSUM TABLE ... [QUICK|EXTENDED]`。选项用 contextual `ID/UNUSED` 匹配，`keywords.go` 未改，避免把一批维护词全局提升成保留字。AST 的 `Format` 对数据库和表标识符加 replay-safe quoting，而不修改全局 `TableName.Format`；作者用 729 个关键字乘 15 个模板做了 10,935 次 round-trip。

## 四种语句不是四种别名的 no-op

`CHECK`、`OPTIMIZE`、`REPAIR` 返回 MySQL 8.0 形状的四列 `(Table, Op, Msg_type, Msg_text)`。`OPTIMIZE` 依次给出 `note`：“Table does not support optimize, doing recreate + analyze instead”和 `status/OK`；`REPAIR` 给出存储引擎不支持 repair 的 note。批准评审明确核对了 `CHECK` 与 `OPTIMIZE` 是兼容响应、不执行物理维护，因此上述文案不能被引用成实际 recreate/analyze 或repair 的回执。

`CHECKSUM` 返回 `(Table VARCHAR, Checksum BIGINT UNSIGNED nullable)`。`QUICK` 直接返回 `NULL`，不做 derived table scan；默认和 `EXTENDED` 才对非隐藏列执行内部 `SELECT`，在当前事务可见性内流式累计结果。每个单元带 NULL/type 标记，字符串使用长度前缀，行间采用可交换求和，所以 NULL 与空二进制、列边界、重复行数量可区分，行顺序不改变结果。空表得到 0。它是 MatrixOne 定义的 checksum，不承诺与 MySQL 逐字节同值。

内部查询还保存并恢复外层 statement profile、`queryInProgress`、query-ID history 和 `result_scan(last_query_id())` 身份，避免维护语句的内部实现覆盖客户端观察到的“上一条语句”。`CHECK/OPTIMIZE/REPAIR` 遵循管理语句隐式提交，`OPTIMIZE/REPAIR` 受 read-only guard；`CHECKSUM` 保留事务，能读到本事务尚未提交的写入。

权限在目标解析前按对象检查：`CHECK/CHECKSUM` 要求 `SELECT`，`OPTIMIZE/REPAIR` 要求 `SELECT + INSERT`，直接会话与 `CALL` 的 `backSession` 共用分发。缺表、view 或无默认库等可恢复错误可形成逐目标状态行；事务终止、取消、RBAC 拒绝及包装的 `*moerr.Error` 等权威 fatal error 必须立即返回，不能继续扫后续目标。time-travel 的 `AtTsExpr/IcebergRef` 明确拒绝。

## 评审前的真实 CI 回归改变了实现

首个功能提交是 `87483f0aab`；`0926d99b8f` 修复了两类已发生的 BVT 回归。作者在 [修复记录](https://github.com/matrixorigin/matrixone/pull/36152#issuecomment-8070318794) 中说明：字符串 `PREPARE` 与 `COM_STMT_PREPARE` 需要用 `moerr.NewRawParseError` 保留无前缀的 1064 错误文本，同时维持 `ErrParseError=20303` 身份；另一处把 `analyze_stmt.result` 中 6 个旧的 `CHECK TABLE not supported` 期望更新为四列结果。这一提交没有改 `mysql_sql.y/go`。

之后 `39ef72a601` 合并上游并重新生成 parser。[正式批准](https://github.com/matrixorigin/matrixone/pull/36152#pullrequestreview-6509630987) 正文审查的是 `39ef72a601`，用独立离线 CRC 控制核对 NULL/empty、列边界、重复行与行序，并明确没有 native 或吞吐测试；其引用的 [Required job 160223296845](https://github.com/matrixorigin/matrixone/actions/runs/51814999000/job/160223296845) 也在 `39ef72a601` 成功。GitHub review 的 `commit_id` 却是最终 `c835e3b2d8`，中间还经历 `307b8f8cb6` 和 `c835e3b2d8` 两次 merge，不能写成批准评审重新完整验证了最终 head。inline review comments 为 0。

## 最终 CI 取消，但独立 QA 已有通过回执

PR body 的作者测试账本以 `87483f0aab` 为 exact HEAD，并记录 focused 570 次、三个完整包 race 5,974 次、embedded 普通与 race 各 39 次通过，修改可执行行覆盖 990/1044（94.8%）；后续提交另有作者回归说明。这些都不能改写成最终 head 的独立 native 复跑。

最终 `c835e3b2d8` 的 [MatrixOne ALL CI](https://github.com/matrixorigin/matrixone/actions/runs/51829901393) 整体 cancelled，`CI Required` 为 failure，Shared Build、Ubuntu UT、arm64 SCA 和两组 coverage cancelled，升级与 target/release compatibility 均 skipped。早期 Required 成功和 connector run 成功不能替代最终 head 的这些空缺。

这里与“尚无 QA”不同：2026-12-26 的 [独立 QA 回执](https://github.com/matrixorigin/matrixone/issues/30418#issuecomment-8082184683) 记录了 macOS arm64 单 CN、包含修复的 `4.2-dev b63a53ff53`。QA 报告 PyMySQL 回归 3/3 轮、PHP MySQLi 普通执行 12/12、二进制 PREPARE 预期拒绝 12/12，并实测 QUICK/空表、NULL/empty、重复与逆序行、事务回滚、OPTIMIZE 隐式提交和存储过程。该结论是独立 QA 对其 `4.2-dev` 范围的验收，不是本文复跑，也不覆盖 main、吞吐或所有部署形态。

## 这次留下的检查项

- 分别断言四种语句的列结构和 note/status/NULL，不把兼容文案当作物理 CHECK、recreate、analyze 或 repair 已执行。
- CHECKSUM 必须覆盖 QUICK 零扫描、事务内可见性、NULL/empty、列边界、重复行和行序，并明确不承诺 MySQL 同值。
- 保留早期 Required、最终 head cancelled/failure/skipped 与独立 QA 的各自对象和范围；post-merge QA 通过不能倒填成最终 PR head CI 全绿。
