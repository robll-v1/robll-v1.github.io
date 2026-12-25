---
title: "named WINDOW 不是语法糖：继承、默认 frame 与吞错边界：PR #36048 复盘"
date: 2026-12-25
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Named WINDOW", "Window Function", "SQL Planner"]
description: "PR #36048 为 4.2-dev 引入 MySQL 8.0 named WINDOW，贯通语法、继承、默认 frame、权限和视图，并修复兄弟窗口表达式中后一个成功解析吞掉前一个错误的问题。"
---

[issue #31565](https://github.com/matrixorigin/matrixone/issues/31565) 中，inline `OVER (...)` 已能正常计算，连空的 named WINDOW 用法却无法解析：

```sql
SELECT 1 AS x WINDOW w AS (ORDER BY 1);
-- ERROR 1064: syntax error near "WINDOW w AS ..."
```

实际影响是 LAG/LEAD、FIRST_VALUE/NTH_VALUE 等多个函数无法共享一份定义，ORM 生成的 MySQL 8.0 SQL 也只能手工展开。[PR #36048](https://github.com/matrixorigin/matrixone/pull/36048) 将 main #27515 回填到 `4.2-dev`；这是新功能，不是给既有窗口执行器换一个名字。

## OVER w 与 OVER (w ...) 是两种用法

最终 AST 和 planner 支持直接引用、继承定义以及引用后的局部扩展：

```sql
SELECT id,
       ROW_NUMBER() OVER ordered AS rn,
       SUM(v) OVER (ordered ROWS BETWEEN 1 PRECEDING AND CURRENT ROW) AS s
FROM events
WINDOW ordered AS (base ORDER BY ord, id),
       base AS (PARTITION BY grp);
```

`OVER w` 直接复用命名定义；`OVER (w ...)` 形成带局部扩展的隐式窗口，也计入窗口数量。定义可以先引用后声明，planner 递归解析继承链并检测环，而不是按 WINDOW 列表顺序做一次替换。

默认 frame 也随最终 ORDER BY 重建：无 ORDER BY 时覆盖整个 partition，有 ORDER BY 时默认 `RANGE UNBOUNDED PRECEDING ... CURRENT ROW`，peer 行因此共享聚合结果。局部显式 frame 可以覆盖继承结果，parser 预先放置的 provisional frame 不能残留。

## 能继承什么，必须拒绝什么

最终 diff 固定了以下语义边界：

- 子窗口不能新增 PARTITION BY，报 MySQL `3581`。
- 带 frame 的 base 不能再被引用，报 `3582`；需要 frame 时应在叶子或最终 OVER 上定义。
- base 与 child 同时定义 ORDER BY 报 `3583`，不能静默拼接两套排序。
- 未定义名字、重名和循环继承分别报 `3579`、`3591`、`3580`。
- 每个用户 query block 最多 127 个窗口；第 128 个报 `4086`，synthetic ROLLUP 不重复计数。

`window` 仍可作为旧 SQL 的非引号标识符，`range` 只在相应 window 语境中特殊处理；保留字或特殊窗口名在 AST format 时保留必要引号。这样新增语法不能把已有表名、列名、alias 或 `ALTER TABLE ... MODIFY` 改坏。

权限和视图也不能只遍历“最终被执行”的窗口。最终实现传递嵌套 validation-only authorization carrier，保留 PREPARE/restore 的视图依赖 resolver；CREATE/ALTER VIEW 中即使 WINDOW 未被 SELECT 使用，引用的临时表仍会拒绝。

## 最后一轮评审：成功的兄弟节点会清空错误

早期扩展器遍历下面的表达式时，左侧 missing 已记录错误并把 spec 置空，右侧合法 `w` 又可能清掉错误：

```sql
SELECT SUM(1) OVER missing + SUM(1) OVER w
FROM t WINDOW w AS ();
```

结果可能不是 `ER_WINDOW_NO_SUCH_WINDOW`，而是左侧被当成普通 aggregate，查询 cardinality 随之改变。评审用源码与离线 traversal model 对比两种兄弟顺序，没有声称运行了 native SQL。

最终在克隆 AST 上扩展，首次错误会停止后续遍历，只有解析成功才替换 `WindowSpec`。回归覆盖 missing-first、valid-first、两个不同错误、CASE/COALESCE、ORDER BY、子查询和合法 pair；窗口计数也在首次溢出后停止增长。

## 最终 CI 状态必须保留不完整部分

PR body 报告作者 focused race 650 次、五个完整包 race 15,981 次、embedded wire 27 次通过，并报告 goyacc 双生成无冲突且哈希一致、同实例 BVT 两轮无残留。这些是作者自测，其中 embedded 用例包含 NTH_VALUE 等原始 issue 验收点。

批准评审记录其 head 的 [Required CI job](https://github.com/matrixorigin/matrixone/actions/runs/51652827562/job/159701067296) 通过，独立工作仅为源码与离线遍历模型，没有 native SQL 复跑。

更重要的是，#31565 的合并后 QA handoff 明确记载：批准 head 与最终 head 不同，最终 merge-queue testing stopped、final Required not met，且没有匹配运行时的独立 native QA。因此不能把批准时绿灯写成最终合并提交已完整验收；原始 LAG/LEAD/FIRST_VALUE/NTH_VALUE 查询仍待独立 QA 在对应 `4.2-dev` build 上确认。

## 这次留下的检查项

- 分开验证 `OVER w` 与 `OVER (w ...)`，覆盖前向引用、循环、默认 RANGE peer、叶子 frame 和 127/128 边界。
- 错误遍历同时测两种兄弟顺序、多个竞争错误和合法控制，确保首错不会被后续成功清除或改变聚合行数。
- 将 legacy identifier、权限/视图/PREPARE/restore 纳入语法功能验收，并分别记录作者测试、离线评审、批准时 CI 与最终 merge-queue/独立 QA 缺口。
