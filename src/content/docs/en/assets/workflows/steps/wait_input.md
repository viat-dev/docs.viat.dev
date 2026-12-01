---
title: 'wait_input step'
description: 'Pause a workflow for human approval or structured selection with JSON Schema validation and audit stamping.'
doc_id: workflow.step.wait_input
verified_release: '1.1.0'
channel: stable
---

# wait_input step

`wait_input` builds on the unified callback table and durable replay engine to pause a workflow for human confirmation, approval or form selection. Submitted payloads are validated against the declared JSON Schema, stamped server-side with an unforgeable `_responded_by` audit record, and atomically wake the workflow to continue.

| Field | Required, default and valid values |
| --- | --- |
| `id` | Required string `[a-z][a-z0-9_]*`, globally unique in this definition. |
| `wait_input.title` | Required non-empty string or workflow expression (such as `"Review report"` or `$prepare.output.title`) rendered in the console approval card and pending inbox. |
| `wait_input.description` | Optional string or workflow expression providing review context. |
| `wait_input.timeout` | Required wait duration string (`10s` to `VIAT_MAX_CALLBACK_TIMEOUT_SECS`, default max 7 days). Expiry raises `callback_timeout`. |
| `wait_input.schema` | Optional Draft-7 JSON Schema whose top level must declare `type: object`. Compiled when the workflow is validated; invalid submissions return `400 schema_validation_failed` and keep the run `waiting`. |
| `wait_input.approvers.roles` | Optional list of project role names. On the project-user track, only users whose role matches (or `is_admin`) can view or respond; omitted/empty allows any authenticated project user. |
| `wait_input.notify` | Optional notification script asset reference (for example sending a Feishu/WeCom/email card). When set, the callback is created first and `notify` receives `ctx.callback` (including `respond_url` and capability token) before suspending into `waiting`. |
| `wait_input.hold_concurrency` | Optional boolean, default **`false`** — human waits often span hours or days, so releasing the `concurrency_key` slot by default avoids blocking subsequent compute runs. |
| `args` | Optional mapping, default `{}`; passed to `notify` when configured. |
| `retry` | Optional retry policy for the `notify` script. |
| `on_error` | Default `fail`; accepts `fail`, `continue` or `{catch: [...]}` to handle rejection (`human_rejected`) and timeout (`callback_timeout`). |

> [!NOTE]
> Like [wait_callback](wait_callback.md), `wait_input` is allowed only in **asynchronous runs** at the top level or inside `if` / `catch` branches; placing it inside `parallel`, `for_each`, `while`, `until` or nested child workflows is rejected at parse time.

## Dual-track response endpoints and authorization

Human input supports three complementary tracks backed by the same JSON Schema validator, 2 MiB payload ceiling and atomic resume path:

| Track | Endpoints | Authorization and use case |
| --- | --- | --- |
| Console track | `GET /projects/{slug}/callbacks`, `POST /projects/{slug}/callbacks/{id}/respond` | Platform session/PAT; listing requires project membership, responding requires **Owner/Admin/Developer**. The console run detail drawer automatically renders a dynamic form from `schema` while a run is `waiting`. |
| Project-user track | `GET /p/{slug}/_callbacks/pending`, `POST /p/{slug}/_callbacks/{id}/respond` | Project end-user bearer token; strictly enforces `approver_roles` / `is_admin` and answers `403` for unauthorized roles. Designed for custom business approval portals. |
| Capability-token track | `POST /p/{slug}/_callbacks/{id}/complete` | Per-callback token handed to `notify`; designed for one-click IM cards or email links, with the same `schema` enforcement. |

Example approval request body:

```json
{
  "input": {
    "decision": "approve",
    "comment": "Negative controls verified"
  }
}
```

Example rejection request body (raises `human_rejected` for `on_error`):

```json
{
  "reject": true,
  "reason": "QC failed, retest required"
}
```

## Server-authoritative `_responded_by`

On every track, the server strips any client-supplied `_responded_by` **before** running JSON Schema validation (preventing spoofing and keeping `additionalProperties: false` compatible), then injects the authoritative responder record:

```json
{
  "decision": "approve",
  "comment": "Negative controls verified",
  "_responded_by": {
    "kind": "project_user",
    "id": "0194b1c2-...",
    "identity": "dr.zhang@hospital.org",
    "role": "clinician",
    "at": "2026-12-01T10:30:00Z"
  }
}
```

`kind` is `platform_user`, `project_user` or `callback_token`. Downstream steps reference `$review.output.decision` and `$review.output._responded_by.identity` directly.

## Complete example and cleanup

Save `workflows/clinical_review.yaml`:

```yaml
inputs:
  sample_id: string
steps:
  - id: review_report
    wait_input:
      title: "Review clinical report"
      description: $inputs.sample_id
      timeout: 48h
      approvers:
        roles: [clinician, reviewer]
      schema:
        type: object
        required: [decision]
        properties:
          decision:
            type: string
            enum: [approve, reject, retest]
          comment:
            type: string
    on_error:
      catch:
        - id: on_reject
          script: wf_echo
          args:
            value:
              status: rejected
              reason: $_error.message
  - id: finalize
    if: "$review_report.output.decision == 'approve'"
    then:
      - id: publish
        script: wf_echo
        args:
          value:
            approved_by: $review_report.output._responded_by.identity
            comment: $review_report.output.comment
outputs:
  review: $review_report.output
  published: $finalize.output
```

```bash
viat workflow create clinical_review --file workflows/clinical_review.yaml
```

Bind and publish on an endpoint, call with `X-Viat-Async: true`, then either open the `waiting` run in the console to submit/reject through the generated form or call `POST /p/{slug}/_callbacks/{id}/respond` as a project user with role `clinician`. Remove bound endpoints before deleting the workflow. See [Workflow YAML reference](../overview.md), [wait_callback step](wait_callback.md) and [Run inspection and cancellation](../../../operations/runs.md).
