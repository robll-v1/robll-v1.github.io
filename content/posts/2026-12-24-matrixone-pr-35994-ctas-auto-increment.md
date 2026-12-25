---
title: "CTAS 复制了数据，为什么不该复制 AUTO_INCREMENT：PR #35994 复盘"
date: 2026-12-24
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "CTAS", "AUTO_INCREMENT", "Planner"]
description: "PR #35994 将 CTAS 去除源列 AUTO_INCREMENT 的修复回迁到 4.2-dev，以类型化零默认值保持 NOT NULL 语义，并守住显式定义、可空列和源表元数据。"
---

下面的 CTAS 看似只复制两列数据，旧行为却把源列的递增生成了目标表属性：

```sql
CREATE TABLE table01 (
  id INT AUTO_INCREMENT PRIMARY KEY,
  col1 VARCHAR(255) NOT NULL
);
INSERT INTO table01(col1) VALUES ('Value2'), ('Value3');
CREATE TABLE table02 AS SELECT * FROM table01;
SHOW CREATE TABLE table02;
```

[issue #24433](https://github.com/matrixorigin/matrixone/issues/24433) 记录的目标是 MySQL 的 `id INT NOT NULL DEFAULT '0'`，旧 MatrixOne 却给出 `AUTO_INCREMENT`。这不只是 `SHOW CREATE` 的文本差异：复制两行之后，后续省略 `id` 的 INSERT 会意外自动生成 `3`、`4`。

[PR #35994](https://github.com/matrixorigin/matrixone/pull/35994) 将 main 的 #27475 修复回迁到 `4.2-dev`，对应 [#34155](https://github.com/matrixorigin/matrixone/issues/34155) 的 CTAS 兼容性事项。

## 根因在推断列定义时复制了源属性

`genAsSelectCols` 已经持有来源列的类型和默认值。若只完成 SELECT 类型推导而不清理 `Typ.AutoIncr`，来源表的存储属性就会混入一张新表的 schema 推断。

但简单删除标志还不够。源列通常是 `NOT NULL AUTO_INCREMENT`，去掉递增后，后续省略该列的写入仍需要一个合法默认值；可空投影则必须继续保持 `NULL`，不能被统一填零。

最终代码先完成 CTAS nullability，再清掉推断列上的 `AutoIncr`。只有“原来确实带 AUTO_INCREMENT、现在不可空、既没有表达式默认值也没有文本默认值”的整数列，才获得类型化的零默认表达式和 `OriginString = "0"`。

## 最终机制用直接构造代替通用折叠

最终 diff 为八种整数类型分别调用现有 literal constructor，包括有符号与无符号的 8/16/32/64 位类型。literal 保留目标类型并显式关闭 `AutoIncr`；`SET` 等不支持的类型不会硬造一个看似通用的零值。

显式目标列定义仍在后续 `buildTableDefs` 阶段取得优先级，因此显式 `AUTO_INCREMENT`、显式 `DEFAULT 42` 不会因为这条推断路径被抹掉。源表元数据不被原地修改，生成列只是新表的副本。

普通默认值、nullable 投影和 unresolved `T_any` 防护也保持原路径。本修复不处理 DECIMAL 精度、字符串宽度等更广的 CTAS 类型对齐问题。

## 提交演变与最终评审

提交链显示初版先建立“去递增并补零”的路径，后续 `527e63d9` 改为直接构造各整数零 literal，避免不可达的 cast/fold 错误分支并补上 `SET` guard。这是可由提交与最终 diff 证实的代码演变，不是虚构的评审对话。

正式 reviews 只有一条最终 APPROVED，行内 review comments 为空。批准评审核对显式定义优先级、默认值 guard 和八种 constructor，并离线比较 BVT：只有三行预期元数据变化，228 个 result metadata header 全部保留。

评审没有匹配的原生环境执行 SQL；其 constructor 提取和结果文件比较属于独立离线核对。

## 验证要包含修复前反例

PR body 报告作者在未修改的 `a2e2f9efe2` 上做 counterfactual：5 个推断列单测子项和 2 个 embedded CTAS 子项失败，显式定义的 4 个控制通过；失败现象包括递增泄漏及后续 INSERT 自动生成 `3`、`4`。

最终 head 的作者自测为 215 个 race test events 与 15 个 embedded events，无失败、跳过或数据竞争，覆盖 permanent、temporary、显式定义和源表保持。

我直接核到 [CI Required 159437097246](https://github.com/matrixorigin/matrixone/actions/runs/51570406931/job/159437097246) 为 `success`，head 为 `527e63d9`。本次查到的 issue 材料只有后续 QA 交接，未见针对该 `4.2-dev` 最终修复的独立 QA 实跑回执，不能用原 main 修复的历史结果代替。

## 尚未覆盖的验收边界

原 issue 后来关闭并转入汇总 tracker，main 的历史修复结果不等于本次 `4.2-dev` 已获独立验收；本 PR 也不承诺解决其他 CTAS 类型、精度与宽度差异。

## 这次留下的检查项

- CTAS 同时比较 `SHOW CREATE`、information_schema 与后续省略列 INSERT，覆盖有符号/无符号整数、复制行后的递增值和源表不变控制。
- 分别保护 nullable、普通/文本/可执行默认值、显式 AUTO_INCREMENT、显式 DEFAULT、TEMPORARY 与 unsupported 类型，不做一刀切填零。
- 保留修复前失败反例；作者反事实与 race/embedded、评审离线源码/BVT 核对、CI 和独立分支 QA 分开记录。
