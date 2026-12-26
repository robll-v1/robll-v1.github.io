---
title: "JSON_MERGE 能合并之后，warning 为什么不能丢：PR #36190 复盘"
date: 2026-12-25
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "JSON", "JSON_MERGE", "MySQL 兼容性"]
description: "PR #36190 复用 JSON_MERGE_PRESERVE 执行路径补回 JSON_MERGE，并把 1287 warning 落实到语法调用点、语句生命周期和 prepare 协议；最终 head CI 成功，但升级检查 skipped，独立 QA 尚未回执。"
---

[issue #28033](https://github.com/matrixorigin/matrixone/issues/28033) 的原始复现很直接：

```sql
SELECT JSON_MERGE('{"a":1}', '{"a":2}');
-- 旧行为：ERROR 20105: not supported: function or operator 'json_merge'
```

`JSON_MERGE_PATCH` 和 `JSON_MERGE_PRESERVE` 已存在，不代表这个废弃但仍受 MySQL 支持的名字可以缺省。[PR #36190](https://github.com/matrixorigin/matrixone/pull/36190) 将 main 的 [#28329](https://github.com/matrixorigin/matrixone/pull/28329) backport 到 `4.2-dev`，于 2026-12-25T21:40:45Z 合并，最终 diff 涉及 29 个文件。

## 根因不是缺一份合并算法，而是别名与诊断都未接通

最终注册表只增加一行映射：`json_merge -> JSON_MERGE_PRESERVE`。没有新增 function ID、overload 或执行器，因此重复键保留、数组拼接、SQL `NULL` 与 JSON `null` 的语义继续由原执行路径负责。

但只加这一行会漏掉兼容合同的另一半。最终 [BVT](https://github.com/matrixorigin/matrixone/blob/0945efe714396abcc361d66037221e7930d33d3f/test/distributed/cases/function/func_json_merge.result) 同时断言结果和 warning：

```sql
SELECT JSON_MERGE('[1]', '[2]');
-- [1, 2]
SHOW WARNINGS;
-- Warning 1287: 'JSON_MERGE' is deprecated and will be removed in a future release.
-- Please use JSON_MERGE_PRESERVE/JSON_MERGE_PATCH instead
```

这里要求每个写出的语法调用点报告一次，而不是每处理一行就报告一次，也不能因为 AST clone、计划缓存或内部重编译而多发、漏发。

## 最终实现把 warning 绑定到调用点，而不是绑定到执行次数

planner 的 `json_merge_warning.go` 用 `map[*tree.FuncExpr]struct{}` 记录已经报告的调用点，并为 clone 保留可归并的 lineage。窗口展开、`GROUP BY/HAVING/ORDER BY` 的语义复用、grouping set、CTAS 多轮建 plan 都走这套去重；推测性的 storage-order probe 不产生用户 warning。相反，两个分别写出的 `JSON_MERGE` 即使表达式相同，也仍应各有一条 1287。

语句边界由 frontend 的 warning context 管理，覆盖多语句 `COM_QUERY`、存储过程、内部 SQL 和 prepared reprepare，并在退出时恢复外层上下文。BVT 明确了 prepared 的特殊形状：`PREPARE` 时有一条 warning，普通 `EXECUTE` 不再重复，增加列触发 replan 后也保持静默。

普通 `COM_QUERY` 则相反：同一条 SQL 再发一次，必须重新出现 warning。因此包含该函数的普通查询绕过 plan-cache 查询和写入；识别使用 MatrixOne MySQL lexer 与有效 `sql_mode`，不是简单 substring，避免把注释、引号或标识符里的 `json_merge` 当成调用。二进制协议还把 `statementWarningCount()` 写入 `COM_STMT_PREPARE_OK` 的第 10–11 字节，embedded 测试用原始 TCP 解包核对它，而不是只看 `SHOW WARNINGS`。

## 没有阻塞评审，也没有可虚构的 inline 讨论

这份 PR 只有一次 [批准评审](https://github.com/matrixorigin/matrixone/pull/36190#pullrequestreview-6510122915)，GitHub inline review comments 为 0，不能写出并不存在的逐行争论。评审用可执行离线控制区分了嵌套重复键的 preserve/replace、SQL `NULL`/JSON `null`、非法 JSON、类型和参数个数；它明确没有独立运行 native MatrixOne，也没有测吞吐。

证据对应的 head 还要再拆一层：review API 的 `commit_id` 是最终 head `0945efe714396abcc361d66037221e7930d33d3f`，但评审正文固定的是 `52bc77d4780f8f4c9c71b9495d81de48018bc807`，引用的是该提交的 [Required job](https://github.com/matrixorigin/matrixone/actions/runs/51829226095/job/160268632377)。`52bc77d` 之后还有 merge `4.2-dev` 的提交才形成 `0945efe`，所以正文中的离线核对不能被改写成最终 head 的 native 验收。

## CI 成功不等于所有检查都执行，更不等于 QA 完成

PR body 记录的是作者自测：focused、完整包与 embedded 合计 12/12 runs PASS，26,055 个 passing test events；修改可执行语句覆盖 395/425、行覆盖 388/427，静态检查通过。这些是作者报告，本文没有重跑 MatrixOne，也没有性能或升级实测。

最终 head 的 [MatrixOne ALL CI](https://github.com/matrixorigin/matrixone/actions/runs/51841901938) 整体 success，[CI Required](https://github.com/matrixorigin/matrixone/actions/runs/51841901938/job/160306647535) 也 success；没有 cancelled 或 failed check。不过 33 个 checks 中只有 18 个 success，另有 14 个 skipped、1 个 neutral，其中 Upgrade CI 的 Release 与 Target compatibility jobs 都是 skipped，不能写成升级矩阵已经验收。

[关联 issue #28033](https://github.com/matrixorigin/matrixone/issues/28033) 仍 open。合并后的 [QA handoff](https://github.com/matrixorigin/matrixone/issues/28033#issuecomment-8077366007) 由作者发布；后续 [范围说明](https://github.com/matrixorigin/matrixone/issues/28033#issuecomment-8079087645) 也明确“this is not acceptance”。核对其 9 条评论，未见独立 QA PASS/FAIL 回执。

## 这次留下的检查项

- 别名测试必须同时断言合并结果、1287 文本和 warning 次数，并区分独立调用点、AST 复用、CTAS、reprepare 与普通重复查询。
- 计划缓存和 wire 协议要一起验证；`COM_STMT_PREPARE_OK` 的 warning count 不能由会话状态间接推定。
- 作者自测、评审离线控制、最终 head CI 与独立 QA 分开记录；run 为 success 时仍要列出 skipped，尤其是升级检查。
