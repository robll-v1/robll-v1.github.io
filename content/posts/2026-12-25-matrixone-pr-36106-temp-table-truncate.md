---
title: "TRUNCATE 临时表：清空数据之前先证明没有选错目标：PR #36106 复盘"
date: 2026-12-25
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "TEMPORARY TABLE", "TRUNCATE", "Stored Procedure"]
description: "PR #36106 为 4.2-dev 实现会话临时表 TRUNCATE，以物理 relation 和 table ID 防误清永久表，传播存储过程父会话所有权，并在 DROP 前安装 alias 恢复保护。"
---

[issue #28257](https://github.com/matrixorigin/matrixone/issues/28257) 用同名永久表和临时表揭示了风险：

```sql
CREATE TABLE sh(id INT PRIMARY KEY);
INSERT INTO sh VALUES(100);
CREATE TEMPORARY TABLE sh(id INT AUTO_INCREMENT PRIMARY KEY);
INSERT INTO sh VALUES(NULL),(NULL);
TRUNCATE TABLE sh;
```

issue 报告当时的 main 返回 `1146: no such table`，临时表仍有 id 1、2，下一个 id 是 3；MySQL 应清空临时表并让下一个 id 回到 1，另一会话始终只看到永久行 100。文本 PREPARE 路径也在 PREPARE 阶段失败。

[PR #36106](https://github.com/matrixorigin/matrixone/pull/36106) 将 main #28398 适配到 `4.2-dev`。原始 planner 拒绝可以删掉，但若直接复用普通 TRUNCATE，最容易出现的就是清掉被遮蔽的永久表，或者 DROP 半途失败后连临时 alias 也丢失。

## 先固定物理 relation，再允许 drop/recreate

最终 compile 从 session mapping 取得物理临时名，由 engine relation 读取真实 table ID。若 prepared plan 中的非零 `TableId` 与当前 relation 不同，返回 definition-changed retry；不能在 PREPARE 与 EXECUTE 之间可见性切换后，把旧计划应用到同名新对象。

临时表仍沿用 TRUNCATE 的 drop/recreate 机制，以重建存储、二级/唯一索引和 AUTO_INCREMENT 状态，而非把普通 DELETE 当作同义词。catalog 中物理 TableDef 的 `IsTemporary=false` 不直接改写；代码复制元数据并恢复逻辑 alias 与 temporary 标记后，再生成 CREATE TEMPORARY TABLE。

永久表的 query-publication 保护和悲观锁路径不为临时表误用，普通永久表 TRUNCATE 保留为控制路径。

## 内部 DDL 必须继承真正的客户端会话

存储过程 CALL、嵌套 CALL 和 backSession 可能产生不同的内部 session ID。最终内部 DROP/CREATE 同时携带原 frontend session 与 `c.proc.GetSessionInfo().SessionId`，让临时物理名前缀、索引归属、session GC 和外层事务回滚都使用权威父会话 UUID。

否则 SQL 文本看似在同一个连接中执行，重建出的表却可能属于内部会话，连接清理与另一会话隔离都会出现错位。

## alias 恢复保护必须装在 DROP 之前

普通 DROP 会在删除 owner table 后移除 session alias，随后仍可能发生索引、auto-increment 或 metadata 清理错误。若等 DROP 成功后才安装恢复逻辑，中段失败就已经没有 alias 可恢复。

最终代码在执行 DROP 前设置 deferred guard；只要 drop/recreate 尚未全部成功，就恢复原 alias→旧物理名映射，由 enclosing transaction 回滚存储变更。完整成功后才关闭 guard。临时 RENAME/ALTER 与 TRUNCATE 的交互也走同一 session ownership 规则。

本 PR 没有 request-changes 轮次；批准评审重点用离线检查区分两种 stale-plan 切换和 mid-DROP 失败时序，并从最终 diff 确认 guard 的位置。它没有把这段推演写成原生故障注入复跑。

## 两轮 BVT 是作者证据，旧 main QA 不是回填 QA

PR body 报告作者在同一 Linux/x86_64 `mo-service` 上连续执行两轮真实 `mo-tester`，每轮 336/336，另有 10 个既有 `@bvt:issue` 忽略项；两轮后均检查 catalog 临时表和 outfile 无残留。focused/full/wire race 合计报告 18,534 个通过事件。

336/336 是实际执行语句的通过数，10 个 ignored 另列，不能写成 346 项全部通过。同一实例连跑证明的是这组用例可重放及清理有效，不等于 fresh install、多 CN 或升级路径已经验收。

这些覆盖同名遮蔽、索引、多会话 lockstep、存储过程 ownership/GC/rollback、mid-DROP 恢复以及 ALTER/RENAME 交互，但仍是作者自测。批准评审记录 [Required CI job](https://github.com/matrixorigin/matrixone/actions/runs/51721493534/job/159920356465) 通过，并明确未独立执行 MatrixOne 或测性能。

embedded wire 还检查空结果的列类型、catalog relation 数量与 session UUID 前缀，防止“行数变成 0”掩盖重建出错误 schema 或错误 owner 的实现。

mid-DROP 用例证明的是注入错误下 deferred guard 的恢复路径，不是直接 kill 进程后的 crash recovery；lockstep barrier 也只覆盖测试强制对齐的并发次序，并未穷尽所有会话调度。

原始 issue 的 1146 属于其 main 环境；PR body 对 `4.2-dev` 只明确说 planner rejection，不能把同一个 errno 当成回填基线已经独立复现的结果。

#28257 中另有独立 QA 在较早 main 上完成三轮 MOTR、预编译和 AUTO_INCREMENT 验收；那不是本次 `4.2-dev` 最终 head 的独立验收。本次未见独立 QA 对合并后 build 的复核，也没有真实进程崩溃恢复、跨版本升级或高并发长时压力证据。

## 这次留下的检查项

- 双会话同时断言临时表清空、自增重置、索引可用和永久表逐行不变，并覆盖 PREPARE 前后可见性切换与 stale table ID。
- 存储过程嵌套调用核对父 session UUID、事务 rollback、disconnect GC；mid-DROP 故障必须验证 alias 恢复而非只看返回错误。
- TRUNCATE 与 DELETE 的事务及 AUTO_INCREMENT 语义分开验证；作者两轮 BVT、离线评审、Required CI 和旧 main/当前 backport 独立 QA 分开记录。
