---
title: "0 行结果也有完整类型，为什么升级后只剩 20301：PR #34352 复盘"
date: 2026-12-12
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Query Result", "Upgrade Compatibility", "Authorization"]
description: "4.2.8 保存的零行结果可以带有完整列类型和空 result path，4.2.9 却把它当成无效结果。PR #34352 用严格限定的只读兼容路径恢复旧 statement ID，并补上 PREPARE、MODUMP 和角色权限边界。"
---

从 4.2.8 升级到 4.2.9 后，三条升级前已经成功保存的零行查询，使用原 statement ID 回读时全部返回：

```text
Error 20301 (HY000): invalid input: empty query result
```

MOI 的结果页和 CSV 下载也随之返回 HTTP 500。奇怪的是，metadata 不但存在，还能完整解码出 `BIGINT`、可空 `VARCHAR(4)` 等列定义；逻辑行数和已保存行数又都明确是 0。

我一开始会先检查列定义是否损坏，因为读取路径确实先解码 `ResultColDef`。但这些定义与升级后正常结果的对应定义逐字节一致。真正不兼容的是旧格式允许 `result_path=""`，而新读取逻辑把空路径直接当成无效结果。

[PR #34352](https://github.com/matrixorigin/matrixone/pull/34352) 没有重跑原 SQL，也没有回填或改写历史对象，而是为这一种旧表示增加严格的只读识别和导出路径。

## 零行结果有两种存储形状

升级后新保存的零行结果已经会写入一个带类型的空 block，因此具有非空路径，可以正常读取和导出。旧结果则可能是：

```text
result_path  = ""
result_size  = 0
savedRowCount = 0
queryRowCount = 0
列类型、nullable、width、scale 均完整
```

预期存在的数据 block 在旧表示中并不存在，但这不代表列类型缺失，更不能把任意文件缺失都解释成空结果。

修复把识别条件收窄到完整的一组证据：statement ID、account、owner、有效期、schema、零字节以及两个零行计数都必须匹配。metadata 缺失、过期、损坏、计数非零或未知、结果被截断时，仍然返回原错误，不能悄悄变成一次成功的空查询。

执行层保留逻辑 `result_scan`，只是这次扫描没有输入文件。这样，原查询权限和当前角色策略仍按正常路径检查，而不是看到一个特殊的 legacy 标记就直接放行。

优化器对这种历史形状继续使用保守的 external-scan 估算，因此空结果参与 join 时可能得到偏大的估计值；这次没有顺带改变那套估算策略。

## 直接读取之外，还有 PREPARE 和 MODUMP 两个边界

旧 statement ID 进入 prepared 路径时，必须先通过原查询权限检查，才能向客户端返回 legacy 列元数据。真正 `EXECUTE` 时还要重新验证 metadata 和当前有效期，不能沿用 prepare 时已经过期的判断。

CSV 导出也不能只根据“两个行数都是 0”就创建文件。评审在后续修改中指出，legacy `MODUMP` 虽然验证了 metadata，却漏掉了 `result_scan` 使用的原查询权限检查。

最终导出路径在打开输出文件前调用同一个 saved-query privilege helper，然后只写列名和换行，形成 header-only CSV。撤销 SELECT 或启用拒绝角色规则后，直接读取、PREPARE 和 MODUMP 都必须失败，而且不能留下导出文件；恢复授权后才可以再次读取。

另一个边界来自评审构造的 `SELECT (NULL) AS null_value WHERE 1=0`：4.2.8 可以用 `T_any` 表示 MySQL NULL 输出类型。初版兼容代码拒绝所有非正数类型 ID，仍会误伤这种合法旧结果。后续接受合法的 NULL 类型，同时继续拒绝缺失或畸形的列元数据。

## 验证必须用旧版本真实写出的对象

这次最重要的证据不是在新版本上手工构造一份空 path metadata，而是走同一数据目录的重启回放：

```text
4.2.8 正常保存零行结果
  → 关闭并升级到 4.2.9，复现 20301
  → 再关闭并启动精确候选版本
  → 原 statement ID 返回带原类型的 0 行，MODUMP 只有表头
```

三个原始 statement ID 都恢复了零行读取和 header-only 导出，额外覆盖的 MySQL NULL 类型也能在 direct 和 PREPARE/EXECUTE 中读回。测试前后，原 metadata 的 SHA-256 保持不变，证明兼容路径没有借修复之名重写历史对象。

本地 HTTP harness 使用真实 MatrixOne backend，复现了六个基线失败，并在候选版本上得到六个成功响应，同时覆盖 fresh-result 和访问控制。已有 `query_result` BVT 则执行了 446 条语句，另有一条由 fixture 原样跳过。

这些证据仍有明确边界：回放使用本地 Darwin/arm64 的 release tag 和候选构建，没有使用 Linux release archives，hosted upgrade jobs 也没有执行；最终评审核对源码和 release tag，但没有独立重跑。模拟 endpoint 的 harness 已通过，**部署后的 MOI 应用验收仍然开放**，不能写成整个客户现场已经验收完成。

原始问题见 [issue #34319](https://github.com/matrixorigin/matrixone/issues/34319)。

## 这次留下的检查项

- 历史兼容测试要由旧版本真实写出对象，再跨版本重开同一数据目录，不能只用当前代码合成一个“看起来像旧格式”的 fixture。
- 空结果回退必须同时验证身份、有效期、完整 schema、零大小和两个零行计数；普通文件缺失、损坏或未知计数仍然失败。
- 对同一历史结果分别检查 direct、PREPARE/EXECUTE 和导出权限，并固定候选提交、核对原 metadata 摘要，区分本地回放、CI 和部署验收。
