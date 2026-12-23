---
title: "时间列转成秒就丢了微秒：PR #35226 的精度与升级兼容复盘"
date: 2026-12-20
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "UNIX_TIMESTAMP", "FROM_UNIXTIME", "Upgrade Compatibility"]
description: "PR #35226 保留 UNIX_TIMESTAMP 的小数秒并校正 FROM_UNIXTIME 边界，同时通过 overload 与视图标记隔离 v4.2.9 持久化表达式和新语义。"
---

同一个 `2024-02-29 23:59:59.999999`，写成字符串传给 `UNIX_TIMESTAMP` 可以得到 `1709269199.999999`，先存进 `TIMESTAMP(6)` 或 `DATETIME(6)` 列再转换，却只剩 `1709269199`。

再执行 `FROM_UNIXTIME(UNIX_TIMESTAMP(ts))`，微秒已经永久丢失。这是 [issue #26979](https://github.com/matrixorigin/matrixone/issues/26979) 报告的时间精度问题：typed temporal expression 与等价字面量走出了不同结果，亚秒时间序列经过 epoch 往返后被截断。

[PR #35226](https://github.com/matrixorigin/matrixone/pull/35226) 在 `4.2-dev` 上对齐 main 与 MySQL 8.0 的小数秒、边界和文本解析。难点不只是多保留六位数字，还包括已持久化的 VIEW、生成列和函数 overload 不能让升级悄悄改变旧结果。

## 新语义必须有新绑定，旧 catalog 仍要能解释

最终实现重新梳理了 `UNIX_TIMESTAMP`（function ID 196）与 `FROM_UNIXTIME`（197）的 overload：

- `UNIX_TIMESTAMP` 保留 released slots 0..3，slot 4 继续不注册，新语义的 slots 5..7 与 main 对齐；
- `FROM_UNIXTIME` 只保留与 main 对齐的 slots 0..7，不为 `4.2-dev` 另造 8..11 的持久化身份；
- 已保存的 zero-width `DATETIME` 调用仍使用 v4.2.9 的 bounds/scale，新绑定才进入新的精度和边界规则。

VIEW 元数据增加 `fresh_epoch_semantics`。新 VIEW 写入该标记，旧版本 VIEW 没有字段时按 legacy 解释；嵌套 VIEW 和 snapshot restore 也传递同一状态，避免恢复过程把旧表达式重绑成新语义。

生成列同样不能只保存一段 SQL 文本。HASH/KEY repartition 和 `CREATE TABLE LIKE` 重放时保留 v4.2.9 的 `FROM_UNIXTIME(DOUBLE/DECIMAL)` 绑定，显式 `MODIFY` 才明确切换到新语义。这与普通新查询使用新精度并不矛盾，关键是绑定来源必须可区分。

## 小数秒、上下界和严格文本解析是一组语义

对 fresh `UNIX_TIMESTAMP`，时间参数的小数部分不再被整数化，scales 1..5 可以转换到对应精度，`DATETIME` 参数通过新的 `TIMESTAMP` 路径求值，无参数形式使用语句时钟。合法 epoch 上界保留到 `32536771199.999999`，超出范围或非法文本返回 0，NULL 与 zero date 则返回 NULL。

文本 epoch 也不能靠“前缀能转成数字”通过。最终解析会检查完整的 signed/exponential token，规范化任意前导零，并在判断精度边界前应用完整指数。这样，非法尾部、溢出指数和看似很小的前导零文本不会绕过同一套范围规则。

`FROM_UNIXTIME` 一侧补齐了对应边界。整数的 DECIMAL64/128/256、scale 0 输入通过内部 `DATETIME(6)` 计算，再投影为规范的 `DATETIME(0)`，避免把无效精度或宽度泄漏到 schema、VIEW、CTAS、`SHOW CREATE`、`LIKE` 和 TRUNCATE 元数据。

带 format 的双参数形式改写为“单参数转换 + `DATE_FORMAT`”。两棵参数子树独立深拷贝，既避免 prepared 参数共享可变 AST，也保证 row-dependent mask 不会被重复求值；最后半秒可以往返，而 `32536771200` 返回 NULL。

## 评审反例：运行时允许 NULL，CTAS 元数据却承诺 NOT NULL

精度与 overload 修正后，评审又抓到一个独立问题：`FROM_UNIXTIME` 对负数或越界 epoch 会返回 SQL NULL，但旧 nullability 推断只看输入是否非空。输入列全部 `NOT NULL` 时，planner 可能把结果也标成非空。

这在普通 SELECT 中不一定暴露，进入 CTAS 就会形成矛盾：

```text
绑定：FROM_UNIXTIME(non_null_input) -> NOT NULL
建表：目标列按 NOT NULL 创建
执行：某个合法输入产生 SQL NULL
写入：目标表拒绝这个本应有效的 NULL
```

行相关的空 `DATE_FORMAT` mask 也有类似边界。最终 `DeduceNotNullable` 不再给这些路径提供错误的非空保证，回归使用非空输入列，同时放入正常值、负数、越界值和空 mask，并区分“合法的空格式化输出”与 SQL NULL。

这个评审发现很重要：时间函数修复并不止于执行器数值正确，planner 对结果的承诺也必须与运行时一致。

## 验证证据覆盖精度，也覆盖旧版本定义

作者在精确候选版本上报告：多个相关包的 focused `-race -count=5` 共 680 个 test/subtest 通过；完整 `pkg/sql/plan/function` race 运行共 5,274 个通过，包括 8 个 ONNX 用例；单 CN embedded MySQL race 重跑覆盖 wire header、语句结果与重复运行后的清理。

作者还用 v4.2.9 生成 legacy VIEW 与 HASH/KEY 生成列定义，再由候选版本读取并重放，检查旧 epoch 值和 fresh 对照。上述数字及 stopped-upgrade 运行均是作者报告，不是最终评审独立复跑。

最终批准评审确认前一轮 CTAS nullability blocker 已修复，Exact Required CI 通过，timestamp BVT 为 79/79；评审另用独立算术模型跨时区偏移核对 epoch 边界，但没有独立启动 MatrixOne 或执行升级。因此，这篇文章把源码审查、算术模型、作者实测和 CI 分开保留。

## 这次留下的检查项

- 时间转换同时验证 typed column、表达式和字符串字面量，检查小数秒、负数、上界、zero date、NULL 与时区，而不是只测中午的整秒值。
- 修改函数执行语义时固定跨分支 overload 身份，并为旧 VIEW、生成列、restore 和显式重定义分别保留新旧语义证据。
- 对可能返回 NULL 的函数同步修正 nullability；CTAS 回归必须使用非空输入列，才能暴露执行结果与目标表元数据之间的矛盾。
