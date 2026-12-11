---
title: "文件与 S3 监听"
description: "监听允许的本地目录或 S3 兼容存储桶（pull / webhook / poll 三种模式），实现去重与有界并发投递。"
doc_id: triggers.watches
verified_release: '1.1.0'
channel: stable
contract_ids: []
---

# 文件与 S3 监听

Watch 支持监听**服务器本地挂载目录**（`source.type: "local"`）或 **S3 兼容对象存储桶**（`source.type: "s3"`，绑定项目内的 `s3` 资源），在文件/对象新增、变更或删除时触发实时**脚本或工作流**（不支持 endpoint 目标）。

先明确四条边界：

- **本地目录白名单**：本地 watch 必须通过 `VIAT_WATCH_ROOTS` 显式允许绝对根目录，未设置时仅禁用**本地**目录监听；**S3 watch 不受 `VIAT_WATCH_ROOTS` 限制**，未设置时同样正常运行。
- **权限门槛**：读取接口（`list`、`show`、`events`、`health`）要求项目成员资格；写接口（`create`、`update`、`delete`、`rotate-token`）要求编辑权限（`Owner` / `Admin` / `Developer`，`Operator` 返回 `403`）。
- **凭据隔离**：S3 / AMQP 凭据绝不进入脚本。脚本从 `inputs.file` 获取对象元信息，并通过 `ctx.resources.<s3_resource>.get(file["key"])` 或 `.download(...)` 读取内容。
- **保留路径前缀**：`/p/:slug/_watch` 为平台保留前缀，专用于 S3 Webhook 接收入口（`POST /p/:slug/_watch/s3/:name`）。

## S3 三种发现模式

当 `source.type` 为 `"s3"` 时，根据网络拓扑与桶规模在 `source.mode` 中三选一：

| 模式 | 适用场景 | 纯出站（适合内网）？ | 桶/队列侧配置 |
| --- | --- | --- | --- |
| `pull` | 内网部署、云端无法回调，或十万级以上大桶 | **是** | 将桶事件投递到 AMQP/RabbitMQ 队列（RustFS / MinIO）或阿里云 MNS/SMQ 队列（阿里云 OSS） |
| `webhook` | 服务公网可达，或内网自建 RustFS/MinIO 直推回调 | 否（入站 HTTP） | 在桶通知 / SNS / EventBridge 配置目标 URL `/p/:slug/_watch/s3/:name` 及 Token |
| `poll` | 小前缀（对象数 < `max_entries`）、不便配置桶通知时 | **是** | 无需桶侧配置——集群内按 `reconcile_secs` 由单个实例分页执行 `ListObjectsV2` |

`pull` 与 `webhook` 统一支持以下事件格式标准化：

- 标准 S3 / MinIO / RustFS（`Records[].eventName = s3:ObjectCreated:*` / `s3:ObjectRemoved:*`、`s3:TestEvent`）
- 火山引擎 TOS（`Records[].eventName = tos:ObjectCreated:*` / `tos:ObjectRemoved:*`）
- AWS SNS 信封（仅对通过 `outbound_guard` 的 HTTPS `*.amazonaws.com` / `*.amazonaws.com.cn` 自动确认 `SubscriptionConfirmation`，并解包 `Notification`）
- 阿里云 OSS 经典 JSON / MNS Base64 正文（`events[].oss`）及 EventBridge CloudEvents
- 简洁通用 JSON（`{"bucket","key","event",...}`）

## 创建示例

### 本地目录监听

省略 `source.type` 时默认 `"local"`，与历史请求完全兼容：

```http
POST /projects/demo/watches
Authorization: Bearer <console-token>
Content-Type: application/json

{"name":"incoming","source":{"type":"local","path":"/srv/viat-input","recursive":true,"max_depth":3},"on":["created","modified"],"filter":{"include":["**/*.json"],"exclude":["**/*.tmp"],"min_size":1},"timing":{"settle_secs":5,"reconcile_secs":300,"max_fires_per_tick":50,"max_concurrent_runs":4,"max_entries":20000},"target":{"kind":"script","name":"ingest"},"inputs":{},"enabled":false}
```

### S3 监听 — `pull` 模式（AMQP / RustFS 或 阿里云 MNS / OSS）

AMQP 传输（复用项目内已有的 `amqp` 资源）：

```http
POST /projects/demo/watches
Authorization: Bearer <console-token>
Content-Type: application/json

{"name":"rustfs-ingest","source":{"type":"s3","resource":"rustfs","prefix":"incoming/","mode":"pull","pull":{"transport":"amqp","resource":"rabbitmq","queue":"bucket-events"}},"on":["created","modified"],"filter":{"include":["**/*.csv"]},"target":{"kind":"script","name":"ingest"},"inputs":{},"enabled":true}
```

阿里云 MNS 传输（使用 HMAC-SHA1 签名长轮询，默认复用所绑 `s3` 资源的 AccessKey / SecretKey / STS Token）：

```json
{
  "name": "oss-mns-ingest",
  "source": {
    "type": "s3",
    "resource": "aliyun-oss",
    "prefix": "drop/",
    "mode": "pull",
    "pull": {
      "transport": "aliyun_mns",
      "endpoint": "https://<account-id>.mns.<region>.aliyuncs.com",
      "queue": "oss-events",
      "wait_secs": 15
    }
  },
  "on": ["created", "modified"],
  "target": { "kind": "script", "name": "ingest" }
}
```

### S3 监听 — `webhook` 模式

```json
{
  "name": "s3-hook",
  "source": {
    "type": "s3",
    "resource": "my-s3",
    "prefix": "incoming/",
    "mode": "webhook",
    "webhook": { "verify_head": false }
  },
  "on": ["created", "modified", "deleted"],
  "target": { "kind": "script", "name": "ingest" }
}
```

创建响应会返回 `webhook_url`（`/p/<slug>/_watch/s3/<name>`）以及**仅展示一次**的 `webhook_token`（`vw_...`）。后续 `GET` 仅返回 `webhook_url`，不再回显 Token。需要轮换时调用 `POST /projects/<slug>/watches/<name>/rotate-token`，旧 Token 立即失效。

对端向 `POST /p/<slug>/_watch/s3/<name>` 推送时，可通过 `Authorization: Bearer <token>`、`X-Viat-Watch-Token: <token>` 或 `?token=<token>` 鉴权。命中的事件会先持久化入 `watch_events` 并立即返回 `202 Accepted`（`{"ok":true,"accepted":...,"deduped":...,"filtered":...}`），再由后台任务按 `max_concurrent_runs` 限流执行。

### S3 监听 — `poll` 模式

```json
{
  "name": "s3-poll",
  "source": {
    "type": "s3",
    "resource": "my-s3",
    "prefix": "small-drop/",
    "mode": "poll",
    "poll": { "initial_baseline": "skip" }
  },
  "on": ["created", "modified", "deleted"],
  "timing": { "reconcile_secs": 60, "max_entries": 20000 },
  "target": { "kind": "script", "name": "ingest" }
}
```

默认 `initial_baseline: "skip"` 时，首次扫描只建立存量快照而不触发事件；后续扫描按 `ETag` 识别同秒覆盖（`modified`），按 vanish-ratio 保护识别删除（`deleted`）。若对象数超过 `max_entries`，实例会标记为 `degraded` 而非处理截断列表。

## 字段与替换语义

| 字段 | 默认/条件 |
| --- | --- |
| `name` | 必填、非空白，不可包含 `/` 或 `\`。 |
| `source.type` | `"local"`（默认）或 `"s3"`。 |
| `source.path` | `local` 必填绝对路径，保存时按 `VIAT_WATCH_ROOTS` 校验。 |
| `source.resource` | `s3` 必填，指向项目内已存在的 `s3` 资源。 |
| `source.prefix` | `s3` 可选对象前缀（自动去除前导 `/`，拒绝 `..`）。 |
| `source.mode` | `s3` 必填：`"pull"`、`"webhook"` 或 `"poll"`。 |
| `source.pull` | `pull` 必填：`{transport: "amqp"\|"aliyun_mns", queue, resource?, endpoint?, wait_secs? (1–30，默认 15)}`。 |
| `source.webhook` | `webhook` 可选：`{verify_head: false}`。 |
| `source.poll` | `poll` 可选：`{initial_baseline: "skip"\|"fire"}`（默认 `"skip"`）。 |
| `source.recursive` / `max_depth` | 默认 `true` / `null`（不限；设置时 ≥1）。 |
| `on` | 默认 `["created","modified"]`，非空，可选 `created`、`modified`、`deleted`。 |
| `filter` | `include`/`exclude` glob（exclude 优先）、`min_size`/`max_size`（S3 删除事件若不含大小会跳过大小过滤）。 |
| `timing.settle_secs` | `local` 默认 `5`，`s3` 默认 `0`（≥0）。 |
| `timing.reconcile_secs` | 默认 `300`（≥5）；本地为对账周期，S3 `poll` 为轮询周期。 |
| `timing.max_fires_per_tick` | 默认 `50`（≥1）；S3 `poll` 超额变更会留到下一轮处理而不会丢失。 |
| `timing.max_concurrent_runs` | 默认 `4`（≥1）。 |
| `timing.max_entries` | 默认 `20000`（≥1）；本地扫描与 S3 `poll` 上限。 |
| `target` | 必填已存在的 `{kind: "script"\|"workflow", name}`。 |
| `inputs` | 可选 JSON 对象，运行时与 `file` 合并。 |
| `enabled` | 默认 `true`。 |

`PUT …/watches/<name>` 为整体替换。修改 S3 watch 的 `source.type`、`source.resource`、`source.prefix` 或 `source.mode` 时，会自动重置 S3 轮询快照状态，避免旧前缀下的键被误报为删除。保持 `webhook` 模式更新时会保留原 Token，从其他模式切换到 `webhook` 时会签发新 Token。

仓库同步支持在 `watches/<name>.yaml` 中声明本地与 S3 watch（`viat pull` / `viat push --only watches`）；被 S3 watch 引用的 `s3` 与 `amqp` 资源都会在 `GET /projects/<slug>/resources/<name>/usage` 的 `triggers` 中显示为 `trigger_kind: "watch"`。

## 投递与脚本输入

目标收到常量 `inputs` 与保留字段 `file`：

- **本地 watch**：`{path, abs_path, name, ext, size, modified_at, event}`。
- **S3 watch**：`{source: "s3", resource, bucket, key, path, name, ext, size, etag, modified_at, event, raw_event}`。

```python
# @resource my-s3
def main(ctx, file):
    if file["event"] == "deleted":
        return {"deleted": file["key"]}
    text = ctx.resources["my-s3"].get_text(file["key"])
    return {"key": file["key"], "bytes": len(text), "etag": file.get("etag")}
```

投递与观测要点：

- 事件在 `watch_events` 中按 `(watch_id, rel_path, version)` 去重，实例异常退出后最多重试 3 次——**脚本副作用必须幂等**。
- `GET /projects/<slug>/watches/<name>/events` 返回历史记录（含可选 `etag` 与 `raw_event`）。
- `GET /projects/<slug>/watches/<name>/health` 返回 `summary: "serving" | "stalled"` 及各实例状态（`ok` / `degraded` / `unavailable`）、`last_scan_at` 与 `last_error`。

## 核验依据

基于 Viat `1.12.0` 核验：`crates/viat-api/src/handlers/watches.rs`、`watcher/{mod,scan,filters,s3,s3_events,s3_poll,s3_pull}.rs`、`crates/viat-db/migrations/0168_s3_watches.sql`、`crates/viat-db/src/watches.rs`、`crates/viat-api/tests/it/s3_watch_flow.rs`、`crates/viat-cli/src/repo/watches.rs` 与 `web/src/pages/watches/`。
