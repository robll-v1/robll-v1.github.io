---
title: "PERIOD_DIFF(9912, 0001) 为什么是 -1：PR #35113 的函数版本兼容复盘"
date: 2026-12-19
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "PERIOD_DIFF", "Function Overload", "Upgrade Compatibility"]
description: "PR #35113 修正 PERIOD_ADD/PERIOD_DIFF 的 YYMM 年份分界与前导零语义，同时保留已发布 overload ID，并堵住 ALTER COPY 重绑旧 CHECK 和生成列时的语义漂移。"
---

`PERIOD_DIFF(9912, 0001)` 在 MySQL 8.0 中是 `-1`：两个参数分别是 1999 年 12 月和 2000 年 1 月。原始 issue 却记录了两个分支的不同失败：

```text
4.2-dev：NULL
main：   ERROR 1210，Incorrect arguments to PERIOD_DIFF
MySQL：  -1
```

这里最容易踩的坑是把 SQL 里的 `0001` 当成四位字符串。它是数值字面量，进入函数前就是整数 `1`；字符串 `'0001'` 则是另一条输入路径。旧实现按十进制字符串长度只接受三、四、六位 period，因此 `9912` 能解释成 199912，数值 `1` 却直接落在无效格式上。

[PR #35113](https://github.com/matrixorigin/matrixone/pull/35113) 修复的是 `4.2-dev`。它不只是改一个年份 if，还把新 SQL 与已经持久化在 CHECK、DEFAULT、生成列中的旧函数绑定分成两个版本。

## 先按数值拆年月，再应用两位年份分界

最终实现不再靠补齐字符串判断年份。`periodMonths` 先取 `period % 100` 得到月份，再用 `period / 100` 得到年份，由 `periodYear` 应用 MySQL 的 pivot：

```text
00–69 → 2000–2069
70–99 → 1970–1999
```

于是数值 `1` 被拆成年 `0`、月 `1`，与六位形式 `200001` 指向同一个月份；`9912` 则对应 1999 年 12 月。两者先换算成绝对 month index，再相减，结果就是 `-1`。

这条路径也明确了失败语义：period 不大于零或月份不在 `1..12`，返回无效并由向量执行层写 SQL `NULL`。输入本身为 NULL、被 select list 屏蔽的行同样保持 NULL，不会拿占位零继续参与计算。

`PERIOD_ADD` 复用同一套月份表示，再做逆向转换。测试覆盖了 `9912 + 1 → 200001`、`0001 - 1 → 199912`、`6912` 与 `7001` 的世纪分界，以及 `999912 + 1 → 1000001`。最后这个例子说明 period 不是 DATETIME，不能被年份 9999 的日期边界顺手截住。

## 新语义不能直接顶替已发布的 overload ID

函数名和 SQL 文本并不是全部持久化状态。旧 CHECK、DEFAULT、生成列的 bound expression 会保存 overload ID；如果把 `0..6` 直接换成新算法，升级后旧定义也会悄悄改变含义。

最终注册方式保留了原顺序：

- `0..6` 仍是七个 released signatures，执行 `legacyPeriodAdd` / `legacyPeriodDiff`；
- 新 SQL 只匹配追加的 `7..13`，执行修正后的 `PeriodAdd` / `PeriodDiff`；
- 旧实现仍要求三、四、六位形式，所以旧定义中的数值 `1` 继续得到 NULL，新定义则得到 2000 年 1 月；
- `versionedBuiltin` 把匹配范围限制在新槽位，再将匹配结果偏移回真实 overload ID，避免新旧候选混选。

这是一种显式的语义版本，而不是假设所有持久化表达式都能在升级时重绑成最新行为。

## 评审反例：ALTER COPY 会把旧 CHECK 重绑成新语义

初版已经保留旧槽位，但评审给出了一个仍会变味的路径：旧表上有

```sql
CHECK (PERIOD_DIFF(p, 200001) IS NOT NULL)
```

在 legacy 语义下，`p=1` 使 `PERIOD_DIFF` 返回 NULL，CHECK 拒绝该行。对列做同名 `INT → BIGINT` 的 `ALGORITHM=COPY` 后，CHECK 会按原始 SQL 重绑；如果选中 fresh overload，同一个调用返回 `0`，`IS NOT NULL` 为真，旧约束就突然放行了 `p=1`。

后续提交把修复延伸到 schema rebind：

- `schemaExprRebindContext` 发现 persisted legacy PERIOD 调用后，在 context 中设置 `legacyPeriodBindingKey`；
- binder 先按新列类型匹配签名，再通过 `LegacyPeriodOverloadIndex` 映射回对应的 legacy 槽位；
- `INT → BIGINT`、`BIGINT UNSIGNED`、`DOUBLE` 分别可落到 legacy slot `0`、`1`、`4`，类型适配改变但函数家族不变；
- `preserveRetypedSchemaSubtree` 对 legacy/current 跨家族切换失败关闭，generated column 也走同一保护，不再只守 CHECK。

因此，“保留旧 ID”与“重绑时仍识别旧 ID”是两道不同的兼容要求，少了后者，COPY ALTER 就能绕过前者。

## 验证覆盖了算术和重绑，但没有替代真实升级

作者在 PR 中报告：`go test -race -count=5 -run 'Period' ./pkg/sql/plan/function` 共 35 项通过；另有 planner 与 embedded 回归。embedded 用例构造带 legacy slot 0 的 CHECK 和 stored generated column，确认 `p=1` 在 widening 前后都被拒绝，而 fresh 对照表在 widening 前后都允许它。

批准评审独立用算术模型比较了 **1,000,001 个输入**，legacy arithmetic 无差异，并确认 ALTER COPY blocker 已消除、对应 Exact Required CI 通过。这个模型核对不是 MatrixOne 数据库实跑；评审也明确没有独立执行 stopped-release upgrade，或验证 main 能读取新持久化的 `7..13` 槽位。

issue 后续另有 QA 在 `4.2-dev` 的 `aded906b43` 上用双 CN 和 PHP 8.4.28/mysqlnd 实测原复现、反向差值、NULL、年份分界及 MySQLi 输入并通过；该记录明确只验收了 `4.2-dev`，不能补写成 main parity 证据。PR body 当时也仍把 main 槽位对齐列为后续事项。

原始复现见 [issue #34586](https://github.com/matrixorigin/matrixone/issues/34586)。

## 这次留下的检查项

- 测试 YYMM 时同时覆盖数值字面量、去引号后的整数值和字符串输入；`0001`、`1`、`'0001'` 不能混为同一种类型路径。
- 修改内置函数语义时固定 released overload ID，并沿 CHECK、DEFAULT、生成列和 ALTER COPY 重绑验证旧定义，而不是只跑新 SELECT。
- 分别记录算术模型、单元/embedded 测试、真实旧目录升级和跨分支读取证据；某一层的通过不能替代另一层。
