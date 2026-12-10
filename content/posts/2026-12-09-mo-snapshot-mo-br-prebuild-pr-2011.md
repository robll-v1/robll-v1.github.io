---
title: "22 次重复编译，怎样改成一次构建、七处复用：PR #2011 复盘"
date: 2026-12-09
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "CI/CD", "Performance", "Backup and Restore"]
description: "Snapshot Backup Restore 的七个 job 在集群里重复编译 mo_br。PR #2011 将构建移出集群，并用同一份经过校验的 artifact 供七个任务使用。"
---

Snapshot Backup Restore 的工作流里有 **22 处 `make build`**，而且都发生在测试集群已经创建之后。把这些步骤展开后，我发现同一个 `mo_br` 要在七个 live-cluster job 里反复编译。

我一开始没有把优化方向放在 `mo_br` 本身。备份、恢复和 clone 的 SQL 逻辑没有问题，真正浪费时间的是每个任务都在重复准备同一个二进制。

[PR #2011](https://github.com/matrixorigin/mo-nightly-regression/pull/2011) 做的事很直接：在集群外构建一次，七个任务下载同一个 artifact，校验通过后再执行原有测试。

## 为什么选在集群外构建

集群里的编译同时占用两类资源：CI 的计算时间，以及已经创建好的测试环境。只要构建还在跑，集群就不能开始真正的回归验证。

我把新的 `build-mo-backup` 放在普通的 amd64 CI runner 上，与 Docker 镜像构建并行。`SETUP MO TEST ENV` 同时依赖这两个 producer，所以 `mo_br` 构建失败时，不会先创建一个集群再失败。

新的流程是：

1. 按原来的规则选择 `main` 或 `for-3.0-dev`；
2. 从 `matrixorigin/mo-backup` 构建一次；
3. 运行 `mo_br --help` 做基本 smoke check；
4. 上传以 run 和 attempt 命名的二进制；
5. 通过 job outputs 传递分支、commit 和 SHA-256。

这里没有继续使用依赖缓存。复用的单位就是这一个有明确身份的 artifact。

## 七个消费者拿到 artifact 后，还要再过一道校验

我没有把下载目录直接当成可执行目录。`snapshot_mo_backup_artifact.sh` 在 `prepare` 阶段检查 artifact 名称并创建私有临时目录，在 `verify` 阶段检查：

- 构建分支和选择分支一致；
- commit 是 40 位 SHA，digest 是 64 位 SHA-256；
- 文件不是软链，非空，实际 digest 与声明一致；
- 安装目标没有已有文件，也没有软链指向其他位置。

安装后还会再跑一次带超时限制的 `mo_br --help`。失败就删除刚安装的目标并终止 job，不让它继续跑备份或恢复。

七个消费者的 job 名称、测试 SQL、golden 检查、数据加载和清理顺序都没动，去掉的只是各自重复的构建步骤。

## Review 提到的三个边界，我没有写成“已经解决”

评审提出的第一个问题是 artifact 只保留 10 天，而失败 workflow 可能在更晚时间重跑。这里的实际约束是日常回归不会重跑很久以前的候选镜像，所以选择了有界保留，而不是承诺任意时间的 rerun 都能成功。

第二个问题是 artifact 步骤默认受 `success()` 影响。前序步骤失败可能跳过安装，而后续 `always()` 数据加载仍执行。这个 PR 保留了原有 workflow 的条件语义，没有顺手重写整个调度模型，不能把这部分说成新的保护。

第三个问题是复用 runner 上可能残留旧的 `mo_br`。当前使用的 runner pool 是临时实例，因此保留了严格的冲突检查：只要目标已经存在就失败，不静默覆盖。

这些结论依赖具体的保留策略和 runner 生命周期。我把它们当作运行前提，而不是 artifact 工具天然具备的能力。

## 实测收益和没跑绿的部分

同一 MatrixOne commit `0dd7fa78cb` 下，baseline 是 `47569595533`，候选运行是 `48039287307`。

集群外构建耗时 **4m31s**，产物大小 **23.3 MiB**，比 Docker 镜像构建早完成 5m53s，没有进入那次运行的关键路径。七个消费者合计减少 **19m24s**，从 **2h48m47s** 降到 **2h29m23s**；所有 `mo_br` 备份、恢复和 clone 步骤都通过。

但整个 workflow 并没有全绿。baseline 和候选运行里，同样的三个 TPCC 路径仍然失败。它们与这次修改无关，所以我没有把 19m24s 写成“Snapshot 工作流整体提速 11.5% 且全部通过”。

W13 规划中的估算是每周节省约 2.5–2.7 集群小时。那是实施前的模型，单次候选运行的七个 job 总时长差并不等于长期的集群关键路径收益。

离线侧，PR 记录了合并后的 44/44 个单测，以及 actionlint、ShellCheck 和 test-control 检查。这里同样保留原始验证口径，不把它写成我重新跑过。

## 下次移除集群内构建时，我会检查这三项

- 先数清楚重复构建的位置和发生时机，确认优化的是环境占用，而不是误改产品逻辑。
-  artifact 在消费端也要验证来源、digest、文件类型和可执行性，不能只验证上传端。
- 对比相同 MatrixOne commit 下的消费者耗时，同时保留无关失败，避免把局部收益包装成整个 workflow 全绿。

最终实现见 [`a2f2e81`](https://github.com/matrixorigin/mo-nightly-regression/commit/a2f2e81b9e1d62659b84d3e0ef3adf12d8280b5d)。
