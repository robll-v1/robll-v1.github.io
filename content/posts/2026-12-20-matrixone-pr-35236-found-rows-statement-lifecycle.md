---
title: "LIMIT 只返回一页，FOUND_ROWS 为什么一会儿该取总数、一会儿该取页数：PR #35236 复盘"
date: 2026-12-20
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "FOUND_ROWS", "Pagination", "Session State"]
description: "PR #35236 实现 SQL_CALC_FOUND_ROWS 与 FOUND_ROWS 的语句级语义，区分分页总数和实际返回行数，并将提交时机、存储过程、CTAS 与连接迁移纳入同一状态生命周期。"
---

同一个三行表，下面两条查询后的 `FOUND_ROWS()` 并不应该返回同一个数：

```sql
SELECT SQL_CALC_FOUND_ROWS * FROM t LIMIT 1;
SELECT FOUND_ROWS();  -- 3：忽略 LIMIT 后的完整匹配数

SELECT * FROM t LIMIT 2;
SELECT FOUND_ROWS();  -- 2：上一条普通结果集实际包含的行数
```

[issue #27304](https://github.com/matrixorigin/matrixone/issues/27304) 中，这几条路径都返回 0，prepared 普通查询也一样。依赖它计算总页数的 ORM 即使拿到了正确的当前页，仍会把分页元数据算错。

[PR #35236](https://github.com/matrixorigin/matrixone/pull/35236) 在 `4.2-dev` 上实现 `SQL_CALC_FOUND_ROWS` 和 `FOUND_ROWS()`。真正困难的不是把硬编码的 0 换成一个计数器，而是定义这个计数器在什么语句上更新、失败时是否保留，以及内部执行怎样继承它。

## 两种计数语义必须从计划到执行一起保证

带 `SQL_CALC_FOUND_ROWS` 时，客户端只看到 LIMIT 后的一页，但函数需要完整匹配行数。最终 planner 禁止会隐藏 qualifying rows 的 limit/top pushdown，执行层在分页前累计匹配流，再向客户端输出 LIMIT/OFFSET 后的页面。

普通 `LIMIT offset, count` 则不能使用同一套“总数”逻辑。它需要保存实际结果集的消费前缀，使上一条语句返回几行，`FOUND_ROWS()` 就得到几行。streaming 与 prebuilt result 都要有对应处理，不能只修一种结果缓存路径。

parser 同时接受 `SQL_CALC_FOUND_ROWS`，并继续拒绝非法的 `SELECT ALL DISTINCT` 组合。函数身份没有重做：`FOUND_ROWS` 仍是 fid 235、overload 0，也没有新增 catalog、moerr 或 protobuf 字段。

## 计数是已提交语句状态，不是执行过程中的全局变量

最终代码把 session 中已经发布的 `FoundRows` 与 attempt-local 计数分开。只有语句成功进入 response boundary 时才发布新值；失败、诊断语句、状态命令、`PERFORM`、重试和中断不能顺手把上一条有效结果清掉。

这条边界覆盖普通 SELECT、SHOW 与 prepared SHOW、EXPLAIN、RETURNING，以及前台和后台执行。连接迁移也携带同一份状态，避免迁移后第一次 `FOUND_ROWS()` 突然归零。

存储过程则需要调用方与过程私有状态。嵌套 CALL、SET、DO、条件处理和 rollback/failure 都要保留正确的调用方计数，不能因为内部执行了一条语句，就把过程外部看到的结果覆盖掉。

## 第一轮评审：DO 不能把未声明名字当成字符串

新增 procedure DO 路径曾复用 SET 专用的 scalar fallback。这个 fallback 会把无法绑定的裸标识符拼成字符串，因此：

```text
DO @seen := missing_local
```

可能不报错，反而把 `"missing_local"` 写入变量并成功发布调用方计数。普通顶层 DO 本来会拒绝这个未解析名字，新增路径不能为了播种私有 FOUND_ROWS 状态而放宽变量解析。

最终修复保留 procedure-local 解析和私有计数，但禁止 DO 使用 SET-only 字符串 fallback。回归同时检查：未声明名失败且不发布新计数，已声明 local 和 `FOUND_ROWS()` 正常成功。

## 第二轮评审：CTAS 子执行也读到同一条前序结果

另一个反例是：

```sql
SELECT ...;  -- 上一条返回 3 行
CREATE TABLE saved AS SELECT FOUND_ROWS() AS n;
```

`n` 应为 3，初版却写入 0。CTAS 会生成内部 INSERT SQL，子 executor 又创建新的 process；如果它只读 process-local 默认值，就丢失了调用方语句的 seed。

最终代码在 CTAS planning 前把当前语句的 FOUND_ROWS seed 传给子执行，包括 procedure-private 值；子执行成功或失败都恢复 caller context，自己的内部计数不能反向发布给调用方。这是常量大小的上下文传播，不是额外扫描一遍结果。

## 验证覆盖的是完整状态链，不是一条 SELECT

作者报告进行了多轮 `-race`、同实例 SQL/BVT 和合并后相关包检查。最终批准评审确认两个 blocker 均已关闭，并核对 Exact Required CI、`TestFoundRowsCTASPropagation`，以及 multi-CN BVT `found_rows.sql` 的 **134/134**、无 ignore。

这些 CI 与作者结果不等于评审独立启动了 MatrixOne；评审明确没有本地数据库实跑，也没有专门执行 prepared CTAS。本文同样不把源码审查写成独立验收。

issue 还曾记录 main 上 indexed SQL_CALC_FOUND_ROWS 用统计估计得到 7、实际匹配 22 的回归。这个历史反例说明不能用 cardinality estimate 代替真实 qualifying count，但也不能被写成这次 `4.2-dev` PR 已完成 main 对齐的证明。

## 这次留下的检查项

- 分别为 calculated query、普通 LIMIT/OFFSET、streaming/prebuilt 和 prepared 固定 FOUND_ROWS 语义，不能用总行数覆盖所有路径。
- 用成功、失败、诊断、retry、嵌套 CALL 和迁移检查状态发布边界；内部子语句不能随意覆盖调用方结果。
- 对 DO 的名字解析和 CTAS 的父子 process 传播增加反例，同时保留前序值与失败不发布控制组。
