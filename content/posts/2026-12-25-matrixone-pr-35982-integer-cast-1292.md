---
title: "CAST('5x') 得到 5 还不够，丢掉的 1292 如何回来：PR #35982 复盘"
date: 2026-12-25
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "CAST", "MySQL 1292", "Schema Replay"]
description: "PR #35982 用显式 CAST provenance 补齐整数截断的 MySQL 1292 诊断与严格写入错误，同时保护旧视图、CHECK、生成列和分区回放，并阻止外部扫描提前求值。"
---

[issue #34458](https://github.com/matrixorigin/matrixone/issues/34458) 的 PHP 8.4/MySQLi 复现只有一行，却同时牵涉结果、诊断和写入策略：

```sql
SELECT CAST('5x' AS UNSIGNED);
-- 两边都返回 5；旧 MatrixOne 的 mysqli::$warning_count 为 0
-- MySQL 8.0 为 1：1292 Truncated incorrect INTEGER value: '5x'
```

`CAST('12abc' AS SIGNED)` 与 `CONVERT(..., SIGNED|UNSIGNED)` 同类。SELECT、IGNORE 和非严格 DML 应保留数值前缀并报告 warning，严格 DML 则应把同一个截断提升为 1292 错误，而不是静默落库。

[PR #35982](https://github.com/matrixorigin/matrixone/pull/35982) 修复 `4.2-dev` 路径。它不能只改字符串 parser：隐式 cast、旧 schema 表达式和提前剪枝都要求保持原有求值边界。

## 根因是“显式、可能损精度”的来源没有保留下来

旧转换提取十进制整数前缀后直接返回，执行层不知道这次转换来自用户显式 CAST 还是内部隐式 coercion，也不知道值是否曾在编译期被折叠。给所有字符串转整数统一加 warning 会误伤隐式转换；给所有常量提前加 warning 又会让被跳过的行或空扫描误报。

升级场景更敏感：已发布视图、生成列、CHECK 和分区表达式保存的是旧 plan。重新绑定时若一律启用新诊断，升级本身就会改变旧对象行为。

## 最终机制用 additive provenance 选择执行语义

`plan.Function` 新增 tag 5 `syntax_explicit_cast`，只标记字符串/datalink 到整数的显式 CAST/CONVERT，并保留原 CAST overload 1。`MayWarnOnIntegerCast` 只让可能截断的表达式进入 diagnostic operator；干净字面量、NULL、二进制和无关 decimal cast 不走新策略。

这个白名单边界决定了兼容面：

| 表达式 | 最终处理 |
| --- | --- |
| `CAST('5x' AS UNSIGNED)` | 留到执行期产生截断诊断 |
| `CAST('5' AS UNSIGNED)` | 干净字面量仍可按原路径折叠 |
| `CAST(NULL AS SIGNED)` | 不产生截断诊断 |
| 隐式字符串 coercion | 不凭显式 CAST 标记启用新策略 |

执行时按向量懒解析当前语句策略：严格写入遇到截断直接返回 1292；SELECT、IGNORE 与 permissive write 添加 1292 warning 后继续使用数值前缀。被 selection mask 跳过的行不报告，prepared executor 重用时保留标记但重新读取 SQL mode，前端再发布实际 wire warning count。

可能损精度的 CAST 不再被常量折叠、runtime-constant、zonemap 或 scan-bound IN 提前吸收；无损字面量仍可折叠。这样既不丢诊断，也不把所有 CAST 都变成禁止优化的表达式。

## 旧对象要回放旧语义，新对象才主动 opt in

released expression 没有新字段，回放时按 legacy integer CAST 处理；新视图通过 `ViewData.IntegerCastDiagnostics` 记录新语义。SQL-only CHECK 经 `CREATE TABLE ... LIKE` 恢复、旧生成列曾被折成字面量、分区 replay，以及 snapshot/restore 和数据库 clone 都保留各自兼容入口。

外部文件路径另外加了两道防线：文件级 pruning 不提前执行诊断 CAST；foreign query 的 `=`、`IN`、`OR` 在求值任何分支前先验证整棵树，避免一个最终被拒绝的混合 OR 已先在空扫描上触发前一个分支的错误。

## 三轮批准评审各自核对了什么

第一轮评审离线解码 released fixture，确认 function ID 21、overload 1 和两个参数保持不变，只有诊断标记从无到有；它验证的是表示差异，不是 native SQL。

后续两轮批准分别核对 rebase 后 40 文件的补丁等价性，以及合入上游行级诊断后新增的 scan-bound IN guard。评审用离线控制确认干净字面量仍折叠、损精度 CAST 留到执行期，没有重复运行 native suite、PHP 客户端或 benchmark。三轮均不是“提出问题后改代码”的阻塞评审，不能虚构演变。

## 作者测试、CI 与合并后 QA 的明确边界

PR body 报告作者在七个相关包完成 race 测试，共 **84,519 个 passing test events**，另有 embedded MySQL wire **39** 个通过事件，覆盖 literal/vector/prepared、严格与非严格写入、IGNORE、旧/新视图、snapshot/clone、LIKE CHECK 和外部 pruning；protobuf 双生成一致。上述均为作者结果。

各轮批准评审记录所核对 pins 的 Required CI 通过，独立部分是源码与离线分析。合并后的 Dot QA 只确认 40 个文件与最终 `4.2-dev` 一致，并明确说没有独立 native PHP/MySQLi 重跑，也没有最终 head 的 Required 回执，因此仅给 source-qualified 结论，不作验收。

issue 要求两个分支都验证，至今仍保持 open；本次合并不证明 main 已验收，也没有真实 shutdown/rolling-upgrade 现场来覆盖所有 released schema 回放。

## 这次留下的检查项

- signed/unsigned CAST 与 CONVERT 分别核对前缀结果、1292 文本、wire warning_count 和 SHOW WARNINGS，并覆盖严格写入零提交、非严格/IGNORE、prepared 重执行及跳过行。
- 新旧 schema 成对回放，检查 function/overload 与 provenance；生成列、SQL-only CHECK、视图、分区、snapshot/clone 不能只验证新建对象。
- 文件 pruning、foreign OR 预检和 scan-bound IN 保留空扫描与混合谓词控制；作者测试、离线 fixture、CI pins、独立 PHP QA 和双分支关闭条件分别记录。
