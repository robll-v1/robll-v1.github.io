---
title: "ONLY_FULL_GROUP_BY 放宽不等于随便选一行：PR #36075 复盘"
date: 2026-12-25
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "ONLY_FULL_GROUP_BY", "Functional Dependency", "SQL Planner"]
description: "PR #36075 为 4.2-dev 引入 MySQL ONLY_FULL_GROUP_BY 单值与函数依赖证明，限定可逆域、完整唯一键和 query-block 传播，并修复 HAVING 中 ANY_VALUE 提前物化导致重复行丢失。"
---

[issue #25327](https://github.com/matrixorigin/matrixone/issues/25327) 报告两类 MySQL 合法查询被旧 MatrixOne 以 1149 拒绝：

```sql
SELECT region, product, SUM(qty)
FROM t_sales
WHERE product='phone'
GROUP BY region;

SELECT id, name, SUM(amount)
FROM t_fd
GROUP BY id;  -- id 是 PRIMARY KEY
```

第一类的 `product` 被 WHERE 限定为单值，第二类的 `name` 函数依赖于完整分组主键；两者都不需要随意挑一条组内记录。[PR #36075](https://github.com/matrixorigin/matrixone/pull/36075) 将 main 的 #26635、#28848、#28873 适配到 `4.2-dev`，同时保持该分支 `42000/1055`、`42000/1140` 诊断与 `MATRIXONE_NATIVE` 严格模式。

## 单值 WHERE 证明必须保持值域一一对应

最终代码识别 `col=const`、`const=col` 及其合取，但只接受 statement-stable、精确值域的可逆比较。它不会把所有“过滤后看似只有一个值”的表达式都当成证明。

mixed DATETIME/TIMESTAMP 在 DST 边界可能非单射，collation、PAD SPACE、float、CHAR 比较也可能把不同显示值折叠；volatile 表达式同样排除。ENUM/SET display wrapper 仅在可逆时接受，SET bitmap normalization 还要求精确 UINT64 路径和可逆定义。

这意味着保守拒绝一些 MySQL 可能接受的复杂式子，比错误放行非确定结果更安全；本 PR 不是完整的 MySQL 证明器复制。

## 函数依赖只从完整、可执行的唯一性出发

完整 PRIMARY KEY 和 enforced `NOT NULL UNIQUE` 可以证明同表其他列依赖。复合键必须全部出现在 GROUP BY，少一列都不行；nullable UNIQUE 则要求每个可空键列都有合取的 `IS NOT NULL`，只过滤一部分或用 OR 连接不能证明非空唯一。

prefix、hidden、stored/virtual generated、float、CHAR、ENUM/SET 和 weight-encoded collated key component 不作为安全 determinant。ROLLUP/CUBE 中若键列在某个 grouping set 内失效，也不能沿用普通 GROUP BY 的依赖。

证明按 query block 传播到透明派生表、CTE、view 以及可确定的 inner/WHERE/USING join。LEFT/RIGHT 的 preserved-to-nullable 方向要重新检查空值与恒等性，collated/CHAR/FLOAT GROUP BY seed 不直接充当 outer-join residual determinant；证明状态不泄漏给 optimizer uniqueness 或其他 query block。

窗口参数、PARTITION BY、ORDER BY 中已证明依赖的 bare column 通过 `ANY_VALUE` 在 AGG 阶段物化，并自底向上刷新 nullability。DDL 增删 UNIQUE、view replace、SQL/binary PREPARE 和普通 plan cache 都把 ONLY_FULL_GROUP_BY 纳入重建条件，避免模式或唯一键变化后复用旧证明。

## 评审反例：非聚合 HAVING 被变成全局聚合

早期 HAVING binder 一旦拿到单值证明就立刻包 `ANY_VALUE`：

```sql
CREATE TABLE t(a BIGINT);
INSERT INTO t VALUES(7),(7),(8);
SELECT a FROM t WHERE a=7 HAVING a>0;
```

两行 7 本应都保留，新增 aggregate 却让 query builder 建立单个全局 group，只返回一行。评审以源码和离线 cardinality 模型发现该问题，没有做 native SQL 复跑。

最终 HAVING 先保留已验证的原始输入引用，等 SELECT、HAVING、ORDER BY 绑定完成、query block 是否真正 grouped/aggregate 已确定后，再统一物化 ANY_VALUE。普通 HAVING 继续逐行过滤；只有 query block 确认为 grouped/aggregate 后，才统一物化需要 ANY_VALUE 的 bare column，并传播加宽后的 NULL 属性。

## 证据边界与未覆盖语义

PR body 报告作者 focused planner/frontend race 分别 835、25 次，完整包 race 10,377、5,145 次，embedded wire 普通与 race 各 30 次通过；覆盖可逆 SET、DST 反例、collated outer join、generated key、DDL/view prepared invalidation 和两轮 BVT 精确结果。

批准评审记录其 head 的 [Required CI job](https://github.com/matrixorigin/matrixone/actions/runs/51720483302/job/159909554382) 通过；独立部分是源码与离线 duplicate/empty-input/outer-join 控制，没有 native SQL 复跑。批准后最终 head 另有测试断言范围修正，不能将上述 job 自动记为该最终提交的重新运行。

#25327 的独立 QA 与 MOTR 171 条断言发生在较早 main，不是本次 `4.2-dev` 最终 head 的 QA。本次未见独立合并后验收，也未覆盖所有时区、collation、生成列和复杂 grouping-set 组合；保守拒绝边界仍需要持续与 MySQL 差分，而不是把“未报错”当作唯一目标。

## 这次留下的检查项

- 单值与 FD 同时写正、反例：精确域/可逆转换才放行，复合键缺列、nullable 部分过滤、DST、collation、float 和 volatile 不得误证明。
- 逐 query block 检查 CTE/view/join/outer-join/grouping-set 传播，并在 DDL、sql_mode、PREPARE 和 view 变化后确认旧 plan 失效。
- 非聚合 HAVING 必须保留重复行，真正聚合再物化 ANY_VALUE 并刷新 nullability；作者测试、离线评审、Required CI 与独立 main/backport QA 分开记录。
