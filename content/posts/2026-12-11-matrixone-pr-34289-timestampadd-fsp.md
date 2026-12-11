---
title: "DATETIME(6) 的值还在，比较时微秒却丢了：PR #34289 复盘"
date: 2026-12-11
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Query Planner", "Datetime", "Correctness"]
description: "TIMESTAMPADD 的运行时值保留微秒，planner 却把结果标成 scale 0，导致字符串时间边界按整秒转换。PR #34289 恢复精度继承，并保留 DATE 与未知单位的类型契约。"
---

同一个 `TIMESTAMPADD(MINUTE, ...)` 派生列，`DATE_FORMAT` 能显示六位微秒，直接用字符串时间边界过滤时却像按整秒比较；把边界显式转成 `DATETIME(6)`，结果又恢复正常。

我一开始怀疑运行时的 `TIMESTAMPADD` 算错了。但显示值没有丢精度，真正出错的是 planner（查询规划器）写进表达式类型的 `Scale`（小数秒位数，也就是 FSP）：运行时值仍有六位微秒，比较规则却把字符串边界按 `scale = 0` 转换。

[PR #34289](https://github.com/matrixorigin/matrixone/pull/34289) 修的是这条类型元数据链路，没有改时间加减算法。

## 一行数据就能看到漏选

原始复现把七条带微秒的时间统一到 UTC，再比较同一个半开窗口：

```sql
utc >= '2024-02-29 23:59:58.250001'
AND utc < '2024-03-01 00:00:00.250009'
```

把直接写字符串边界的谓词称为 plain，把边界显式写成 `DATETIME(6)` 的谓词称为 typed。看窗口内这一行：

```text
派生值 utc                     正确判断   修复前 plain   修复前 typed   修复后两者
2024-03-01 00:00:00.000008     窗口内     0，漏选         1             1
```

下界之前的三行则出现相反方向的问题：plain 都判成 `1`，typed 都判成 `0`，也就是多选。到达窗口上界后，两种谓词都判成 `0`。因此，这不是统一多算或少算几秒，而是微秒边界采用了错误的转换精度。

## Scale 0 怎样进入比较计划

`TIMESTAMPADD` 的 DATETIME/TIMESTAMP overload（同一函数名下的一组类型实现）原来不管输入精度是多少，都返回 `Scale = 0`。`base_binder`（把 SQL 表达式绑定成计划表达式的模块）也只对第三个参数为 `DATE` 的情况补充类型推导。

字符串与时间值比较时，`comparisonTypeCastRule` 按 coercion contract（类型转换约定：决定比较两侧如何补 `CAST`）处理，并参考时间操作数的 scale。表达式明明产出六位微秒，计划类型却写着零，字符串边界便沿用了这个错误的精度。

下面省略无关节点，只保留计划中的类型传播：

```text
修复前：
  Filter: utc >= 下界 AND utc < 上界
    utc: TIMESTAMPADD(...)
      计划类型: DATETIME(0)       ← 实际值却有 6 位微秒
    字符串边界: 按 scale 0 转换

修复后：
  Filter: utc >= 下界 AND utc < 上界
    utc: TIMESTAMPADD(...)
      计划类型: DATETIME(6)       ← 继承输入精度
    字符串边界: 按 scale 6 转换
```

这也解释了为什么 `DATE_FORMAT` 和比较结果会互相矛盾：前者看运行时值，后者还受计划类型影响。

## 修复是继承精度，同时保留特殊单位约定

DATETIME 的第 1、5 个 overload 和 TIMESTAMP 的第 2、6 个 overload，现在直接继承第三个参数的 scale。原有 overload ID、参数列表、返回类型 OID、VARCHAR 输入实现，以及运行时用于显示的标记都保持不变，避免修类型时破坏函数解析兼容性。

binder 再按单位处理特殊情况：

- `MINUTE`、`HOUR`、`SECOND` 等整秒或日历单位保留输入精度；
- `MICROSECOND`，以及绑定阶段无法确定的动态、未知或 `NULL` 单位，保守使用 scale 6；
- `DATE` 加日历单位仍返回 `DATE`，`DATE` 加整数时间单位仍返回 `DATETIME(0)`。

真正低精度的 `DATETIME(0)` 与六位字符串边界之间的跨精度比较，仍遵循已有的全局 coercion contract。这次没有顺带改变那套规则。

## 验证同时看结果和旧表达式兼容性

- 基线 `80c6e35897` 上，七行 plain flags 为 `1,1,1,1,1,0,0`，typed flags 为 `0,0,0,1,1,1,0`；修复后两种形式都为 `0,0,0,1,1,1,0`，过滤得到 `9007199254740995`、`9007199254740996`、`9007199254740997`。新建视图和基于视图的 CTAS 也保留了 `DATETIME(6)` / `TIMESTAMP(6)` 元数据。
- 把基线序列化过的 `TIMESTAMPADD` generated-column expression（生成列表达式）放到候选版本上解码并执行，旧表达式仍能正常运行。这项重放直接覆盖了返回类型元数据变更的兼容性边界。

本 PR 合入 `4.2-dev`；`main` 已通过 [PR #27522](https://github.com/matrixorigin/matrixone/pull/27522) 处理同一 scale 约定。

原始复现见 [issue #34141](https://github.com/matrixorigin/matrixone/issues/34141)。

## 这次留下的检查项

- 时间值显示精度正确时，仍要分别检查计划类型、比较、显式转换、视图和 CTAS 的小数秒位数。
- 窗口用例要覆盖下界前、下界等于、上界前和上界等于，才能同时发现多选与漏选。
- 修改 overload 返回类型时保留 overload ID 和参数列表，并用旧的序列化表达式重放，不能只验证新写入的表达式。
