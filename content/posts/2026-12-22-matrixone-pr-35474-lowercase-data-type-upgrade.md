---
title: "DATA_TYPE 改成小写，为什么还要动历史升级：PR #35474 复盘"
date: 2026-12-22
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "information_schema", "Doctrine DBAL", "Catalog Upgrade"]
description: "PR #35474 统一 information_schema.COLUMNS 与 publication metadata 的小写 DATA_TYPE，保留 COLUMN_TYPE，并以独立 v4.0.6/13 升级刷新已有租户视图。"
---

Doctrine DBAL 等 ORM 读取 `information_schema.COLUMNS.DATA_TYPE` 时，期待的是 `int`、`varchar`、`tinyint` 这样的 MySQL 类型名。MatrixOne 当时却可能返回 `INT`、`VARCHAR`、`BOOL`，甚至把 `unsigned` 一并放进 `DATA_TYPE`。

看似只是大小写和格式差异，实际会影响 ORM 的类型映射和 schema 比较。[PR #35474](https://github.com/matrixorigin/matrixone/pull/35474) 将 main #26712 的修复 backport 到 `4.2-dev`，同时处理已有租户和 publication metadata，避免同一个视图里出现两套格式。

## DATA_TYPE 与 COLUMN_TYPE 不能一起改

MySQL 的两个字段承担不同职责：

```text
DATA_TYPE：基础类型名，例如 int、tinyint、varchar
COLUMN_TYPE：完整声明，例如 int unsigned、tinyint(1)、varchar(32)
```

最终普通 COLUMNS 视图把内部类型名规范为小写，`BOOL` 映射为 `tinyint`，并从 `DATA_TYPE` 去掉 `unsigned` 装饰；完整 `COLUMN_TYPE` 仍保留 unsigned 等信息，不能为了让一个字段匹配 MySQL 而丢掉另一个字段的声明语义。

同一个 normalization 还要覆盖 SET/ENUM、JSON array 和带 SRID 的 geometry 等类型，不能用一条简单 `LOWER()` 假设所有内部表示都等于 MySQL 基础名。

## 评审发现同一个视图的两个生产者并不一致

初版只改普通 COLUMNS 视图，publication metadata 查询却仍可能返回 `bigint unsigned` 和 `bool`。两部分数据进入同一个公开视图后，ORM 看到的类型格式仍取决于行来自哪里。

另一个反例是包含空字符串成员的 SET。若类型识别只靠简单字符串拆分或前缀判断，空成员可能让 SET 被误归类。评审因此要求两个生产者共享同一个 display expression，并加入 unsigned、boolean、SET 等控制，而不是分别修一条 SQL。

最终普通视图与 publication query 使用一致的 normalization，同时保持 `COLUMN_TYPE` 和其他列 tuple 不变。批准评审的离线检查覆盖 12 个类型案例、311 行既有结果和三个视图 DDL，重点就是防止局部修复带来无关元数据漂移。

## 历史升级 DDL 不能就地改写

初版还修改了一个历史 COLUMNS DDL 常量。这个常量已经被 `v4.0.5` migration 使用，就地改变它会让同一个历史版本号在不同二进制上执行不同定义，破坏升级可重放性。

最终方案恢复历史定义，在 `v4.0.6` 将 `VersionOffset` 从 12 推到 13，增加独立且幂等的 tenant upgrade entry，用目标 COLUMNS 视图刷新已有租户。这样：

- 新实例直接创建新视图；
- 已有实例沿明确的 `4.0.6/13` 路径升级；
- 重试不会反复改变或降低视图定义；
- `4.0.5` 的历史迁移仍引用原来的 DDL。

这也是“只改一个视图字符串”最终必须触及 bootstrap version、tenant upgrade 和路由测试的原因。

## 验证不能停在 candidate-only fixture

作者在 PR 中报告，sysview、`v4_0_6` 和 plan 的 focused `-race -count=5` 共 **4,100/4,100** 通过，另有静态检查。评审要求补充真实 stopped-upgrade 后，作者提供了从 released v4.2.9 开始的 **5/5** 升级检查，覆盖已有和新租户；这些是作者证据。

最终批准评审核对固定源码、离线类型控制和 Exact Required CI，确认普通视图与 publication metadata 一致、offset 13 可重复刷新且不影响历史定义。评审没有独立运行原生升级或 PHP/Doctrine，广泛 PHP 验收仍归入 #35438，不能由这次合并直接宣称完成。

## 这次留下的检查项

- 对 `DATA_TYPE` 与 `COLUMN_TYPE` 分别断言，覆盖 unsigned、BOOL、SET/ENUM 和特殊类型，避免格式兼容变成声明丢失。
- 同一公开视图有多个生产者时共享 normalization，并用既有结果行检查无无关列漂移。
- 视图修复同时验证新实例、已有租户、历史 DDL 不变、最终 offset、幂等 retry 和 released-artifact stopped upgrade。
