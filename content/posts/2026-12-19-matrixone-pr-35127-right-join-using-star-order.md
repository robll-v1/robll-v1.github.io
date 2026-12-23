---
title: "RIGHT JOIN 的值没算错，为什么 SELECT * 的列序还是错了：PR #35127 复盘"
date: 2026-12-19
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Planner", "RIGHT JOIN", "Upgrade Compatibility"]
description: "PR #35127 修正 RIGHT JOIN USING 与 NATURAL RIGHT JOIN 的星号展开顺序，并通过视图元数据标记避免升级后旧别名按新列序错位。"
---

同一个 `RIGHT JOIN ... USING`，连接键和每列的值都正确，`SELECT *` 仍可能给客户返回另一种结果。原始 issue #28258 给出的对照是：

```sql
SELECT * FROM l RIGHT JOIN r USING (id) ORDER BY id;
```

```text
MatrixOne：id, lv, lonly, rv, ronly
MySQL：    id, rv, ronly, lv, lonly
```

右表独有的行也一样：MatrixOne 把两个 `NULL` 放在中间，MySQL 把它们放在末尾。这个差异不只影响直接查询，还会进入 VIEW、CTAS 的持久化列定义和 PREPARE 的结果元数据；按位置取值的客户端看到的就不再只是“显示顺序不同”。

[PR #35127](https://github.com/matrixorigin/matrixone/pull/35127) 将 main 上的 #28464 backport 到 4.2-dev。真正复杂的地方不是把右子树移到前面，而是修正新查询后，怎样让升级前已经保存的 VIEW 继续返回原来的列值。

## 合并列取对了来源，不代表星号遍历也取对了顺序

原来的绑定逻辑其实已经从右绑定中取得 RIGHT JOIN 的合并列值，问题发生在后续的非公共列展开：`doUnfoldStar` 无条件先遍历 `root.left`，再遍历 `root.right`。

因此，绑定树与输出顺序分别是：

```text
改前：USING 合并列 → left 非公共列 → right 非公共列
改后：USING 合并列 → right 非公共列 → left 非公共列
```

最终代码只在显式 `RIGHT JOIN ... USING` 和 `NATURAL RIGHT JOIN` 上设置 `rightJoinUsingStar`，由 `starChildren` 决定遍历方向。多个公共列也不能机械照抄 `USING` 子句：对保留右侧的 RIGHT JOIN，`orderJoinUsingColumns` 会按右操作数中的星号展开顺序排列合并列。

作用范围必须保持狭窄：

```text
l RIGHT JOIN r USING (a, b)   → 合并列按右操作数顺序，再右列、左列
l NATURAL RIGHT JOIN r        → 同上
l LEFT JOIN r USING (b, a)    → 仍保留声明的 b、a 顺序
l INNER JOIN r USING (b, a)   → 仍保留声明的 b、a 顺序
l RIGHT JOIN r ON ...         → 仍是左列、右列，不启用该标记
```

这里改的是 SQL 表面的绑定与结果列顺序，不是运行时 JOIN 算法。

## 评审反例：旧 VIEW 会把右表值装进左表别名

初版修复直接改变了所有重绑。评审指出，v4.2.9 的 VIEW 同时保存原始 SQL 和按旧顺序生成的列元数据；再次绑定 SQL 后，显式别名会按 ordinal 重新应用。

假设旧定义为：

```sql
CREATE VIEW v (id, left_value, right_value) AS
SELECT * FROM l RIGHT JOIN r USING (id);
```

旧绑定中的 `left_value`、`right_value` 分别来自 `l`、`r`。如果升级后直接采用新顺序，第二个输出位置却变成 `r.right_value`，再按位置套上 `left_value`，就会出现：

```text
错误重绑：left_value  ← r.right_value
          right_value ← l.left_value
```

列数和类型都没变，普通 schema 检查还发现不了；只有使用不同的同类型值，并包含一行只有右表匹配的数据，才能同时暴露别名错位和 NULL 位置变化。

## 最终方案：元数据缺字段本身就是旧语义

最终修复给 `ViewData` 增加 `right_join_using_star_order`：

- 新查询和新 VIEW 使用修正后的右优先顺序，新 VIEW 将该字段保存为 `true`；
- v4.2.9 已保存的 `ViewData` 没有该字段，反序列化后的 `false` 被解释为 legacy，继续按旧的左优先顺序绑定；
- 显式 `ALTER VIEW` 或 `CREATE OR REPLACE VIEW` 会生成新定义，写入新标记，完成明确迁移，而不是在读取旧 VIEW 时偷偷换语义；
- snapshot/PITR、database clone 的 VIEW restore 将同一 legacy 状态传入 binder，避免恢复过程改变列与值的对应关系。

绑定旧 VIEW 时，`QueryBuilder` 保存并恢复自己的 legacy 状态。这个作用域隔离很重要：旧 VIEW 内部保持旧顺序，不应让外层新写的 `RIGHT JOIN USING` 也退回旧行为。

planner 回归因此不只比较 `Headings`，还沿投影表达式追踪到 `l.left_value` 和 `r.right_value` 的真实来源；旧 VIEW、新 VIEW、恢复定义和外层新 JOIN 分别检查。

## 最关键验证来自真实旧版本数据目录

作者在 PR 评论中报告了一次 stopped upgrade：先用固定的 v4.2.9 二进制 `6c05e42f9f` 创建旧 VIEW 和数据，再用候选版本 `e0fafcc933` 打开同一已停止的数据目录，最后重启候选版本。

旧 VIEW 的两行结果保持为：

```text
(id, left_value, right_value)
(1, 10, 20)
(2, NULL, 200)
```

同一候选版本上的新查询、新 VIEW 和显式迁移后的 VIEW 则返回：

```text
(id, right_value, left_value)
(1, 20, 10)
(2, 200, NULL)
```

重启后，两种语义仍各自保持；外层新 JOIN 和 clone 路径也有对应回归。PR body 另记录了作者运行的 planner `-race` 测试。

最终批准评审独立核对了固定版本源码、后续修订与上述证据，确认旧别名、右独有 NULL 行、新顺序、ALTER 和 restart 均被覆盖；评审明确说明没有独立运行这次原生升级。因此，旧版本数据目录验证应归为作者证据，不能写成评审或本文再次实测。

原始复现见 [issue #28258](https://github.com/matrixorigin/matrixone/issues/28258)。

## 这次留下的检查项

- 比较 JOIN 兼容性时，同时检查结果值、结果元数据和 positional consumer；合并列来源正确不能证明星号展开顺序正确。
- 修改已持久化 SQL 的重绑规则前，用同类型不同值和 unmatched row 验证旧 VIEW，不能只看列数、类型和 `Headings`。
- 新旧语义需要显式版本标记和作用域隔离，并沿普通查询、VIEW、restore、clone 与显式迁移分别验证；旧定义默认保持，新定义默认新语义。
