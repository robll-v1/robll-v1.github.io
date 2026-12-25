---
title: "REGEXP 补上 match_type 后，为什么大小写反而错了：PR #36074 复盘"
date: 2026-12-25
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "REGEXP", "Collation", "MySQL 兼容性"]
description: "PR #36074 补齐 REGEXP match_type、捕获组替换和宽多行语义，并在评审后修复新 overload 丢失 subject collation、u/m/n 误改大小写默认值的问题。"
---

[issue #28304](https://github.com/matrixorigin/matrixone/issues/28304) 给出了合法调用与返回值的成对复现：

```sql
SELECT REGEXP_INSTR('Abc abc','abc',1,1,0,'i');  -- MySQL: 1
SELECT REGEXP_SUBSTR('Abc abc','abc',1,1,'c');   -- MySQL: abc
SELECT REGEXP_REPLACE('Abc abc','abc','X',1,0,'i'); -- MySQL: X X
SELECT REGEXP_LIKE('abc','abc','u');              -- MySQL: 1
```

当时的 MatrixOne 缺少 INSTR 六参、SUBSTR 五参、REPLACE 六参 overload，并把合法的 `u` 当作非法 match_type；表中某一行含 `u` 还会让整条查询失败。问题既是函数签名缺口，也是正则方言缺口。

[PR #36074](https://github.com/matrixorigin/matrixone/pull/36074) 将 #28794、#30646、#31125 的相关实现组合回填到 `4.2-dev`，最终 diff 远超几行 registry：它还包含 replacement 展开、两套匹配引擎和 CRLF candidate classifier。

## match_type 是整组语义，不是新增一个字符分支

最终保留已有 12 个 overload，新增 INSTR overload 4、SUBSTR/REPLACE overload 3，ID 与 main 对齐。`c/i` 仍按最右侧字符决定大小写覆盖，`m` 控制多行断言，`n` 让 dot 匹配换行，`u` 表示 Unix-only 行模式，不能顺带把大小写敏感写死。

原始 pattern 在添加 `(?flags)` 前验证，并在 nullable shortcut、`pos/occurrence` 范围检查之前完成新 arity 的错误处理，避免 NULL 或越界参数掩盖本应先报的 pattern 错误。masked row 与 NULL match_type 的既有行为保持独立。

REGEXP_REPLACE 支持 `$0-$9` 与 `\0-\9` 捕获组展开及转义，并保留 `pos/occurrence` 语义；替换结果设置 64 MiB 上限。扩展 regexp2 fallback 的 pattern admission 另有 1 MiB 限制，拒绝时不发布 cache entry。

## MySQL 的 m 与 Unix 的 u 不能用同一条换行规则

最终内部引擎区分 wide `m` 和 Unix `mu`：前者识别 CR、LF、原子 CRLF、VT、FF、NEL、LS、PS，后者只看 LF。matcher cache key 也包含行模式，避免同一 pattern 在不同模式下复用错误编译结果。

CRLF 还必须作为一个候选边界处理，不能让 `^` 或 `$` 落在 CR 与 LF 之间。#31125 的 dialect-aware classifier 同时接入 RE2 与 regexp2 binary 路径，配套处理 UTF-8 character class、`(?x)` 注释、`\Q...\E` 和转义扫描。

这些边界说明“多行测试有一条 `\n` 通过”远远不够；CRLF、C1 控制和 Unicode line separator 是不同语义输入。

## 评审反例：u、m、n 不应覆盖 collation 默认值

早期新 overload 给 `getPureMatchType` 传入固定 `false`，而 REGEXP_LIKE 已从字符集推导默认值。对非 binary 的 `utf8mb4_general_ci` subject `Abc abc`、pattern `abc`、flag `u`，候选与 MySQL 预期出现：

```text
INSTR:    5       -> 1
SUBSTR:   abc     -> Abc
REPLACE:  Abc X   -> X X
```

评审通过源码追踪和可执行离线比较确认问题，并用 `ic`、`ci` 与 case-sensitive 控制检查最右侧覆盖规则；没有独立运行 native SQL。

最终 planner 保留 operand collation 与 binary identity，executor 每个 batch 只推导一次默认 case sensitivity，显式 `c/i` 再按最右侧优先覆盖。批准评审的离线结果同时覆盖 `u/m/n` 与混合 flags，但这仍是评审离线核对，不是独立 QA。

## 验证覆盖很广，仍有明确缺口

PR body 报告作者 focused 五包 race 4,400 次、完整四包 race 5,799 次，embedded MySQL wire 在普通和 race 下各 39 次通过；另报告 15 个三分支 overload ID 无冲突、两轮同实例 BVT 无残留和静态检查。这些是作者结果。

批准评审记录 [Required CI job](https://github.com/matrixorigin/matrixone/actions/runs/51664591957/job/159793345252) 通过。评审没有 native MatrixOne 复跑，最终 head 在批准后还同步过分支，因此不能把该 job 描述成合并提交上的独立验收。

未见这次 `4.2-dev` 最终 head 的独立 QA、跨全部 collation/ICU 版本的差分矩阵或 64 MiB 附近生产性能数据；unit conformance 通过也不等于所有 regexp2 fallback 与真实集群编码组合都已现场覆盖。

## 这次留下的检查项

- 对四种 REGEXP 函数同时检查 overload、错误优先级、NULL/masked row，以及 nonbinary collation 默认与最右侧 `c/i` 覆盖。
- 多行测试分列 wide `m`、Unix `u`、dot-all `n`，覆盖原子 CRLF、NEL/LS/PS、cache 隔离和两套引擎一致性。
- 捕获替换验证 `$0-$9`、反斜杠、occurrence 与 64 MiB 上限；作者测试、离线评审、Required CI 和独立 QA 不互相代签。
