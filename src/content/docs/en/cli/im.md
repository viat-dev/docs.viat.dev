---
title: "CLI: im"
description: "Complete Viat 1.1.0 im grammar, per-command permissions, outputs, effects and recovery."
doc_id: cli.im
verified_release: '1.1.0'
channel: stable
contract_ids: ["cli.im.account.bind","cli.im.account.create","cli.im.account.delete","cli.im.account.disable","cli.im.account.enable","cli.im.account.groups","cli.im.account.health","cli.im.account.list","cli.im.account.messages","cli.im.account.show","cli.im.bind-link.create","cli.im.bind-link.list","cli.im.bind-link.revoke","cli.im.bind-link.uses","cli.im.identity.bind","cli.im.identity.list","cli.im.identity.unbind","cli.im.trigger.create","cli.im.trigger.delete","cli.im.trigger.disable","cli.im.trigger.enable","cli.im.trigger.list","cli.im.trigger.show"]
---

# CLI: im

Read the [CLI overview](overview.md) for session/CWD resolution, exit conventions, role boundaries, synthetic IDs and execution authorization. This page documents leaf-specific exceptions; the commands are not a script to run in order.

- [viat im account bind](#viat-im-account-bind)
- [viat im account create](#viat-im-account-create)
- [viat im account delete](#viat-im-account-delete)
- [viat im account disable](#viat-im-account-disable)
- [viat im account enable](#viat-im-account-enable)
- [viat im account groups](#viat-im-account-groups)
- [viat im account health](#viat-im-account-health)
- [viat im account list](#viat-im-account-list)
- [viat im account messages](#viat-im-account-messages)
- [viat im account show](#viat-im-account-show)
- [viat im bind-link create](#viat-im-bind-link-create)
- [viat im bind-link list](#viat-im-bind-link-list)
- [viat im bind-link revoke](#viat-im-bind-link-revoke)
- [viat im bind-link uses](#viat-im-bind-link-uses)
- [viat im identity bind](#viat-im-identity-bind)
- [viat im identity list](#viat-im-identity-list)
- [viat im identity unbind](#viat-im-identity-unbind)
- [viat im trigger create](#viat-im-trigger-create)
- [viat im trigger delete](#viat-im-trigger-delete)
- [viat im trigger disable](#viat-im-trigger-disable)
- [viat im trigger enable](#viat-im-trigger-enable)
- [viat im trigger list](#viat-im-trigger-list)
- [viat im trigger show](#viat-im-trigger-show)

## viat im account bind

**Prerequisites and permissions.** Platform login, selected project, and effective project Owner/Admin/Developer. Operator cannot use this command, including its read-only form. Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im account bind [OPTIONS] <NAME>
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `invert`: `--invert` | `bool`, 0, `SetTrue` | no; conditional requirements below; `false` | — | help: Invert QR dark/light blocks (helpful on some dark terminal themes) |
| `json`: `--json` | `bool`, 0, `SetTrue` | no; conditional requirements below; `false` | — | — |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | yes; no explicit Clap default | — | — |
| `timeout_secs`: `--timeout-secs` | `u64`, 1, `Set` | no; conditional requirements below; `300` | — | help: Overall wait timeout in seconds before giving up |

Clap argument groups (literal metadata): `{"arguments":["invert","json","name","timeout_secs"],"id":"Bind","multiple":true,"required":false}`

**Inputs, behavior and side effects.** Starts WeChat QR binding via POST /bind/start (requires project editor role), renders a compact UTF-8 QR code in the terminal (plus QR URL fallback), and polls POST /bind/poll every 2s until confirmed, expired or error. Never prints or writes poll_handle or tokens.

**Actual output and exit.** Prints the QR code, QR URL, status transitions on stderr, and final confirmation (or JSON summary with --json). Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im account bind demo_bot --timeout-secs 300
```

**Failure handling, verification and cleanup.** Timeout, expiry or 409 already-bound conflicts exit 1 without mutating other accounts. Use --invert if your terminal theme needs inverted quiet zones.

## viat im account create

**Prerequisites and permissions.** Platform login, selected project, and effective project Owner/Admin/Developer. Operator cannot use this command, including its read-only form. Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im account create [OPTIONS] --name <NAME> --platform <PLATFORM>
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `app_id`: `--app-id` | `String`, 1, `Set` | no; conditional requirements below; no explicit Clap default | — | help: Inline application / bot ID (WeCom bot_id, Feishu/Lark app_id, DingTalk clientId) |
| `app_secret`: `--app-secret` | `String`, 1, `Set` | no; conditional requirements below; no explicit Clap default | — | conflict IDs: app_secret_stdin; help: Inline application secret. Pass `-` or omit it (with --app-id) to read from stdin or a hidden terminal prompt so the secret stays out of shell history |
| `app_secret_stdin`: `--app-secret-stdin` | `bool`, 0, `SetTrue` | no; conditional requirements below; `false` | — | help: Read `--app-secret` from stdin (or a hidden terminal prompt when interactive) |
| `enabled`: `--enabled` | `bool`, 1, `Set` | no; conditional requirements below; `true` | `{"aliases":[],"help":null,"hidden":false,"name":"false"}` / `{"aliases":[],"help":null,"hidden":false,"name":"true"}` | help: Whether the account starts enabled (e.g. `--enabled=false`) |
| `groups`: `--group` | `String`, 1, `Append` | no; conditional requirements below; no explicit Clap default | — | help: Account population group(s); repeatable |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | no; conditional requirements below; `false` | — | — |
| `meta`: `--meta` | `String`, 1, `Set` | no; conditional requirements below; no explicit Clap default | — | help: Optional JSON object of custom account metadata |
| `name`: `--name` | `String`, 1, `Set` | yes; no explicit Clap default | — | help: Account name (unique within the project) |
| `platform`: `--platform` | `String`, 1, `Set` | yes; no explicit Clap default | — | help: Platform: weixin &#124; feishu &#124; lark &#124; wecom &#124; dingtalk |
| `resource`: `--resource` | `String`, 1, `Set` | no; conditional requirements below; no explicit Clap default | — | conflict IDs: app_id, app_secret, app_secret_stdin; help: Name of a resource holding this bot's credentials (mutually exclusive with --app-id/--app-secret) |

Clap argument groups (literal metadata): `{"arguments":["app_id","app_secret","app_secret_stdin","enabled","groups","json","meta","name","platform","resource"],"id":"Create","multiple":true,"required":false}`

**Inputs, behavior and side effects.** POST /projects/{slug}/im/accounts creates a chat account (requires project editor role). For weixin, omit static credentials: the CLI sends the pending placeholder and prompts you to run viat im account bind. For feishu/lark/wecom/dingtalk, pass --resource or --app-id plus --app-secret / --app-secret-stdin (or omit --app-secret to enter without echo on a TTY).

**Actual output and exit.** Text prints created chat account &lt;name&gt; (&lt;platform&gt;) and next-step hint for weixin; --json emits AccountPublic without secrets. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im account create --name demo_bot --platform weixin --enabled=false
```

**Failure handling, verification and cleanup.** Prefer --resource or --app-secret-stdin so secrets stay out of shell history. Duplicate name, mismatched flags or account cap errors exit 1. Clean up disposable accounts with im account delete.

## viat im account delete

**Prerequisites and permissions.** Platform login, selected project, and effective project Owner/Admin/Developer. Operator cannot use this command, including its read-only form. Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im account delete <NAME>
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | yes; no explicit Clap default | — | — |

Clap argument groups (literal metadata): `{"arguments":["name"],"id":"Delete","multiple":true,"required":false}`

**Inputs, behavior and side effects.** DELETE /projects/{slug}/im/accounts/{name} removes the account (requires project editor role). Refused with 400 if any IM trigger or alert rule still references this account.

**Actual output and exit.** stdout: deleted chat account &lt;name&gt;; 0 on success. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im account delete demo_bot
```

**Failure handling, verification and cleanup.** Deleting a scan-bound weixin account discards its token permanently; confirm before deleting.

## viat im account disable

**Prerequisites and permissions.** Platform login, selected project, and effective project Owner/Admin/Developer. Operator cannot use this command, including its read-only form. Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im account disable <NAME>
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | yes; no explicit Clap default | — | — |

Clap argument groups (literal metadata): `{"arguments":["name"],"id":"Disable","multiple":true,"required":false}`

**Inputs, behavior and side effects.** GETs the current account and PUTs it back with enabled=false, omitting resource and credentials so stored secrets stay untouched (requires project editor role).

**Actual output and exit.** stdout: disabled chat account &lt;name&gt;; 0 on success. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im account disable demo_bot
```

**Failure handling, verification and cleanup.** Verify with im account show or health; run im account enable to reverse.

## viat im account enable

**Prerequisites and permissions.** Platform login, selected project, and effective project Owner/Admin/Developer. Operator cannot use this command, including its read-only form. Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im account enable <NAME>
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | yes; no explicit Clap default | — | — |

Clap argument groups (literal metadata): `{"arguments":["name"],"id":"Enable","multiple":true,"required":false}`

**Inputs, behavior and side effects.** GETs the current account and PUTs it back with enabled=true, omitting resource and credentials so stored secrets stay untouched (requires project editor role).

**Actual output and exit.** stdout: enabled chat account &lt;name&gt;; 0 on success. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im account enable demo_bot
```

**Failure handling, verification and cleanup.** Verify with im account show or health; run im account disable to reverse.

## viat im account groups

**Prerequisites and permissions.** Platform login, selected project, and effective project Owner/Admin/Developer. Operator cannot use this command, including its read-only form. Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im account groups [OPTIONS] <NAME>
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `groups`: `--group` | `String`, 1, `Append` | no; conditional requirements below; no explicit Clap default | — | help: Population group name(s); omit all to clear |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | no; conditional requirements below; `false` | — | — |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | yes; no explicit Clap default | — | — |

Clap argument groups (literal metadata): `{"arguments":["groups","json","name"],"id":"Groups","multiple":true,"required":false}`

**Inputs, behavior and side effects.** PUT /projects/{slug}/im/accounts/{name}/groups replaces population group membership without touching credentials (requires project editor role); omitting --group clears groups.

**Actual output and exit.** Text prints updated groups; --json prints {"groups":[...]}. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im account groups demo_bot --group demo-team
```

**Failure handling, verification and cleanup.** Re-run with previous --group values to restore membership.

## viat im account health

**Prerequisites and permissions.** Platform login, selected project, and membership in that project (including Operator). Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im account health [OPTIONS] <NAME>
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | no; conditional requirements below; `false` | — | — |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | yes; no explicit Clap default | — | — |

Clap argument groups (literal metadata): `{"arguments":["json","name"],"id":"Health","multiple":true,"required":false}`

**Inputs, behavior and side effects.** GET /projects/{slug}/im/accounts/{name}/health reports the account status, status_message and which server instance currently holds its connection lease.

**Actual output and exit.** Text prints name, platform, enabled, status, message, held_by and peer; --json prints AccountHealth. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im account health demo_bot --json
```

**Failure handling, verification and cleanup.** needs_reauth requires re-binding (weixin) or rotating credentials. Read-only; no cleanup.

## viat im account list

**Prerequisites and permissions.** Platform login, selected project, and membership in that project (including Operator). Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im account list [OPTIONS]
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | no; conditional requirements below; `false` | — | — |

Clap argument groups (literal metadata): `{"arguments":["json"],"id":"List","multiple":true,"required":false}`

**Inputs, behavior and side effects.** GET /projects/{slug}/im/accounts lists all chat-platform accounts in the selected project without returning credentials.

**Actual output and exit.** Text table shows name, platform, enabled, display status (awaiting_binding for unbound weixin), credential source and groups; --json emits the raw array. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im account list --json
```

**Failure handling, verification and cleanup.** Empty list exits 0. Read-only; no cleanup.

## viat im account messages

**Prerequisites and permissions.** Platform login, selected project, and membership in that project (including Operator). Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im account messages [OPTIONS] <NAME>
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | no; conditional requirements below; `false` | — | — |
| `limit`: `--limit` | `i64`, 1, `Set` | no; conditional requirements below; `20` | — | help: Maximum number of messages to return (1-1000) |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | yes; no explicit Clap default | — | — |

Clap argument groups (literal metadata): `{"arguments":["json","limit","name"],"id":"Messages","multiple":true,"required":false}`

**Inputs, behavior and side effects.** GET /projects/{slug}/im/accounts/{name}/messages?limit=&lt;n&gt; inspects the account’s inbound message ledger (limit clamped 1–1000, default 20).

**Actual output and exit.** Text prints timestamp, status, chat type, sender, msg id, error, request_id and attempts; --json emits MessagePublic array. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im account messages demo_bot --limit 20 --json
```

**Failure handling, verification and cleanup.** Follow request_id into viat logs show to diagnose handler failures. Read-only; no cleanup.

## viat im account show

**Prerequisites and permissions.** Platform login, selected project, and membership in that project (including Operator). Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im account show [OPTIONS] <NAME>
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | no; conditional requirements below; `false` | — | — |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | yes; no explicit Clap default | — | — |

Clap argument groups (literal metadata): `{"arguments":["json","name"],"id":"Show","multiple":true,"required":false}`

**Inputs, behavior and side effects.** GET /projects/{slug}/im/accounts/{name} reads one chat account’s public metadata and status without exposing secrets.

**Actual output and exit.** Text prints metadata, credential mode, groups, peer identity and timestamps; --json prints AccountPublic. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im account show demo_bot --json
```

**Failure handling, verification and cleanup.** 404 means unknown account name; inspect im account list. Read-only; no cleanup.

## viat im bind-link create

**Prerequisites and permissions.** Platform login, selected project, and effective project Owner/Admin/Developer. Operator cannot use this command, including its read-only form. Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im bind-link create [OPTIONS] --platform <PLATFORM>
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `groups`: `--group` | `String`, 1, `Append` | no; conditional requirements below; no explicit Clap default | — | help: Population group(s) stamped onto accounts admitted by this link; repeatable |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | no; conditional requirements below; `false` | — | — |
| `label`: `--label` | `String`, 1, `Set` | no; conditional requirements below; no explicit Clap default | — | help: Optional operator label for auditing |
| `max_uses`: `--max-uses` | `i32`, 1, `Set` | no; conditional requirements below; `1` | — | help: Maximum successful bindings allowed (default 1) |
| `meta`: `--meta` | `String`, 1, `Set` | no; conditional requirements below; no explicit Clap default | — | help: Optional JSON object merged into resulting accounts' metadata |
| `platform`: `--platform` | `String`, 1, `Set` | yes; no explicit Clap default | — | help: Platform (currently `weixin`) |
| `ttl_hours`: `--ttl-hours` | `i64`, 1, `Set` | no; conditional requirements below; no explicit Clap default | — | help: Lifetime in hours (default 24, clamped by server max) |

Clap argument groups (literal metadata): `{"arguments":["groups","json","label","max_uses","meta","platform","ttl_hours"],"id":"Create","multiple":true,"required":false}`

**Inputs, behavior and side effects.** POST /projects/{slug}/im/bind-links mints a one-time-displayed self-service binding URL (--max-uses defaults to 1). Requires VIAT_IM_BIND_BASE_URL configured on the server and project editor role.

**Actual output and exit.** Text prints id, one-time url, expires_at and max_uses; --json emits MintResp. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im bind-link create --platform weixin --ttl-hours 24 --max-uses 1
```

**Failure handling, verification and cleanup.** Treat the URL as a capability token; revoke unused or leaked links immediately with im bind-link revoke &lt;id&gt;.

## viat im bind-link list

**Prerequisites and permissions.** Platform login, selected project, and membership in that project (including Operator). Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im bind-link list [OPTIONS]
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | no; conditional requirements below; `false` | — | — |

Clap argument groups (literal metadata): `{"arguments":["json"],"id":"List","multiple":true,"required":false}`

**Inputs, behavior and side effects.** GET /projects/{slug}/im/bind-links lists self-service binding links and usage counts without exposing raw link tokens.

**Actual output and exit.** Text table shows id, platform, active/exhausted/expired/revoked status, uses/max_uses, expiry and label/groups; --json emits BindLinkPublic array. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im bind-link list --json
```

**Failure handling, verification and cleanup.** Read-only; no cleanup.

## viat im bind-link revoke

**Prerequisites and permissions.** Platform login, selected project, and effective project Owner/Admin/Developer. Operator cannot use this command, including its read-only form. Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im bind-link revoke <ID>
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `id`: `<ID> (#1)` | `String`, 1, `Set` | yes; no explicit Clap default | — | — |

Clap argument groups (literal metadata): `{"arguments":["id"],"id":"Revoke","multiple":true,"required":false}`

**Inputs, behavior and side effects.** DELETE /projects/{slug}/im/bind-links/{id} revokes a self-service binding link so it cannot admit further accounts; existing bound accounts remain intact.

**Actual output and exit.** stdout: revoked bind link &lt;id&gt;; 0 on success. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im bind-link revoke 00000000-0000-4000-8000-000000000001
```

**Failure handling, verification and cleanup.** 404 means unknown or already-revoked link. Verify with im bind-link list.

## viat im bind-link uses

**Prerequisites and permissions.** Platform login, selected project, and membership in that project (including Operator). Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im bind-link uses [OPTIONS] <ID>
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `id`: `<ID> (#1)` | `String`, 1, `Set` | yes; no explicit Clap default | — | — |
| `json`: `--json` | `bool`, 0, `SetTrue` | no; conditional requirements below; `false` | — | — |

Clap argument groups (literal metadata): `{"arguments":["id","json"],"id":"Uses","multiple":true,"required":false}`

**Inputs, behavior and side effects.** GET /projects/{slug}/im/bind-links/{id}/uses audits which accounts and peer identities were created through a binding link.

**Actual output and exit.** Text table shows bound_at, account_id and peer_identity; --json emits BindLinkUse array. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im bind-link uses 00000000-0000-4000-8000-000000000001 --json
```

**Failure handling, verification and cleanup.** Read-only audit query; no cleanup.

## viat im identity bind

**Prerequisites and permissions.** Platform login, selected project, and effective project Owner/Admin/Developer. Operator cannot use this command, including its read-only form. Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im identity bind [OPTIONS] --platform <PLATFORM> --sender-key <SENDER_KEY> --user <USER>
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | no; conditional requirements below; `false` | — | — |
| `platform`: `--platform` | `String`, 1, `Set` | yes; no explicit Clap default | — | help: Platform: weixin &#124; feishu &#124; lark &#124; wecom &#124; dingtalk |
| `sender_key`: `--sender-key` | `String`, 1, `Set` | yes; no explicit Clap default | — | help: Platform-side sender identifier |
| `user`: `--user` | `String`, 1, `Set` | yes; no explicit Clap default | — | help: Project user identity |

Clap argument groups (literal metadata): `{"arguments":["json","platform","sender_key","user"],"id":"Bind","multiple":true,"required":false}`

**Inputs, behavior and side effects.** POST /projects/{slug}/im/identities binds a platform sender key to an existing project user identity (bound_via=admin). Requires project editor role.

**Actual output and exit.** Text prints bound &lt;platform&gt;:<sender_key> -> &lt;user&gt; (id &lt;UUID&gt;); --json emits IdentityPublic. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im identity bind --platform weixin --sender-key demo-sender --user demo_user
```

**Failure handling, verification and cleanup.** Missing project user or insufficient role exits 1. Remove a binding with im identity unbind &lt;id&gt;.

## viat im identity list

**Prerequisites and permissions.** Platform login, selected project, and membership in that project (including Operator). Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im identity list [OPTIONS]
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | no; conditional requirements below; `false` | — | — |
| `platform`: `--platform` | `String`, 1, `Set` | no; conditional requirements below; no explicit Clap default | — | help: Filter by platform |
| `user`: `--user` | `String`, 1, `Set` | no; conditional requirements below; no explicit Clap default | — | help: Filter by project user identity |

Clap argument groups (literal metadata): `{"arguments":["json","platform","user"],"id":"List","multiple":true,"required":false}`

**Inputs, behavior and side effects.** GET /projects/{slug}/im/identities lists chat-sender to project-user bindings, optionally filtered by --platform and/or --user.

**Actual output and exit.** Text table shows binding UUID, platform, sender key, user, bound_via and timestamp; --json emits IdentityPublic array. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im identity list --json
```

**Failure handling, verification and cleanup.** Unknown --user returns 404. Read-only; no cleanup.

## viat im identity unbind

**Prerequisites and permissions.** Platform login, selected project, and effective project Owner/Admin/Developer. Operator cannot use this command, including its read-only form. Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im identity unbind <ID>
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `id`: `<ID> (#1)` | `String`, 1, `Set` | yes; no explicit Clap default | — | — |

Clap argument groups (literal metadata): `{"arguments":["id"],"id":"Unbind","multiple":true,"required":false}`

**Inputs, behavior and side effects.** DELETE /projects/{slug}/im/identities/{id} removes one sender-to-user binding by UUID. Requires project editor role.

**Actual output and exit.** stdout: unbound chat identity &lt;id&gt;; 0 on success. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im identity unbind 00000000-0000-4000-8000-000000000001
```

**Failure handling, verification and cleanup.** 404 means unknown UUID; inspect im identity list. Re-bind with im identity bind if needed.

## viat im trigger create

**Prerequisites and permissions.** Platform login, selected project, and effective project Owner/Admin/Developer. Operator cannot use this command, including its read-only form. Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im trigger create [OPTIONS] --name <NAME> --platform <PLATFORM> --target <TARGET>
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `account`: `--account` | `String`, 1, `Set` | no; conditional requirements below; no explicit Clap default | — | help: Pin this trigger to one chat account by name (omit to fan in across accounts) |
| `account_groups`: `--account-group` | `String`, 1, `Append` | no; conditional requirements below; no explicit Clap default | — | help: Restrict fan-in to accounts in these population groups; repeatable |
| `ack_after_ms`: `--ack-after-ms` | `u64`, 1, `Set` | no; conditional requirements below; `1500` | — | help: Delay in milliseconds before showing in-flight feedback (0–60000) |
| `ack_text`: `--ack-text` | `String`, 1, `Set` | no; conditional requirements below; no explicit Clap default | — | help: Optional delayed acknowledgement text sent after `--ack-after-ms` |
| `chat_type`: `--chat-type` | `String`, 1, `Set` | no; conditional requirements below; `any` | — | help: Chat scope: any &#124; direct &#124; group |
| `enabled`: `--enabled` | `bool`, 1, `Set` | no; conditional requirements below; `true` | `{"aliases":[],"help":null,"hidden":false,"name":"false"}` / `{"aliases":[],"help":null,"hidden":false,"name":"true"}` | help: Whether the trigger starts enabled (e.g. `--enabled=false`) |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `identity_key`: `--identity-key` | `String`, 1, `Set` | no; conditional requirements below; no explicit Clap default | — | help: Dotted envelope path for sender identity key (default `message.sender_id`) |
| `identity_mode`: `--identity-mode` | `String`, 1, `Set` | no; conditional requirements below; `off` | — | help: Sender identity resolution mode: off &#124; optional &#124; required |
| `identity_prompt`: `--identity-prompt` | `String`, 1, `Set` | no; conditional requirements below; no explicit Clap default | — | help: Reply message for unbound senders in `required` mode containing `{url}` |
| `identity_rule`: `--identity-rule` | `String`, 1, `Set` | no; conditional requirements below; no explicit Clap default | — | help: Auto-bind rule template containing `{key}` |
| `inputs`: `--inputs` | `String`, 1, `Set` | no; conditional requirements below; `{}` | — | help: Static JSON object merged into trigger inputs |
| `json`: `--json` | `bool`, 0, `SetTrue` | no; conditional requirements below; `false` | — | — |
| `keyword`: `--keyword` | `String`, 1, `Set` | no; conditional requirements below; no explicit Clap default | — | help: Optional keyword prefix/substring filter |
| `max_concurrent_runs`: `--max-concurrent-runs` | `i32`, 1, `Set` | no; conditional requirements below; `4` | — | help: Maximum concurrent runs allowed for this trigger |
| `name`: `--name` | `String`, 1, `Set` | yes; no explicit Clap default | — | help: Trigger name (unique within the project) |
| `on_error_reply`: `--on-error-reply` | `String`, 1, `Set` | no; conditional requirements below; no explicit Clap default | — | help: Optional error fallback reply template (supports `{request_id}` and `{error_kind}`) |
| `platform`: `--platform` | `String`, 1, `Set` | yes; no explicit Clap default | — | help: Platform: weixin &#124; feishu &#124; lark &#124; wecom &#124; dingtalk |
| `require_mention`: `--require-mention` | `bool`, 0, `SetTrue` | no; conditional requirements below; `false` | — | help: Require an @-mention in group chats (Feishu / Lark only) |
| `target`: `--target` | `String`, 1, `Set` | yes; no explicit Clap default | — | help: Target to run: `script:<name>` or `workflow:<name>` |
| `typing`: `--typing` | `bool`, 1, `Set` | no; conditional requirements below; `true` | `{"aliases":[],"help":null,"hidden":false,"name":"false"}` / `{"aliases":[],"help":null,"hidden":false,"name":"true"}` | help: Enable native in-flight feedback (WeChat typing, Feishu reaction, WeCom stream placeholder) |

Clap argument groups (literal metadata): `{"arguments":["account","account_groups","ack_after_ms","ack_text","chat_type","enabled","identity_key","identity_mode","identity_prompt","identity_rule","inputs","json","keyword","max_concurrent_runs","name","on_error_reply","platform","require_mention","target","typing"],"id":"Create","multiple":true,"required":false}`

**Inputs, behavior and side effects.** POST /projects/{slug}/im/triggers creates a chat trigger targeting script:&lt;name&gt; or workflow:&lt;name&gt; (requires project editor role). Validates platform, chat type, target existence, require_mention platform support, max_concurrent_runs (1–256), params schema, feedback settings (--typing, --ack-after-ms, --ack-text, --on-error-reply) and identity-mode combinations server-side.

**Actual output and exit.** Text prints created chat trigger &lt;name&gt; (&lt;platform&gt; -> &lt;target&gt;); --json emits TriggerPublic. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im trigger create --name demo_trigger --platform weixin --target script:demo_echo --chat-type direct --enabled=false
```

**Failure handling, verification and cleanup.** Invalid target, mismatched account platform or inert --require-mention exits 1. Clean up disposable triggers with im trigger delete.

## viat im trigger delete

**Prerequisites and permissions.** Platform login, selected project, and effective project Owner/Admin/Developer. Operator cannot use this command, including its read-only form. Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im trigger delete <NAME>
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | yes; no explicit Clap default | — | — |

Clap argument groups (literal metadata): `{"arguments":["name"],"id":"Delete","multiple":true,"required":false}`

**Inputs, behavior and side effects.** DELETE /projects/{slug}/im/triggers/{name} deletes the routing rule (requires project editor role); does not delete target scripts, workflows or chat accounts.

**Actual output and exit.** stdout: deleted chat trigger &lt;name&gt;; 0 on success. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im trigger delete demo_trigger
```

**Failure handling, verification and cleanup.** Verify absence with im trigger list; recreate via im trigger create or viat push --only chat if needed.

## viat im trigger disable

**Prerequisites and permissions.** Platform login, selected project, and effective project Owner/Admin/Developer. Operator cannot use this command, including its read-only form. Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im trigger disable <NAME>
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | yes; no explicit Clap default | — | — |

Clap argument groups (literal metadata): `{"arguments":["name"],"id":"Disable","multiple":true,"required":false}`

**Inputs, behavior and side effects.** GETs the complete trigger, resolves any pinned account_id back to its account name, and PUTs every field back with enabled=false (requires project editor role) so params, feedback, identity rules, inputs, require_mention and max_concurrent_runs are preserved.

**Actual output and exit.** stdout: disabled chat trigger &lt;name&gt;; 0 on success. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im trigger disable demo_trigger
```

**Failure handling, verification and cleanup.** Verify with im trigger show; run im trigger enable to reverse.

## viat im trigger enable

**Prerequisites and permissions.** Platform login, selected project, and effective project Owner/Admin/Developer. Operator cannot use this command, including its read-only form. Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im trigger enable <NAME>
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | yes; no explicit Clap default | — | — |

Clap argument groups (literal metadata): `{"arguments":["name"],"id":"Enable","multiple":true,"required":false}`

**Inputs, behavior and side effects.** GETs the complete trigger, resolves any pinned account_id back to its account name, and PUTs every field back with enabled=true (requires project editor role) so params, feedback, identity rules, inputs, require_mention and max_concurrent_runs are preserved.

**Actual output and exit.** stdout: enabled chat trigger &lt;name&gt;; 0 on success. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im trigger enable demo_trigger
```

**Failure handling, verification and cleanup.** Verify with im trigger show; run im trigger disable to reverse.

## viat im trigger list

**Prerequisites and permissions.** Platform login, selected project, and membership in that project (including Operator). Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im trigger list [OPTIONS]
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | no; conditional requirements below; `false` | — | — |

Clap argument groups (literal metadata): `{"arguments":["json"],"id":"List","multiple":true,"required":false}`

**Inputs, behavior and side effects.** GET /projects/{slug}/im/triggers lists chat routing rules in the selected project, resolving pinned account_id to account name in text output.

**Actual output and exit.** Text table shows name, enabled, platform, account/groups, chat type, keyword and target; --json emits TriggerPublic array. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im trigger list --json
```

**Failure handling, verification and cleanup.** Empty list exits 0. Read-only; no cleanup.

## viat im trigger show

**Prerequisites and permissions.** Platform login, selected project, and membership in that project (including Operator). Use the synthetic names below only in your isolated demo project; replace identifiers with values returned by its list/create commands.

```text
Usage: viat im trigger show [OPTIONS] <NAME>
```

**Command aliases:** none.

| Argument ID / all spellings | Type, value count, action | Required / default | Allowed values | Conflicts, aliases, parsing and original Clap help |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | no; conditional requirements below; no explicit Clap default | — | help: Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | no; conditional requirements below; `false` | — | — |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | yes; no explicit Clap default | — | — |

Clap argument groups (literal metadata): `{"arguments":["json","name"],"id":"Show","multiple":true,"required":false}`

**Inputs, behavior and side effects.** GET /projects/{slug}/im/triggers/{name} reads one trigger’s full routing, concurrency, params and identity configuration.

**Actual output and exit.** Text prints all trigger fields; --json prints TriggerPublic. Unless this section states otherwise, normal completion is 0; argument/file/HTTP/runtime errors are nonzero (typically 2 for parsing, 1 for runtime errors).

**Synthetic invocation (syntax validation only; not executed).**

```sh
viat im trigger show demo_trigger --json
```

**Failure handling, verification and cleanup.** 404 means unknown trigger name; inspect im trigger list. Read-only; no cleanup.

## Verification basis

Grammar comes from the pinned Clap contract and main.rs; behavior/permissions were checked against these files. Paths are relative to the product repository root.

- `crates/viat-cli/src/commands/im.rs`
- `crates/viat-api/src/handlers/im.rs`
- `crates/viat-api/src/handlers/im_identities.rs`
- `crates/viat-api/src/handlers/im_bind.rs`
