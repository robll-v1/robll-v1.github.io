---
title: "STR_TO_DATE 修对了，为什么旧生成列却可能被改错：PR #34802 复盘"
date: 2026-12-18
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "STR_TO_DATE", "Generated Column", "MySQL Compatibility"]
description: "PR #34802 补齐 PHP/MySQL 兼容行为，也通过保留旧 catalog 的表达式绑定，避免 STR_TO_DATE 修复在 TRUNCATE 和 ALTER COPY 中改写旧生成列语义。"
---

旧表中的一个日期生成列，定义没有改，只把输入列从 `VARCHAR(32)` 扩到 `VARCHAR(64)`，生成值却可能从 2 月 20 日变成 2 月 29 日。评审在 [PR #34802](https://github.com/matrixorigin/matrixone/pull/34802) 的 COPY 重绑定路径上给出了这个反例：

```sql
CREATE TABLE legacy_t (
  id INT PRIMARY KEY,
  raw VARCHAR(32),
  g DATE GENERATED ALWAYS AS
    (STR_TO_DATE(raw, '%Y-%m-%d %j')) STORED
);
INSERT INTO legacy_t (id, raw) VALUES (1, '2024-02-20 060');

ALTER TABLE legacy_t
  CHANGE COLUMN raw raw VARCHAR(64), ALGORITHM=COPY;
```

这里同时存在两个都正确、但不能混用的结果：v4.2.9 持久化下来的旧绑定会消费 `%j`，却不把它应用到已解析的月日，所以 `g` 是 `2024-02-20`；新 SQL 按 MySQL 的第 60 天解析，结果应是闰日 `2024-02-29`。初版兼容修复在扩宽输入列时重新绑定未修改的 `g`，把旧表也切到了新日历语义。

这个 PR 从 main 向 `4.2-dev` 回移一组 PHP 8.4 / MySQL 8.0 兼容修复，包括 `INVISIBLE` 拒绝、`JSON_DEPTH`、`STR_TO_DATE`、声明 collation 展示和临时表 `SHOW` 元数据。真正困难的部分不是再支持几个格式符，而是让新语义只作用于新绑定。

## `%j` 的行为升级，不能靠同一条 SQL 文本判断新旧

最终执行器增加了 week/day-of-year 解析：`%j` 可以覆盖直接解析的月日，week 与 weekday 再继续覆盖前面的结果；`%W`、`%a`、`%w`、`%U`、`%u`、`%V`、`%v`、`%X`、`%x` 也进入同一套 calendar 解析。

新旧计划通过 `STR_TO_DATE` 的第三个内部参数区分。SQL 用户只写两个参数，第三个参数是 binder 添加的返回类型标记：

```text
旧 catalog：str_to_date(raw, format, typed NULL) -> 保留 released calendar 行为
新绑定：    str_to_date(raw, format, typed zero) -> 启用 ordinal / week 解析
```

执行器用第三个参数是否 `IsConstNull` 选择路径，函数 ID 和既有 overload 身份不需要整体替换。binder 对运行时才确定的 format 默认绑定 `DATETIME(6)`，避免因为 format 不是常量而丢掉时间部分。

这也给出了 planner 修复必须保持的结构。以 COPY 扩宽为例：

```text
改前的旧绑定：
  str_to_date(Col(raw, VARCHAR(32)), '%Y-%m-%d %j', NULL:DATE)

初版错误重绑定：
  str_to_date(Col(raw, VARCHAR(64)), '%Y-%m-%d %j', zero:DATE)

最终保留：
  str_to_date(Col(raw, VARCHAR(64)), '%Y-%m-%d %j', NULL:DATE)

显式重定义 g：
  str_to_date(Col(raw, VARCHAR(64)), '%Y-%m-%d %j', zero:DATE)
```

输入列位置和新类型仍要更新，但不能顺手把持久化的版本标记更新掉。

## 两次评审把问题从函数执行器推到了 schema 生命周期

第一次评审指出，单测通过并不能覆盖 TRUNCATE。`4.2-dev` 的 TRUNCATE 会通过 `SHOW CREATE` 重建表；如果只输出原始 CHECK SQL，再交给新 binder，旧表达式的日历模式就会改变。最终代码增加面向重建的 `ConstructCreateTableSQLForTruncate`，让 replay 携带继承的生成列、CHECK 和表默认元数据，而不是把展示 SQL 当成一份全新的建表请求。

同一次评审还抓到另一个 replay 缺口：列声明为 `utf8mb4_general_ci`，表尾却输出隐式的 `utf8mb4_bin` 时，省略列级 collation 会让重放后的定义漂移。最终 `SHOW CREATE` 与 TRUNCATE 分别处理“展示时可省略的冗余声明”和“重建时必须保留的原始默认”，不能用同一条简化规则。

第二次评审进一步把反例推进到 same-name COPY `CHANGE COLUMN`。最终 `rebindGeneratedInputs` 做了三件事：

- 识别哪些被引用列真的改变了类型，并 remap 旧表达式中的列位置；
- 对带旧 calendar 标记的表达式，在 legacy context 中重绑，再用 remap 后的 stored tree 保留 fresh bind 无法重建的绑定信息；
- 无法证明替换等价时失败关闭；只有显式重定义生成列才明确切到新绑定。

因此，“DDL 文本没改”不是唯一判断依据，“旧绑定能否被证明保留”才是。

## 同批兼容修复各自有明确边界

`JSON_DEPTH` 在 ByteJSON 上迭代遍历，scalar、JSON null 和空容器深度为 1，每进入一层 object/array 增加 1，不为计算深度再构造一棵通用 JSON 树。文本中的 malformed JSON 映射为 MySQL `3141` / SQLSTATE `22032`；prepared 参数还保留来源类型检查，不能把整数、二进制等参数的 wire bytes 都当成 JSON 文本再解释。函数注册保持 main 的 ID `584`、overload `0`，避免分支回移另造持久化身份。

`SHOW FULL COLUMNS` 则不能只读 `mo_columns.atttyp`：released selector 无法表达所有声明过的 collation。最终代码从保存的 `CREATE TABLE` 元数据解析列级和表级声明，同时保持 `information_schema.COLUMNS` 的既有 selector 语义。临时 CTAS 表的 `SHOW COLUMNS` / `DESC` 使用解析后的物理临时表名，并对拼入 catalog 查询的标识符做 SQL literal quoting；类型展示也不再给 `FLOAT` / `DOUBLE` 拼出 `(0)`。

对于尚未支持的列级 `INVISIBLE`，CREATE 和 ALTER 现在直接报 `not supported: invisible columns`，不再接受语法后悄悄创建可见列。`STR_TO_DATE` 的 row-scoped warning `1411` 仍明确留待后续处理，不能把这个 PR 写成完整的 MySQL 日期诊断兼容。

## 验证最关键的是旧行、新行和 fresh control 同时存在

最终新增的 embedded regression 覆盖了四种结果：旧绑定表在 COPY 前得到 `2024-02-20`；COPY 后旧行不变，新插入行仍得到 `2024-02-20`；同 DDL 新建的表得到 `2024-02-29`；显式 `MODIFY` 生成列后，旧行重算和后续插入都切到 `2024-02-29`。这个对照同时防止“旧语义丢失”和“所有新定义也被锁死在旧语义”两类回归。

作者在 PR 评论中报告，使用 official v4.2.9 停止升级、执行上述 COPY、再重启后，旧表三行均为 `2024-02-20`，fresh 表保持 `2024-02-29`。同一评论说明升级二进制基于 pre-amend 提交，和修正提交只相差测试中的 timeout；最终批准评审明确指出，它没有独立匹配这个 pre-amend 二进制，也没有独立执行 Go、SQL 或 PHP 测试。PR body 中 PDO / MySQLi、text / native prepared 对 MySQL 8.0.46 的 78 项对照，以及后续 exact-HEAD 的 embedded 重跑，同样应归为作者报告；批准评审独立核对的是源码和 Required CI。

原始兼容矩阵见 [issue #34155](https://github.com/matrixorigin/matrixone/issues/34155)。

## 这次留下的检查项

- 修改函数执行语义时，同时检查 catalog 中已有的 bound expression；SQL 原文相同不代表绑定的版本语义相同。
- 对 TRUNCATE、ALTER COPY、DUMP/LOAD 分别验证旧行重算、新行写入和 fresh-definition control，显式重定义才可以切换语义。
- 元数据修复要区分展示与可执行 replay：collation、generated expression、CHECK 和临时表物理名都不能在往返中漂移。
