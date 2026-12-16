---
title: "ORDER BY 只要 20ms，普通 SELECT 为什么却卡死：PR #34448 复盘"
date: 2026-12-12
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "External Table", "Memory Admission", "Query Execution"]
description: "同一个 CSV 外部表，排序和聚合都能返回，普通投影却等待到客户端超时。PR #34448 将只读 SELECT 移出 import memory admission，同时保留 INSERT SELECT 和 CTAS 的写侧内存准入。"
---

在 `4.2-dev` 和 v4.2.9 上，查询一个只有两行的 CSV 外部表：

```sql
SELECT id, v FROM extscan_repro.stage_csv;
```

可能一直等到客户端超时。更反常的是，同一个实例上的下面这些操作都能很快完成：

```sql
SELECT id, v FROM extscan_repro.stage_csv ORDER BY id;
SELECT COUNT(*) FROM extscan_repro.stage_csv;
LOAD DATA ...;  -- 小文件导入
```

Stage 路径和直接文件路径都能复现，MinIO-backed Stage 也一样，所以问题不在 CSV 内容，也不在某一种存储后端。

我一开始会从 external scan 的读取和文件服务查起。但 `ORDER BY` 与 `COUNT(*)` 都能读出正确结果，说明扫描本身可以完成。真正让普通投影停住的是扫描之前的 import memory admission。

[PR #34448](https://github.com/matrixorigin/matrixone/pull/34448) 将只读 SELECT 从这条准入路径中移出，没有改变 external reader 的解码逻辑。

## 多一个 Sort，反而绕开了等待

`beginStatementImportMemory` 会根据执行计划生成 `MemoryManifest`，再申请 import working set。普通投影的形状是：

```text
Output → Projection → External Scan
```

这组节点恰好符合当时的 controlled operator set，于是一个没有任何 import writer 的只读 SELECT 也进入了内存准入。CN 没有可用内存余量，或者 cgroup 只提供部分统计、RSS 样本无效时，它就可能一直在 admission 中等待。

`ORDER BY` 和 `COUNT(*)` 的计划分别多出 Sort / MergeOrder 和 Group，不在同一受控集合内，因此绕开准入并正常返回。小文件 `LOAD DATA` 也因为具体 writer 配置走了另一条路径。

这解释了看似矛盾的现象：增加一个排序节点不是让查询变快了，而是让它避开了本不该属于只读查询的等待。

这条 admission 路径由 `4.2-dev` 的 #32065 引入，`main` 不受同一问题影响，不能从 `main` 正常反推发布分支也正常。

## 修复按语句责任区分读和写

修复在 `beginStatementImportMemory` 入口增加一个 nil-safe 的判断：

```text
Query_SELECT → 直接进入普通执行路径，不申请 import working set
```

Stage 和直接文件路径的普通 SELECT、`INTO OUTFILE` 以及 prepared SELECT 都不再等待 import admission。

写侧边界保持不变：

- `INSERT ... SELECT` 仍走 import memory admission；
- CTAS 的 INSERT 阶段仍走相同准入；
- 符合条件的写计划在零可用内存时仍应被拒绝，而不是绕过保护直接执行。

因此，这不是简单删除 external scan 的内存控制，而是让只读查询不再占用一个它本来就没有的 import writer 工作集。

## 回归既验证立即返回，也验证写侧仍然拒绝

基线复现中，Stage 和直接 CSV 的普通 SELECT 都超时；修复后，两条路径都约在 5ms 内返回：

```text
(1, 'one')
(2, 'two')
```

显式事务里的 `INSERT ... SELECT` 则作为反向控制：在可用内存为零时，写侧 admission 仍然拒绝。这个控制证明的是写路径没有被放开，不表示测试成功写入了一份非空数据。

新回归还故意把 `CNMemoryThrottler` 替换成无效 RSS sampler，确定性地制造准入等待。这个 throttler 会被该 CN 上所有 session 和后台消费者共享，所以测试必须使用隔离 CN，不能把一个可能拖住其他测试的全局状态装进共享 fixture。

## 测试拓扑本身也要算成本

初版回归同时启动 1-CN 和 2-CN 集群。评审指出，2-CN 子测试执行相同 SQL，却没有验证跨 CN scan placement；准入本来就发生在 coordinator 的扫描前阶段，多一个 CN 并没有增加对应的行为证明。

后续删除 2-CN，只保留隔离的 1-CN，并在同一台机器、同一构建队列和相同参数下测量 owning package 的耗时：

| 模式 | 原 1+2 CN | 保留 1 CN |
| --- | ---: | ---: |
| 普通 | 27.784s | 14.326s |
| `-race` | 35.441s | 19.523s |

这些是作者提供的本地 package 测量，不是 CI 节省量；最终 head 的 Required CI 和 race UT 另行通过。生产修复在删减 fixture 前后没有变化，变化的是测试是否用最小拓扑证明了同一个根因。

原始复现见 [issue #34397](https://github.com/matrixorigin/matrixone/issues/34397)。

## 这次留下的检查项

- 看到排序或聚合正常、普通投影却阻塞时，先比较完整执行计划进入了哪些准入分支，不要只查扫描 I/O。
- 内存 admission 必须按语句责任区分读取和写入，并用写侧拒绝控制证明保护没有被一起删除。
- 新增嵌入式集群回归时测量 owning package 的增量成本；没有额外拓扑断言的 CN，不应只为“看起来更完整”而保留。
