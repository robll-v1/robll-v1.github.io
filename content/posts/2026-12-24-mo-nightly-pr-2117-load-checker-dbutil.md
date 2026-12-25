---
title: "性能检查全绿，为什么两张 200 列表根本没被查：PR #2117 复盘"
date: 2026-12-24
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Nightly Regression", "LOAD", "False Green"]
description: "PR #2117 修复 LOAD 模式重复检查 20 列表却遗漏 200 列表的问题，统一失败关闭语义，并避免 DBUtil 用 TypeError 掩盖真实数据库连接错误。"
---

性能结果检查器可以正常退出，却不代表所有 benchmark 都执行过。旧 `Checker.py` 在显式 `LOAD` 模式中把 `table_20_columns_1y` 和 `s3_table_20_columns_1y` 各查了两遍，却完全没有检查：

```text
table_200_columns_1000w
s3_table_200_columns_1000w
```

因此，这两张表即使出现性能回归，检查器仍可能退出 0。[issue #2113](https://github.com/matrixorigin/mo-nightly-regression/issues/2113) 还记录了另一个诊断问题：数据库连接失败时，`DBUtil` 自己先抛 `TypeError`，把真正的 MySQL 错误吞掉。

[PR #2117](https://github.com/matrixorigin/mo-nightly-regression/pull/2117) 修复的是结果检查的覆盖面和失败路径，而不是 LOAD 本身的执行性能。

## 默认与 LOAD 模式共享清单，但不能共享出重复查询

最终代码把 default 的 12 个 case 与显式 LOAD 的 13 个 case 抽成共享定义，统一经 `checkLoadCases()` 遍历。LOAD 多出 `parquet_load`，default 不应因此多查它。

这条路径同时完成三件事：

- 恢复本地与 S3 的 200-column tables；
- 去掉重复的 20-column queries；
- 每个 intended case 恰好执行一次，单个失败不短路后续表。

default 路径此前已经修过同类 copy-paste，LOAD 路径却遗留了下来。共享清单和非短路 helper 让两种模式不再各自维护一份容易漂移的表名列表。

## 没有历史结果和查询失败不能都变成 Python 异常

`getLastSuccessfulLoadDataIndex()` 返回 `None` 时，旧代码会对它取 `len`，最终以 `TypeError` 结束。新实现把这类失败查询明确转成 checker exit 1，同时继续执行后续检查。

这里保留了一个重要边界：真正的查询失败要 fail closed，但“历史数据不足以做某些比较”仍按原有规则处理，不能把所有空历史都伪造成性能回归。

批准前的边界检查覆盖空历史、单行历史、零 baseline、恰好及刚超过 25% threshold 的 cost；组合故障中同时出现 query error、fetch error 和 S3 regression，checker 仍尝试全部 13 项、关闭每个 cursor 并以 1 退出。

## 连接错误的日志也不能再抛第二个异常

旧 `DBUtil.init()` 使用：

```python
"Failed to connect db, cause: " + e.__cause__
```

未链式异常时 `e.__cause__` 是 `None`，链式异常时又是 `BaseException`，两种情况都不能直接与字符串相加。于是调用方看到的是二次 `TypeError`，真正的连接错误反而消失。

最终 `_format_exception_cause(e)` 安全格式化原异常及可选 cause，日志用 `%s` 插值；初始化失败将 `dbcon` 重置为 `None` 并统一 `sys.exit(1)`。`executeQuery` / `executeUpdate` 的 cursor 在 `finally` 中关闭，包含 `%` 的 MySQL 错误文本也不会被日志格式再次误解释。

## 离线测试覆盖的是 checker 契约，不是真实数据库性能

作者报告 `python -m pytest -v result/` **72 passed**，与 wiki query quality suite 两种顺序合计 **100 passed**，test-control validate/scan/current-workflow checks 通过。未打补丁的 main 上，200-column omission 和 DBUtil TypeError 的新测试均失败。

评审另外执行了上述边界与组合故障检查，所有 72 个 result tests 通过；这些数据库边界由模拟对象提供，没有连接 live MySQL。文章因此只声称检查器不会再静默漏掉这两张表、错误路径更可诊断，不把离线结果写成一次完整 LOAD benchmark 验收。

## 这次留下的检查项

- 性能检查比较“预期 case 清单”和实际 query 清单，覆盖 default/LOAD、local/S3、parquet，并断言每项恰好一次。
- 查询失败、空历史、阈值边界和组合故障分别验证 fail closed 与既有 insufficient-history 语义，不能用一个异常类型笼统处理。
- 错误处理自身要有无 cause、有 cause、含 `%` 文本和 cursor 清理测试；真实数据库性能与离线 checker 验证分开报告。
