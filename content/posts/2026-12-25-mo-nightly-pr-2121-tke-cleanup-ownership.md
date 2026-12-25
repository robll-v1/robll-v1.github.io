---
title: "清理自己创建的集群，为什么还可能误删别人的 namespace：PR #2121 复盘"
date: 2026-12-25
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Nightly Regression", "TKE", "Cleanup"]
description: "PR #2121 为 Upgrade/CH 增加 owner/UID 约束的有界清理，修复额外集群与 TPCC 目标替换反例，并限制 release offline runner 的连续排队。"
---

Upgrade 和 CH 工作流会创建完整 MatrixOneCluster，却长期没有 `if: always()` 的清理 job。成功、失败或取消后，Pod、PVC、BucketClaim 和 namespace 都可能继续占用 TKE；CH 还按日期命名 namespace，同一天重试可能撞在一起。

另一边，release binary 在 offline runner 上出现过连续 **48 小时**等待：J_1 排队 24 小时超时后，J_2 因条件只检查 `!cancelled()` 又排队 24 小时。[issue #2116](https://github.com/matrixorigin/mo-nightly-regression/issues/2116) 要求同时解决资源泄漏、所有权和队列堆积。

[PR #2121](https://github.com/matrixorigin/mo-nightly-regression/pull/2121) 增加的是一整套边界，而不是简单补一条 `kubectl delete namespace`。

## 清理必须先证明“这确实是我的环境”

Upgrade 与 CH 使用 `prepare_run_identity` 为每次 run attempt 创建带 run-owner labels 的 namespace，CH 还加入 invocation identifier 隔离并发调用。namespace 创建到部署之间再做 occupancy check；遇到非预期资源时拒绝自动 teardown，不领养 legacy namespace。

两个 `clean_up_env` jobs 都是 checkout-free、30 分钟上限，并在依赖任务后执行。它们通过本地 kubectl proxy 检查 owner/UID，发送带 `preconditions.uid` 和 `Foreground` propagation 的真实 JSON DeleteOptions，再等待 operator 清理 BucketClaims。两套 workflow 共用同一段 teardown，contract 防止以后只修一边。

这也修复了 `kubectl delete --raw ... -f -` 丢弃 stdin 的问题：删除预条件必须真正进入请求体，而不是只出现在命令文本里。

## 删完预期集群，不代表 namespace 已空

评审用模拟 Kubernetes API 在同一个 run-owned namespace 放入本次 `nightly-regression-dis` 和另一个 UID 的 `another-mo`。旧清理先按 UID 删除自己的集群，再删除整个 namespace，导致另一个集群也被连带删除。

最终逻辑在 namespace DELETE 前同时检查：

- 固定名称的目标 cluster 已不存在；
- 完整的 MatrixOneCluster collection 为空。

出现额外 cluster、list 请求失败、malformed items 或不完整分页，都必须非零退出并保留 namespace。删除前还会再次核对 namespace identity，但实现也明确承认：Kubernetes 的 list 与 delete 不是一个原子操作，不能把两次检查写成绝对无竞态保证。

复审重放 occupied namespace 与 malformed BucketClaim response，两个场景均为 **zero DELETE requests**，才关闭这个 blocker。

## TPCC 压测也必须绑定当前目标身份

第二个评审反例发生在 Upgrade：`Export committed data` 已发现集群 UID 被替换并返回失败，但只要先前源码校验成功且未取消，`Start TPCC` 的条件仍成立。它会使用先前缓存 IP 启动 100 个终端、运行 60 分钟；若地址已经指向替换集群，就会向错误目标写入。

最终 Upgrade 在 load、export、benchmark 和 verify 前重新检查 namespace ownership、cluster UID 与 proxy，固定预期 proxy Service UID 和 IPv4。benchmark 依赖成功 export，flush monitor 只在 benchmark step 内运行。身份检查失败必须阻断压测，而不是只记录一条失败日志后继续执行。

## release 排队要有上限，但不能取消正在验证的版本

自动 release dispatch 按 runner 跨版本共享 concurrency group，`cancel-in-progress=false`：活动验证继续，新的 pending dispatch 可以替代较旧的 pending 版本，避免 offline runner 前堆出一串过时任务。手动运行仍独立，方便指定 build。

J_0 设为 15 分钟，J_2 只有在 J_1 success 后才能启动，不再发生第二次 24 小时空等；cleanup 失败也会阻止部署，runner labels 保持不变。

这些规则限制的是 backlog，不是承诺 offline runner 一定可用。失败清理可以按原 identity 重试；环境拆除后要重新创建时，应使用 **Re-run all jobs**，不能复用半清理状态。

## 验证强于普通 YAML 静态检查，但仍没有真实 TKE 验收

作者报告 82 个 offline cleanup/CH/Upgrade CLI/rollout tests，以及 29 个 benchmark migration/tool contract tests，包含使用 loopback API 的真实 kubectl 调用。两个评审反例都在修复前复现、修复后验证；test-control validate/scan/current-workflow checks 通过。

批准评审确认 occupied namespace、malformed response、cluster replacement 和 TPCC target change 的负例进入 Linux validate。没有使用 live TKE resources、release hosts 或 benchmark workloads；TKE 容量能否支撑更多 per-run 隔离环境也尚未验证。macOS 上一个 GNU sed 兼容失败在 Linux 通过，另外 11 个 CLI failures 在未修改 main 同样存在，均不能算作本 PR 的新增通过或回归。

## 这次留下的检查项

- 清理同时校验 run owner、namespace UID、cluster UID、额外资源与响应完整性，异常时保留现场，不能只按固定名字删除。
- 对 benchmark 固定目标 Service UID/IP 和身份检查依赖，覆盖替换、terminating、export failure，防止向错误集群装载或压测。
- 用 loopback API 验证真实 DELETE 请求和零删除负例；离线 runner 的排队上界、活动任务不取消与真实容量验收分别记录。
