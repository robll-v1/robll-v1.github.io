---
title: "EOS 用例只跑两分钟，为什么 job 要等 42 分钟：PR #2003 复盘"
date: 2026-12-09
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "CI/CD", "Performance", "Build Security"]
description: "把 EOS connector 的 Maven 构建移出集群只是第一步。后续评审发现，真正需要修复的还有共享依赖缓存的信任边界。"
---

一条 EOS 回归 job 跑了 **42m06s**，其中 **37m44s** 花在 Maven 构建上。真正的两 worker EOS 用例只有 **126.14 秒**。

看到这个拆分，我的第一反应是构建位置放错了。测试集群已经启动，却还要等 Java 安装、依赖下载和 connector 编译。另一次 nightly 更是在 `actions/setup-java` 遇到网络错误，回归还没开始就结束了。

[PR #2003](https://github.com/matrixorigin/mo-nightly-regression/pull/2003) 最初只是把构建移到集群外。真正让我在合并前重新修改设计的，是评审指出的 Maven 缓存污染路径。

## 先把构建移出 EOS 回归 job

我新增了独立的 `build-eos-connector` producer。它从 `build-image` 获取唯一的 MatrixOne commit，在该 commit 上运行仓库自带的 Maven wrapper，并上传一个 JAR。

消费者 `eos-sink-regression` 不再安装 Java，也不保留 Maven 构建作为 fallback。它必须拿到 producer 的成功结果，然后检查 source SHA、MOTR SHA、JAR 文件类型和 SHA-256。目标目录里已有 JAR 或存在软链时，也直接失败。

这样做有两个好处：集群占用期间不再编译；如果 producer 失败，也不会悄悄换一个现场构建的版本继续跑。EOS job 的超时时间因此从 50 分钟降到了 30 分钟。

早期的冷、热缓存运行看起来已经证明了收益。冷缓存时 producer 用 36m13s，EOS 回归降到 4m36s；热缓存时 producer 只要 2m21s，回归为 4m13s。三组运行都完成了 1,000 次 delivery 和 250 个 effect。

但这些运行验证的是“预构建 artifact 能否被正确使用”，还不能证明缓存策略本身是安全的。

## Review 指出的不是 JAR，而是 JAR 的依赖来源

我起初给 `setup-java` 开了 Maven cache。缓存 key 主要来自 POM 内容，而 GitHub cache 的可见范围看的是运行 workflow 的分支，不是 workflow 里 checkout 的 MatrixOne 仓库。

这个 workflow 又允许维护者通过 `workflow_dispatch` 指定自定义 `Repo`。于是会出现一条不理想的路径：

```text
自定义源码 debug run
  → 写入相同 POM 对应的 Maven cache
  → 正式 Weekly 后续恢复这份依赖缓存
```

JAR 的 SHA-256 只能证明下载前后字节一致，不能证明构建这些字节时使用了什么依赖。评审要求我把正式 Weekly 的共享缓存和自定义源码调试彻底分开，这个意见成立。

## 最后把缓存写入权限收窄到正式定时任务

我移除了 `setup-java` 隐式管理的 Maven cache，改成显式的 restore 和 save。

共享 cache 的 restore 只允许 `matrixorigin/matrixone` 的 `main`。save 更严格，必须同时满足：事件是 `schedule`、源码是官方 `main`、profile 是 `weekly-shadow-1x2`，并且 restore 没有命中。任何 `workflow_dispatch` 都不能写正式共享缓存。

自定义仓库或非 `main` 分支不再读写共享 cache，而是在 `RUNNER_TEMP` 下使用 run/attempt 独立的 Maven 本地仓库。这样 debug 构建仍有自己的依赖目录，但不会把依赖发布到正式 Weekly 的缓存里。

修复后，我又看了一次正式源码的 dispatch 运行 `48039066566`：restore 执行了，save 按预期跳过，EOS 回归用 **4m33s** 通过，资源健康检查和清理也通过。最终 revision 的 Linux contracts 与 Test Control Inventory 同样通过。

不过，最终版本的一次冷构建仍用了 **57m12s**，距离 60 分钟超时只剩不到三分钟。首次正式 schedule 的 cache save，以及后续 schedule 的 restore，当时都还没有实测。因此我没有把早期热缓存的 2m21s 当成最终版本在正式 Weekly 上的稳定收益。

W13 里的每周约 1.5 集群小时仍然是规划估值，不是最终缓存策略上线后的实测周报。

## 这次我会保留的三个检查项

- 把长构建移出集群后，还要检查 producer 失败时是否存在隐式 fallback，避免测试悄悄换用另一个构建版本。
- 同时验证产物 digest 和构建输入的信任边界；POM hash 不能代替源码仓库与分支身份。
- 冷、热缓存结果要对应到最终代码和真实触发方式。dispatch 的 save 必须跳过，正式 schedule 的首次 save 和后续 restore 需要单独验收。

最终实现见 [`1931659`](https://github.com/matrixorigin/mo-nightly-regression/commit/193165909423646ef16cee2447bcb7d53f7ecfa1)，缓存隔离修复见 [`79b7373`](https://github.com/matrixorigin/mo-nightly-regression/commit/79b7373a44b56fe8e340b27a6ca5832c7aa0691f)。
