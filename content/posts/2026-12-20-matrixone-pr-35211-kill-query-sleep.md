---
title: "KILL QUERY 后为什么 SLEEP 要返回 1：PR #35211 的取消所有权复盘"
date: 2026-12-20
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "KILL QUERY", "SLEEP", "MySQL Protocol"]
description: "PR #35211 区分 standalone SLEEP 的唤醒与普通查询取消，使 KILL QUERY 分别得到标量 1 和 1317/70100，并补齐变量、CAST、位运算及 admission 阶段边界。"
---

[Issue #34372](https://github.com/matrixorigin/matrixone/issues/34372) 需要两个会话才能复现。会话 A 先取得 `CONNECTION_ID()` 并异步执行：

```sql
SELECT SLEEP(5);
```

会话 B 随后执行 `KILL QUERY <A 的 connection_id>`。MySQL 8.0.46 中，A 得到一行标量 `1`，errno 为 0；当时的 MatrixOne main 返回 `1317/70100`，4.2-dev 更返回 generic `1105/HY000`，两者都把一个应正常结束的 standalone SLEEP 变成错误。

但同样是 KILL QUERY，带表扫描或谓词的查询仍应失败：

```sql
SELECT 1 FROM t WHERE SLEEP(5) = 0;
-- 期望 1317 / SQLSTATE 70100，连接之后仍可使用
```

[PR #35211](https://github.com/matrixorigin/matrixone/pull/35211) 在 `4.2-dev` 同时处理这两个表面相反的结果。核心不是给 SLEEP 特判一个错误码，而是明确：何时只唤醒函数等待，何时必须取消整个 request context。

## 先严格识别 standalone，不能看到 SLEEP 就改语义

最终新增的 `isStandaloneSleep` 只接受单个 SELECT expression 中的一个 SLEEP 调用，允许外层括号。WITH、LIMIT、ORDER BY、实际 FROM、WHERE、GROUP BY、HAVING、DISTINCT、多个 select items 与锁选项都会退出这条路径。

SLEEP 参数本身也不能只接受数字字面量。最终 `isStandaloneSleepDuration` 递归接受：

- numeric literal、prepared parameter、纯变量读取和 CAST；
- 一元 `+`、`-`、`~`；
- 全部十一种 numeric binary operators，覆盖算术与位运算，其中包括 `|`、`&`、`^`、`<<`、`>>`。

变量赋值表达式、嵌套 SLEEP，以及 `SELECT SLEEP(5) + 0` 这种外层 compound expression 都不符合 standalone。前者可能改变求值语义，后两者仍要让整个查询走取消路径。

直接文本在执行前 arm，resolved prepared `EXECUTE` 则在 result-row 路径补 arm；如果编译或 admission 阶段尚未进入函数等待，也仍然保留普通 request cancellation。

## 唤醒通道与请求取消是两个不同的所有权

standalone 语句通过 `Routine.armSleep` 在 `SessionInfo` 上暂挂 `BeginSleep`。真正进入 `sleepSeconds` 等待时，函数才调用它注册一个 buffered wake channel，并在退出时注销。

`Routine.killQuery` 读取这个 waiter：存在时只向 channel 发送唤醒，不调用 `cancelRequestFunc`；不存在时才按原逻辑取消 request。这样取消所有权落在最了解当前阶段的函数与 routine 之间，而不是由协议层猜测“这个错误要不要忽略”。

等待函数现在同时监听 timer、wake 和 `proc.Ctx.Done()`：

```text
timer 到期       → SLEEP 返回 0，无错误
wake-only KILL   → SLEEP 返回 1，request context 未被取消
request 已取消   → 返回 proc.Ctx.Err()
```

注销 waiter 后还会检查一次 buffered wake，处理 KILL 与 timer 同时到达的竞争。request/connection cancellation 不会被转换成正常标量，admission 阶段尚未注册 waiter 的 KILL 也继续返回 context error。

等待实现还按最长一小时分片计时，避免把超大秒数直接乘进 `time.Duration` 后溢出，并显式拒绝 NaN。大时长测试验证它不会因整数回绕提前返回，只能由后续取消结束。

## 普通取消还要统一公开错误身份

与 #34372 相连的 [issue #29693](https://github.com/matrixorigin/matrixone/issues/29693) 关注的是另一个问题：查询已被取消，客户端却收到 `1105/HY000: context canceled`，而不是 MySQL 的 `1317/70100`。

最终在 `MysqlProtocolImpl.SendResponse` 对 `COM_QUERY` 与 `COM_STMT_EXECUTE` 增加 narrow mapping。只有整棵 error tree 都是纯 `context.Canceled` 时才转换成 `NewQueryInterrupted` 的 errno/SQLSTATE：

- `context.DeadlineExceeded` 不被混入；
- execution/cleanup error 与 cancellation 同时存在时保留原错误身份；
- 原 cancellation wire text 和 `attachAbort` 信息继续保留。

所以 standalone 的标量 1 来自 wake-only 执行路径，普通查询的 1317 来自协议归一化；两者不是同一个“捕获错误后返回成功”的分支。

## 两轮评审都在收紧 duration classifier

第一次 Request Changes 指出，`SELECT SLEEP(CAST(@seconds AS UNSIGNED))` 与 prepared parameter 都只是一个 scalar SLEEP，却因 session variable 被分类器拒绝而返回中断错误。修复加入纯变量读取，同时继续拒绝变量赋值。

第二轮又给出等价 duration：`SLEEP(2 | 3)` 与 `SLEEP(2 + 1)` 都只调用一次 SLEEP、时长都是 3，初版却只接受加法。最终补齐五个缺失的 binary bitwise operators，并保留 compound outer expression、nested call 和 table predicate 的取消控制组。

最终批准核对了 waiter cleanup、cancellation ownership 和九条 embedded MySQL wire cases 的 Ubuntu race CI 日志，包括 bitwise duration、variable/cast、prepared parameter 与 compound/predicate controls；评审没有独立运行原生 SQL。

## 验证要固定“确实中断到了目标语句”

作者在最终 bitwise 修订回复中报告 frontend focused race `195/195`、embedded wire `20/20`，以及 vet、lint、err-check 通过。PR body 中较早 HEAD 的 25 个 frontend top-level、125 个 subtests 和函数测试计数，应与最终修订证据分开理解。

合并后的 issue QA 在 4.2-dev、PHP 8.4.28 下使用 MySQLi async 与独立 PDO 连接，先通过 SHOW FULL PROCESSLIST 确认目标 connection ID 和 SQL 正在执行，再发送 KILL QUERY。追加的 45 次测试中，裸 SLEEP、括号形式和 WHERE 对照各 15/15 符合预期，每次之后 `SELECT 1` 都成功。

这份 QA 也记录了一次真实计时问题：最初只按时间等待时，六次 WHERE 对照有一次返回普通行；未证明语句仍在执行，就不能把这次 KILL 当成有效中断。随后用 processlist 同步才形成可靠回执。

上述结果仍不能替代 main parity、多 CN 分布式 workload 或所有 PHP driver 的验收。最终评审也明确把批准范围限定为 scoped 4.2-dev fix，而不是 #34372 最初要求的双分支完整关闭证据。

## 这次留下的检查项

- 对 KILL QUERY 分别验证 standalone 唤醒、普通 query 取消、connection 取消和 admission 阶段，不能把 wake channel 与 request context 混为一个信号。
- duration classifier 用等价的 literal、变量、CAST、参数、算术和位运算做正向对照，同时保留 nested/compound/predicate 负向控制。
- 异步取消测试先确认目标 SQL 正在运行，再检查标量结果或 1317/70100、原错误文本和连接复用；超时返回普通行的用例不能计为中断通过。
