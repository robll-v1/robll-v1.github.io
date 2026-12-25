---
title: "只改 3 行 BVT 期望，为什么仍能修错观察点：PR #36054 复盘"
date: 2026-12-25
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "BVT", "JSON_OBJECTAGG", "MySQL 兼容性"]
description: "PR #36054 只更新 JSON_OBJECTAGG NULL key 的三行 BVT 期望，把过期内部错误改为 MySQL 3158 诊断，同时保留失败写入与目标表零行观察。"
---

同一个 `JSON_OBJECTAGG` NULL key，旧 fixture 记录的是内部错误：

```text
invalid input: json_objectagg key cannot be NULL
Error  ¦  20301  ¦  invalid input: json_objectagg key cannot be NULL
```

[issue #30531](https://github.com/matrixorigin/matrixone/issues/30531) 报告的是 MySQL 错误号、SQLSTATE 和消息不兼容，而不只是文案不同。[PR #36054](https://github.com/matrixorigin/matrixone/pull/36054) 则是 `4.2-dev` 上的 **test(bvt) 结果跟进**：它不实现 JSON 聚合，也不改变错误码，只修正已经落后的三行期望。

fixture 中的真实执行顺序同时包含查询、诊断读取和写入控制，不是人为新造的一段错误示例：

```sql
select d.k, d.j
from (select k, json_objectagg(object_key, v) as j from c group by k) d
join b on d.k = b.k where b.v = 1;
show warnings;
create table dst(k int, j json);
insert into dst
select d.k, d.j
from (select k, json_objectagg(object_key, v) as j from c group by k) d
join b on d.k = b.k where b.v = 1;
select count(*) from dst;
```

## 旧结果为什么必然失配

此前的实现跟进已把 NULL member name 对齐为 MySQL `3158`、SQLSTATE `22032`，消息为 `JSON documents may not contain NULL member names.`。但 `agg_pullup_fallible_input.result` 在那次功能 PR 的较早 BVT 之后才进入分支，仍期待旧的 `20301 invalid input`。

因此失败发生在“实际诊断已经变化、测试观察点没有同步”的接缝，而不是本次补丁又修改了一次运行时行为。最终 diff 只有 `test/distributed/cases/optimizer/agg_pullup_fallible_input.result` 一个文件，三增三删，生产代码为零。

## 三行修改分别在校准什么

第 75 行是派生表查询直接返回给客户端的错误，第 78 行是紧接着的 `SHOW WARNINGS`，第 84 行是 `INSERT INTO dst ... SELECT` 的客户端错误：

```text
Data truncation: JSON documents may not contain NULL member names.
Error  ¦  3158  ¦  JSON documents may not contain NULL member names.
Data truncation: JSON documents may not contain NULL member names.
```

这三种文本不能混为同一个观察面。客户端错误带有 `Data truncation:` 前缀；诊断区记录保留 `Error` 级别、独立代码 `3158` 和不带前缀的消息。`SHOW WARNINGS` 里出现 Error 并不表示聚合已经成功降级为普通 warning。

最后一段仍保留 `select count(*) from dst` 的结果 `0`。所以这次不是把失败悄悄改成成功，而是让“查询失败、失败诊断、写入失败且没有目标行”四个事实重新一致；`.result` 本身并不直接验证 SQLSTATE `22032`。

## 没有可虚构的评审演变

GitHub reviews 和 inline review comments 均为 0；讨论区只有 Qodo 暂停评审的机器提示与合并队列信息。因而本 PR 没有“评审指出反例、作者再修订”的过程可写，合并也不能替代一份人工或独立评审结论。

## 作者核对、CI 与独立 QA 必须分开

PR body 报告作者把三处新文本与三份实时 `4.2-dev` BVT `ACTUAL RESULT` 逐字节比较，九份诊断载荷一致；又在指定基线扫描 1,422 个 `.result` 文件，没有再发现同类 `json_objectagg` / `20301` 遗留。这些是作者核对结果，不是本文独立重跑 BVT。

最终 head 的 `gh pr checks` 反而显示 `CI Required`、PROXY BVT 和 multi-CN PESSIMISTIC BVT 失败，不能写成“最终 CI 全绿”。已获取的控制台日志没有给出这三行再次失配的直接证据，因此也不能把失败原因反推为本 fixture 仍错误。未找到针对该最终结果的独立 QA 验收。

## 这次留下的检查项

- 修改错误码或消息后，按客户端错误、`SHOW WARNINGS` 代码与文本、事务或写入副作用分别更新观察点，不只替换一个错误字符串。
- fixture 与功能补丁跨 PR 落地时记录先后关系，并全量搜索旧内部码；同时保留目标表零行等控制，防止把测试修绿变成放宽语义。
- 作者的日志逐字节核对、最终 PR 的 CI 状态和独立 QA 分开记录；Required/BVT 失败或缺少逐案日志时，明确保留证据缺口。
