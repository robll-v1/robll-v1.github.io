---
title: "1.26 GiB 缓存一次也没命中，我为什么直接删掉它：PR #2008 复盘"
date: 2026-12-08
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "CI/CD", "Performance", "PITR"]
description: "PITR checkpoint job 每次都在集群里准备 mo-tool，旧缓存既大又从未命中。PR #2008 改用 73.4 MiB 的集群外运行时包，并验证了失败重跑时的复用。"
---

`CHECKPOINT DUMP S3 WITH PITR DATA` 每次正式跑测试前，都要先花 **16m26s** 准备 `mo-tool`。更不合理的是，它还会维护一个约 **1.26 GiB** 的 per-commit cache，而我看到的命中率是 **0%**。

看到这个数据，我没有继续调 cache key。一个从不命中的缓存不会让构建变快，只会多占存储，并增加保存缓存的时间。

[PR #2008](https://github.com/matrixorigin/mo-nightly-regression/pull/2008) 最后直接删掉了这套缓存，把构建移到集群外，再用一个 **73.4 MiB** 的运行时包替代原来的构建目录和依赖缓存。

## 基线里的 16 分钟到底花在哪里

我先把准备阶段拆开，而不是只看 job 总时长：

| 步骤 | 耗时 |
| --- | ---: |
| clone | 15s |
| cache restore | 2s |
| 编译 | 10m28s |
| post-cache save | 5m41s |

真正执行 S3 checkpoint dump/restore 的时间约为 53 分钟，准备阶段并不改变测试逻辑。因此，这里最该删的是集群内的准备工作，而不是去动 PITR SQL。

新的 `build-mo-tool` 在普通 CI runner 上构建，与测试环境 setup 并行。原 job 不再 checkout `mo-tool` 源码、安装 Go、执行 `make mo-tool`，也不保留失败后现场重建的 fallback。producer 失败就应该让任务失败，否则计时和来源都会变得不清楚。

## 只拷贝二进制还不够

接下来的一个坑是运行时依赖。`mo-tool` 涉及 CGo，如果只把可执行文件放进测试镜像，很容易到消费端才发现缺共享库。

我用 `ldd` 找出非系统的 CGo/runtime 动态库，把它们和 `mo-tool` 一起打包。构建端先在干净环境里执行：

```text
mo-tool ckp --help
mo-tool ckp list --help
mo-tool ckp dump --help
```

下载安装后再执行同一组检查。这样验证的不只是文件存在，而是它离开构建机后仍能启动。

消费端还会检查 source commit、bundle SHA-256、二进制 SHA-256，以及 tar 成员的软链和路径穿越问题。`LD_LIBRARY_PATH` 则保留测试镜像原有的值，再补充 bundle 里的库路径，避免覆盖环境中已有的依赖。

## 真正的收益包括一次失败重跑

同一 MatrixOne commit `9f67090e6e` 下，baseline 的准备耗时是 16m26s，候选运行 Attempt 2 只有 **30s**。checkpoint job 的集群占用从 **1h10m29s** 降到 **55m05s**，少了 **15m24s**。

更重要的是，这次节省没有改变测试本身：S3 工作负载在 baseline 和候选中分别为 53m22s 与 53m46s，基本一致。

Attempt 1 并没有顺利走到测试。它在 setup 阶段因为冷节点拉取 CN 镜像超时而失败，但 `mo-tool` producer 已经成功。随后执行 failed-jobs rerun，Attempt 2 复用了 Attempt 1 的 artifact，并重新做 SHA-256 校验，没有重新编译。

这次重跑给了我一个比单次提速更有用的证据：artifact 的 run/attempt 作用域确实能支撑失败恢复。

不过，整个 workflow 仍不是全绿。另外两个 TPCC job 继续出现已有的连接失败，与这次修改无关。live 验证覆盖了 `main`，`4.2-dev` 只有离线调度条件检查。W13 里每周约 0.8 集群小时的数字也只是按每周三次、每次约 15.5 分钟估算出来的，不能替代长期实测。

离线侧，PR 新增了 13 个测试方法和 7 组 subTest，覆盖 digest、commit 不匹配、tar 安全、环境变量和 rerun artifact 复用；最终 CI 和 test-control 检查记录为通过。

## 下次处理类似缓存，我会先查这三项

- 先看命中率和 post-cache 成本。零命中还保存数 GiB 数据时，删除缓存往往比继续调参更有效。
- 在消费端做 clean-room smoke check，尤其是带 CGo 动态库的二进制，不能只检查 tar 能解开。
- 用一次真实 failed-jobs rerun 验证 artifact 复用，并把单个 job 的收益与整个 workflow 是否全绿分开记录。

最终实现见 [`73cbf04`](https://github.com/matrixorigin/mo-nightly-regression/commit/73cbf04ea67b28aeb9fcb626807ef96238c3013f)。
