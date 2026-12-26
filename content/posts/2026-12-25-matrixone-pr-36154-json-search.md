---
title: "JSON_SEARCH 找到字符串之后，路径为什么仍会错：PR #36154 复盘"
date: 2026-12-25
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "JSON", "JSON_SEARCH", "MySQL 兼容性"]
description: "PR #36154 为 4.2-dev 实现 JSON_SEARCH 的字符串遍历、LIKE/escape、路径过滤与 prepared SQL mode 生命周期；两轮评审修正 range 拒绝和 ASCII 空白，最终 head CI 成功但升级检查 skipped，独立 QA 未验收。"
---

[issue #28033](https://github.com/matrixorigin/matrixone/issues/28033) 留下的故障不是搜索结果不准，而是函数根本不存在：

```sql
SELECT JSON_SEARCH('{"a":"x"}', 'one', 'x');
-- 旧 4.2-dev：ERROR 20105 (HY000):
-- not supported: function or operator 'json_search'
```

[PR #36154](https://github.com/matrixorigin/matrixone/pull/36154) 于 2026-12-25T23:07:29Z 合入 `4.2-dev`，最终 diff 修改 23 个文件。它要实现的不是一次字符串 `Contains`：`JSON_SEARCH` 必须返回匹配值所在的 JSON location，并同时处理 `one/all`、LIKE escape、path filter、递归下降和 prepared 语句。

## 根因是函数注册与路径感知遍历都缺失

最终注册 `JSON_SEARCH = 669`，`FUNCTION_END_NUMBER = 670`，没有占用 666–668。执行层新增 `ByteJson.Search`，只匹配 JSON 字符串 scalar；对象 key、数字、Boolean、JSON `null` 都不是候选。匹配复用 LIKE regexp 转换并保持大小写敏感，`%`、`_`、自定义或反斜杠 escape 在 SQL 函数层处理。

`one` 在首个命中后立即停止；`all` 保留确定性的遍历顺序，并按 canonical location 去重，所以重叠 path filter 和多个 `**` 不会重复返回同一路径。数组下标、`last` 和 range 使用 `auto_wrap=false`，不能把非数组对象偷偷包装成数组后命中。递归路径由 stack-backed NFA 处理，对象和数组的 sibling loop 都调用 `checkCancel()`，不是先复制完整文档再做一次性搜索。

返回路径也不是直接复用共享 `Path.String()`：`formatSearchLocation` 按 codepoint 判断 ECMAScript identifier，普通 key 写成 `$.a`，空格、符号和 emoji 等 key 按需加引号。SQL binder 另外负责有顺序的错误诊断和编译期常量 escape 校验；列、子查询、用户变量、volatile function 与 `ParamRef` 不能冒充常量 escape。

## `NO_BACKSLASH_ESCAPES` 是会改变计划的依赖

同一个 escape 字面量在普通模式与 `NO_BACKSLASH_ESCAPES` 下可以产生不同匹配语义，因此仅让执行器读取当前 session mode 不够。最终 `PrepareStmt` 记录 `NoBackslashEscapes` 及其是否显式捕获，session 在双向 mode 切换时清理相应 plan cache，prepared 语句在依赖变化时 reprepare；session migration proof 也保留该模式。

这意味着测试不能只跑一次直接 SQL。最终 [embedded MySQL-wire 测试](https://github.com/matrixorigin/matrixone/blob/affe4408c9682a88cbb356022d75543cb0d58640/pkg/embed/json_search_test.go) 覆盖 normal/`NO_BACKSLASH_ESCAPES` 的 escape 矩阵、表扫描、多行、动态路径和 prepared 场景。最终 diff 没有新增 `test/distributed` canonical BVT，不能把这套 embedded 测试改写成另一套 BVT 结果。

## 两轮 Request Changes 都落在 range 解析，而非搜索算法外观

第一轮 [评审](https://github.com/matrixorigin/matrixone/pull/36154#pullrequestreview-6508482395) 固定 `0185e8be0c2dfaa193896f467a19666db6510015`，给出：

```sql
SELECT JSON_SEARCH('["hit","other"]', 'one', 'hit',
                   NULL, '$[0]', '$[2 to 1]');
```

候选实现先命中 `$[0]` 就返回，接受了本应在搜索前拒绝的倒序 numeric range；MySQL 8.0.45 对应 `3143/42000`。作者在 `e822e16dc8dbfa4e18ab105334b0b14afa7f9b8a` 增加 `start > end` 拒绝，同时保留 equal-endpoint 与 mixed-origin 合法范围，并补上“前一个 path 已命中”和 `NULL search_str` 的回归。

第二轮 [评审](https://github.com/matrixorigin/matrixone/pull/36154#pullrequestreview-6509380823) 又发现解析器只接受字面空格，合法的 tab/newline range 被报 `3143`。评审随后更正过复现 witness：`CHAR(9)` 默认是 binary，可能先触发 path charset 错误，应使用包含真实 tab 的 `_utf8mb4` 字符字面量。这是证据修正，不是 native MySQL 实跑结果。

作者在 `d5d1a1194c27487bb5cb06571d3fe6e1bcd5a4f5` 增加 JSON_SEARCH 专用 `trySearchArrayIndex/generateSearchIndex`，接受空格、`\t`、`\n`、`\r`、`\v`、`\f`，仍要求 `to` 两侧有分隔、保持小写 `to/last`、uint32 上限和倒序拒绝；共享 `path.go` 不改。最终 [批准评审](https://github.com/matrixorigin/matrixone/pull/36154#pullrequestreview-6510165655) 只确认源码和离线正负控制，明确没有独立 native execution。三份 formal reviews 之外，inline review comments 为 0。

批准记录也有 head 边界：API 的 `commit_id` 是最终 `affe4408c9682a88cbb356022d75543cb0d58640`，正文实际固定 `bbc557cb639fd6a63672563d385ec9a370cc0bf2` 及其 [Required job](https://github.com/matrixorigin/matrixone/actions/runs/51830361558/job/160272061953)。之后还有 merge `4.2-dev` 的提交，二者不能混称。

## 作者数字、最终 CI 和 QA handoff 各自有限定

PR body 的自测固定在早期 `deed0263d9b7556b51fa029b0e683f9062f79ab9`：focused race 960 次、coverage unit 192 次、完整包 race 22,341 次、embedded 普通与 race 各 255 次，修改行覆盖 1,077/1,158。它们都是作者报告，且不是对最终 head 的独立复跑；后续回帖中的更新数字也不能 retroactively 塞进这组结果。

最终 head 的 [MatrixOne ALL CI](https://github.com/matrixorigin/matrixone/actions/runs/51852057344) 为 success，[CI Required](https://github.com/matrixorigin/matrixone/actions/runs/51852057344/job/160338385935) 也 success，没有 cancelled/failed check；但 33 个 checks 的分布是 18 success、14 skipped、1 neutral。Upgrade CI 的 Release 与 Target compatibility jobs 均 skipped，不能声称升级或完整测试矩阵通过。

#28033 仍 open。作者发布了 [JSON_SEARCH QA handoff](https://github.com/matrixorigin/matrixone/issues/28033#issuecomment-8078815580)，后续 [QA scope clarification](https://github.com/matrixorigin/matrixone/issues/28033#issuecomment-8079087645) 明确最终 native run 未独立获得、“this is not acceptance”，且 umbrella 还有 `JSON_OBJECTAGG(1,2)` 等残留范围；未见独立 QA PASS/FAIL 回执。

## 这次留下的检查项

- 搜索正确性要同时覆盖字符串值限定、location 去重、`one` 短路、非数组禁止 auto-wrap、递归取消和 Unicode path quoting。
- path 必须在搜索前全部验证；倒序 range、真实 ASCII 空白、缺失分隔、大小写和非法控制字符要做成对控制。
- escape 测试要穿过 plan cache、文本/二进制 prepared 与 session 迁移；作者早期 head 数字、最终 CI、skipped 升级检查和独立 QA 不得互相代签。
