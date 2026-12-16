---
title: "14 个兼容修复合成一个 PR，真正难的是边界没有互相踩：PR #34356 复盘"
date: 2026-12-14
draft: false
categories: ["开源贡献"]
tags: ["MatrixOne", "MySQL Compatibility", "PHP", "Upgrade Compatibility"]
description: "PR #34356 合入 14 个 PHP 8.4 / MySQL 8.0 兼容修复。单项行为并不复杂，真正困难的是合包后默认值重建、系统变量 DEFAULT、AES 分布式执行和版本化升级不能互相破坏。"
---

PHP 8.4 的 `mysqlnd` 兼容性不是一条“补上 MySQL 协议”就能完成的工作。`mysqli::stat()` 需要 `COM_STATISTICS`，PDO 二进制结果里的 `FLOAT 1.5` 不能因为 scale 错报变成 `2.0`，未定义用户变量应返回 `NULL`，而 `SHOW EVENTS` 即使没有行，也必须给出 MySQL 8.0 的 15 列元数据。

[PR #34356](https://github.com/matrixorigin/matrixone/pull/34356) 把 `4.2-dev` 上 14 个相互独立的修复按 commit 叠在一起，跟踪总单是 [issue #34155](https://github.com/matrixorigin/matrixone/issues/34155)。作者同时声明这批改动与另一个兼容批次 #34303 没有文件重叠。

这次复盘不能只列“支持了什么”。更值得记录的是：单项修复都合理，合包后仍然在默认值、变量语义、分布式调度和升级路径上暴露了四个交叉问题。

## 14 个修复分别补哪一层兼容性

| 分组 | Issue | 对外行为 |
| --- | --- | --- |
| 协议与事务 | #34277 | CN 实现 `COM_STATISTICS`，Proxy 顺序透传时保留事务状态，proxy-consumed slot 正常释放，pipelined 歧义代际对称 fail closed。 |
| 锁超时 | #29906 | 接入 `innodb_lock_wait_timeout` global/session alias；显式事务中的 `1205` 只回滚 statement workspace，设置该变量不隐式提交事务。 |
| 索引元数据 | #34281 | 保留每个 key part 的 `ASC`/`DESC`，在 `STATISTICS.COLLATION`、`SHOW INDEX` 和 `SHOW CREATE TABLE` 中一致呈现。 |
| 用户变量 | #25123 | 读取未定义 `@user_var` 返回 `NULL`，同时保留 plan-cache dependency tracking。 |
| ODKU | #34329 | `INSERT ... SELECT ... ON DUPLICATE KEY UPDATE` 接受 executor 默认宽度 VARCHAR image vector 与表声明宽度的差异，key/ordinal 校验不放松。 |
| DO / EXECUTE | #34347 | 执行 `DO expr [, expr] ...`，包括赋值和 prepared DO；未知或已释放的 statement handle 返回 `HY000/1243`。 |
| 空结果元数据 | #34360 | 空 `SHOW EVENTS` 返回 MySQL 8.0 的 15 个命名列，不再用占位 `"1"`。 |
| 二进制浮点 | #25097 | 未指定 scale 的 `FLOAT`/`DOUBLE` 返回 MySQL decimals 字节 `0x1f`，避免 PDO/MySQLi 把 `1.5` 四舍五入。 |
| 连接字符集 | #25239 | `SET NAMES ... COLLATE` 同步更新 `@@collation_connection`。 |
| AES | #28393 | CBC 模式缺失或过短 IV 返回类型化 MySQL 错误，不再静默返回 `NULL`。 |
| 临时表错误码 | #26684、#31451 | 缺失或不可访问的临时表返回 `42S02/1146`；只有同名持久表时，临时表删除返回 `42S02/1051`。 |
| 正则与日期 | #28305、#29331 | `REGEXP_REPLACE` 支持 capture backreference，`STR_TO_DATE` 支持 `%j` day-of-year。 |
| PROCESSLIST | #34348 | `INFORMATION_SCHEMA.PROCESSLIST.ID` 暴露数值连接 ID，支持按 `CONNECTION_ID()` 自查询。 |
| COLUMN_DEFAULT | #34336、#30991 | 使用 MySQL lexer 解引用存储的字符串默认值，并去掉显式 `COLLATE ...` 后缀。 |

其中 descending index 和 PROCESSLIST 都修改持久化视图，共用一次 `v4_0_6` 升级；历史 `v4_0_0`、`v4_0_1`、`v4_0_5` SQL 保持冻结，通过新 offset 刷新 sys 和已有 tenant，而不是改写已经发布过的迁移内容。

## 交叉问题一：让 AES 表达式不可折叠，为什么会改变旧表默认值

AES overload 调整后，表达式不再按原方式 fold。问题出在 copy ALTER 的表重建：实现可能从 SQL text 重新 bind 默认值，导致 released 版本里已经保存的 folded default 在新会话模式下得到不同结果，后续 INSERT 行为也随之变化。

最终方案不是重新把所有默认值强制 fold，而是对未修改列保留持久化的 bound `col.Default` 表达式。显式修改、删除、rename 或类型变化仍重新绑定；`ADD PRIMARY KEY` 提升列时则清掉已经失效的 `NULL` default。

验证从 released `v4.2.9` 创建带 folded `AES_ENCRYPT` default 的表开始，在同一数据目录升级候选版本，再执行 copy ALTER、切换 `aes-128-cbc` / `aes-256-cbc`、INSERT 和 restart。sys 与普通 tenant `acc_upg` 都走了一遍。这样测试的是“旧版本真实持久化的表达式能否跨版本继续执行”，不是只在新代码上重新建一张表。

## 交叉问题二：`DEFAULT` 和 `TRUE` 不能共用一个哨兵

原来的 `doSetVar` 用 boolean true 兼作 compiled-default 标记，于是 `SET SESSION innodb_lock_wait_timeout = DEFAULT` 与布尔表达式 `TRUE` 可能走同一条解释路径。对 timeout 来说，两者含义显然不同：前者要读取当前 global 值，后者应经过数值转换得到 1。

修复把 `*tree.DefaultVal` 语法节点和 `TRUE`/`FALSE` 字面量分开。session `DEFAULT` 从当前 account catalog 的 global 值重新解析，global `DEFAULT` 才回到编译默认值；布尔值进入 signed、unsigned、double setter 时仍做各自的 range check，成功后才发布转换后的值。

作者报告的跨 CN 对照很直观：global 改为 33 后，session `DEFAULT` 得到 33；global 自身使用 `DEFAULT` 时得到 120；`TRUE` 得到 1。迁移 replay 如果遇到尚未解析的 `DEFAULT` 或 `COLLATE DEFAULT`，则 pin 住并 fail closed，避免不同 CN 各自猜出不同结果。

## 交叉问题三：传播 AES mode，不等于把计划压回单 CN

初版为了让所有执行节点拿到一致的 `BlockEncryptionMode`，把原本可以多 CN 执行的 AES 查询强制放到单 CN，连默认 ECB 模式也受到影响。功能结果可能正确，但分布式 placement 被无条件改变了。

后续改成通过 process context 的 tag 18 传播 `BlockEncryptionMode`，保留普通 worker placement。测试同时覆盖默认 ECB 和 `aes-256-cbc`，确认非 ECB 不再靠单 CN 兜底。

这里的升级约束也不能省略：作者使用 same-binary two-CN cluster 验证 6/6 distributed plans、1,584 个 remote rows，并核对 ECB 与 CBC 的 ciphertext/plaintext pairs。仓库的 shutdown-upgrade 约定不允许 mixed-peer downgrade execution，所以这套证据不能外推成“新旧二进制混跑也支持”。

## 交叉问题四：迁移测试必须指出从哪个发布版本升上来

索引方向和 PROCESSLIST 的代码本身并不足以完成升级验收。评审当时无法把报告的升级运行追溯到 released artifact，hosted release-upgrade lane 又没有执行，因此缺少“旧 catalog 真实状态 → 新 offset → restart”的证据链。

补充验证明确选择 released `v4.2.9`，source commit 为 `6c05e42f9f660a207077b050b8ec285ccf3f8103`，其 catalog 位于 `v4_0_6` offset 5。候选版本在同一数据目录执行 offset `5 → 7`，再 restart，sys 与 `acc_upg` 合计报告 93/93 检查通过，另有 fresh HEAD 12/12。

检查内容不仅包括新 `DESC` index 能显示 `D`/`AD`，还包括历史 ordinary、RTREE、FULLTEXT、FULLTEXT2、IVFFLAT index 仍显示 `A`，旧视图被刷新，PROCESSLIST ID 为数值，以及已发布历史 SQL 保持 byte-identical。兼容迁移既要让新元数据出现，也不能把旧对象解释成另一种方向。

## 合包验证要保留证据边界

PR 初始分 chunk 验证了 owning Go packages 的普通测试与 `-race`、PHP 8.4.28 实测，以及 DO、CBC、Proxy 等 BVT。后续修复又补了 prepared DO 的 database remap、session SQL 恢复和 quote-aware view comment 处理。

作者在运行证据对应的 `559e7d9bec` 上报告：focused `-race -count=10` 覆盖 320 个 top-level 和 460 个 subtests，parser 另跑 1,090 + 2,490；full owning packages `-race` 为 4,363 + 7,500 subtests，另有更早的 12-package sweep。CGo vet、lint、write-conflict 和 2-CN migration probes 也均报告通过。

最终评审在 `2c08186c` 上确认四个 blocker 已关闭，并核对 source 与 release provenance，但**没有独立重跑 SQL、upgrade 或 two-CN tests**。该 head 的 Required CI 已通过；PR 当时仍落后于 `4.2-dev` tip，因此 approve 不等于已经完成最新分支集成或部署验收。

## 这次留下的检查项

- 合包 PR 除了逐 commit 验证，还要专门检查共享的默认值、session 状态、process 序列化和 catalog migration，文件不重叠不代表行为不交叉。
- 对 `DEFAULT` 这类语法、布尔字面量和运行时取值分别建模；对配置传播优先扩展上下文，不要顺手改变分布式 placement。
- 升级证据从明确 released artifact 起步，固定 source commit、catalog offset、两个 tenant 范围和 restart，并区分作者实测、评审核对与 hosted CI。
