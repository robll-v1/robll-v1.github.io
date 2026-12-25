---
title: "显式 CAST 与隐式赋值为什么不能共用 JSON 错误码：PR #36017 复盘"
date: 2026-12-25
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "JSON", "SQLSTATE", "MySQL 兼容性"]
description: "PR #36017 对齐 JSON 参数、路径和 NULL key 的 MySQL 诊断，以独立 overload 区分显式 CAST 与隐式赋值，并保护已发布 schema 表达式回放。"
---

同一个“非法 JSON”在 MySQL 中并不是一个可以随处复用的内部错误。下面的三类失败有不同的 errno 与 SQLSTATE：

```sql
SELECT CAST('{bad}' AS JSON);                    -- 3141 / 22032
SELECT JSON_EXTRACT('{"a":1}', 'no-dollar');    -- 3143 / 42000
SELECT JSON_OBJECTAGG(NULL, 1);                  -- 3158 / 22032
```

[issue #30531](https://github.com/matrixorigin/matrixone/issues/30531) 的真实复现记录旧 MatrixOne 在这些路径返回通用 `20301`，部分内置参数路径为 `20203`，SQLSTATE 多为 `HY000`；依赖错误码或 SQLSTATE class 分支的应用因此行为不同。

[PR #36017](https://github.com/matrixorigin/matrixone/pull/36017) 只处理其中的 JSON 诊断切片，并关联 [#34155](https://github.com/matrixorigin/matrixone/issues/34155)；原 issue 的 REGEXP 部分不在本次范围内。

## 根因是入口差异被通用 parser 错误吞掉

JSON built-ins 各自解析文档、路径和聚合 key 时，多个入口将失败统一包装成 invalid argument，导致参数序号、函数名以及 MySQL 诊断身份丢失。

显式 `CAST(... AS JSON)` 更棘手：它与 INSERT/UPDATE 到 JSON 列时的隐式转换曾共用 overload slot 0。若直接修改公共 cast 的错误，就会连隐式赋值诊断一起改变。

已发布版本保存的 generated column、partition/hash expression、CHECK constraint 还会重放旧函数绑定。把所有 slot 0 都解释为“旧显式 CAST”，又会误伤新表达式里真正存在的隐式转换。

## 最终机制先区分绑定身份，再映射错误

最终 binder 对新鲜显式 JSON CAST 选择 overload slot 1，`castToJSON` 只有在 explicit 模式下才把文本解析失败转换为 `3141/22032`；隐式 DML 赋值继续使用 slot 0 和原有错误。

schema 回放同时检查 legacy slot 0 与 explicit slot 1：只有“存在旧绑定且没有显式新绑定”时才恢复 released 语义，避免用“任意 legacy slot”覆盖混合表达式。

JSON built-ins 则通过共享文档参数解析路径保留函数名和参数位置，非法文档映射 3141，非法路径映射 3143；`JSON_OBJECT`、`JSON_OBJECTAGG` 的 NULL member name 映射 3158。

例如 `JSON_CONTAINS` 的 target/candidate 分别标记参数 1/2，`JSON_OVERLAPS` 与 `MEMBER OF` 也保留左右操作数身份；这决定 3141 消息是否指向正确输入。

`error.go` 新增的内部错误项对应 NULL key、vacuous path 和 oneOrAll；非法 JSON text/path 的既有映射则由各 SQL 入口正确触发，避免为每个函数重复注册相同 MySQL errno。

最终 diff 还处理 path wildcard、vacuous path、`oneOrAll` 等细分诊断，并保留已编码 JSON、typed comparison 与 aggregate cleanup 的原有路径，不是把错误文本做全局替换。

## 提交演变与最终评审

提交链只有一项功能提交和后续分支合并，正式 reviews 只有最终 APPROVED，行内 review comments 为空，因此没有可虚构的“评审要求再改一版”过程。

批准评审重点核对了显式/隐式 overload 与 mixed-overload replay，独立离线比较相关 MySQL 诊断映射，并确认共享 parser 没有引入额外文档解析。

评审明确没有独立执行 MatrixOne；精确 parser-position 消息逐字一致和 REGEXP 诊断也仍在本切片之外。批准范围不能扩大成“整个 #30531 已关闭”。

## 验证覆盖错误身份，也覆盖旧行为不变

PR body 报告作者在相关包完成 full-package `-race -count=5`，记录 82,045 次通过；embedded wire 分别为 `-count=3` 的 126 次与 `-race -count=5` 的 210 次通过，另有多 CN 回归。

作者还报告受影响 BVT fixture 两轮各 1,343 项成功、JDBC wire 两轮各 48/48，以及 replay、window、aggregate 与既有结果文件的配套更新。这些都是作者自测，不是评审或 QA 实跑。

我直接核到 [CI Required 159482149919](https://github.com/matrixorigin/matrixone/actions/runs/51565611220/job/159482149919) 在 attempt 2 为 `success`，head 为 `55c6bdc5`。CI 通过不等于独立 QA。

issue 后续评论将 JSON 切片交接 QA，但本次未见针对最终修复的独立 QA 验收回执；原 issue 保持开放以跟踪剩余范围，不能拿作者的 BVT/JDBC 数字替独立 QA 签名。

## 这次留下的检查项

- 对每个 JSON 入口同时断言 errno、SQLSTATE、函数名与参数序号，覆盖非法文档、非法路径、wildcard、vacuous path、oneOrAll 和 NULL key。
- 显式 CAST 与 INSERT/UPDATE 隐式赋值必须成对回归；generated column、分区表达式、CHECK 与 ALTER 重放要覆盖 slot 0/1 混合情况。
- 保留合法 JSON、已编码 JSON、typed comparison 与清理路径控制；作者 race/BVT/JDBC、评审离线映射、CI 和独立 QA 分开记录。
