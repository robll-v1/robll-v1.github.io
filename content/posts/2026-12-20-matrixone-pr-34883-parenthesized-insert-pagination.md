---
title: "LIMIT 0 为什么仍把 SELECT 全部写入：PR #34883 的括号源绑定复盘"
date: 2026-12-20
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Optimizer", "INSERT", "Binder"]
description: "PR #34883 修复 INSERT/REPLACE 使用括号 SELECT 源时丢失外层 ORDER BY、LIMIT 和 OFFSET 的问题，并保留 CTE 作用域、预处理参数类型推断与 legacy INSERT 路径的既有约束。"
---

一条明确写着 `LIMIT 0` 的 INSERT，最后却报告写入了 2 行：

```sql
CREATE TABLE t_0(i INT);

INSERT INTO t_0
  (SELECT 1 UNION ALL SELECT 2)
  LIMIT 0;
```

[issue #34860](https://github.com/matrixorigin/matrixone/issues/34860) 的报告者在 main `4d320227da` 上重复执行三次，目标表每次都包含 `1,2`，affected rows 也都是 2。问题不只影响零行写入：`LIMIT 1` 仍写入全部行，`LIMIT 1 OFFSET 1` 没有跳过第一行，外层 `ORDER BY ... LIMIT 1` 也没有选出排序后的那一行。

但把同一来源包一层派生表，行为就正常：

```sql
INSERT INTO t_1
SELECT * FROM (SELECT 1 UNION ALL SELECT 2) AS s
LIMIT 0;  -- 0 行
```

这说明 executor 并非不支持 LIMIT，而是前一种写法在生成计划时已经把外层子句弄丢了。

## 计划里没有 Limit，执行器自然无从限制

issue 给出的改前计划是：

```text
Multi Update
  -> PreInsert on t_0
    -> Project
      -> Union All
        -> Project -> Values Scan
        -> Project -> Values Scan
```

其中没有 `Limit` 节点。派生表对照则在 `Union All` 上方出现 `Limit: 0`，所以两条 SQL 的差异在 binder 输出就已经确定。

MatrixOne 的 AST 中，括号查询不是简单的一对语法符号。外层 `*tree.Select` 可以持有自己的 `WITH`、`ORDER BY`、`LIMIT`，它的 `Select` 再指向 `*tree.ParenSelect`；括号内部才是 `SELECT` 或 `UNION` 主体。普通 SELECT binder 会处理这些层次，INSERT 的专用入口却做了额外拆解。

[PR #34883](https://github.com/matrixorigin/matrixone/pull/34883) 的改前代码在共享 INSERT/REPLACE planner 中，对 `ParenSelect` 选择内部节点再绑定；legacy INSERT 路径也直接取 `slt.Select`。其结构可以压缩为：

```text
改前：DML Rows(*tree.Select)
        -> 取 ParenSelect.Select
        -> bindSelect(内部主体)
        -> 外层 OrderBy / Limit / Offset 没有进入绑定

改后：DML Rows(*tree.Select)
        -> bindSelect(rowsForInsert)
        -> 普通 SELECT binder 处理完整括号层次
        -> Project -> Limit -> Union All
```

最终代码把 `SelectClause`、`UnionClause`、`ParenSelect` 合并到同一个分支，统一传入完整的 `rowsForInsert`；legacy 路径同样传入 `stmt.Rows`。修复因此同时覆盖共享 INSERT/REPLACE planner 和 keyless `ON DUPLICATE KEY UPDATE` 会经过的 legacy INSERT 路径，而不是只给原始复现加特判。

legacy 路径原有的唯一性快捷判断仍只用于未加括号的来源，没有顺手扩大适用范围。

## 保留外层 AST 后，作用域问题才暴露出来

这次修复不是把一行参数换掉就结束了。作者在 PR 评论中记录，本地交叉评审发现了两个回归：带括号的 CTE 源中，`DECIMAL(7,2)` 目标的预处理参数推断可能丢失；带 table rewrite hint 的 CTE 源叠加多层分页时，rewrite policy 也可能没有保留下来。

原因仍是“谁拥有这一层语法”。外层排序表达式可能引用 CTE、派生表别名，或者使用没有出现在最终 projection 中的排序键；把多层括号展开成分页节点时，不能把内层 `FROM` 的可见列误当成每层 wrapper 的可见列，也不能让内层同名 CTE 捕获外层引用。

最终 `page_sort_correlations.go` 用 `peelPageSuffixes` 逐层收集 `ORDER BY`/`LIMIT` 及其词法作用域，再按从内到外的顺序处理。CTE 声明仍按声明位置解析，后面的 sibling CTE 不会提前可见。`base_binder.go` 与 `query_builder.go` 同步调整 numeric projection 的来源解析，使参数目标类型跟随正确的 CTE 声明上下文，并保持派生表列别名、VALUES 输出名和隐藏列在星号展开时的位置关系。

这些改动的目的不是引入另一套分页语义，而是让完整 AST 进入普通 binder 后，已有的排序键补列、CTE 和 INSERT 类型推断仍能组合工作。

## 修复边界：保留外层子句，不等于接受所有嵌套分页

最小行为对照如下：

| 语句 | 修复前 | 修复后 |
| --- | --- | --- |
| `INSERT ... (SELECT 1 UNION ALL SELECT 2) LIMIT 0` | 写入 `1,2` | 0 affected，空表 |
| `INSERT ... (SELECT 1 UNION ALL SELECT 2) LIMIT 1 OFFSET 1` | 写入 `1,2` | 只写入 `2` |
| `INSERT ... (SELECT 2 AS i UNION ALL SELECT 1) ORDER BY i LIMIT 1` | 外层排序与限制未生效 | 只写入 `1` |
| `REPLACE ... (SELECT 1 UNION ALL SELECT 2) LIMIT 0` | 同一绑定缺口 | 0 affected，空表 |

PR 明确不实现 MySQL 8.0 的所有 nested pagination 兼容行为。在 MatrixOne 当前普通 SELECT 规则下，没有 `WITH` 分隔的同一括号链上重复出现 `LIMIT` 或 `ORDER BY`，仍应在写入前报错，而不是静默忽略其中一层。新增 SQL 测试也检查未知排序列、非法 `BY RANK` 选项和重复 LIMIT 失败后目标表仍为空。

`FOR UPDATE` 的回归则是直接构造 AST 的 planner 测试：parser 并不接受这种尾部语法，测试只验证两条 DML 绑定路径不会再绕过普通 SELECT 的锁校验，不能把它写成新支持的 SQL 语法。

## 作者验证与合入后独立验收

作者在最终功能提交 `3e25807951` 上报告，专项 embedded SQL 测试普通模式和 `-race` 均为 **107/107**；这是作者运行结果。最终评审核对了固定源码及相邻调用方，确认共享与 legacy 两条路径都绑定完整来源，Required CI 通过，但评审没有独立运行 MatrixOne。

合入后，issue 中另一位成员在 main `782cd14ce9` 上做了独立验收：本地 macOS 双 CN 逐端确认版本，原始 `LIMIT 0` 均为 0 affected 且回读为空；`LIMIT 1`、`OFFSET`、升降序以及 INSERT/REPLACE 对照符合预期。重复 LIMIT、重复 ORDER BY 返回 `1149`，未知排序列返回 `1054`，失败后均无写入；实际 EXPLAIN 也在 `Union All` 上方保留了 `Limit` 和 `Offset`。对应 MOTR 的 Linux 双 CN 专项步骤通过。该成员另启动的一份 planner 单测因本机资源占用停止，没有计入通过结果。

因此，原始故障有最终 main 上的独立 SQL 验收；更广的 CTE、预处理参数和多层分页组合，主要来自最终代码、planner/embedded regression 与作者报告的测试证据。

## 这次留下的检查项

- 检查括号查询时，先确认 `OrderBy`、`Limit`、`With` 和锁信息挂在哪一层 AST，不能把括号当成可随意剥离的透明节点。
- DML 复用 SELECT binder 后，同时回归 shared 与 legacy 路径，并检查 CTE 遮蔽、派生表别名、未投影排序键和目标列类型推断。
- 分页回归同时断言 affected rows、目标表内容和计划中的 Limit/Offset；非法子句还要确认错误发生在任何写入之前。
