---
title: "CLI：admin"
description: "Viat 1.1.0 admin 的完整语法、逐命令权限、输出、副作用与恢复。"
doc_id: cli.admin
verified_release: '1.1.0'
channel: stable
contract_ids: ["cli.admin.usage"]
---

# CLI：admin

先读 [CLI 总览](overview.md)：会话/目录、退出约定、角色边界、合成占位 ID 和执行授权规则在其中统一定义。本页逐叶补充例外；以下命令不是按顺序执行的脚本。

- [viat admin usage](#viat-admin-usage)

## viat admin usage

**前提与权限。** 平台 Admin/Owner；项目角色不能赋予此平台权限。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat admin usage [OPTIONS]
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | 否；条件必填见行为; `false` | — | — |

Clap 参数组（literal metadata）：`{"arguments":["json"],"id":"Usage","multiple":true,"required":false}`

**输入、行为与副作用。** GET /admin/usage 汇总全平台资源占用：各在线 viat-api 节点的系统与运行态指标（CPU%、负载、RSS/内存、cgroup v2 限额、磁盘、DB 连接池、Worker 池、资源连接池、WebSocket、异步任务、日志订阅）、PostgreSQL 总库体积与 Top 表（将 line_logs_* 等分区表汇总到父表）、集群合计，以及按项目的存储与运行态占用。要求未限定项目的平台 Admin/Owner 凭据，拒绝项目限定 PAT。

**实际输出与退出。** 文本打印集群摘要、Instances 表、前 10 张数据库大表（超出时提示用 --json 查看全部）及 Projects 占用表；--json 输出完整 AdminUsageResponse；尚未上报快照的对等节点显示 -；成功退出 0。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat admin usage --json
```

**失败处理、验证与清理。** 403 表示缺少平台 Admin/Owner 权限或使用了项目限定 PAT。只读运维视图，不会重启节点、清理连接池或执行数据库维护。

## 核验依据

语法来自固定 Clap 合同与 main.rs；行为/权限核对以下源文件，路径相对产品仓库根。

- `crates/viat-cli/src/commands/admin.rs`
- `crates/viat-api/src/handlers/usage.rs`
- `crates/viat-api/src/system_stats.rs`
- `crates/viat-db/src/usage.rs`
