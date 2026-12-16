---
title: "函数 ID 没变，为什么 CHECK 约束升级后也不能换实现：PR #34682 复盘"
date: 2026-12-15
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "MySQL Compatibility", "Function Overload", "Upgrade Compatibility"]
description: "PR #34682 合入 6 个 PHP/MySQL 兼容修复，最关键的一轮评审来自 QUOTE：新 SQL 要对齐 MySQL，已经持久化的 CHECK、DEFAULT 和生成列表达式却必须继续执行 released 语义。"
---

把 `QUOTE()` 对齐 MySQL 8.0，看起来只是一个字符串函数修复：转义 `'`、`\`、NUL 和 `^Z`，`QUOTE(NULL)` 返回四字节字符串 `'NULL'`，而不是 SQL NULL。

但 `4.2-dev` 上已经持久化的表达式仍然保存着相同的函数身份。假设旧表有：

```sql
CHECK (LENGTH(QUOTE(s)) = 4)
```

released v4.2.9 对一个换行输入返回 4 字节，新实现则返回 3 字节。如果升级只是替换同 ID 的实现，旧约束就会从“接受换行和 `ab`”变成另一套规则，后续写入可能突然以 `3819` 被拒绝。

[PR #34682](https://github.com/matrixorigin/matrixone/pull/34682) 是 PHP 8.4 / MySQL 8.0 兼容总单 #34155 的 Batch 4。它包含 6 个独立修复，而最终最关键的设计，是让**旧持久化表达式继续调用旧实现，新编译 SQL 才绑定 MySQL 语义**。

## 六个兼容修复分别改什么

这批改动基于 `4.2-dev`，作者声明六项之间没有路径重叠，也能与 Batch 3 #34675 干净合并。

| Issue | 修复内容 |
| --- | --- |
| #28220 | 从 main #28777 backport `BINARY(N)` 的 `<<`、`>>`、`~` overload，保留结果宽度，并保持 overload ID 与 main 对齐。 |
| #28203 | 从 main #28443 backport `QUOTE()` 的 byte-oriented escaping 和 `QUOTE(NULL) = 'NULL'`；最终通过新旧 overload 分离处理持久化表达式。 |
| #28921 | 从 main #29076 backport `DATETIME(6)` exact-second fractional suffix，并传播 `DATE_ADD`/`DATE_SUB` prepared scale metadata，避免 native PDO/MySQLi 丢失小数秒。 |
| #34626 | `NOW()`、`CURRENT_TIMESTAMP`、`LOCALTIME` 默认 FSP 0；显式 fsp 仍支持 0..6。Timestamp 和 Datetime 都截断而非四舍五入。 |
| #34622 | direct `INSERT`/`REPLACE ... VALUES` 的 FLOAT/DOUBLE 参数遇到 `INF`、`-INF`、`NaN` 时，在写行前返回 `01000/1265`，保证零行写入且 statement/connection 可复用。 |
| #34621 | row-constructor comparison 和 scalar tuple `IN`/`NOT IN` 宽度不一致时返回 MySQL `21000/1241`；tuple IN 中 subquery member 的既有 NYI 保持不变。 |

时间函数还有一组容易忽略的一致性约束：`NOW() <= NOW(6)`、`CAST(NOW() AS DATE) = CURDATE()`，以及示例时区下 `CONVERT_TZ(UTC_TIMESTAMP(), '+00:00', '+08:00') = NOW()` 都应成立。原有 plan-cache/prepare 测试如果依赖微秒值唯一性，需要显式改成 `NOW(6)` 或 `CURRENT_TIMESTAMP(6)`，不能靠默认精度继续碰巧通过。

非有限浮点校验也没有被扩大到所有 prepared 参数。`SELECT ?`、比较谓词和 VARCHAR target 仍保持 MySQL 8.0 的 wire decoding 行为；拒绝只发生在 direct FLOAT/DOUBLE VALUES assignment。

## 第一轮评审：正确性检查不能长成嵌套扫描

初版非有限浮点校验先遍历 VALUES，再在识别到可疑参数时调用 `isBinaryValuesFloatParam`，重新扫描完整 bound rowset，确认该参数是否对应浮点列。多行 prepared INSERT 中，这个过程会随参数和 rowset 规模形成嵌套扫描；即使 statement 只有受支持的 string-only insert，也会支付额外检查成本。

后续把判断改为先调用一次 `binaryValuesFloatParams`，从 plan rowset 和 table definition 预计算直接浮点赋值的位置集合：

- 没有直接浮点参数时返回 `nil`，立即退出，不分配位置数组；
- 有目标时才建立 `[]bool` 标记；
- 后续 VALUES 遍历只查参数位置是否已标记，不再重复扫描完整 rowset；
- `INF`、`+INF`、`-INF`、`NAN` 的拒绝范围和原错误码不变。

这是一条源码复杂度结论，不是实测 latency regression。评审明确没有运行 benchmark；它要求的是验证工作量随 bound rowset 线性增长，同时不扩大语义检查范围。

## 第二轮评审：函数实现也是持久化兼容面

`QUOTE()` 的问题比单条 SQL 的结果差异更深。旧 CHECK 在升级后仍然加载成功，函数 ID 也没变，所以它不会主动提示“需要迁移”；它只会用新实现重新求值，让约束含义悄悄变化。

最终修复没有改写旧定义，也没有强制用户重建表，而是把 registry 中的绑定分成两代：

- released overload `356/0..2` 继续绑定 `QuoteLegacy`，保留 v4.2.9 的 rune escaping 和 SQL NULL propagation，服务已经持久化的 CHECK、DEFAULT 和 generated expressions；
- 新编译 SQL 通过 `quoteTypeMatch` 绑定追加的 `356/3..5`，覆盖 varchar、char、text、`T_any`/NULL 和 implicit casts，使用 MySQL-aligned `Quote`；
- 新旧绑定保留各自参数和返回类型，fresh SQL 不会落回旧 slot，旧表达式也不会被重写到新 slot。

因此不需要 catalog migration：旧表达式保存的 overload 身份本身就能找到 legacy 实现。代价是函数注册表必须长期保留这段历史，后续支持 `4.2 → main` shutdown upgrade 前，main 也要为 `QUOTE` 的 `356/3..5` 保留兼容槽位，不能让另一分支再次复用这些编号。

## 同一个数据目录里，旧约束和新约束必须同时成立

作者使用 official v4.2.9，source commit `6c05e42f9f660a207077b050b8ec285ccf3f8103`，在同一个 stopped datadir 上依次启动 v4.2.9、候选 `f1d170a87a` 和候选 restart，三次停止均为 SIGTERM exit 0。

对照表包含两张表：

| 阶段 | v4.2.9 创建的 `t_legacy` | 候选创建的 `t_fresh` | 新 SQL 的 `QUOTE` 结果 |
| --- | --- | --- | --- |
| released v4.2.9 | `CHECK LENGTH = 4`：接受换行和 `ab`，拒绝 `a` | 尚未创建 | `QUOTE(NULL)` 为 SQL NULL，换行长度 4，`ab` 长度 4 |
| 升级候选 | 仍接受换行和 `ab`、拒绝 `a`，继续使用 `356/0` | `CHECK LENGTH = 3`：接受换行、拒绝 `ab`，使用 `356/3` | `QUOTE(NULL)` 为 `'NULL'`，换行长度 3，`ab` 仍为 4 |
| 候选 restart | 已读旧行保持完整，新旧写入继续遵循 legacy CHECK | fresh CHECK 行为保持 | 与重启前一致 |

这个对照最有力的地方，是同一份换行输入在旧 CHECK 中长度为 4，在 fresh CHECK 中长度为 3，而普通 `ab` 在两边都为 4。它既证明旧定义没有漂移，也证明新 SQL 确实走到了新实现，而不是为了兼容把所有 `QUOTE()` 都冻结在旧行为。

## 验证数字和仍未完成的边界

Batch 4 原始验证报告：focused `-race -count=5` 覆盖 5 个 package、100 个 top-level 和 1,520 个 subtests；full `-race` 为 5,583 个 top-level 和 11,306 个 subtests，只有 5 个既有 skip。PHP 8.4.28 的 PDO/MySQLi 70/70 assertions 在单 CN MatrixOne 上通过，并与 MySQL 8.0.46 对照；plan cache、prepare、时间函数、ODKU、timezone 和 row-constructor BVT 也通过。

`QUOTE` 修复后又增加 focused race 50 + 235、full `pkg/sql/plan/function` 与 `pkg/sql/plan` 3,512 + 8,311 的作者实测，覆盖三种字符串类型、`T_any`、隐式 cast、NULL 和 invalid UTF-8。最终 CI 的 Pessimistic multi-CN BVT 报告 QUOTE 30/30、prepare 531/531，Required 通过。

最终评审独立核对了源码、official release identity 和 CI logs，确认 stored-expression blocker 已关闭，但没有新增 runtime execution；两个 hosted upgrade jobs 都是 skipped，stopped-upgrade/restart 证据来自作者。相关 issue 仍保持开放，等待 dual-branch parity 和适用的独立 QA，不能把技术 approve 写成这些 issue 已全部关闭。

## 这次留下的检查项

- 函数 ID、overload slot、参数和返回类型是持久化表达式的兼容契约；替换实现前，先搜索 CHECK、DEFAULT、generated expression 等保存消费者。
- 新旧语义必须共存时，保留 released slot 并追加新 binding，让旧表达式继续 legacy evaluation、fresh SQL 明确走新实现，同时记录 peer-branch slot 对齐要求。
- 升级测试从 official release 的 stopped datadir 开始，同时放旧定义和 fresh definition，做 restart 和写入正反对照；另外检查校验代码是否引入每参数重复扫描。
