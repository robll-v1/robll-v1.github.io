---
title: "同一个 SET 里到底该看见旧值还是新值：PR #35192 的分阶段赋值复盘"
date: 2026-12-20
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Session Variables", "Prepared Statements", "Transaction Semantics"]
description: "PR #35192 修复直接文本多赋值 SET 读取新用户变量的问题，以 staged overlay 延迟发布，并处理 prepared 可见性、TIMESTAMP 时区、混合 GLOBAL/SESSION 顺序和提交失败边界。"
---

[Issue #34587](https://github.com/matrixorigin/matrixone/issues/34587) 的四条 SQL 很适合暴露“每条语句都成功，结果却悄悄错了”的兼容问题：

```sql
SET @a=1,@b=@a+1;
SELECT @a,@b;
SET @a=3,@b=@a+1;
SELECT @a,@b;
```

在同一个新连接上，MySQL 8.0.46 返回 `(1,NULL)`、`(3,2)`，当时的 MatrixOne 4.2-dev 与 main 都返回 `(1,2)`、`(3,4)`。第二条 SET 开始时 `@a` 已经是 1，MySQL 的 `@b` 仍按这个语句前值计算；MatrixOne 却让右侧表达式读到了本条语句刚写入的 3。

PHP 分页变量同样受影响：`SET @page=3,@rn=(@page-1)*@size` 会把页码提前代入，得到 4 而不是基于旧页码的 2。

[PR #35192](https://github.com/matrixorigin/matrixone/pull/35192) 合入 `4.2-dev`。最终方案不是简单地“全部改成从左到右”或“全部读旧值”，而是把协议差异、延迟发布和提交顺序放进同一个 `doSetVar` 流程。

## 关键边界：direct text 与 prepared 的可见性不同

初版为所有多赋值 SET 安装用户变量 overlay，后续 RHS 都先读 staged value。评审用原 issue 指出，这只是把失败回滚做好了，却把直接文本的错误语义固定下来；另一方面，[issue #26685](https://github.com/matrixorigin/matrixone/issues/26685) 所覆盖的 prepared 多赋值本来就要求从左到右可见。

最终代码据此分开：

```text
direct text SET： RHS 读语句开始前的用户变量值和类型
SQL PREPARE / binary prepared SET： RHS 可读前面已验证的用户变量赋值
两种路径：        所有目标都等整条语句验证成功后才发布
```

实现上，多赋值语句先创建 `setVariableOverlay`，其中 session/global 值总是可以暂存；只有 `preparedExpression` 为真时才创建 `staged.user`。直接文本的用户变量 lookup 因 staged.user 为 nil 回落到 session 旧值，prepared 则把每个已验证赋值连同类型写入 overlay。

这解释了为什么不能只保存 scalar value：prepared 的参数类型推导也调用 `resolveUserVariableBinding`，后续 RHS 需要看到前项的 staged type，而不只是一个 Go interface 值。

## staged overlay 让系统变量也参与同一条语句

赋值先按原顺序计算到 `values []setValue`，经过权限检查、类型转换和变量 setter 的 prepare，再统一发布。中间任何表达式或 validation 失败，都不提前改写用户变量、session/global 状态和 runtime side effects。

系统变量与用户变量又有一个差别：后续 RHS 可以读取 staged session/global 值，`SESSION var = DEFAULT` 也会先观察同语句里已暂存的 GLOBAL 值；`SET NAMES` 则暂存 charset 与 collation，而不是逐项提前改 session。

第二个评审反例发生在 typed TIMESTAMP。语句先把 `time_zone` 从 UTC 改为 `+02:00`，再把 TIMESTAMP 表达式读进用户变量时，scalar extraction 仍使用未提交的 session zone，格式化结果就落在旧时区。

最终 `effectiveSetTimeZone` 优先返回 overlay 中的 zone，并传入 vector scalar extraction。修复测试不只使用已经格式化的文本，还覆盖真正的 `types.Timestamp` instant，以及后续赋值失败时旧 zone、旧变量保持不变的控制组。

存储过程的 assignments 也走 staged 流程：后续表达式可在临时内层作用域看到已验证项；如果整条语句失败，handler 仍看到进入语句前的 local/user 状态，而不是半发布结果。

## 第三次评审抓的是“持久化成功后的发布顺序”

混合 SESSION/GLOBAL 赋值还有另一层副作用。`runtime_filter_limit_in` 等变量最终写同一个 runtime key，旧实现按语句顺序应用，最后一项生效；中间版本却先集中发布 GLOBAL，再发布 SESSION，导致 `GLOBAL, SESSION` 与 `SESSION, GLOBAL` 的结果不再符合原顺序。

最终代码先完成必要的持久化，再只在原来的 assignments 循环里调用 `applySetSystemVariableEffects`。两种顺序、两种 runtime-filter 变量、三种协议，以及 late validation 和 commit/persistence failure 都有对应测试。

因此“延迟发布”不是简单拆成 global loop 与 session loop；发布阶段本身也必须保留语句顺序，并使用 setter 实际接受的值，而不是未转换的原始表达式类型。

## autocommit 与 GLOBAL catalog 不能假装是一次分布式提交

`SET autocommit=...` 可能先隐式提交当前事务，混合 GLOBAL 赋值又需要写 catalog。最终实现先规划第一次 autocommit transition，用一次 session commit 配合 `persistGlobalSysVars`；session commit 失败时回滚已暂存的 catalog writes。

对于多语句事务里尚未进入隐式提交阶段的 SET validation failure，rollback 分支也避免顺手回滚整个已有事务。`transaction_read_only` 的 next-statement mode、time_zone plan-cache invalidation 等既有副作用则保留到 apply 阶段。

最终评审明确留下的边界是：session transaction 与 catalog transaction 仍是两个提交点，这里提供协调与失败补偿，不提供跨两者的分布式原子性。文章不能把“staged”写成任何崩溃窗口下都原子。

## 验证与未覆盖范围要按修订和协议拆开

作者 PR body 报告过 frontend focused race 350 passes、embed 63 passes，以及 pre-rebase 两个包更完整的 race 运行；这些不是最终 HEAD 上重新执行的全量结果。最后一个混合作用域修订的作者回复另报告 focused suite `160/160`，并明确覆盖三种协议与失败注入。

最终批准评审核对了最终源码与 Exact Required CI，并运行独立的 88-case offline ordering model；没有独立运行原生数据库。offline model 能检查赋值顺序，不能替代事务、wire protocol 或故障注入实测。

合并后的 issue QA 在 4.2-dev、双 CN、PHP 8.4.28 下用 PDO 与 MySQLi 验证原例得到 `(1,NULL)`、`(3,2)`，分页变量也读取语句前值；两个 CN 各三轮共 6/6。这是后续独立验收，且只覆盖 4.2-dev，不能据此宣称 main parity 已验证。

同一 QA 还观察到 `SET @a=9` 后执行 `SET @a=5,@b=badcol` 未报错且 `@a=5`。测试者没有把裸标识符行为当作已确认缺陷，而是明确说明缺少独立基准，不能用它判断失败回滚；真正可靠的 rollback oracle 应使用已定义会失败的 conversion、validation 或注入的 commit failure。

## 这次留下的检查项

- 多赋值 SET 要分别固定 direct text、SQL PREPARE、binary prepare 与存储过程的 RHS 值和类型可见性，不能用一种顺序覆盖所有协议。
- 将计算、validation、持久化和 side-effect publication 分阶段，并用原赋值顺序发布；失败用例必须同时检查用户变量、session/global、catalog、runtime 与已有事务。
- 涉及时区、autocommit 或混合作用域时，使用 typed value 和真实失败点验证；两个持久化提交点的补偿逻辑不能被描述成分布式原子提交。
