---
title: "日期值已经算对，为什么客户端仍收到错误诊断：PR #36031 复盘"
date: 2026-12-25
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "STR_TO_DATE", "MySQL Warnings", "短路求值"]
description: "PR #36031 为 STR_TO_DATE 补齐 MySQL 1411/1292 行级诊断，同时修正常量折叠、zonemap、AND/OR 求值顺序，并在评审后消除普通表达式的宽 VARCHAR 复制。"
---

[issue #30213](https://github.com/matrixorigin/matrixone/issues/30213) 的复现很隐蔽：返回值已经和 MySQL 一致，诊断却消失。

```sql
SET SESSION sql_mode = '';
SELECT STR_TO_DATE('2024-02-30', '%Y-%m-%d');
SHOW WARNINGS;
SELECT STR_TO_DATE('2024-01-02xyz', '%Y-%m-%d');
SHOW WARNINGS;
```

旧 MatrixOne 对第一式返回 `NULL`、第二式返回 `2024-01-02`，但没有 warning；MySQL 8.0 分别给出 `1411 Incorrect datetime value` 和 `1292 Truncated incorrect date value`。issue 还补充了七位 `%f`：结果截到六位微秒，旧实现仍漏报 1292。

[PR #36031](https://github.com/matrixorigin/matrixone/pull/36031) 将诊断带回 `4.2-dev`。难点不是多调用一次 `AddWarning`，而是让每一行只在真正执行到该函数时报告一次。

## 根因在解析返回值之外

旧解析器只返回成功布尔值。格式已经耗尽、输入仍有尾随字符时，它直接把这当成成功；非法日历值则变成 `NULL`，两条路径都没有把“invalid”与“truncated”传到语句诊断区。

即使直接补上 warning，优化器仍可能提前折叠表达式、用 zonemap 探测、复制索引残余条件，或对 AND/OR 全量求值。这样会产生执行前 warning、重复 warning，以及本应被 `FALSE AND ...` 或 `TRUE OR ...` 跳过的 warning。

## 最终机制把值、截断和行选择一起传递

解析核心改为返回 `(success, truncated)`。非法 DATE/TIME/DATETIME 保留 `NULL` 结果并发出 1411；合法前缀带尾随内容时保留原值并发出 1292；NULL 输入保持静默。诊断回显最多取 128 字节，并按 UTF-8 前缀截断，避免长输入撑大消息或切出非法字符序列。

三个 STR_TO_DATE overload 被标记为 `rowScopedDiagnostics`。这个标记沿表达式 executor 子树传播，常量折叠先用无副作用 probe 试探，出现 warning 就保留表达式到真正执行；runtime-constant、zonemap 和外部扫描准入也不再把这些调用当成可随意提前求值的纯函数。

AND/OR 最终按行维护 remaining mask：AND 遇到确定的 FALSE、OR 遇到确定的 TRUE 才关闭后续分支，NULL 仍遵守 SQL 三值逻辑。planner 同时保留原始 WHERE 合取顺序，并避免 warning-bearing residual predicate 在索引扫描或子查询展开后重复执行。

可以用下面的表达式理解观察点，而不是把整批行当成一个布尔值：

```sql
SELECT v FROM t
WHERE keep_row AND STR_TO_DATE(bad_value, '%Y-%m-%d') IS NULL;
SELECT v FROM t
WHERE keep_row OR STR_TO_DATE(bad_value, '%Y-%m-%d') IS NOT NULL;
```

第一式中 `keep_row=false` 的行不应执行右侧解析，第二式中 `keep_row=true` 的行同理；其他行仍须按实际解析结果产生诊断。验证对象因此是每行选择掩码，而不只是整个查询最终的 warning 总数。

## 评审拦住的不是正确性，而是普通查询的复制放大

初版让所有 AND/OR 都进入新的 logical evaluator。一旦出现部分行短路，`evalSelectedRows` 会 gather 输入、scatter 输出；评审给出的例子是 8,192 个 1 KiB VARCHAR，仅一个 `enabled=false`，为了跳过剩余 `LENGTH(payload)` 的一次求值，却临时复制 **8,387,584 字节**。

这份阻塞意见来自源码和离线控制，不是实测延迟结论。最终修订在 executor 构建时自底向上计算诊断标记，只有后续操作数含行级诊断的 AND/OR 才启用 `shortCircuitLogical`；调用方 branch mask 与诊断 mask 分离，全 TRUE 的继承 mask 归一为 `nil`，普通操作数继续直接读取原 vector。

批准评审用离线控制确认该例的临时 payload copy 消失，并检查嵌套 AND/OR 与部分 IF mask；它没有独立运行 MatrixOne，也没有给出性能提升百分比。

## 验证数字属于不同执行者与修订

PR body 汇总作者报告：七个相关包 focused `-race -count=5` 共 1,895 次通过，六个核心包 full-package race 共 15,870 次通过，另有 embedded SQL wire 和旧 `ALTER COPY` 生成列兼容测试。评审后作者又单独报告 955 次 focused race、274 次完整 colexec race、81 次 embedded warning 测试，以及宽 VARCHAR 零复制控制；两组数字不能拼成同一轮最终测试。

批准评审核对了修订源码和离线控制，并记录对应 Required CI 通过，但明确没有 native SQL 实跑。issue 中较早的独立 QA 验收的是 main 上 #30373，不是这次 `4.2-dev` 回移及其性能修订，不能转记为本 PR 的独立验收。未找到最终 head 的独立 PHP/PDO 或真实集群 QA。

## 这次留下的检查项

- STR_TO_DATE 分别断言非法值、合法前缀尾随字符、七位微秒、NULL 和多行输入的结果、warning 代码与数量，并检查 prepared 重执行不继承陈旧诊断。
- 用 FALSE/TRUE/NULL 组合验证 AND/OR 跳过和求值次数，同时覆盖常量折叠、zonemap、索引残余条件与子查询展开，防止诊断提前或重复。
- 性能回归同时设置普通宽 VARCHAR 与部分选择控制；作者 race、评审离线复制量分析、Required CI 和独立 native QA 分开留证。
