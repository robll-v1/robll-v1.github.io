---
title: "外键约束拦对了，为什么客户端仍当成内部故障：PR #35145 复盘"
date: 2026-12-19
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "Foreign Key", "MySQL Compatibility", "Error Code"]
description: "PR #35145 将被外键引用阻止的父表 DELETE/UPDATE 从内部错误 20101/HY000 统一为 MySQL 1451/23000，并保持约束检查、级联动作和子表错误语义不变。"
---

删除一行仍被子表引用的父表数据，MatrixOne 正确拒绝了操作，父子行也都没有变化；但客户端收到的不是 MySQL 的完整性约束错误，而是：

```text
ERROR 20101 (HY000): internal error:
Cannot delete or update a parent row: a foreign key constraint fails
```

MySQL 8.0 对同一场景返回 `ERROR 1451 (23000)`。消息正文已经相似，错误码、SQLSTATE 和 `internal error:` 前缀却把它分成了另一类故障。[issue #31453](https://github.com/matrixorigin/matrixone/issues/31453) 指出，很多应用会专门捕获 1451 做清理或重试，20101 则会落入通用的内部错误处理。

[PR #35145](https://github.com/matrixorigin/matrixone/pull/35145) 在 `4.2-dev` 上修正父表 `RESTRICT` / `NO ACTION` 外键阻断路径。它不改变约束是否生效，而是让“正确拒绝”以客户端能识别的错误类型返回。

## 同一套外键语义，不能一半像 MySQL、一半像内部故障

原 issue 给出了很清晰的对照：

| 操作 | 修复前 MatrixOne | MySQL 8.0 |
| --- | --- | --- |
| 子表 INSERT/UPDATE 找不到父行 | 1452 / 23000 | 1452 / 23000 |
| DELETE 被引用的父行 | 20101 / HY000，带 internal 前缀 | 1451 / 23000 |
| UPDATE 被引用的父键 | 20101 / HY000，带 internal 前缀 | 1451 / 23000 |

所以问题不是约束引擎不知道发生了什么。它已经走到了“存在引用行，拒绝父表修改”的分支，只是出口把预期的完整性拒绝包装成了内部错误。

这个区别直接影响 ORM 和驱动。`23000` 表示 integrity constraint violation，调用方可以与唯一键冲突、子侧 1452 一起归入可预期的数据约束处理；`HY000` 加内部错误前缀则更像服务端异常，通常会触发完全不同的告警和重试策略。

## 修复同时落在共享错误映射和 DELETE assert 路由

最终代码把 `ErrFKRowIsReferenced` 的 MySQL 错误映射从 `ER_ROW_IS_REFERENCED` 改为 `ER_ROW_IS_REFERENCED_2`，对应 errno 1451，SQLSTATE 保持 `23000`，消息继续使用：

```text
Cannot delete or update a parent row: a foreign key constraint fails
```

父表 DELETE 的计划还有一处独立缺口。外键检查通过 `assert` 表达式阻止非空结果，最终代码为这条路补入 `foreignKeyRowIsReferencedAssert` 标记：

```go
BindFuncExprImplByPlanExpr(..., "assert", []*Expr{
    isEmptyExpr,
    errExpr,
    makePlan2StringConstExprWithType(foreignKeyRowIsReferencedAssert),
})
```

这样，DELETE 不再只生成一段正确消息却落入通用错误出口，而是与 UPDATE 一样进入明确的 1451 类型。子表缺父行仍走 1452，CASCADE、SET NULL 和 `foreign_key_checks` 开关也没有被合并成同一个错误。

23 个变更文件中有不少是分布式 SQL 与 restore golden。它们同步去掉通用内部错误前缀，证明这次变化覆盖自引用、多层外键和恢复后的约束路径；这些期望变化不代表级联行效果被重写。

## 回归要同时检查错误类型和失败后的行

新增 prepared DELETE 覆盖不仅断言 `mysql.MySQLError.Number == 1451`，还检查 SQLSTATE 为 `23000`、消息保持父表外键语义，并回读父行确认被拒绝的删除没有生效。`foreign_key_checks=0` 的对照则保留既有行为，避免为了修错误码把约束开关也固定成启用。

作者在 PR 中报告：`moerr` focused race 运行共 295 个 top-level/subtest 通过，planner 相关运行共 590 个通过，均为 `-race -count=5`；`go vet`、固定版本 `golangci-lint`、`make err-check`、格式和 diff 检查通过。这些是作者自测结果。

最终批准评审核对了固定候选的源码与 golden，确认 DELETE 和 UPDATE 使用同一 1451 类型，同时保留限制谓词、CASCADE、SET NULL 和子表独立错误；Exact Required CI 通过。评审没有独立启动 MatrixOne 或客户端，focused race 数字仍归为作者报告。

原 issue 中还有一次针对 main 上 #31472 的独立 QA：原始父 DELETE/UPDATE 和显式 RESTRICT 返回 1451/23000，子 INSERT 返回 1452，多行拒绝后数据保持不变，CASCADE 与 SET NULL 也通过。那次验收证明的是 main 的先前修复，不能倒写成这次 `4.2-dev` backport 的独立复测。

## 这次留下的检查项

- 外键回归同时检查 errno、SQLSTATE、消息前缀和失败后的行；只看消息文本或约束是否拒绝会漏掉协议分类错误。
- 父侧 1451、子侧 1452、CASCADE、SET NULL 和 `foreign_key_checks` 应分别保留对照，不能为统一兼容性而合并语义。
- backport 需要本分支的计划路由和 prepared DML 证据；main 的 QA 可以解释来源，但不能替代目标分支验收。
