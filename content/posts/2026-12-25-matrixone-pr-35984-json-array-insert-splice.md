---
title: "JSON_ARRAY_INSERT 不只是补函数：错误顺序也会改变结果：PR #35984 复盘"
date: 2026-12-25
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "JSON_ARRAY_INSERT", "ByteJSON", "MySQL 兼容性"]
description: "PR #35984 将 JSON_ARRAY_INSERT 回填到 4.2-dev，实现严格父路径上的顺序数组插入，并在评审后修正非数组单元诊断、文档优先校验与 NULL 路径的错误优先级。"
---

[issue #28033](https://github.com/matrixorigin/matrixone/issues/28033) 的原始复现很直接：

```sql
SELECT JSON_ARRAY_INSERT('[1,3]', '$[1]', 2);
```

MySQL 8.0 应返回 `[1, 2, 3]`，issue 报告当时的 MatrixOne main 连续三轮都报 `20105: not supported`。这不是 `JSON_ARRAY_APPEND` 的别名：前者能在指定单元之前插入，还能依次处理多组 path/value。

[PR #35984](https://github.com/matrixorigin/matrixone/pull/35984) 将 main 的 #29519、#29770 回填到 `4.2-dev`。最终 diff 显示，函数注册只是入口，真正的正确性集中在 ByteJSON 的父路径解析、顺序修改和诊断顺序。

## 数组插入不能使用追加的宽松路径规则

最终注册共享 function ID `586`、overload `0`，保留已有 `JSON_ARRAY_APPEND=571`。批准评审另做 registry 比较，确认该 ID 与 main 对齐，且在所核对的 `v4.2.9` 和 `4.2-dev` 基线上未占用；这只是编号与源码核对，不是升级演练。

ByteJSON 新增严格父路径查询：中间下标必须落在真实数组上，不能把对象或标量自动包装成数组。父路径缺失或父节点不是数组时返回原文档；但路径本身不是 array-cell terminal，例如 `$.a` 或 `$`，必须报 MySQL `3165/42000`，不能当作 no-op。

插入位置支持 `last`、`last-N`。正向越界在末尾追加，反向 underflow 钳到 `0`，重建结果仍受 uint32 大小与深度 100 限制。多组参数从左到右消费前一次结果：

```sql
JSON_ARRAY_INSERT('[1,2]', '$[0]', 3, '$[1]', 4)
-- [3, 4, 1, 2]
```

SQL `NULL` document/path 使结果为 SQL NULL，NULL value 则插入 JSON `null`。值参数只在路径有效且父数组存在后求值，binary prepared 参数还保留 FLOAT 等原始类型信息，避免全部退化成文本。

SQL NULL document 与 JSON 文本 `'null'` 不能混为一谈：后者是有效 JSON scalar，简单下标的父节点并非数组时按 no-op 返回 `null`，不是 SQL NULL，也不是非法 JSON。

数组重建采用 copy-on-rebuild，不在原 document 上就地覆盖。多对参数传递的是前一次重建结果，批处理中其他行或其他 JSON_ARRAY_APPEND 调用仍应保持自己的输入与诊断。

## 评审发现：先收集 NULL 路径会吞掉更早的错误

早期实现先收集所有路径，再解析文档。批准前的 request-changes 给出三个反例：

```text
JSON_ARRAY_INSERT('{}','$.a',1)          候选 3143，MySQL 3165
JSON_ARRAY_INSERT('{}','$.a',1,NULL,2)   候选 NULL，MySQL 3165
JSON_ARRAY_INSERT('not-json',NULL,1)     候选 NULL，MySQL 3141
```

因此，“遇到 NULL 就返回”并不是全局最高优先级。最终执行循环先验证 document，再逐对解析并应用 path/value；当前对为 NULL path 时才结束该行，且不能抹去前一对已经应报的 3141、3143、3149 或 3165。

评审者明确说明这些反例来自 MySQL 与候选源码对照及独立离线模型，没有在原生 MatrixOne/MySQL 服务器上复跑。后续批准评审确认最终循环和 modifier 已按这个顺序修改，并核对顺序插入、反向 underflow、空数组和越界控制。

## 验证数字必须按来源拆开

PR body 报告作者在四个相关包执行 `-race -count=5`，记录 103,140 个通过事件；embedded MySQL wire 回归另报告 125 个 race 事件和 75 个普通事件，覆盖 binary prepared FLOAT 参数、NULL、错误优先级和 `JSON_ARRAY_APPEND` 控制。这些是作者自测，不是独立 QA。

批准评审记录其核对 head 的 [Required CI job](https://github.com/matrixorigin/matrixone/actions/runs/51632636724/job/159709309007) 通过；评审自身的增量证据是源码检查和离线控制，没有独立 native 执行或升级排练。批准 head 之后最终 head 还同步过分支，不能把上述 job 写成合并提交的重新实测。

合并后作者在 issue 只留下“可进行 4.2-dev QA”的交接，#28033 仍因其他 JSON API 保持打开。未见针对这次回填的独立 QA 结果，也没有大数据量性能、真实滚动升级或所有 MySQL 点版本的差分证据。

## 这次留下的检查项

- 用顺序多对参数覆盖 `last`、相对下标、越界和 no-op，并区分 SQL NULL、JSON null、非法 document 与非 cell terminal。
- 把错误优先级做成表单：document 先于路径，前一对错误先于后一对 NULL；prepared 参数同时核对类型和值。
- 函数 ID 做跨分支冲突检查，但编号核对、作者 race/wire、Required CI、评审离线模型与独立升级/QA 分别记账。
