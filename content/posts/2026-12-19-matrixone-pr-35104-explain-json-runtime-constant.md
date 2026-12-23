---
title: "列加一还是主键常量点查？PR #35104 的 EXPLAIN JSON 误判复盘"
date: 2026-12-19
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "EXPLAIN", "Optimizer", "MySQL Compatibility"]
description: "PR #35104 修正 EXPLAIN FORMAT=JSON 把行相关表达式和 RAND 当作索引常量条件的问题，统一 planner 与 JSON 分类的 runtime constant 判定，但不改变物理索引选择。"
---

`EXPLAIN FORMAT=JSON` 已经能输出 MySQL 风格的 `query_block` 后，还剩一种更隐蔽的错误：查询明明依赖当前行，JSON 却把谓词报告成主键常量点查。

```sql
SELECT n_name
FROM nation
WHERE n_nationkey = n_regionkey + 1;
```

等号一侧确实是主键列，但另一侧不是常量。修复前，这条路径仍可能给出 `access_type=const`，并填入 `PRIMARY` 对应的 `key` 和 `possible_keys`；`IN (1, n_regionkey + 1)`、`> n_regionkey + 1` 以及 `= CAST(RAND() AS INT)` 也会被误归为可用的 `range` 或常量条件。

[PR #35104](https://github.com/matrixorigin/matrixone/pull/35104) 是 #34764 的后续修复，合入 `4.2-dev`。它只修正 EXPLAIN JSON 对已有 plan 的解释，不重新选择物理索引，因此不能把这次改动写成执行性能优化。

## “一侧是列”不等于“另一侧可按键查找”

原实现判断等值和范围条件时，主要看表达式两侧是否出现索引列。`singleSideScanCol` 甚至只要求一侧是列、另一侧不是列；于是 `n_regionkey + 1` 这种包含其他列的表达式，也会因为 AST 顶层不是 `ColRef` 而被当成常量。

最小对照是：

```text
错误分类：n_nationkey = n_regionkey + 1
          access_type=const，key=PRIMARY，possible_keys=[PRIMARY]

正确分类：n_nationkey = n_regionkey + 1
          access_type=ALL，key/possible_keys 为空，条件仍留在 attached_condition

正向控制：n_nationkey = 1
          access_type=const，key=PRIMARY，possible_keys 包含 PRIMARY
```

这里的 `ALL` 是 EXPLAIN JSON 对该表访问方式的报告，不能据此反推本 PR 改了底层 scan 或 join 算法。最终回归仍检查 `matrixone` 字段中的 steps 和 nodes 非空，避免修展示时把 MatrixOne 自己的计划图弄丢。

## 最终修复复用 planner 已有的常量语义

PR 新增 `function.IsRuntimeConstant`，并让 `apply_indices.go` 原来的 `isRuntimeConstExpr` 直接委托给它。这样 EXPLAIN 分类与 planner 索引预过滤使用同一条规则，而不是另写一套“看起来像常量”的判断。

判定会递归穿过函数和列表：

- 字面量、参数以及原有的 `V`、`Vec`、`T` 表达式可以保留；
- 列引用不是 runtime constant；
- 函数未知或 `CannotFold()` 时直接拒绝，`RAND()` 因而不是常量；
- 函数参数、IN 列表中只要含列或 volatile expression，整个表达式就不能作为索引常量；
- `nil` 函数、列表和表达式安全返回 false。

`CAST(RAND() AS INT)` 很关键：只看最外层 CAST 仍会漏掉内部的不确定性，必须沿参数递归到底。

## 等值、IN、BETWEEN 要分别检查所有操作数

最终代码在 `singleSideScanCol`、`collectScanColumnPredicates` 和 `inspectIndexKeyExpr` 三条分类路径上加入同一个 guard，但不同谓词不能共用一句粗糙的“另一个参数是常量”：

- `=`、`<`、`<=`、`>`、`>=`：列在哪一侧都可以，另一侧必须是 runtime constant；
- `prefix_eq`、`in`、`prefix_in`：索引列后的查找值必须整体为常量；
- `between`、`prefix_between`：上下界都必须为常量；
- `in_range`、`prefix_in_range`：除索引列外的所有边界逐一检查，空参数列表不能蒙混通过。

因此，`IN` 中混入一个行相关值时，不是删掉那一项继续宣传索引 range，而是不再生成这组虚假的 key 分类。JOIN 驱动的 `ref`、`eq_ref` 仍走原有独立路径，没有被这次 scan 常量判断一并禁掉。

## 验证要同时保留反例、正例和真实客户端边界

作者在 PR 中报告运行了 `pkg/sql/plan/explain` 的 `-race` 测试、相关用例重复测试和 `pkg/sql/plan` 的 Index 测试。新增 real-planner 回归同时覆盖两个字面量正例，以及左右交换的行相关等值、行相关范围、混合 IN 列表和 CAST RAND 反例；单元测试还覆盖 prefix 系列和多边界条件。这些是作者报告的测试结果，不是本文独立重跑。

正式评审核对了 `d361cbdf` 的源码和测试，并确认 Exact Required CI、Ubuntu x86 UT 与 pessimistic multi-CN BVT 通过；评审明确说明没有独立运行 MatrixOne、PHP client 或 prepared SQL，也没有声称查询性能改善。

合并后的独立 QA 记录在 [issue #34337](https://github.com/matrixorigin/matrixone/issues/34337)：测试者在 `4.2-dev` 的 `aded906b43` 上，用 PHP 8.4.28 连接本地两个 CN，验证字面量 `FORCE INDEX` 查询仍报告 `table_name=t`、`key=uq_email`、`access_type=const`，再用 `email=email` 自比较确认结果为 `ALL`、不标成常量点查。该用例在两个 CN 各跑三轮，QA 报告本项 6/6 通过。这个证据来自合并后包含本修复的版本，不应改写成评审在合并前独立复现了所有算术反例。

## 这次留下的检查项

- 判断索引条件时同时验证索引列和查找值；“另一侧顶层不是列”不能代替 runtime constant 检查。
- 函数、CAST、IN 列表和多边界条件要递归覆盖，并保留字面量、参数与 JOIN `ref` 的正向控制。
- 修改 EXPLAIN 分类时分别核对 MySQL 风格字段和 MatrixOne plan graph；展示修正不等于物理计划或性能已经改变。
