---
title: "SELECT 能减去 480 分钟，CTAS 为什么却卡在 MINUTE：PR #34364 复盘"
date: 2026-12-12
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Parser", "CTAS", "Datetime"]
description: "TIMESTAMPADD 单独查询可以执行，放进 CTAS 却在二次解析时把 MINUTE 变成字符串。PR #34364 只改一个 AST 节点类型，恢复格式化与重新解析的一致契约。"
---

下面这条只读 SQL 在 `4.2-dev` 上可以正常执行：

```sql
SELECT TIMESTAMPADD(MINUTE, -offmin, ts) FROM p;
```

输入是 `2024-03-01 07:59:58.250001`，`offmin = 480`，结果为 `2024-02-29 23:59:58.250001`。但把同一个表达式直接放进 `CREATE TABLE ... AS SELECT`，却在解析阶段返回 `1105`，错误位置是 `"minute"`。

我一开始会先怀疑时间函数或 CTAS 执行器，毕竟 #34289 刚处理过 `TIMESTAMPADD` 的微秒元数据。但这里的失败发生在建表和数据计算之前：直接 CTAS 根本没有走到时间比较或表达式执行。

[PR #34364](https://github.com/matrixorigin/matrixone/pull/34364) 修的是 parser 在 CTAS 重写过程中对时间单位的表示，而不是时间加减算法。

## CTAS 多走了一次 SQL 格式化与重新解析

最小复现只需要一张表：

```sql
CREATE TABLE p(ts DATETIME(6), offmin INT);
INSERT INTO p VALUES ('2024-03-01 07:59:58.250001', 480);

-- 成功
SELECT TIMESTAMPADD(MINUTE, -offmin, ts) FROM p;

-- 4.2-dev：1105，near "minute"
CREATE TABLE t AS
SELECT TIMESTAMPADD(MINUTE, -offmin, ts) AS utc FROM p;
```

普通 SELECT 只需要解析一次。CTAS 在 `build_ddl.go` 中还要构造一条内部 `INSERT ... SELECT`：先把 SELECT AST 格式化回 SQL，再交给内部 SQL executor 重新解析。

问题就出在这个往返过程。`mysql_sql.y` 原来把 `TIMESTAMPADD` 的第一个参数构造为普通字符串：

```go
arg1 := tree.NewNumVal(str, str, false, tree.P_char)
```

CTAS 使用带字符串引号的格式化配置时，`MINUTE` 因而被输出为 `"minute"`。重新解析时，时间单位应是由专门 AST 类型表示的关键字，而不是字符串字面量，于是第二次解析直接失败。

```text
普通 SELECT：
  SQL → 解析一次 → 执行 TIMESTAMPADD → 返回正确时间

直接 CTAS：
  SQL → SELECT AST → 格式化为 INSERT ... SELECT
      → MINUTE 变成 "minute" → 再次解析 → 1105
```

这也解释了为什么临时绕路可以工作：先 `CREATE VIEW`，再基于视图 CTAS 当时能够保留正确结果，但直接 CTAS 仍然会在自己的重写入口失败。

## 一行修改修正的是 AST 类型，不是 SQL 文本替换

修复把上面的构造改为：

```go
arg1 := tree.NewTimeUnitExpr(str)
```

`TimeUnitExpr` 在格式化时保留时间单位关键字，因此 CTAS 再解析时看到的仍然是 `MINUTE`，而不是 `"minute"`。`MICROSECOND`、`SECOND`、`HOUR`、`DAY`、`WEEK`、`MONTH`、`QUARTER`、`YEAR` 也走同一个 AST 契约，不需要逐个单位打补丁。

这不是在生成的 SQL 上做字符串替换，也没有改变单位参数最终绑定的值或时间运算规则。除 `mysql_sql.y` 外，PR 同步重新生成了 `mysql_sql.go`；生产逻辑的实质修改仍然只有这一行 AST 构造。

该改动从 `main` 的 #28316、提交 `e9e81e62aa` backport 到 `4.2-dev`。基线对照中，`4.2.9` 也能复现失败，而 `main` 和 MySQL 8.4 在相同 SQL 上成功，因此不能把 `main` 已有的结果当成这个发布分支已经修复的证据。

## 验证先覆盖 AST 往返，再检查结果和重复清理

第一层是 parser round-trip。`TestTimestampAddUnitRoundTrip` 覆盖全部九种时间单位，并分别使用单引号和双引号格式化：

```text
解析 SQL → 格式化 AST → 再次解析 → 再次格式化
```

两次格式化结果必须一致。用例还放入一个普通字符串 marker，确认测试改变的是时间单位的表示，而不是顺手改变所有字符串字面量的引号行为。

第二层是真实 CTAS。分布式 BVT 对 `DATETIME(6)` 和 `TIMESTAMP(6)` 源列都减去 480 分钟，随后检查：

- 建表成功，目标列仍为 `DATETIME(6)` / `TIMESTAMP(6)`；
- 两列读回值都是 `2024-02-29 23:59:58.250001000`，微秒没有丢失；
- 会话时区被恢复，fixture schema 被删除。

这里与 #34289 的边界也不同：那个 PR 修复比较阶段的 scale 元数据，这个 PR 保证 CTAS 能先通过二次解析。两者不能互相替代。

评审还要求补齐同一实例上的重复证据。作者随后在祖先提交 `a3bfa63598` 的同一个 1-CN 实例上连续执行两轮，都是 **13/13**；第一轮后、第二轮前以及第二轮后，fixture schema 数量都为 0。这个记录不是最终 head 的独立重跑，评审接受它时另外结合了当前 head 的 multi-CN BVT **13/13** 和 Required CI 通过，证据归属不能混写。

合入后的 issue 验收继续对照了 SELECT、直接 CTAS 和 View→CTAS：三条路径结果一致，并覆盖九种单位、NULL、非法单位、跨年、两个逻辑 CN 的交替执行。Linux MOTR SQL 阶段最终为 **48/48**。这些属于隔离双逻辑 CN 和 CI 证据，不代表生产部署或双物理机验证。

原始复现见 [issue #34357](https://github.com/matrixorigin/matrixone/issues/34357)。

## 这次留下的检查项

- 涉及 AST 格式化后重新执行的功能，要做 parse → format → reparse 往返测试，不能只验证第一次执行成功。
- 时间单位这类“看起来像标识符”的参数，要检查专门 AST 类型及其序列化契约，不能在生成 SQL 上临时替换文本。
- 重复 BVT 时明确是否同一实例，并在轮次之间检查 schema 已清理；同时区分祖先提交的作者记录与最终 head 的独立 CI。
