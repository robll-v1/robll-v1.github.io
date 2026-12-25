---
title: "SET TRANSACTION 返回成功，为什么下一个事务仍用旧快照：PR #36037 复盘"
date: 2026-12-25
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Transaction Isolation", "SET TRANSACTION", "CN Migration"]
description: "PR #36037 贯通 SET TRANSACTION 的会话状态、一次性 NEXT 作用域与 TxnMeta 快照，并在评审后阻止混合访问模式时静默接受不支持的隔离级别。"
---

[issue #26648](https://github.com/matrixorigin/matrixone/issues/26648) 给出的 JDBC/ODBC 复现不是显式报错，而是更危险的静默无操作：

```sql
SET transaction_isolation = 'REPEATABLE-READ';
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
SELECT @@transaction_isolation;
-- 旧结果仍是 REPEATABLE-READ，语句却返回成功
```

直接 `SET transaction_isolation='READ-COMMITTED'` 却能改变变量。后续报告还出现变量显示 REPEATABLE READ、同一事务两次读却看到新提交值的错位，说明只修变量回显并不够。

[PR #36037](https://github.com/matrixorigin/matrixone/pull/36037) 回移并补齐 `4.2-dev` 的作用域和快照语义：客户端设置的级别必须进入下一个事务的 `TxnMeta`，而不只是停留在 session map。

## 根因是三份状态没有成为一条链

标准 `SET [SESSION|GLOBAL] TRANSACTION`、不带作用域的一次性 `SET TRANSACTION`、`@@transaction_isolation` / `@@tx_isolation` 各有入口；旧逻辑又分别处理 access mode、系统变量和事务创建。变量、pending NEXT 值与实际事务 snapshot 因而不一致。

一次性设置还容易被中间 `SELECT`、session workspace 或 `COMMIT AND CHAIN` 提前消费；CN 迁移若只搬运一个字符串，也会把“用户显式覆盖”和“继承全局默认”混为一谈。

## 最终机制从 SET 一直落到事务创建

`setTransactionCharacteristics` 统一遍历 isolation 与 access mode。无作用域的 NEXT 设置只保留下一事务，在活动事务中返回 MySQL `1568/25001`；SESSION/GLOBAL 更新后续事务默认值，GLOBAL 无条件经过角色权限检查。别名先规范化，失败时不能先发布另一半状态。

这也意味着 NEXT 不能靠紧接着读取 session 变量来验收：

```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
SELECT @@transaction_isolation;  -- 仍显示 session 默认，不代表 pending 丢失
START TRANSACTION;               -- 这一次事务才消费 RC
```

中间的标量查询可以经过 session workspace，但不能把一次性特征吃掉；真正的快照检查必须发生在事务启动之后。

创建事务时，显式 READ COMMITTED 通过 `WithTxnIsolation(RC)` 进入 operator；REPEATABLE READ 使用 `WithRepeatableReads()`，在 RC 集群保留 current-read lock retry，在 SI 集群保留 SI。`AND CHAIN` 同时继承 read-only 与 snapshot，而不是只继承读写模式。

pending isolation 与 pending access mode 一起经过临时 workspace，只有真正消费事务特征的 plan 才清除。新会话读取持久化 global isolation，并同步旧 `tx_isolation` catalog 名；迁移快照分别保存 explicit 与 implicit 值，使显式覆盖优先、隐式会话不被目标 CN 的新全局值悄悄改写。

## 最后一轮评审：混合列表仍会吞掉不支持的级别

初版只在特征列表长度恰好为 1 时拒绝 unsupported isolation。因此在 READ COMMITTED 会话中：

```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE, READ ONLY;
START TRANSACTION;
```

仍会成功，只是启动成 READ COMMITTED + READ ONLY；去掉 `READ ONLY` 才会报错。也就是隔离级别继续静默失配，还部分发布了访问模式。

最终代码独立计算 `isolationClauses`，在发布 pending、session 或 global 状态之前拒绝单个不支持的 isolation；支持顺序反转和重复 access mode 控制，并保留旧的多 isolation 列表兼容分支。`REPEATABLE READ, READ ONLY` 的合法组合仍可使用。

批准评审用离线 transition model 比较了旧版部分发布与新版拒绝，没有独立运行 native SQL。作者补充的回归则检查 `20105/HY000`、失败后 pending/session/global 均不变，以及合法混合与旧重复 isolation 控制。

## 验证不能停在 SELECT 变量回显

PR body 报告作者在 exact head 上完成 frontend、embed、moerr race 与非 race SQL 回归，合计 **1,329** 次通过，覆盖首语句快照、FOR UPDATE/UPDATE 锁重试、NEXT、GLOBAL 继承、迁移和 AND CHAIN。评审修复后作者另报 105 次 frontend 与 200 次 embed focused race、120 次非 race 回归，属于另一轮作者证据。

批准评审记录对应 Required CI 通过，独立部分仅是源码和离线状态控制。issue 里 main 上较早 #26665 的独立 QA 曾在 Proxy 与两个 CN 各跑 19/19，但它既不是本次 `4.2-dev` 最终 head，也没有执行真实 JDBC/ODBC 驱动，不能代替本 PR 的独立验收。

## 这次留下的检查项

- 隔离级别测试同时读取 session 变量、检查 TxnMeta，并用双会话首读/重读与锁重试验证实际快照，不能只断言 SET 返回成功。
- NEXT、SESSION、GLOBAL、活动事务 1568、权限失败和混合 characteristics 都要检查原子发布；合法 READ ONLY 组合与旧重复列表保留控制。
- AND CHAIN、标量 workspace、global catalog 别名和显式/隐式 CN 迁移分别留回归；作者测试、离线模型、CI 与独立多 CN/驱动 QA 不混记。
