---
title: "递归上限没有错，为什么 PHP 收到的 errno 不对：PR #35586 复盘"
date: 2026-12-22
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "MySQL Protocol", "Recursive CTE", "Error Compatibility"]
description: "PR #35586 将递归 CTE 超限错误的 MySQL wire errno 从内部 20819 修正为 3636，同时保留内部错误码、递归计数和连接复用语义。"
---

`WITH RECURSIVE` 超限后，SQLSTATE 已经是 `HY000`，错误文本也明确说递归层数越界，PHP/ORM 仍可能进入错误的异常分支。原因是它们读取的 MySQL errno 不是标准的 `3636`，而是 MatrixOne 内部的 `20819`。

[issue #34459](https://github.com/matrixorigin/matrixone/issues/34459) 用 PHP 8.4.28/mysqlnd 给出复现：

```sql
SET SESSION cte_max_recursion_depth = 5;
WITH RECURSIVE levels(n) AS (
  SELECT 1
  UNION ALL
  SELECT n + 1 FROM levels WHERE n < 8
)
SELECT MAX(n) FROM levels;
```

MySQL 8.0.46 返回 `3636/HY000`；当时的 `4.2-dev` 和 main 都返回 `20819/HY000`。所以问题不在 CTE 是否及时终止，而在内部错误向 MySQL 协议转换时暴露了 vendor code。

[PR #35586](https://github.com/matrixorigin/matrixone/pull/35586) 把 main 上 #34533 的修复 backport 到 `4.2-dev`，最终只改三个文件，没有重写递归执行器。

## 根因是一张映射表把内部编号当成了 wire errno

最终 diff 中真正的生产代码改动只有一行：`errorMsgRefer` 原来把 `ErrCheckRecursiveLevel` 的 MySQL code 也设成 `ErrCheckRecursiveLevel`，因此内部编号 `20819` 原样进入错误包。

修复后该条目使用 `ER_CTE_MAX_RECURSION_DEPTH`，即 MySQL errno `3636`。SQLSTATE 仍为 `HY000`，错误消息仍为 `recursive level out of range`，`err.ErrorCode()` 也仍返回内部 `ErrCheckRecursiveLevel`。

这个区分很重要：日志和内部控制流继续识别 MatrixOne 错误身份，只有客户端可见的 `MySQLCode()` 改号。它没有顺手调整递归深度定义，也没有改变其他 moerr 的映射。

## 测试必须穿过真实前端，而不是只比较常量

`error_test.go` 分别断言内部 code、MySQL code 和 SQLSTATE，防止有人用“把内部 code 也改成 3636”的方式让表面测试通过。

嵌入集群回归则通过 Go MySQL driver 连接真实前端，覆盖以下顺序：

- 保存原 session 的 `cte_max_recursion_depth`，测试结束恢复；
- 把深度设为 2，先执行限内递归并确认 `MAX(n)=2`；
- 再执行更深的递归，用 `errors.As` 取得带类型的 `mysql.MySQLError`，断言 `Number=3636`、SQLSTATE=`HY000`；
- 在同一个连接上执行 `SELECT 1`，确认错误没有破坏 session。

测试注释特别说明 `4.2-dev` 会把最后一次空迭代计入递归上限，所以限内用例按这个分支的计数方式设置，而不是照抄 main 的边界数字。

## 评审批准的是映射不变量，不是 PHP 实测

作者在 PR body 报告 exact HEAD `0ba143626d` 上运行两个相关包的 `-race -count=5`，记录 315 个 pass event、0 failure/skip/race，并做了 vet、lint 和错误码冲突检查。这些属于作者运行证据。

批准评审核对了后续 `32a6ff2ecb` 与目标分支，确认只有对外 errno 改变，并独立做了离线 packet encode/decode 和六个边界模型。评审明确没有独立运行 MatrixOne、Proxy 或 PHP，因此不能把批准写成一次 PHP 复跑。

合并后的 issue 评论才补上 QA 证据：QA 报告在 main 与 `4.2-dev` 的完整提交源码构建上，用 PHP 8.4.28 的 MySQLi 和 PDO 验证限内、超限、同连接恢复及 session 值恢复；本地双驱动共 12/12，并接入 MOTR 工作流。那也是 QA 的报告，不是本文重新执行的结果。

## 为什么原有 CTE 回归一直能 pass

作者的全仓 sweep 找到四个既有 BVT 递归用例，它们只断言错误消息，不断言 errno；所以文本仍是 `recursive level out of range` 时，旧回归无法区分 20819 与 3636。新增 wire 测试补的正是这个观察点。

同一 sweep 还确认没有遗留要求 20819 的 Go/BVT 断言，并核对 v4.2.9、`4.2-dev`、main 的内部 ID 与 MySQL 映射没有冲突。这些静态检查降低跨分支改号风险，但不能替代驱动读取错误包。

QA 记录的可观察结果也更具体：限内递归最大值为 5，报错前后连接 ID 不变，`SELECT 1` 继续成功，最后 session 深度恢复为 1000。这些结果属于合并后的 QA 验收范围。

## 仍未被这项修复覆盖的边界

这次修复不承诺 main 与 `4.2-dev` 的终止空迭代计数已经统一，也不推导其他 CTE 错误或 Proxy 行为。它证明的是指定递归上限错误在 MySQL 协议上的身份，以及报错后的基本连接复用。

对调用方而言，迁移代码仍不应只匹配英文错误文本；但修复后可以按 MySQL 的 `3636/HY000` 处理这一类超限，而不必识别 MatrixOne 私有编号。

## 这次留下的检查项

- 错误兼容测试同时断言内部 code、wire errno、SQLSTATE 和消息，避免用改写内部身份来换取表面兼容。
- 递归边界用例固定分支的迭代计数语义，并在报错后复用同一连接、恢复 session 设置。
- 区分作者测试、评审离线检查和 QA 双分支客户端验收；协议映射修复不能替代目标驱动与部署路径的实测。
