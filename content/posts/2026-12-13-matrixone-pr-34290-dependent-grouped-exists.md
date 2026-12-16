---
title: "同一个 EXISTS 修复，main 为什么没有照抄 tuple domain：PR #34290 复盘"
date: 2026-12-13
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Optimizer", "Dependent Subquery", "EXISTS"]
description: "PR #34290 是 #34294 的 main 对应修复，但没有照搬 tuple-domain 方案，而是在破坏性 pull-up 前按可观察语义选择 dependent execution，并保留可证明安全的集合化路径。"
---

前一篇 [PR #34294](https://robll-v1.github.io/posts/2026-12-12-matrixone-pr-34294-correlated-grouped-exists/) 写过 `4.2-dev` 上的 grouped `EXISTS` 错误：相关谓词被提到 AGG 上方后，原来的 SQL group 被 `(g, k)` 拆细，`HAVING COUNT(*) >= 2` 最终返回 0 行，而正确结果是 2 行。

[PR #34290](https://github.com/matrixorigin/matrixone/pull/34290) 是同一个 issue 在 `main` 上的对应修复。不过这次没有照抄 release 分支的 native tuple-domain 实现，而是把判断放在破坏性 predicate pull-up 之前：哪些形状仍能走原来的集合化计划，哪些必须保留每个外层调用的语义，转入 dependent execution。

## 修复边界不是“所有相关 EXISTS 都改走 dependent”

`existentialAggregateNeedsDependent` 是一个只读 admission 检查。它先观察相关 filter 跨过 AGG 后，哪些差异会被后续操作看见，再决定是否调用 `bindDependentSubquery`，而不是先拆谓词、改 GroupBy，事后才发现计划语义已经变化。

需要转入 dependent 的典型情况包括：

- `HAVING` 会观察到被拆细后的 count；
- 隐式聚合或内层 `ROLLUP` 的空输入行会在 pull-up 后丢失；
- 非零或动态 `OFFSET` 让行选择变得可观察；
- volatile 相关谓词必须保留每次外层调用时的求值；
- 混合类型 equality 不能保证每个 outer value 只对应一个 inner domain 值。

反过来，普通显式 `GROUP BY` 上没有 `HAVING`、`OFFSET`、内层 `ROLLUP` 等观察操作的 `EXISTS` / `NOT EXISTS`，仍保留原集合化路径。`=` 和 `<=>` 只有在 domain 与 Unicode collation 等条件足以证明 equality partition 是 injective 时才享受这个例外；`JSON`/`BOOL`、`JSON`/numeric 这类混合 domain 不能因“看起来是等值”就豁免。

因此，这个 PR 的核心不是把慢路径换成快路径，而是把“是否能改写”变成一个在改写发生前完成的证明。

## 进入 dependent 之后，ROLLUP 仍然要完整

路由正确只是第一步。dependent aggregate 如果丢掉 `SortRollup`，`SET SESSION rollup_algorithm = 'SORT'` 下的 super-aggregate rows 仍会消失。

执行侧因此保留 `SortRollup`，并让 dependent program 复用共享的 grouping-set expansion projection kernel。对于 derived table / grouping-set 场景，`projection.Call` 必须在展开前传播 `ExecYield`，否则 grand-total row 仍可能缺失。配套测试同时检查 batch 生命周期，避免为了保留这些行引入泄漏或 double free。

这部分也说明为什么 main 的改动不能只落在 `flatten_subquery.go`：planner 选择了语义正确的执行方式之后，dependent kernel 本身也必须能完整表达原来的聚合结果。

## 六轮评审补的是不同语义边界

这次 review 没有停留在一个 P2 标签上，而是逐轮把新路径的边界推完整。

第一轮发现，equality-domain 证明同时影响了**不带聚合**的相关分页，但 dependent guard 当时只接收跨 AGG 的形状。`JSON/BOOL` 的 null-safe equality 再叠加 `LIMIT/OFFSET`，可能反而撞上 non-equality LIMIT 错误。修复是把这种本可支持的形状也接入已有 dependent executor，而不是放松 equality 证明。

第二轮对齐 prepared NULL 分页参数：普通分页约定 `NULL LIMIT` 返回空页、`NULL OFFSET` 视为 0，新 dependent evaluator 不能把它改成 internal error；negative 和 overflow 的既有处理不变。

第三轮补上两件更隐蔽的事：inner page 会被后续 filter 或 `HAVING` 观察时，不能只保留分页而删掉 `ORDER BY`；另一个 sibling conjunct 即使没有直接包含 correlated column，只要是 volatile，也不能让 equality 单独被提到 AGG 上方，破坏 invocation-local 求值。

第四、第五轮则处理“过度转入 dependent”的问题。`EXISTS` 只关心是否有满足条件的 group，select list 中未使用的 `MAX(UUID())` 不应迫使整个查询走 dependent，进而在 shared CTE capture 上被拒绝。需求分析要追踪真正被 `HAVING`、alias、ordering 或 pagination 使用的 aggregate 输出；即使中间再套一个未使用的 `ROW_NUMBER() OVER ()` window projection，也要把 demand 继续传下去，同时保留实际被消费表达式的检查。

最后一轮已经不是产品代码问题，而是 BVT 证据：fixture 自己会创建并清理 database，开头又有清理语句，所以“连续两次通过”仍可能掩盖 teardown 失败。必须在同一个 test-owned instance 上运行精确文件两次，并分别检查运行前、两次之间和第二次后的 catalog。

## 通过数之外，还要能定位到同一份 fixture

原始问题在 baseline `15fb9ff185` 上返回 0，修复后返回 2，ordered keys 为 `3, 4`；作者报告该对照在 1-CN 和 2-CN 的两个 coordinator 上均成立。

fixture 从早期的 47 条扩展到 62 条后，rebase head `d719a328f27b1` 在同一个新建 mo-service 实例上连续运行两次，均为 `62/62`、failed 0、ignored 0。catalog 中的 `correlated_grouped_exists` database 在运行前、两次之间和运行后都为 0，而且 catalog 查询与下一个 tester 进程分开执行，避免启动清理或 fixture 开头的清理语句掩盖泄漏。

最终评审独立核对了 SQL 和 expected-result 的 SHA-256 与提交一致，但没有独立重跑 SQL、race 或 integration suites；作者另外报告 focused planner、dependent/projection package race 和 1-CN/2-CN MySQL-wire integration 均通过。最终评审时 exact-head CI 仍在运行，因此技术 approve 与 CI 状态仍分开记录。

原始问题见 [issue #34001](https://github.com/matrixorigin/matrixone/issues/34001)。

## 这次留下的检查项

- 在破坏性 pull-up 前判断语义是否可观察，不要先改 GroupBy 再靠结果测试反推；安全 fast path 要有 equality-domain 证明。
- 新 dependent 路径要对齐普通执行的分页、NULL、排序和 volatile 语义，同时检查“该走却没走”和“不该走却走了”两类错误。
- BVT 连续运行之间增加独立 catalog 检查，并把运行结果、资源清理、精确提交和 fixture hash 固定到同一份证据上。
