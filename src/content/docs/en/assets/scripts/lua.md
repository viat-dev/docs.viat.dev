---
title: 'Lua scripts'
description: 'In-process Lua 5.4 runtime, entrypoint, built-in library, resource calls and sandbox limits.'
doc_id: script.lua
verified_release: '1.1.0'
channel: stable
---

# Lua scripts

Use language `lua` to run scripts directly inside `viat-api` on the embedded Lua 5.4 runtime, with zero external worker subprocesses and zero shared Python/TypeScript pool occupancy. It is designed for lightweight glue endpoints, auth hooks and frequent schedules that orchestrate platform-brokered resources (databases, HTTP, KV, object storage, LLM, tasks) alongside JSON, string and hash transforms. Directives use the `--` comment marker; see [directives](annotations.md).

## Complete minimal script

Save as `scripts/hello.lua`:

```lua
-- timeout: 10

function main(args, ctx)
  local name = args.name or "world"
  ctx.logger.info("greet", { who = name })
  return { hello = name }
end
```

```bash
viat script create --name hello --language lua --file scripts/hello.lua
viat script run hello --args '{"name":"Ada"}'
viat script update hello --file scripts/hello.lua
```

Expected result body: `{"hello":"Ada"}`. Omitting `name` falls back in Lua and returns `{"hello":"world"}`. These are authenticated server **draft** operations requiring project authoring/execution access; publication follows the same workflow as [Testing](testing.md). No resource is required for this example.

## Entrypoint, arguments and JSON conventions

Define a global `main(args, ctx)` (or return a top-level function `return function(args, ctx) ... end`). `args` is the endpoint-bound input table: JSON `null` object fields are omitted so `args.limit or 20` works idiomatically, while JSON `null` array elements are preserved as `viat.null` so `#arr` keeps its length.

An empty Lua table `{}` serializes as a JSON object `{}`; use `viat.array()` (or `viat.array(tbl)`) when an empty JSON array `[]` is required. Non-empty tables with contiguous `1..n` integer keys serialize as JSON arrays. Each execution loads cached bytecode into a fresh isolated VM, so top-level state is never shared across requests.

Lua scripts do not run static schema extraction; input/output schemas remain open, so validate required fields in code or via endpoint bindings. Drafts can switch languages (for example between `python` and `lua`) via the API/MCP `language` field or `viat push --allow-rebind`; published endpoint snapshots stay frozen until republished, and script revision history records both language and source.

## Built-in `viat` library and error handling

`viat`, `ctx`, `ViatError` and `ViatResponse` are available as globals (`require("viat")` also returns `viat`):

- `viat.json.encode(val)` / `viat.json.decode(str)`: JSON encoding and decoding.
- `viat.array(tbl?)` / `viat.null`: explicit JSON array marker and in-array null sentinel.
- `viat.time.now()` / `.now_ms()` / `.iso(ts?)` / `.parse_iso(str)` / `.format(ts, fmt)`: UTC timestamps and formatting.
- `viat.uuid.v4()` / `.v7()`: UUID generation.
- `viat.re.match/find/find_all/replace/replace_once`: linear-time regex matching and replacement bounded by pattern, input, match-count and output-size limits.
- `viat.base64.encode/decode/url_encode/url_decode`: Base64 encoding and decoding.
- `viat.crypto.sha256/sha1/md5/hmac_sha256/hmac_sha1`: hex-encoded digests and HMACs.
- `viat.get_resource(name)` / `viat.set_resource(name, val)` / `viat.im_send(account, req)`: intentional reads/updates of declared `secret` resources and IM delivery.

For intentional HTTP refusals, call `viat.error(400, "invalid_name", "name must not be blank")` or `error(ViatError(400, "invalid_name", "..."))`. For explicit envelopes, return `ViatResponse({ body = { ok = true }, status = 201, headers = { ["x-example"] = "1" } })` or `ViatResponse(body, status, headers, content_type)`, supplying exactly one of `body`, `file` or `bytes`. See [Runtime](runtime.md) for full envelope semantics.

## Context, resources and shared modules

Declared resources are exposed under `ctx.resources` (use `ctx.resources["folder/name"]` for names containing `-` or `/`). Resource methods accept both `.` and `:` call syntax and await the platform broker directly in-process without an explicit `await` keyword; raw upstream credentials never enter the Lua VM.

- Databases (PostgreSQL / MySQL / SQLite): `db.query(sql, params)`, `db.execute(sql, params)` and `db.transaction(function(tx) ... end)` (automatically rolled back on error, timeout, cancellation or if left uncommitted).
- Managed resources (HTTP, GraphQL, LLM, KV, MongoDB, Storage, Mail, IMAP, AMQP, Push, CryptoKey, Library) expose brokered methods; object storage exposes managed object operations only and never host filesystem paths.
- Platform helpers: `ctx.logger.debug/info/warn/error/sensitive`, `ctx.progress`, `ctx.authz.check`, `ctx.cache.purge`, `ctx.tasks.enqueue/get/cancel`, `ctx.ws`, `ctx.platforms` and `ctx.project`.
- Shared modules: declare same-language project modules with `-- uses: common` and import them via `local common = require("common")`; snapshot freezing and `(live)` semantics follow [Dependencies](dependencies.md).

## Sandbox limits and unsupported cases

To protect the host server process, the Lua VM strips `io`, `os`, `package`, `debug`, `ffi`, `coroutine`, `dofile`, `loadfile`, `load`, `collectgarbage`, `warn` and `string.dump`, and bounds Lua's native pattern functions against backtracking DoS (use `viat.re` for general regex work).

Every execution is bounded by three hard limits: VM memory (`VIAT_LUA_MEMORY_LIMIT_MB`, default `32` MiB), instruction count (`VIAT_LUA_MAX_INSTRUCTIONS`, default `50000000`), and the resolved wall-clock timeout and cancellation signal. Deployments can disable Lua authoring with `VIAT_LUA_AUTHORING=0` (see [runtime configuration](../../configuration/runtime.md)).

Third-party package installation (no `requirements:`), `stream: true` streaming responses and `dedicated` worker pools are not supported. Use [Python](python.md), [TypeScript](typescript.md) or [Rust](rust.md) when you need ecosystem packages, streaming output or heavy computation.
