---
title: "EXPLAIN JSON 里出现索引名，还可能答错：PR #35636 复盘"
date: 2026-12-24
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "EXPLAIN", "JSON", "Optimizer"]
description: "PR #35636 补齐 EXPLAIN FORMAT=JSON 的 query_block 表与索引元数据，保留覆盖索引来源，并在评审中修正 UNION 假连接和失效的公共回归断言。"
---

下面这条查询在旧 MatrixOne main 上能返回合法 JSON，却拿不到管理工具需要的表名和索引名：

```sql
CREATE TABLE t (
  id INT AUTO_INCREMENT PRIMARY KEY,
  email VARCHAR(50) NOT NULL,
  UNIQUE KEY uq_email (email)
);
INSERT INTO t (email) VALUES ('a@x'), ('b@x');
EXPLAIN FORMAT=JSON
SELECT id FROM t FORCE INDEX (uq_email) WHERE email = 'a@x';
```

[issue #34337](https://github.com/matrixorigin/matrixone/issues/34337) 使用 PHP 8.4.28 读取结果，`query_block.table_name` 与 `key` 都是 `null`，MySQL 8.0.46 则分别为 `t` 和 `uq_email`。同 issue 还记录旧 4.2-dev 的语法错误与 `SHOW TABLE STATUS` collation 问题；[PR #35636](https://github.com/matrixorigin/matrixone/pull/35636) 只负责 main 的 EXPLAIN JSON 移植和加固，不能把其他分支或其他语句一并记成已修。

## 从执行图恢复 MySQL 元数据，而不是替换原图

最终 JSON 保留完整 `matrixone` plan graph，同时在 `query_block` 填充 `table_name`、`access_type`、`possible_keys`、`key` 和 `attached_condition`。单表写入 `table`，真实 join 才写入 `nested_loop`。

访问类型区分 `const`、`eq_ref`、`ref`、`range`、`index_merge`、`index` 与 `ALL`。等值或范围判断要求另一侧是 `function.IsRuntimeConstant`，所以 `email=email` 不会被包装成常量点查。单段字符串的 `prefix_eq` 可以匹配多个不同唯一键，应报告 range；多段编码 tuple 的完整唯一等值才可进入 const/eq_ref。

覆盖索引重写后，物理扫描节点叫 `__mo_index_secondary_*`，但用户语义仍属于原表。最终实现通过 `scanTableAliasByTag` 和 `ColRef.TblName` 单独传递已验证的 source binding，覆盖普通、FORCE INDEX、index merge、`SELECT 1` literal projection、大小写别名与带点标识符；未验证的物理索引名仍不能泄漏成逻辑表名。

planner 生成的 regular index merge 只在最终去重 `Node_UNION` 上带 `RegularIndexMergeOption`。JSON collector 借此合并多个选中索引，同时不把用户自己写的 UNION 当成同一表的分支。

## 三轮评审修的是“看似有字段，实际说错话”

早期修订把 covering scan 的 `nameByColRef` 改成逻辑表名，导致文本 EXPLAIN 不再剥离内部索引前缀。作者随后恢复物理列名映射，把逻辑 binding 走独立通道，避免修 JSON 却改坏文本 Filter Cond。

第一轮正式 request changes 的反例不是两个无 join 分支，而是只有一侧带 join：

```sql
EXPLAIN FORMAT=JSON
SELECT n.n_name, r.r_name
FROM nation n LEFT JOIN region r ON n.n_regionkey = r.r_regionkey
UNION ALL
SELECT m.n_name, m.n_name FROM nation m;
```

collector 用全局 `hasUserJoin` 拼接所有分支，独立的 `m` 扫描因此被描述成第三张 joined table。最终 `hasPhysicalSetBoundary` 在收集前遍历全部 step roots；普通 set operation、共享 SINK_SCAN 和 recursive CTE 都抑制无法忠实表达的扁平 table/nested_loop，仅保留完整 MatrixOne 图，显式 index-merge 例外仍可用。

第二轮 request changes 针对测试本身：旧 BVT regex 在 `matrixone` 图之后寻找表名，哪怕 `query_block` 只有 `select_id` 也能通过。最终公共 SQL fixture 要求 `table_name:"t"` 与 `key:"uq_email"` 位于 `query_block.table` 且出现在 `matrixone` 之前；embedded integration 再用 `encoding/json` 解码，并加入 graph-only、wrong-key 等反例。

## 验证要分清公共 CI、离线评审和跨分支 QA

PR body 记录作者在指定提交上进行 explain race 2,655 次、planner focused race 2,915 次，并列出先前相同 planner 逻辑的完整 29,434 次测试；后续修订又在评论中报告新的 focused 与 integration 结果。它们都是作者自测，且不是同一个 head 的一次总运行。

最终批准评审独立执行的是离线 regex 16/16 和源码 patch 对比，没有 native MatrixOne 或 PHP 实跑。所审版本的 Exact Compose Proxy BVT 记录该脚本 164/164，Required CI 通过；此前的 UNION 反例则来自六组离线 shape 与 SQLite 分支语义核对，不冒称 MatrixOne 原生复现。

已有独立 PHP QA 只在 4.2-dev `aded906b43` 上完成：两个 CN 各三轮，共 6/6，确认 `table_name=t`、`key=uq_email`、`access_type=const`，并以 `email=email` 得到 ALL 作负控制。它没有验证本 PR 的 main head；批准评审也明确保留 main PHP 验收要求。本文不据此推断完整 MySQL JSON 已逐字段兼容，更没有性能结论。

## 这次留下的检查项

- EXPLAIN JSON 同时断言 `query_block` 内层字段和完整 MatrixOne 图，regex 必须能拒绝 graph-only、candidate-only、wrong-key 与虚构 nested_loop。
- 覆盖索引、index merge、literal projection、别名和文本 EXPLAIN 分开核对逻辑 binding 与物理列名；set operation 不可表达时宁可省略扁平摘要。
- 常量点查、前缀 range、完整唯一等值和 join eq_ref 保留正负控制；作者 race、离线模型、公共 CI 与 main/4.2-dev PHP QA 分开记录。
