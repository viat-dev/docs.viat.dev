---
title: 'wait_callback step'
description: 'Submit an external long-running job, suspend the workflow and resume on progress and final callbacks.'
doc_id: workflow.step.wait_callback
verified_release: '1.1.0'
channel: stable
---

# wait_callback step

`wait_callback` delegates long-running computation to an external scheduler (such as Slurm, Nextflow, Kubernetes Jobs or a remote compute service), frees the local worker and suspends the workflow in `waiting` status. When the external job calls back with its capability token, the engine replays completed steps from durable checkpoints and continues execution.

| Field | Required, default and valid values |
| --- | --- |
| `id` | Required string `[a-z][a-z0-9_]*`, globally unique in this definition. |
| `wait_callback.submit` | Required project script asset reference (bare name or `folder/name`) that submits the external job. |
| `wait_callback.on_cancel` | Optional project script asset reference; when a `waiting` run is cancelled, the platform invokes it asynchronously with a 30-second cap to cancel the remote job. |
| `wait_callback.timeout` | Required wait duration string supporting `s`/`m`/`h`/`d` (e.g. `30m`, `24h`, `7d`), bounded by `10s` to `VIAT_MAX_CALLBACK_TIMEOUT_SECS` (default 7 days). |
| `wait_callback.heartbeat_timeout` | Optional heartbeat duration string using the same syntax and bounds, and never greater than `timeout`. Missing progress heartbeats raise `callback_heartbeat_timeout`. |
| `wait_callback.hold_concurrency` | Optional boolean, default `true`. When `true`, the run keeps its `concurrency_key` slot while `waiting`; set `false` to release the slot during external wait. |
| `args` | Optional mapping, default `{}`; resolved arguments passed to `submit` and forwarded as `args` to `on_cancel`. |
| `retry` | Optional retry policy; see [Workflow errors and retries](../error-handling.md). |
| `on_error` | Default `fail`; accepts `fail`, `continue` or `{catch: [...]}`. |

> [!NOTE]
> `wait_callback` is valid only in **asynchronous runs** (`X-Viat-Async: true`, always-async endpoints, `ctx.tasks.enqueue` or detached test runs) at the top level or inside `if` / `catch` branches. The parser rejects `wait_callback` inside `parallel`, `for_each`, `while`, `until` or nested child workflows; synchronous HTTP runs fail if they reach the step.

## Submit script and callback context

When `submit` runs, the platform injects a fresh 256-bit capability token and callback URLs:

- Python / TypeScript / Lua: `ctx.callback` exposes `id`, `token`, `progress_url`, `complete_url` and `fail_url` (full URLs when `VIAT_PUBLIC_URL` is configured, otherwise relative `/p/{slug}/_callbacks/...` paths).
- Shell: the `VIAT_CALLBACK` environment variable carries the same fields as JSON.

The token is automatically redacted from line logs. External workers authenticate callback calls via `Authorization: Bearer <token>` or `X-Viat-Callback-Token: <token>`; missing tokens, invalid tokens and unknown callback IDs all return `404`.

## External callback protocol

| Endpoint | Request body | Behavior and idempotency |
| --- | --- | --- |
| `POST /p/{slug}/_callbacks/{id}/progress` | `{"percent": 45, "message": "aligning", "logs": ["line 1"]}` (all optional; `percent` in `0..=100`, up to 100 lines / 64 KiB of `logs` per request) | Refreshes `last_heartbeat_at`, updates run progress and appends `logs` to the active step's live line logs. Terminal callbacks answer `409 conflict`. |
| `POST /p/{slug}/_callbacks/{id}/complete` | `{"output": {...}}` (2 MiB serialized limit; store large artifacts in object storage and pass keys) | Writes the step checkpoint and re-enqueues the workflow. The value binds to `$id.output`. Retries are idempotent (`200 already_completed`); conflicting terminal states return `409 conflict`. |
| `POST /p/{slug}/_callbacks/{id}/fail` | `{"code": "oom", "message": "killed", "retryable": false}` (all optional) | Writes a failed checkpoint and wakes the workflow to evaluate `retry` / `on_error`. Retries are idempotent (`200 already_failed`). |

The callback row is inserted as `pending` before `submit` runs: even if the external system calls `/complete` before `submit` returns, the engine consumes that result without losing the wakeup.

## Cancellation and reverse control

Cancelling a `waiting` run via the console API or `ctx.tasks.cancel` atomically marks both the run and the callback `cancelled`. When `on_cancel` is configured, a background task invokes it with a 30-second timeout and passes:

```json
{
  "run_id": "0194b1c2-...",
  "step_id": "run_pipeline",
  "submit_output": {"job_id": "slurm-4821"},
  "args": {"sample_id": "S-001"}
}
```

Failure or timeout of `on_cancel` is logged as a warning and never reverses cancellation.

## Complete example and cleanup

Create submit script `scripts/submit_job.py` (fixture only; returns a simulated job ID without contacting a cluster):

```python
from viat import ctx

def main(sample_id: str):
    cb = ctx.callback
    return {
        "job_id": f"sim-{sample_id}",
        "complete_url": cb.complete_url,
    }
```

Save workflow `workflows/external_pipeline.yaml`:

```yaml
max_concurrent: 2
concurrency_key: bio_cluster
inputs:
  sample_id: string
steps:
  - id: run_pipeline
    wait_callback:
      submit: submit_job
      timeout: 24h
      heartbeat_timeout: 30m
      hold_concurrency: true
    args:
      sample_id: $inputs.sample_id
    on_error:
      catch:
        - id: record_failure
          script: wf_echo
          args:
            value:
              failed: true
              code: $_error.code
outputs:
  result: $run_pipeline.output
```

```bash
viat script create --name submit_job --language python --file scripts/submit_job.py
viat workflow create external_pipeline --file workflows/external_pipeline.yaml
```

Bind and publish the workflow on an endpoint, call it with `X-Viat-Async: true` to enter `waiting`, then POST `{"output":{"variants":42}}` to `complete_url` to resume and observe `{"result":{"variants":42}}`. Remove bound endpoints before deleting the workflow and scripts. See [Workflow YAML reference](../overview.md), [Limits and snapshots](../limits.md) and [Run inspection and cancellation](../../../operations/runs.md).
