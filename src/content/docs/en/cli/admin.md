---
title: "CLI: admin"
description: "Complete Viat 1.1.0 admin grammar, per-command permissions, outputs, effects and recovery."
doc_id: cli.admin
verified_release: '1.1.0'
channel: stable
contract_ids: ["cli.admin.usage"]
---

# CLI: admin

Read the [CLI overview](overview.md) for session/CWD resolution, exit conventions, role boundaries, synthetic IDs and execution authorization. This page documents leaf-specific exceptions; the commands are not a script to run in order.

- [viat admin usage](#viat-admin-usage)

## viat admin usage

**Prerequisites and permissions.** Platform Admin/Owner; project role does not grant this platform permission. Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat admin usage [OPTIONS]
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | no; conditional requirements below; `false` | — | — |

Clap argument groups (literal metadata): `{"arguments":["json"],"id":"Usage","multiple":true,"required":false}`

**Inputs, behavior and side effects.** GET /admin/usage reports platform-wide resource occupancy across live viat-api instances (CPU%, load, RSS/memory, cgroup v2 limits, disk, DB pool, worker pools, resource pools, WebSockets, active async runs, log tail subscribers), PostgreSQL total database size and top tables (rolling up partitioned child tables such as line_logs_*), cluster totals, and per-project storage/runtime breakdown. Requires unscoped platform Admin/Owner credentials; project-scoped PATs are refused.

**Actual output and exit.** Text prints a cluster summary line, Instances table, top 10 Database tables (noting omitted count if more) and Projects table; --json emits the full AdminUsageResponse. Peers without a snapshot yet display -. Exit 0 on success. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat admin usage --json
```

**Failure handling, verification and cleanup.** 403 indicates missing platform Admin/Owner role or a project-scoped PAT. Read-only operator view; does not restart nodes, evict pools or vacuum tables.

## Verification basis

Grammar comes from the pinned Clap contract and main.rs; behavior/permissions were checked against these files. Paths are relative to the product repository root.

- `crates/viat-cli/src/commands/admin.rs`
- `crates/viat-api/src/handlers/usage.rs`
- `crates/viat-api/src/system_stats.rs`
- `crates/viat-db/src/usage.rs`
