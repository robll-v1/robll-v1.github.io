---
title: "ALTER CHECK 返回 OK 却仍在拦截 INSERT：PR #35259 的状态持久化复盘"
date: 2026-12-23
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "CHECK Constraint", "DDL", "Catalog"]
description: "PR #35259 让 ALTER CHECK [NOT] ENFORCED 真正持久化并参与 DML，在事务内用已绑定谓词验证存量行，同时修复复合 ALTER 与窄类型自增的连带问题。"
---

一条 DDL 返回成功，下一条违反约束的 INSERT 却仍报 `3819`，比直接报“不支持”更危险：调用方会以为约束已经关闭，并据此安排数据迁移。

[issue #34450](https://github.com/matrixorigin/matrixone/issues/34450) 的复现是：

```sql
CREATE TABLE p8_stock (
  id INT PRIMARY KEY,
  qty INT NOT NULL,
  CONSTRAINT ck_qty CHECK (qty >= 0)
);
INSERT INTO p8_stock VALUES (1, 5);
ALTER TABLE p8_stock ALTER CHECK ck_qty NOT ENFORCED;
INSERT INTO p8_stock VALUES (2, -1);
```

MySQL 8.0 接受最后一行；当时的 MatrixOne `4.2-dev` 和 main 对 ALTER 返回 OK，却继续拒绝它。

[PR #35259](https://github.com/matrixorigin/matrixone/pull/35259) 最终把 parser、catalog、DML、information schema 和重新启用时的存量验证连成一个状态机，而不是只让 SQL 能解析。

## 根因：约束名在 AST 中丢失，planner 又跳过动作

旧 AST 的 `AlterOptionAlterCheck` 没有 `Name` 字段，格式化结果甚至只剩 `alter CHECK enforce`。planner 的 INPLACE 分支又把 `AlterOptionAlterCheck` 与暂不处理的选项一起 `continue`，所以语句可以成功走完，却没有目标约束和可执行动作。

最终 parser 通过 lexer 的 `finishAlterOption` 保存约束名，AST 增加 `Name` 并正确输出 `[NOT] ENFORCED`。planner 按大小写不敏感查找约束，找不到时新增 `ErrCheckConstraintNotFound=20491`，对外映射 MySQL `3821/HY000`。

CREATE TABLE 的 `CHECK (...) NOT ENFORCED` 也不再被拒绝。所有 CHECK 仍保留绑定表达式，另外用 `mo_check_not_enforced` property 记录例外名单；写入 engine 时进入 `SchemaExtra.not_enforced_checks=25`。

旧记录没有这个字段，默认仍是全部 ENFORCED，避免升级后突然放开历史约束。disttae、TAE replay、DeepCopy、CREATE LIKE 和分区重建都同步携带名单，不能只修内存中的 TableDef。

## DML 与 SHOW 必须读取同一份状态

`EnforcedChecks()` 成为写路径的统一入口：普通 INSERT/UPDATE、ON DUPLICATE KEY UPDATE 和 repeated candidate 只生成启用约束的检查，不再直接遍历完整 `Checks` 列表。

`SHOW CREATE TABLE` 给禁用项补回 `NOT ENFORCED`；`information_schema.check_constraints` 与 `table_constraints` 按同一名单输出 `YES/NO`。这样 DDL 后的实际写入、定义回读和迁移工具观察到的状态才一致。

最终代码还有一个与早期 PR body 不同的关键点：单纯 CHECK 状态切换保持 INPLACE，不再由 CHECK 自身强制 COPY。RENAME、COMMENT 等 companion 由统一算法选择执行路径，复合 AUTO_INCREMENT 或其他本身需要重建的选项才会触发 COPY；不能再用“重新启用必然 COPY”概括最终方案。

## 重新启用：在发布状态前验证同一条绑定谓词

对真正的 `NOT ENFORCED → ENFORCED` 转换，executor 在 DDL 锁和当前事务内验证存量行，并在需要时推进 RC snapshot，覆盖拿到锁前已提交的写入。验证失败返回 3819，原例外名单保持不动。

这里不能拿 `OriginSql` 到新上下文重新 parse。评审给出的反例是 `e ENUM('0','1')` 配 `CHECK(e)`：存储绑定按 ENUM ordinal 判断，标签 `'0'` 的 ordinal 为 1；按文本标签重新绑定却可能得到 false，导致合法存量行无法重新启用约束。

最终 `CatalogCheck` 把 catalog 中已绑定的 `check.Check` 和列定义交给内部一致性扫描，保留 ENUM ordinal、SET bitmap 以及 SQL 三值逻辑：UNKNOWN/NULL 与 DML 一样通过 CHECK。

复合 ALTER 先按子句顺序得到一份最终定义，再做验证和发布。无论 `ENFORCED, NOT ENFORCED` 的顺序如何，都不会出现一份定义用于验证、另一份用于 catalog，导致用户刚关闭的 CHECK 又悄悄启用。

COPY 路径则重新插入全部行，由启用约束完成验证；失败时保留原表、原名和原禁用状态。分区表还要同步父表、物理分区和 partition metadata 的重命名。

## 评审如何把一个状态位逼成完整事务语义

第一轮发现强制 COPY 会让空 TINYINT AUTO_INCREMENT 表继承 10,000 个未用预留，合法 ALTER 因目标宽度失败；同时 COPY actions 中的空槽会让 plan marshal 解引用 nil，rename 目的地也没被 deep copy。

第二轮发现复合 CHECK 的启用状态写在 `CopyTableDef`，禁用动作却写在 `oTableDef`，最终可能发布两个 ENABLED；窄类型自增问题在 CHECK+AUTO_INCREMENT 组合下也仍存在。

第三轮在 INPLACE 方案中继续找到 ENUM 重绑定差异，以及另一个顺序问题：TINYINT 已到 127 时，失败 INSERT 会先把 128 持久化，再报宽度错误，之后合法 COPY 又被这个虚高 offset 卡住。

最终窄整数按实际 generated demand 预留，并在持有 allocator 锁时先验证请求范围、后写 store；失败批次重复报告同一个首个越界候选，不继续消耗 ID。历史上已经膨胀且来源不明的 reservation 仍保守拒绝，不会被擅自当成未使用。

## 验证覆盖与未关闭的边界

作者在 PR body 和后续评论报告 parser/plan/compile/catalog、嵌入单 CN/双 CN、同实例两轮、race 与 BVT，覆盖大小写约束名、缺失约束、NULL、ENUM/SET、两种复合顺序、回滚、分区 rename 和自增高水位。后来一次 CI 失败来自旧 refill 测试 hook 阻塞新同步路径，最终用 test-only 提交移除 hook，再测真实双 CN 流程。

批准评审独立核对源码，并通过 1,080 个算术控制与 4,096 个 enforcement/rollback 模型；它明确没有独立运行原生 MatrixOne、升级或性能测试。本文同样不把这些记录写成本地复跑。

此次只合并到 `4.2-dev`，issue 仍要求 main 对齐和 QA 验收。新增 catalog 字段采用旧记录默认 ENFORCED 的兼容策略，但这不等于已经完成 released-artifact 升级实测，也没有证明所有历史异常 allocator 都能自动修复。

## 这次留下的检查项

- 对约束开关同时验证 AST 目标名、catalog 持久化、DML 过滤、SHOW/information_schema 与重放路径，DDL 返回 OK 不是状态生效的证据。
- 重新启用 CHECK 时使用与 DML 相同的绑定谓词和 NULL 语义，并验证并发快照、复合子句顺序及失败后的原状态。
- 将自增“预留”与“已签发”分开，覆盖空窄类型、耗尽失败后 ALTER、跨 CN 和历史异常 reservation；范围检查必须先于持久化。
