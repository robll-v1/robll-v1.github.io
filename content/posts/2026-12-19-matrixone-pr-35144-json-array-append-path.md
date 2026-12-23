---
title: "从不支持函数到错误路径会改错 key：PR #35144 的 JSON_ARRAY_APPEND 复盘"
date: 2026-12-19
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "JSON", "MySQL Compatibility", "Error Semantics"]
description: "PR #35144 在 4.2-dev 补齐 JSON_ARRAY_APPEND 的顺序修改、自动包装与 MySQL 路径错误，并修复共享路径解析器把孤立 UTF-16 surrogate 当成 U+FFFD key 的评审反例。"
---

[Issue #27392](https://github.com/matrixorigin/matrixone/issues/27392) 的原始故障很直接：应用已经能用 `JSON_SET` 和 `JSON_REMOVE`，同样的 UPDATE 换成 `JSON_ARRAY_APPEND` 就被服务器拒绝。

```sql
SELECT JSON_ARRAY_APPEND('{"arr":[1,2]}', '$.arr', 3);

UPDATE t
SET doc = JSON_ARRAY_APPEND(doc, '$.arr', 3)
WHERE id = 1;
```

当时 direct CLI 与 ODBC 都返回 `20105/HY000: not supported`。客户端可以先读出整个文档、在本地追加后再写回，但如果没有额外的版本检查或行锁，这并不是等价的原子修改。

[PR #35144](https://github.com/matrixorigin/matrixone/pull/35144) 将这项能力 backport 到 `4.2-dev`。它看起来只是新增一个 builtin，最终 diff 却同时落在函数注册、向量化执行、二进制 JSON 重建、路径解析和错误码上；评审还发现了一条会修改错误 key 的共享解析路径。

## 根因不只是缺少函数名

最终代码用与 main 一致的函数 ID `571` 注册 `json_array_append`，overload 0 接收 JSON、路径和任意值，并复用 `jsonSetCheckFn` 处理可变的 path/value 对。只有名字而没有这条注册链，planner 仍然到不了执行器。

执行层接入已有的 `opBuiltInJsonSet`，但新增独立的 `JsonModifyArrayAppend`。`ByteJson.Modify` 内部按 path/value 顺序逐对修改，所以多对参数不是并行计算后再合并，而是后一对看到前一对的结果：

```sql
SELECT JSON_ARRAY_APPEND('{"a":[]}', '$.a', 1, '$.a', 2);
-- {"a": [1, 2]}
```

目标路径不存在时保持原文档；目标是数组就追加一个元素，目标是 scalar 或 object 则先自动包装成数组。SQL `NULL` 作为文档或路径时结果仍为 SQL NULL，但作为待追加值时写入的是 JSON `null`，这两种语义不能共用一个“遇 NULL 就返回”的分支。

底层 modifier 因此同时处理 array 与 scalar/object 的存储布局，再重建二进制 JSON。最终 diff 还加了数组尺寸和文档尺寸的 `uint32` 上界检查，并在重建后重新验证嵌套深度；只把元素 append 到 Go slice 并不能覆盖这些编码边界。

## 路径错误必须在对文档动手之前确定

`JSON_ARRAY_APPEND` 不接受 wildcard 或 array range。最终执行器把 malformed path 映射为 MySQL `3143/42000`，把这类非 simple path 映射为 `3149/42000`，内部分别使用 `ErrInvalidJSONPath = 20359` 和 `ErrInvalidJSONPathWildcard = 20340`。

BVT 同时固定了诊断与正常结果：

```text
'$.*' → In this situation, path expressions may not contain ...
'$['  → Invalid JSON path expression.
```

这里不能只依赖已有 `JSON_SET` 的 generic invalid argument。函数名兼容但公开 errno、SQLSTATE 不同，依赖重试或错误分类的迁移工具仍会看到另一种行为。

## 评审反例：合法 U+FFFD key 与坏转义被合并了

初版 quoted-member 解码交给 Go `encoding/json`。Go 会把孤立 UTF-16 surrogate 替换成 U+FFFD，而旧解析器和 MySQL 的 quoted-member parser 会拒绝它。

于是，如果文档里本来就有一个合法的 U+FFFD key，malformed path 不再报 `3143`，反而可能选中这个 key 并追加值。这不是单纯的错误消息差异，而是把无效输入变成了对另一成员的写操作；共享 parser 的其他 JSON 消费者也会受到影响。

最终新增的 `unquoteQuotedPathKey` 在 `json.Unmarshal` 之前扫描原始 quoted key：

- 拒绝孤立 high/low surrogate、反序或残缺组合，以及 quoted escape 在 EOF 处截断；
- 保留合法 surrogate pair，例如 `\uD83D\uDE00`；
- 区分转义反斜杠与真正的 `\u` 序列；
- 保留显式 `\uFFFD` 和字面 UTF-8 U+FFFD key，避免把合法成员一并禁用。

最终评审确认，共享 `JSON_EXTRACT` 仍能接受标准的 quoted slash escape，unquoted identifier 检查和文本输入与显式 JSON cast 的区别也没有被顺手改写。

## 验证覆盖了函数语义，不等于复跑了 ODBC 场景

新增的 bytejson 与 function 测试覆盖嵌套数组、scalar index autowrap、JSON null、missing path、多对顺序修改、非法路径、select list 跳过坏行，以及上述 surrogate 正反例。分布式 BVT 还覆盖了 issue 中的 SELECT 与 UPDATE 形态。

作者在 PR body 报告 Go 1.26.4、CGo、`-race` 下，bytejson 五轮共 1,030 个 top-level/subtest passes，相关 function 测试五轮共 1,930 个 passes，moerr 58 个 passes；最终修订回复也报告了定向 race、vet、lint 和 err-check。上述均为作者证据。

最终批准评审核对的是源码、fixture 与 Exact Required CI，明确没有独立运行 Go 或 SQL。本文同样没有复跑这些测试；现有结果也不能替代 issue 中 Windows ODBC/pyodbc 栈的原客户端验收，更不能外推到 `JSON_ARRAY_INSERT` 或 `JSON_MERGE` 等其他缺口。

相关函数族背景见 [issue #30471](https://github.com/matrixorigin/matrixone/issues/30471)。

## 这次留下的检查项

- 新增 SQL 修改函数时，沿函数 ID、overload、向量化执行、二进制编码和 UPDATE 消费者逐层验证，不能只注册一个名字。
- 用多对 path/value、missing path、scalar/object autowrap、SQL NULL 与 JSON null 对照执行顺序和类型语义，并固定公开 errno/SQLSTATE。
- 修改共享路径解析器时，同时保留合法 Unicode、合法 U+FFFD 和既有 JSON 消费者控制组；malformed input 绝不能被规范化成另一个可写 key。
