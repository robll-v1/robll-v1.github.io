---
title: "7 秒变绿的 Hive 用例，实际上少跑了四个文件：PR #2013 复盘"
date: 2026-12-10
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "CI/CD", "Test Reliability", "Hive"]
description: "Query 1Y 的 Hive Partition 用例在四个 SQL 文件缺失时仍然成功。修复不仅是更新文件名，还包括完整预检、目录发现和资产版本固定。"
---

`Query 1Y / 16 Hive Partition` 这个 job 只用了约 7 秒就报 `success`。日志里却连续出现了四次 `case path not exists`。

看到这样的组合，我第一反应不是 Hive 为什么这么快，而是它到底执行了多少 SQL。把三次定时运行的日志对齐后，结果很明确：矩阵声明了五个文件，实际只执行了 `24_external_hive_parquet_issues.sql`，另外四个文件早已不存在。

[PR #2013](https://github.com/matrixorigin/mo-nightly-regression/pull/2013) 修的就是这个 false green。过程中我先后补了三次校验范围，直到“会执行的文件集合”和“预检的文件集合”一致。

## 四个文件为什么消失，job 又为什么仍然是绿色

继续追资产历史，我发现 `big_data` 分支在 2026 年 9 月把四个拆分文件合并成了：

```text
04_QUERIES/26_external_hive_partition_2000_large.sql
```

新文件有 36 条语句，覆盖 6 条 `HIVE_SCAN`、12 条 `HIVE_PRUNE`、8 条 `HIVE_FILEPATH` 和 10 条 `HIVE_AGG`，同时保留了 golden result。资产做了合并，矩阵却一直引用旧名字。

真正让 job 变绿的是后面的执行逻辑。runner 找不到文件时仍调用 `run.py`，`getcasefile()` 只打印错误并返回空列表。没有 SQL 可跑，`run.py` 最后以 0 退出。对 CI 来说，这就是一次成功执行；对测试覆盖来说，这实际上是一次空跑。

所以我先做两件事：把矩阵里的四个旧名字替换成合并后的文件，并在执行任何 SQL 前检查声明的 SQL 和 Hive golden 文件。文件必须是可读、非空、非软链的普通文件，缺失时直接报出具体路径并非零退出。

## 第一次漏判：只检查了显式文件，没检查目录用例

我以为“每个声明文件都预检”已经够了，评审随后补了一个目录用例：`07_WINDOW`。

当 `SUPPORTS_WINDOW=true` 时，即使目录不存在或目录里一条 SQL 都没有，旧 runner 仍能返回 0。原因和 Hive 类似，执行器最后拿到的是空文件列表。

这里不能一刀切地把所有空目录都判失败，因为 `SUPPORTS_WINDOW!=true` 时，`07_WINDOW` 本来就是有意跳过。第二次修改只处理“应该执行”的分支：目录必须存在、可读、非软链，并且在执行器支持的发现范围内至少有一个有效 SQL。

## 第二次漏判：一个有效文件掩盖了其他无效文件

目录预检加上后，评审又给了一个混合目录：

```text
01_ok.sql       # 正常
02_empty.sql    # 空文件
03_alias.sql    # 指向正常文件的软链
```

当时的实现找到第一个有效 SQL 就 `break`，随后把整个目录交给 `run.py`。这样预检确实通过了，但空文件和软链仍进入实际执行集合，同一份 SQL 还可能被重复执行。

这次我删掉“找到一个就停”的逻辑，改成与执行器相同的两层目录发现范围，并逐项检查所有候选文件。隐藏文件也在范围内，过深嵌套的 SQL 不算有效覆盖；软链目录、不可读目录、空文件、非普通文件都在调用 `run.py` 前直接失败。

这一步让我意识到，预检不是随便找一个文件证明目录“看起来能用”。它必须覆盖执行器接下来真正会看到的完整集合。

## 还补了一个时间差问题：预检和执行不能用不同资产

只在校验阶段说“文件存在”还不够。如果预检用的是 `big_data` 当时的分支头，后面的 job 又 checkout 了新的分支头，仍然可能出现资产漂移。

workflow 现在先把 `assets_ref` 解析成唯一的 40 位 commit SHA，再用这份固定 checkout 跑矩阵资产检查，后续消费方也使用同一个 SHA。特殊场景继续使用原本的 `github.sha`，没有改动。

这样，校验通过的资产和执行时的资产才是同一份，检查也提前到了镜像构建和集群创建之前。

## 验证记录与尚未完成的部分

初版 PR 记录了 25/25 个聚焦单测、843 个更广泛的 Big Data 与 workflow 测试通过。目录修复阶段报告了 29 个通过、1 个环境相关 skip；完整目录校验阶段是 36 个通过、1 个 skip。不同数字属于不同提交，不能拼成一次最终测试的结果。

离线覆盖包括缺失、空文件、软链、不可读文件、非普通文件、混合目录，以及有意跳过、custom driver 和报告上传后再传播 SQL 错误等行为。

我没有把上线验收写成完成。PR 自己的清单里，`main` 和 `4.2-dev` 的 live Hive 运行仍未勾选。要真正确认修复，两个分支都需要执行合并后的 36 条语句、完成 golden 比较，并且日志里不再出现 `case path not exists`。

## 这次留下的检查项

- 看到异常短时间的绿色 job，先核对实际执行条数，不要只看退出码。
- 文件或目录预检必须覆盖执行器的完整发现范围，尤其检查“一个有效文件带着多个无效文件”的混合场景。
- 把资产 ref 固定成 commit SHA 后再同时用于预检和执行，避免时间差让绿色校验失去意义。

最终修改见 [`406f8be`](https://github.com/matrixorigin/mo-nightly-regression/commit/406f8bea7ba7ebc0b11666b106d55c39d1810b80)，原始 false-green 现场和验收条件见 [issue #2007](https://github.com/matrixorigin/mo-nightly-regression/issues/2007)。
