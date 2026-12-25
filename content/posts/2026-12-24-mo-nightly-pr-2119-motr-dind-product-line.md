---
title: "解除产品线排队前，先确认 4.2 不会清掉 main 的 Docker：PR #2119 复盘"
date: 2026-12-24
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Nightly Regression", "TKE", "Concurrency"]
description: "PR #2119 将 motr-tail DinD mutex 按 Product_Line 隔离，同产品线继续串行；同时把静态 Docker helper 清理限制在 main，避免跨产品线并行后的相互干扰。"
---

`main` 与 `4.2-dev` 的 nightly 都在同一时间启动，顶层 namespace 和容量锁已经隔离，`motr-tail` 却仍共用一个 repository-wide `tke-family-motr-dind` mutex。

结果是 `4.2-dev` 经常等 main 的 MOTR tail **28–59 分钟**，同时让自己已经创建的 1TP+2AP TKE 集群空着。[issue #2114](https://github.com/matrixorigin/mo-nightly-regression/issues/2114) 估计这类等待约为每周 3.2 个集群小时，但这不是修复后的实测节省。

[PR #2119](https://github.com/matrixorigin/mo-nightly-regression/pull/2119) 将锁改为 `tke-family-motr-dind-${{ inputs.Product_Line }}`。真正的安全重点不是这行 group，而是两条产品线并行以后，4.2 的 cleanup 会不会碰到 main 的静态 Docker 资源。

## 同产品线仍串行，不同产品线才并行

新的 concurrency group 保留 `cancel-in-progress: false`。同一 Product_Line 的后续任务继续等待，不能用新配置取消正在运行的 campaign；main 与 4.2 则不再互相占用这一把 DinD mutex。

这个变化成立的前提是两条线的实际工作面和资源所有权已经隔离。4.2 的 `MOTR / Java + MyBatis` 在执行任何 Docker 命令前就会跳过，SQL/Python/Go suites 使用自己的 run-owned namespace 和 job-local workspace。若未来有人在 4.2 开启 Java helper，这个前提就会失效，所以 contract 必须直接拒绝，而不能只依赖今天的分支条件。

## final_cleanup 必须复用创建侧的 main-only guard

旧 `final_cleanup` 无条件检查 `motr-ruoyi`、`motr-yudao`、`mo-redis`、`motr-java` 及关联 network。单线执行时，这能发现 foreign owner；跨线并行后，4.2 却可能因为 main 正在使用这些静态资源而失败，甚至干扰对方清理。

最终代码把这些 Docker helper/network 操作移入与创建侧一致的条件：`main` 且非 `fulltext-motr-debug-1x1`。4.2 不再检查或删除它们，main 仍保留 foreign-owner refusal 和自有资源 teardown。

以下检查则保持无条件：

- workspace 中的 `hashbuild-varlen-cleanup-required`、`change-watch-cleanup-required`、`cleanup_required.json`；
- `maven_settings` 清理；
- main 对真正外部 owner 的拒绝与报告。

换句话说，产品线隔离的是共享 Docker 名称，不是放宽每个 run 自己工作区的交付门槛。

## 测试直接执行真实 workflow steps，而不是只比较 YAML 字符串

新增 contract 使用禁止 Docker 的 stub 执行真实 `MOTR / Java + MyBatis` step，确保 4.2 在任何 Docker call 前退出；再执行真实 `final_cleanup`，模拟 main-owned helpers/network，确认 4.2 零 Docker 调用，main 只删除自有对象并拒绝 foreign owner。

后续评审还在隔离 workspace 中并发跑一个 main 和四个 4.2 cleanup，共享同一 Docker stub：4.2 没有 Docker 调用，三个 cleanup markers 各自都能阻止 handoff，main 保留 foreign container/network 并报告冲突。

作者报告 actionlint、14 个 MOTR/TKE contract suites **100 passed、6 skipped、375 subtests**，以及 family contracts 和 test-control checks。批准评审确认 6 个 targeted tests 通过，但明确没有 live Docker daemon 或 TKE campaign；下一次真实重叠运行的 queue-time 收益仍需观察。

## 这次留下的检查项

- 缩小 concurrency mutex 时同时证明同线串行、跨线隔离和不取消活动 run，并把估计排队收益与修复后实测分开。
- 共享静态资源必须让创建与清理使用同一 ownership guard；跨线并行前，先验证另一条线不会 inspect/delete 对方资源。
- 用真实 workflow steps 加 Docker stub 做负例，同时保留 workspace cleanup gates；离线并发演练不能替代 live TKE campaign。
