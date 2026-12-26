---
title: "EXPLAIN 接受 FORMAT=TREE 之前，先确保 DELETE 不会误执行：PR #36147 复盘"
date: 2026-12-26
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "EXPLAIN", "SQL Parser", "MySQL 兼容性"]
description: "PR #36147 为 4.2-dev 增加 EXPLAIN FORMAT=TREE/TRADITIONAL、12 列结果和协议路由，并经阻塞评审修复畸形选项误执行 DML；最终 head 的 CI cancelled、Required failure，独立 QA 未回执。"
---

[issue #31359](https://github.com/matrixorigin/matrixone/issues/31359) 给出的兼容性故障可以直接复现：

```sql
EXPLAIN FORMAT=TRADITIONAL SELECT 1; -- 旧行为：ERROR 1064
EXPLAIN FORMAT=TREE SELECT 1;        -- 旧行为：ERROR 1064
EXPLAIN FORMAT=JSON SELECT 1;        -- 原有 JSON 路径可用
```

[PR #36147](https://github.com/matrixorigin/matrixone/pull/36147) 于 2026-12-26T01:14:34Z 合入 `4.2-dev`，最终 diff 修改 22 个文件。它既要接受两种语法，也要生成对应结果形状；更危险的是，`EXPLAIN ANALYZE` 包着 DML 时，选项错误必须发生在任何行被修改之前。

## 根因不只是 grammar 少了两个分支

最终 `mysql_sql.y` 通过 contextual `ID` 接受大小写不敏感的 `tree/traditional`，没有把二者提升为全局关键字，因此它们仍可用于列名、表名、别名、role 和函数名；`FORMAT=XML` 等未支持值仍在 parser 阶段拒绝。生成的 `mysql_sql.go` 占最终 diff 的 16,282 行变更，提交记录说明通过两次 `goyacc` 核对为 0/0 conflicts，而不是手编辑生成文件。

`FORMAT=TRADITIONAL` 新增固定 12 列结果：`id`、`select_type`、`table`、`partitions`、`type`、`possible_keys`、`key`、`key_len`、`ref`、`rows`、`filtered`、`Extra`。renderer 覆盖 scan、join、derived table、subquery、DML target 和 covering index；选择索引时复制 `TableDef.Props` slice，避免为了补 `key_len` 而改写共享 catalog 缓存的底层数组。

`FORMAT=TREE` 输出缩进树，并在遍历查询图时区分 `inStack` 与 `done`：合法 DAG 可以共享子查询，真正的 cycle、空 background query 和无效节点引用则报错。frontend 还要为文本与二进制 prepared 协议选择正确 result-row 路径，不是把计划字符串塞进旧响应就结束。

未指定 `FORMAT` 的默认 EXPLAIN 形状没有被这次补丁强制切换成 TRADITIONAL；批准评审明确接受 unchanged default shape。因此，#31359 中同时记录的 default-shape 分歧不能凭本 PR 合并就宣称全部关闭。

## 阻塞评审发现：畸形 FORMAT 会被“清洗”成合法 TREE

第一轮 [Request Changes](https://github.com/matrixorigin/matrixone/pull/36147#pullrequestreview-6508070769) 固定 `71a882291cc1a677fc5595413d4ac1e4febca2b3`，给出的不是显示问题，而是写入护栏：

```sql
EXPLAIN (ANALYZE, FORMAT 'TREE"') DELETE FROM explain_guard WHERE id=1;
```

scanner 已去掉 SQL 字符串的外层 delimiter，留下 `TREE"`；候选 normalizer 又 strip 首尾引号，把它变成合法的 `TREE`。结果是畸形选项通过验证，frontend 继续执行内部 `DELETE`。评审依据固定源码路径和离线控制提出问题，没有声称自己运行过 native DML。

作者在 `16ed3e3dc9eda73c5e7b6039de77fd84d4005bdd` 删除 format 与 Boolean 选项的引号、空白清洗，剩余引号或周围空白都按字面畸形值拒绝。AST `Format()` 对非 bare payload 使用 `sqlquote.StringWithMode`，避免 stored procedure 或 inline `PREPARE` 经 AST→SQL→reparse 后把畸形 payload 变成可执行 DML。

最终 [embedded MySQL-wire guard](https://github.com/matrixorigin/matrixone/blob/89c9288e08381434181023bf53877042e1ae9c37/pkg/embed/explain_format_tree_traditional_test.go) 覆盖 direct、prepared 和存储过程 `CALL`，逐例断言错误后 guard row 不变，并保留合法 quoted `FORMAT 'TREE'` 的正控制。最终 diff 没有 `test/distributed` BVT 文件，这些 SQL 级结果应准确称为 embedded 测试。

[批准评审](https://github.com/matrixorigin/matrixone/pull/36147#pullrequestreview-6510684945) 确认旧 blocker 已消失，但只做了离线选项、dispatch 和 12 列 metadata 控制，明确没有独立 native DML execution。该 PR 的 inline review comments 为 0，讨论演变来自 formal reviews 与作者回帖，不存在可补写的 inline 对话。

## 批准证据、最终 head 与最终 CI 是三个不同状态

review API 将批准挂在最终 head `89c9288e08381434181023bf53877042e1ae9c37`，但批准正文固定的是此前 `a67bff5b98c2883af0ce6df50eacec36d33366ae`，引用该提交的 [Required attempt 2](https://github.com/matrixorigin/matrixone/actions/runs/51835819010/job/160321431371) 成功。之后还有 merge `4.2-dev` 的提交才形成最终 head，不能把这次 Required 成功外推过去。

作者自测也有版本边界：PR body 固定早期 `71a88229`，报告 focused race 3,660 次、完整包 race 17,809 次、embedded 普通与 race 各 27 次，修改行覆盖 1,864/2,172；修复评审问题后的 [作者回帖](https://github.com/matrixorigin/matrixone/pull/36147#issuecomment-8072700242) 另报完整包 17,935 次及 embedded 通过。这些都不是评审或本文的 native 重跑，更不是性能结论。

最终 head 的 [MatrixOne ALL CI attempt 2](https://github.com/matrixorigin/matrixone/actions/runs/51862004383) 整体为 **cancelled**，[CI Required](https://github.com/matrixorigin/matrixone/actions/runs/51862004383/job/160384542911) 为 **failure**。当前 33 个 checks 的分布是 14 success、13 skipped、3 cancelled、1 failure、2 neutral；Upgrade CI 的 Release 与 Target compatibility jobs 都是 skipped。合并状态不能覆盖这个未绿结果，也不能生成升级验收结论。

#31359 仍 open，唯一一条 issue comment 是作者合并后的 [QA handoff](https://github.com/matrixorigin/matrixone/issues/31359#issuecomment-8081071910)。截至核对，未见独立 QA PASS/FAIL 回执；本文也没有生产环境、升级或全版本协议矩阵实测。

## 这次留下的检查项

- parser 接受 contextual format 后，要同时验证未加引号的 `tree/traditional` 标识符、12 列顺序、DAG 共享和 prepared 文本/二进制响应。
- 对 `EXPLAIN ANALYZE` 的 DML guard，必须让畸形 decoded payload 在执行前失败，并穿过 AST 重序列化、direct、prepared 与存储过程路径核对行未变化。
- 将评审固定的 head、最终 head、每次 Actions attempt 和 QA 分开归档；cancelled、failure、skipped 与 merged 可以并存，不能相互改写。
