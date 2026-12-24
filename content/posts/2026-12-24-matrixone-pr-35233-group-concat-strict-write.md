---
title: "GROUP_CONCAT 截断结果一样，为什么严格写入仍应失败：PR #35233 复盘"
date: 2026-12-24
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "GROUP_CONCAT", "SQL Mode", "Diagnostics"]
description: "PR #35233 补齐 GROUP_CONCAT 的 MySQL 1260 截断诊断与严格写入失败策略，贯通分布式 warning 汇总，并修复 ORDER BY 复用造成的表达式碰撞和 RAND 重复求值。"
---

将 `group_concat_max_len` 设为 8，对 `éé`、`中中`、`abcd` 做聚合，MatrixOne 和 MySQL 都能返回合法的 UTF-8 前缀：

```text
éé|中    C3A9C3A97CE4B8AD
```

但旧 MatrixOne 的 `SHOW WARNINGS` 没有任何记录，MySQL 则对两个独立聚合实例分别给出：

```text
Warning 1260  Row 2 was cut by GROUP_CONCAT()
```

[issue #28252](https://github.com/matrixorigin/matrixone/issues/28252) 关注的是调用方无法区分完整结果和被 session limit 缩短的结果。[PR #35233](https://github.com/matrixorigin/matrixone/pull/35233) 将这一诊断补齐到 `4.2-dev`，并进一步实现严格 SQL mode 下写语句的失败策略。

## warning 不是前端看到截断后再猜一次

截断可能发生在本地或 distributed `remoterun` pipeline。最终聚合 finalization 记录每个 contributing group 的第一次 cut，包括 separator 和多字节字符边界，再通过 `ProcessInfo.statement_runtime_dml` 传递到语句诊断。

内部错误 `ErrGroupConcatCut=20209` 映射 MySQL `1260/HY000`，proto tag 18 与 main 对齐。warning 总数在 SELECT、RETURNING、EOF/OK（包括 `CLIENT_DEPRECATE_EOF`）和 `COM_STMT_CLOSE` 上保持一致，既不能因 reused ORDER BY aggregate 重复计数，也不能把失败或 canceled retry 的 warning 泄漏给下一次成功响应。

截断字符串仍保持完整 UTF-8 前缀。诊断修复不是把字符切成无效 bytes 后再报 1260，而是让结果和实际发生的 cut 都可观察。

## 严格写入的关键是发布前失败

只读 SELECT 可以把截断降级为 warning；写语句却可能把不完整值持久化。最终实现对 INSERT、UPDATE、DELETE、REPLACE、CTAS population INSERT 和 prepared statement 检查 strict SQL mode，在提交或发布 external CSV、JSONLine、Iceberg sink 之前返回错误。

`IGNORE` 和 non-strict mode 继续降级为 warning。严格路径还要保留 destination error 的优先级，并确保 cut 状态不依赖 warning 是否被保留，避免客户端没读诊断就跳过写入保护。

因此，验证不能只看 `SHOW WARNINGS`：严格 INSERT 应失败且目标表没有新增行，INSERT IGNORE 应成功并留下相应诊断，外部 sink 也不能在错误之后出现一份已发布结果。

## ORDER BY 复用引入了另一条正确性链

为了让 warning 数量与聚合实例一致，planner 会尝试复用 SELECT 中已有的 aggregate slot 作为排序键。早期 matcher 比较格式化 SQL 和部分 expression shape，不同的 CASE 条件却可能碰撞，复用错误的 SELECT 值作为 ORDER BY key；配合 LIMIT 后，原本应返回 `a` 的查询会返回 `b`。

后续修订只对当前 query block 中含 non-window GROUP_CONCAT 的排序表达式进入复用，比较完整 expression tree 和既有 identifier normalization；显式 alias identity 优先，独立 SELECT 调用仍保留独立 warning。作者在 embedded MatrixOne 上验证普通和 CASE-wrapped 查询都重新返回 `a`，这是作者实跑证据。

## 最后一轮评审：GROUPING + RAND 不能被隐藏键再算一次

最终评审又给出全部操作数都已投影的反例：

```sql
SELECT k, GROUPING(k) AS grp,
       LENGTH(GROUP_CONCAT(v)) + RAND() AS g
FROM t
GROUP BY k WITH ROLLUP
ORDER BY GROUPING(k) + g;
```

等价的 `ORDER BY grp + g` 可以直接读取显示列，但旧 classifier 在 non-DISTINCT 路径不解析已投影的 `GROUPING()`，于是把 `g` 的整体表达式放进 hidden key 并再次绑定。aggregate slot 虽可共享，`RAND()` 却是 volatile，显示值和排序值可能来自两次不同调用。

最终 classifier 与 binder 按 qualified expression identity 把 projected GROUPING operand 解析到 visible slot，使 `GROUPING(k)+g` 与 `grp+g` 消费同一组值，每个 branch 只做一次 volatile evaluation。反序 grouping 参数、未投影调用和独立 GROUP_CONCAT 表达式仍分别处理，没有被强行合并。

## 验证需要覆盖 warning 数量、排序值和提交结果

PR body 报告作者在 13 个相关包做 race、并发 pipeline adaptive race、同实例两轮 271 条 SQL/BVT 和清理检查；后续修订另有同步前后的 focused race。批准评审核对最终源码，独立比较 560 组 byte-limit、separator、NULL 和 DISTINCT 组合，并确认原例在第 2 行发生 cut。

最终 Exact Compose Proxy BVT 记录 GROUP_CONCAT **292/292**、CTAS **9/9**，覆盖 warning multiplicity 与 strict rollback，Required CI 通过。评审没有独立运行 native MatrixOne 或测量性能。

issue 中已有的独立 SQL QA 针对 main 上较早的 #28504，证明两个聚合实例各一条 1260、prepared warning 和无截断时清空 stale diagnostics；它不是这次 `4.2-dev` 严格写入和 planner 修订的独立验收，不能混用。

## 这次留下的检查项

- GROUP_CONCAT 按 group、separator、UTF-8、多聚合实例和 prepared 检查第一次 cut 与 warning 数量，并验证 stale diagnostics 不跨语句泄漏。
- 严格写入在外部 sink 发布和事务提交前失败，保留 IGNORE/non-strict、目标错误优先级、retry cleanup 和目标表零写入控制。
- 排序复用比较完整表达式身份，覆盖 CASE 碰撞、GROUPING、volatile alias 和独立 aggregate；显示值与 hidden sort key 不能重复求值。
