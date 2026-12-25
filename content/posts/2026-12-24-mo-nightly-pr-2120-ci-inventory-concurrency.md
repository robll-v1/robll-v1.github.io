---
title: "并行跑测试不难，难的是证明一个用例也没丢：PR #2120 复盘"
date: 2026-12-24
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Nightly Regression", "CI/CD", "GitHub Actions"]
description: "PR #2120 取消过时 PR runs、并行 inventory tests，并把轻量 janitor discover 移出 2xlarge16；评审最终用测试 ID 对照证明并行与串行拆分没有漏例。"
---

一周内，60 多个已经被新提交取代的 PR contract runs 仍继续跑到结束；`test-control-inventory` 的 1,160 多个测试串行执行，每次约 13–15 分钟；每小时一次的 warm-session discovery 则占用稀缺的 `2xlarge16`，即使没有过期 session，也把空证据保存 30 天。

[issue #2115](https://github.com/matrixorigin/mo-nightly-regression/issues/2115) 将这三类浪费放在一起处理。[PR #2120](https://github.com/matrixorigin/mo-nightly-regression/pull/2120) 的目标不是单纯把 CI 调快，而是在不减少产品测试、不破坏手动调试和清理锁的前提下减少等待与空转。

## 取消范围必须限定在过时的 PR runs

四个 contract workflows 增加 workflow-level `concurrency`，只有 `pull_request` 事件启用 `cancel-in-progress`。新提交可以取消同一 PR 的旧运行，push 不被这个规则误杀。

双触发工作流还要保留手动调试能力：不同 `workflow_dispatch` 用 `github.run_id` 隔离，不会因为有人再次手动触发就排队或取消前一次。`128-family-contract` 则继续满足已有 workflow-scope contract，没有为了统一写法破坏检查。

轻量的 hourly janitor `discover` 从 `amd64-mo-guangzhou-2xlarge16` 移到 `medium8`，discovery evidence 只在发现过期 session 或失败时上传，保留期从 30 天降为 3 天。实际 cleanup job 和两道 session concurrency locks 保持不变，不能把省资源变成并发清理同一 session。

## xdist 提速的前提是完整测试清单

inventory 改用固定的 `pytest==9.2.0`、`pytest-xdist==3.9.0`，主体测试用 `-n auto` 并行；两个依赖真实墙钟时间的 chaos timing modules 立即再做一次串行 pass。actionlint 版本统一并缓存，相关 workflows 也复用 pip/actionlint 缓存和已有 shellcheck。

这里最容易出现“速度变快、用例变少”的假优化。作者因此把并行 exclusions 与串行 positional targets 写成明确的两组路径，并对总数和测试 ID 做校验，而不是只看 pytest 最后返回 0。

## 评审发现：漏掉一个串行模块，contract 仍然全绿

初版 contract test 在整个 shell block 中搜索两个 timing 文件名。可是它们本来就会出现在并行命令的 `--ignore=` 中，所以即使从串行命令删掉 `test_targeted_chaos_recovery.py`，四个新增 contract tests 仍全部通过，CI 会悄悄少跑 22 个测试。

修订后的检查分别解析 parallel ignore paths 和 serial positional paths，要求二者都等于预期集合；逐个删除串行参数的负例现在都会失败。最终评审又使用 CI 固定的 Python/pytest 工具收集测试 ID，比较为 **1,143 个并行 + 28 个串行 = 1,171 个**，包括新增回归测试，全部恰好出现一次。

PR body 较早记录的是 **1,142 + 28 = 1,170**，最终收集包含后来新增的 contract test，两个数字不能混写成同一次运行。最终 ID 对照证明的是 collection 无遗漏、无重复，不等于评审重新跑完了整个并行套件。

## 验证数字与真实收益分开看

作者报告本地 wall-clock 从 548 秒降到 135 秒，约 **4.05x**，且 xdist 没有观察到竞争；另有 actionlint、8 个 targeted contract suites、inventory build/validate/scan/current-workflow checks。未打补丁的 main 上，11 个新增断言全部失败，说明测试确实能识别旧行为。

这些结果证明离线契约和本地提速，不承诺每次共享 CI 都获得同样倍率，也不等于已经统计了一周真实 runner-hour 收益。批准评审核对了 PR 取消范围、手动 dispatch 隔离、串行 timing coverage 和 janitor locks，结论仍是 offline checks，没有 live campaign 验收。

## 这次留下的检查项

- 为 CI 加取消和并发时分别验证 PR、push、手动 dispatch 与 workflow scope，不能用取消旧 run 的方式打断独立调试。
- 并行测试同时比较测试 ID、ignore/serial 参数集合和负例；总耗时下降不能证明测试覆盖没有减少。
- 将轻量发现与实际清理分开评估 runner 和锁，区分本地 wall-clock、离线 contract 与长期真实资源收益。
