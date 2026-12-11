---
title: "DATETIME(6) 的值还在，比较时微秒却丢了：PR #34289 复盘"
date: 2026-12-11
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Query Planner", "Datetime", "Correctness"]
description: "TIMESTAMPADD 的运行时值保留微秒，planner 却把结果标成 scale 0，导致字符串时间边界按整秒转换。PR #34289 恢复精度继承，并保留 DATE 与未知单位的类型契约。"
---

同一个 `TIMESTAMPADD(MINUTE, ...)` 派生列，`DATE_FORMAT` 明明显示了六位微秒，使用字符串时间边界的谓词却像按整秒比较；把同样的边界显式 cast 成 `DATETIME(6)`，结果又正常了。

我一开始以为问题出在运行时的 `TIMESTAMPADD` 计算。但显示值没有丢精度，真正出错的是 planner 给表达式标注的 `Scale`：运行时值仍是 `DATETIME(6)`，比较规则却把字符串边界按 `scale = 0` 转换。

[PR #34289](https://github.com/matrixorigin/matrixone/pull/34289) 修的是这个时间类型元数据链路，而不是修改时间加减算法。

## 一个窗口里同时出现多选和漏选

原始复现把七条带微秒的时间统一到 UTC，再比较同一个半开窗口：

```sql
utc >= '2024-02-29 23:59:58.250001'
AND utc < '2024-03-01 00:00:00.250009'
```

字符串边界的 plain predicate 与显式 `DATETIME(6)` 边界的 typed predicate 出现明显分歧：

- 窗口开始前的三行，plain 判成 1，typed 判成 0；
- 窗口结束前的 `00:00:00.000008`，plain 判成 0，typed 判成 1；
- 到达窗口上界后，两种谓词都判成 0。

这不是单纯“多算了几行”。下界附近会多选，上界附近又会漏选，因为字符串边界被按整秒处理后，微秒参与比较的语义已经变了。

## Scale 0 是从哪里传进比较规则的

`TIMESTAMPADD` 的 DATETIME/TIMESTAMP overload 原来不管输入精度是多少，都返回 `Scale = 0`。`base_binder` 也只对第三个参数为 `DATE` 的情况补充类型推导。

到了字符串和时间值比较时，`comparisonTypeCastRule` 会参考时间操作数的 scale 来转换字符串边界。于是，一个真实拥有六位微秒的表达式，因为 plan type 写着 `scale = 0`，让边界也被当成整秒处理。

这解释了一个看似矛盾的现象：计算结果和 `DATE_FORMAT` 都正常，只有比较结果错误。问题发生在表达式类型向其他规则传播的过程中。

## 修复先恢复 overload 的精度继承

DATETIME overload 1、5 和 TIMESTAMP overload 2、6 现在直接继承第三个参数的 scale：

```go
scale := parameters[2].Scale
return types.New(types.T_datetime, scale, scale)
```

`TIMESTAMP` 分支使用同样的继承方式。原有 overload ID、参数列表、返回 OID、VARCHAR 输入 overload 和 runtime display marker 都保持不变，避免修类型时破坏函数解析兼容性。

binder 再按单位处理特殊情况：

- `MINUTE`、`HOUR`、`SECOND` 等整秒或日历单位保留 overload 传来的输入精度；
- `MICROSECOND`，以及 bind 阶段无法确定的 dynamic、unknown 或 NULL unit，保守使用 scale 6；
- `DATE + calendar unit` 仍返回 `DATE`，`DATE + integral time unit` 保持 `DATETIME(0)`。

真正低精度的 `DATETIME(0)` 与六位字符串边界之间的跨 FSP 比较，仍遵循已有的全局 coercion contract，这次没有顺手改掉。

## 验证同时覆盖结果、元数据和旧表达式

基线 `80c6e35897` 上，七行 plain flags 为 `1,1,1,1,1,0,0`，typed flags 为 `0,0,0,1,1,1,0`。修复后两种形式都返回 `0,0,0,1,1,1,0`，过滤后准确得到：

```text
9007199254740995
9007199254740996
9007199254740997
```

PR 还验证了 fresh view 和 view-backed CTAS 的 `DATETIME(6)` / `TIMESTAMP(6)` 元数据，避免只在当前 SELECT 里算对，落到视图定义后又丢 scale。

BVT 方面，新的用例在 fresh two-CN 环境连续两轮 **73/73** 通过，全部 8 个 `TIMESTAMPADD` 分布式 case 合计 **693/693** 通过。另有一次兼容性检查：把 baseline 序列化过的 `TIMESTAMPADD` generated-column expression 放到候选版本上解码执行，确认旧表达式仍能正常运行。

相关 unit、race、go vet、增量 golangci-lint、gofmt 和 diff check 也记录为通过。

本 PR 合入 `4.2-dev`，merge commit 为 [`d461942`](https://github.com/matrixorigin/matrixone/commit/d461942c9579df4ca11a721ea54e2d5f96144fb6)。`main` 已通过 #27522 处理同一 scale contract。

## 这次留下的检查项

- 时间值显示精度正确，不代表 plan type 正确；比较、cast、视图和 CTAS 都要检查结果 scale。
- 窗口测试要同时覆盖下界前、下界等于、上界前和上界等于，避免只发现多选或漏选中的一种。
- 修改 overload 返回类型时保留 overload ID 和参数列表，并用旧的序列化表达式做重放验证。

原始复现见 [issue #34141](https://github.com/matrixorigin/matrixone/issues/34141)。
