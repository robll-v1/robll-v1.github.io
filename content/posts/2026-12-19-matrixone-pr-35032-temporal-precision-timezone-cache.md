---
title: "默认时间已经修好，为什么显式 NOW(6) 仍不相等：PR #35032 复盘"
date: 2026-12-19
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "CONVERT_TZ", "Timestamp", "Plan Cache"]
description: "PR #35032 保留 CONVERT_TZ 与跨类型时间比较的完整小数秒，在 time_zone 变化时失效缓存计划，并守住 v4.2.9 持久化表达式和 DUMP/LOAD 升级语义。"
---

在同一个 `+08:00` 会话里，下面两个结果本应是 `8` 和 `1`：

```sql
SELECT
  TIMESTAMPDIFF(HOUR, UTC_TIMESTAMP(), NOW()),
  CONVERT_TZ(UTC_TIMESTAMP(), '+00:00', '+08:00') = NOW();
```

[issue #34626](https://github.com/matrixorigin/matrixone/issues/34626) 中，`4.2-dev` 却得到 `7` 和 `0`。原因不是时区偏移算错，而是 `NOW()` 已带小数秒，`UTC_TIMESTAMP()` 仍按整秒计算；接近一秒边界时，本应相同的 instant 在精度和小时差上同时分叉。

更早的 #34682 修过默认形式，后续 QA 却发现显式六位精度仍全部失败：默认比较通过，`CONVERT_TZ(UTC_TIMESTAMP(6), ...) = NOW(6)` 在多个时区、两个 CN 的 360 次检查中都为 0。[PR #35032](https://github.com/matrixorigin/matrixone/pull/35032) 因而成为独立修复，而不是把“默认已通过”当成整单关闭。

## 修复对象包括函数精度和比较链

最终 fresh overload 保留 `CONVERT_TZ` 的完整六位小数，并让 DATETIME、TIMESTAMP、文本之间的比较和 `BETWEEN` / `NOT BETWEEN` 使用一致的精度。索引列保持 bare，不能为了对齐精度把列包进函数后破坏索引路径。

动态 `NOW(fsp)`、CTAS 和 TRUNCATE 也保留目标 timestamp scale。released v4.2.9 已持久化的 slot-0 表达式继续走旧语义，fresh CONVERT_TZ 才进入新的 slot 2；旧绑定中 invalid-offset 的行为也不能随精度修复一起改写。

这里有两个必须分开的升级目标：新 SQL 应得到正确的小数秒，旧 catalog 中的函数 ID 和结果定义却不能在打开旧数据目录时悄悄改变。

## time_zone 改了，预处理计划不能继续用旧环境

只修执行函数仍不够。会话 `time_zone` 会影响时间表达式、比较和结果展示，而 plan cache 与 prepared execution plan 可能复用旧环境生成的结果。

最终 frontend 在所有 `SET time_zone` 形式上失效相关缓存并重建 prepared plan，同时保留 #34764 的 SQL mode cache invalidation 与既有 query-based publication 参数绑定。测试因此不能只执行一次直接 SQL，还要在同一 prepared statement 上切换 UTC、`+08:00`、`-05:00` 后再次 EXECUTE。

## 旧表达式会沿 DDL 和备份迁移

这次改动同时覆盖 ALTER COPY、`LIKE`、TRUNCATE 和 HASH/KEY repartition。未被显式修改的 inherited binding 应尽量保留；repartition target 与普通 copy target 分开标记，避免修生成列时误伤常规、MASTER 或 FULLTEXT index 的维护路径。

DUMP/LOAD 还要证明旧定义在新执行语义下是否等价。可选的 `v2` manifest 记录 ordered bound-expression 信息，无歧义的 v4.2.9 `v1` manifest 仍可移植；无法证明兼容的 nullable 或改变精度的定义应在处理 relation 前拒绝，而不是加载后悄悄改变 CHECK 和生成列结果。

## 最后一轮评审：能解析的 zero date 不等于值不可能为 NULL

候选中的备份兼容检查曾把“字面量可解析”当作“BETWEEN bound 不可能为 NULL”。但 zero date 在严格 `NO_ZERO_DATE` 下转换时仍可能得到 NULL。

这会造成两种约束结果：

```text
旧 BETWEEN：NULL  -> CHECK 按 UNKNOWN 接受
新 BETWEEN：FALSE -> CHECK 拒绝
```

如果兼容证明把这类定义放行，LOAD 就可能改变已有约束。最终检查排除两侧 parsed zero date 和 zero-valued temporal literal，普通 DATETIME 的等价恢复继续支持，nullable 或不兼容的绑定仍失败关闭。

批准评审用独立三值逻辑模型检查了 20 个控制例，确认没有发现被错误放行的分叉；这个模型不是 MatrixOne restore 实跑。

## 验证终于覆盖显式 0..6 位与 prepared 复用

作者在 exact HEAD 上报告九个变更包的 focused/full race、三个 cache lifecycle 的 100/100 stress，以及 8 个 BVT suite 的 1,001 个值检查和 63 个元数据检查。另有 PHP 8.4/mysqlnd 72 项断言，以及 v4.2.9 停止升级、READY 和 restart 的 74 项检查；这些是作者结果。

合并后的 issue QA 才补齐目标分支的独立复测：直接 SQL 与原生 prepared 在多个时区切换，覆盖默认及显式 0..6 位的小数秒比较，并检查旧 DUMP 的 DATETIME(6)+CHECK 恢复、非法值和精度不兼容拒绝。最终 QA 结论针对 `4.2-dev`，不能扩展成 main forward-port 或整个 #34155 已完成。

## 这次留下的检查项

- 时间函数同时验证默认与显式 fsp、跨类型比较、BETWEEN、非整点偏移和语句时钟，不能用默认形式代替显式六位精度。
- 切换 `time_zone` 后复用同一 prepared statement，分别检查计划失效和结果正确性。
- 对旧 DUMP/DDL 使用可失败的等价证明，覆盖 zero date、NULL 与 CHECK 三值逻辑；作者升级回执、离线模型和独立 QA 分开记录。
