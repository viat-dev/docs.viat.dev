---
title: "File & S3 watches"
description: "Watch allowed local directories or S3-compatible buckets (pull, webhook, or poll) with deduplicated, bounded delivery."
doc_id: triggers.watches
verified_release: '1.1.0'
channel: stable
contract_ids: []
---

# File & S3 watches

A watch observes either a **local mounted directory** (`source.type: "local"`)
or an **S3-compatible object storage bucket** (`source.type: "s3"`, backed by a
project `s3` resource) and runs a live **script or workflow** when objects
appear, change, or disappear. It has no endpoint target.

Key boundaries up front:

- **Local watches** require the deployment to explicitly allow absolute roots
  via `VIAT_WATCH_ROOTS`; unset disables *local* filesystem watches only.
  **S3 watches** do not require `VIAT_WATCH_ROOTS` and run even when it is
  unset.
- **Permissions**: read routes (`list`, `show`, `events`, `health`) require
  project membership; write routes (`create`, `update`, `delete`,
  `rotate-token`) require an editor role (`Owner`, `Admin`, or `Developer` —
  `Operator` is rejected with `403`).
- **Secret isolation**: S3/AMQP credentials never reach the target script.
  Scripts receive object metadata in `inputs.file` and read bytes through
  `ctx.resources.<s3_resource>.get(file["key"])` or `.download(...)`.
- **Reserved route prefix**: `_watch` is reserved under `/p/:slug/` for
  platform-hosted S3 webhook ingress (`POST /p/:slug/_watch/s3/:name`).

## S3 discovery modes

When `source.type` is `"s3"`, choose one of three discovery modes in
`source.mode` to match your network topology and bucket size:

| Mode | Best for | Outbound only? | Bucket/queue setup |
| --- | --- | --- | --- |
| `pull` | Intranet deployments where cloud object stores cannot push webhooks inward; large buckets (100k+ keys) | **Yes** | Route bucket events into an AMQP/RabbitMQ queue (RustFS / MinIO) or Aliyun MNS/SMQ queue (Aliyun OSS) |
| `webhook` | Reachable deployments or internal S3/RustFS pushing directly to Viat | No (inbound HTTP) | Point bucket notification / SNS / EventBridge at `/p/:slug/_watch/s3/:name` with the watch's bearer token |
| `poll` | Small prefixes (< `max_entries`) when bucket notification setup is unavailable | **Yes** | None — single cluster instance runs paginated `ListObjectsV2` on `reconcile_secs` |

Supported notification envelopes for `pull` and `webhook`:

- Standard S3 / MinIO / RustFS (`Records[].eventName = s3:ObjectCreated:*` / `s3:ObjectRemoved:*`, `s3:TestEvent`)
- Volcengine TOS (`Records[].eventName = tos:ObjectCreated:*` / `tos:ObjectRemoved:*`)
- AWS SNS envelopes (`SubscriptionConfirmation` auto-confirmed only over HTTPS `*.amazonaws.com` / `*.amazonaws.com.cn` passing `outbound_guard`, and `Notification` unwrapped)
- Aliyun OSS classic JSON / Base64-encoded MNS body (`events[].oss`) and EventBridge CloudEvents
- Simple generic JSON (`{"bucket","key","event",...}`)

## Creation examples

### Local filesystem watch

`source.type` defaults to `"local"` when omitted, preserving legacy payloads:

```http
POST /projects/demo/watches
Authorization: Bearer <console-token>
Content-Type: application/json

{"name":"incoming","source":{"type":"local","path":"/srv/viat-input","recursive":true,"max_depth":3},"on":["created","modified"],"filter":{"include":["**/*.json"],"exclude":["**/*.tmp"],"min_size":1},"timing":{"settle_secs":5,"reconcile_secs":300,"max_fires_per_tick":50,"max_concurrent_runs":4,"max_entries":20000},"target":{"kind":"script","name":"ingest"},"inputs":{},"enabled":false}
```

### S3 watch — `pull` mode (AMQP / RustFS or Aliyun MNS / OSS)

AMQP transport (reuses an existing `amqp` resource):

```http
POST /projects/demo/watches
Authorization: Bearer <console-token>
Content-Type: application/json

{"name":"rustfs-ingest","source":{"type":"s3","resource":"rustfs","prefix":"incoming/","mode":"pull","pull":{"transport":"amqp","resource":"rabbitmq","queue":"bucket-events"}},"on":["created","modified"],"filter":{"include":["**/*.csv"]},"target":{"kind":"script","name":"ingest"},"inputs":{},"enabled":true}
```

Aliyun MNS transport (signs requests with HMAC-SHA1 reusing the bound `s3`
resource's AccessKey/SecretKey/STS token):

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

### S3 watch — `webhook` mode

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

The `POST` response returns `webhook_url` (`/p/<slug>/_watch/s3/<name>`) and a
**one-time** `webhook_token` (`vw_...`). Subsequent `GET` calls include
`webhook_url` and omit `webhook_token`. Call
`POST /projects/<slug>/watches/<name>/rotate-token` to rotate the token
(the previous token is rejected immediately).

Send notifications to `POST /p/<slug>/_watch/s3/<name>` with the token in
`Authorization: Bearer <token>`, `X-Viat-Watch-Token: <token>`, or
`?token=<token>`. Matching events are persisted to `watch_events` and return
`202 Accepted` (`{"ok":true,"accepted":...,"deduped":...,"filtered":...}`),
then drained asynchronously bounded by `max_concurrent_runs`.

### S3 watch — `poll` mode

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

With `initial_baseline: "skip"` (default), the first scan snapshots existing
objects without firing events; subsequent scans fire `created`, `modified`
(including same-second overwrites detected via `ETag`), and `deleted`
(guarded by the vanish-ratio check). Exceeding `max_entries` marks the watch
`degraded` rather than processing a truncated listing.

## Fields and replacement semantics

| Field | Default / condition |
| --- | --- |
| `name` | Required, non-blank, no `/` or `\`. |
| `source.type` | `"local"` (default) or `"s3"`. |
| `source.path` | Required absolute path for `local`; validated against `VIAT_WATCH_ROOTS` at save. |
| `source.resource` | Required existing `s3` resource name for `s3`. |
| `source.prefix` | Optional key prefix for `s3` (leading `/` trimmed, `..` rejected). |
| `source.mode` | Required for `s3`: `"pull"`, `"webhook"`, or `"poll"`. |
| `source.pull` | Required for `pull`: `{transport: "amqp"\|"aliyun_mns", queue, resource?, endpoint?, wait_secs? (1–30, default 15)}`. |
| `source.webhook` | Optional for `webhook`: `{verify_head: false}`. |
| `source.poll` | Optional for `poll`: `{initial_baseline: "skip"\|"fire"}` (default `"skip"`). |
| `source.recursive` / `max_depth` | Default `true` / `null` (unlimited; ≥1 when set). |
| `on` | Default `["created","modified"]`; non-empty subset of `created`, `modified`, `deleted`. |
| `filter` | `include`/`exclude` globs (exclude wins), `min_size`/`max_size` (S3 delete notifications without size skip size bounds). |
| `timing.settle_secs` | Default `5` for `local`, `0` for `s3` (≥0). |
| `timing.reconcile_secs` | Default `300` (≥5); local reconcile interval or S3 `poll` interval. |
| `timing.max_fires_per_tick` | Default `50` (≥1); excess S3 `poll` changes defer cleanly to the next tick. |
| `timing.max_concurrent_runs` | Default `4` (≥1). |
| `timing.max_entries` | Default `20000` (≥1); local scan or S3 `poll` ceiling. |
| `target` | Required existing `{kind: "script"\|"workflow", name}`. |
| `inputs` | Optional JSON object merged with `file`. |
| `enabled` | Default `true`. |

`PUT …/watches/<name>` replaces the configuration. Changing `source.type`,
`source.resource`, `source.prefix`, or `source.mode` resets S3 poll snapshot
state so keys from the previous location are not treated as deletions. In
webhook mode, existing tokens are preserved across `PUT` unless switching into
webhook mode from another mode.

Repository sync supports both local and S3 watches in `watches/<name>.yaml`
(`viat pull` / `viat push --only watches`), and both `s3` and `amqp` resources
referenced by S3 watches appear under `triggers` (`trigger_kind: "watch"`) in
`GET /projects/<slug>/resources/<name>/usage`.

## Delivery and script input

The target receives constant `inputs` plus the reserved `file` object:

- **Local watch**: `{path, abs_path, name, ext, size, modified_at, event}`.
- **S3 watch**: `{source: "s3", resource, bucket, key, path, name, ext, size, etag, modified_at, event, raw_event}`.

```python
# @resource my-s3
def main(ctx, file):
    if file["event"] == "deleted":
        return {"deleted": file["key"]}
    text = ctx.resources["my-s3"].get_text(file["key"])
    return {"key": file["key"], "bytes": len(text), "etag": file.get("etag")}
```

Delivery semantics:

- Events are deduplicated in `watch_events` by `(watch_id, rel_path, version)`
  and retried up to 3 attempts on instance crashes — **side effects must be
  idempotent**.
- `GET /projects/<slug>/watches/<name>/events` returns event rows including
  optional `etag` and `raw_event`.
- `GET /projects/<slug>/watches/<name>/health` reports `summary: "serving" | "stalled"`
  and per-instance `status` (`ok` / `degraded` / `unavailable`), `last_scan_at`,
  and `last_error`.

## Verification basis

Verified against Viat `1.12.0`: `crates/viat-api/src/handlers/watches.rs`,
`watcher/{mod,scan,filters,s3,s3_events,s3_poll,s3_pull}.rs`,
`crates/viat-db/migrations/0168_s3_watches.sql`,
`crates/viat-db/src/watches.rs`, `crates/viat-api/tests/it/s3_watch_flow.rs`,
`crates/viat-cli/src/repo/watches.rs`, and `web/src/pages/watches/`.
