---
title: "同一个 UNION，包一层括号就能 INSERT：PR #35129 的入口遗漏复盘"
date: 2026-12-19
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "INSERT", "Set Operation", "Binder"]
description: "PR #35129 让两条 4.2-dev INSERT 规划路径直接绑定 SELECT UNION/INTERSECT/EXCEPT，保留整查询 ORDER BY/LIMIT、分支宽度校验和目标类型转换。"
---

同一个集合查询，单独执行、放进 CTAS、写成 CTE 或派生表都正常，直接作为 INSERT 来源却失败：

```sql
INSERT INTO dst
SELECT i FROM a
UNION ALL
SELECT i FROM b;
-- invalid input: insert has unknown select statement
```

但只要加一层括号，同一条语句就能成功：

```sql
INSERT INTO dst
(SELECT i FROM a UNION ALL SELECT i FROM b);
```

[issue #26935](https://github.com/matrixorigin/matrixone/issues/26935) 覆盖了 UNION ALL、UNION DISTINCT、INTERSECT 和 EXCEPT/MINUS，直接形式稳定失败，目标表保持空表。这说明集合运算执行器本身可用，问题发生在 INSERT 的入口类型分派。

[PR #35129](https://github.com/matrixorigin/matrixone/pull/35129) 将 main 的修复 backport 到 `4.2-dev`，同时处理两条 INSERT planner 路径。

## 根因是 UnionClause 没有进入已支持的来源集合

两条 INSERT 规划路径都会对 `Insert.Rows.Select` 的具体 AST 类型做 switch。VALUES、普通 SelectClause 和 ParenSelect 有明确分支，直接集合运算的 `*tree.UnionClause` 却落到 default，于是返回 `insert has unknown select statement`。

加括号后，入口先看到的是已经支持的 ParenSelect，再由下游 binder 展开内部 UNION，所以同样的语义只因为包装方式不同就得到相反结果。

最终修复让 `bind_insert.go` 与 `build_constraint_util.go` 都接受直接 set operation，并复用现有 SELECT binder，而不是在 INSERT 中再实现一套 UNION/INTERSECT/EXCEPT 语义。

## 保留外层 SELECT，才能保留整查询语义

集合运算不是一个可以随便拆成单分支的列表。最终代码保留 outer SELECT，使：

- `ORDER BY` 和 `LIMIT` 作用于整个 set operation，而不是只作用于最后一个 SELECT branch；
- 每个分支的列数与宽度先经过集合语义校验；
- 目标表列映射和类型转换在集合结果形成之后应用；
- UNION ALL 保留重复行，UNION DISTINCT、INTERSECT、EXCEPT/MINUS 继续由原执行语义处理。

这样，修复的是入口覆盖，不是通过特殊拼接绕过集合 binder。批准评审也确认没有新增执行状态或 per-row 工作。

对于非法分支宽度，语句仍应在写入前失败，目标表保持不变。这个失败原子性与接受合法 UNION 同样重要，否则“支持语法”可能变成部分分支已写入。

## 回归同时看集合结果、目标转换和失败后的表

新增 planner 与 BVT 覆盖 UNION ALL 的重复保留、UNION DISTINCT 的 NULL 去重、INTERSECT、EXCEPT/MINUS、显式目标列和类型转换，并保留 parenthesized、CTE 与 CTAS 控制。列数不匹配等非法集合运算返回预期错误，目标表仍为 0 行，后续会话继续可用。

作者在 PR 中报告相关 planner `-race -count=5` 共 40 个 top-level tests 和 115 个 subtests 通过，静态检查全部通过。批准评审核对两条规划路径和 Exact Required CI，但没有独立运行 SQL、Go 或 PHP。

issue 中另有 main 的独立 QA：直接 UNION ALL、UNION、INTERSECT、EXCEPT、MINUS 均验证结果，类型转换和失败原子性连续三轮通过。那份验收针对 main 的先前修复，不能倒写成这次 `4.2-dev` backport 的独立数据库实测。

## 这次留下的检查项

- 对同一查询比较直接、括号、CTE、派生表和 CTAS 入口，定位 AST 类型分派遗漏，而不是先改集合执行器。
- 集合 INSERT 同时验证整查询 ORDER BY/LIMIT、分支宽度、重复/NULL 语义和目标列转换。
- 两条 INSERT planner 路径都要有覆盖；非法语句还需断言错误发生在任何目标写入之前，并区分 backport 与 main QA。
