---
title: 'Lua 脚本'
description: '进程内 Lua 5.4 运行时、入口、内置库、资源调用与沙箱限制。'
doc_id: script.lua
verified_release: '1.1.0'
channel: stable
---

# Lua 脚本

语言值为 `lua`，使用平台内置的 Lua 5.4 运行时在 `viat-api` 进程内直接执行，不启动外部 worker 子进程，也不占用 Python/TypeScript 共享热池槽位。适合只编排平台托管资源（数据库、HTTP、KV、对象存储、LLM、任务等）与 JSON/字符串/哈希转换的轻量接口、鉴权钩子和高频调度。注释指令使用 `--`，见[指令](annotations.md)。

## 完整最小脚本

保存为 `scripts/hello.lua`：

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

预期正文 `{"hello":"Ada"}`。省略 `name` 时通过 Lua 默认回退返回 `{"hello":"world"}`。这些是认证后的服务器**草稿**操作，账号需要项目编辑/执行权限；发布步骤与[测试](testing.md)相同。本例不需要资源。

## 入口、参数与 JSON 约定

定义全局 `main(args, ctx)`（或从脚本顶层 `return function(args, ctx) ... end`）。`args` 是已由端点绑定的输入表，对象中的 JSON `null` 会省略以便 `args.limit or 20` 惯用写法工作；数组中的 `null` 保留为 `viat.null` 以保持 `#arr` 长度一致。

Lua 空表 `{}` 默认序列化为 JSON 对象 `{}`；需要空 JSON 数组 `[]` 时返回 `viat.array()`（或 `viat.array(tbl)`）。非空连续 `1..n` 整数键表自动序列化为 JSON 数组。顶层代码每次请求都在全新隔离 VM 中从缓存字节码加载，不跨请求共享全局状态。

Lua 脚本不做静态类型推导，输入/输出 Schema 为开放结构，应在脚本内校验关键输入或配置端点绑定。草稿阶段允许在 `python` 与 `lua` 间切换语言（通过 API/MCP `language` 字段或 `viat push --allow-rebind`），已发布端点快照保持冻结直到重新发布；修订历史同时保存语言和源码。

## 内置 `viat` 库与错误处理

全局提供 `viat`、`ctx`、`ViatError`、`ViatResponse`（同时可通过 `require("viat")` 获取 `viat`）：

- `viat.json.encode(val)` / `viat.json.decode(str)`：JSON 编解码。
- `viat.array(tbl?)` / `viat.null`：显式 JSON 数组标记与数组内空值哨兵。
- `viat.time.now()` / `.now_ms()` / `.iso(ts?)` / `.parse_iso(str)` / `.format(ts, fmt)`：UTC 时间戳与格式化。
- `viat.uuid.v4()` / `.v7()`：UUID 生成。
- `viat.re.match/find/find_all/replace/replace_once`：基于线性时间正则引擎的匹配与替换（受模式、输入、匹配数和输出大小上限约束）。
- `viat.base64.encode/decode/url_encode/url_decode`：Base64 编解码。
- `viat.crypto.sha256/sha1/md5/hmac_sha256/hmac_sha1`：摘要与 HMAC 十六进制输出。
- `viat.get_resource(name)` / `viat.set_resource(name, val)` / `viat.im_send(account, req)`：主动读取/更新已声明 `secret` 与发送 IM 消息。

有意 HTTP 拒绝可调用 `viat.error(400, "invalid_name", "name must not be blank")` 或 `error(ViatError(400, "invalid_name", "..."))`。显式响应返回 `ViatResponse({ body = { ok = true }, status = 201, headers = { ["x-example"] = "1" } })` 或 `ViatResponse(body, status, headers, content_type)`，支持 `body`、`file`、`bytes` 三选一。完整信封语义见[运行时](runtime.md)。

## 上下文、资源与共享模块

声明的资源注入在 `ctx.resources` 中，含 `-` 或 `/` 的名称用 `ctx.resources["folder/name"]` 访问；资源方法同时支持 `.` 与 `:` 调用语法，在进程内直接异步等待平台 broker，无需额外 `await`，底层连接凭据不会进入 Lua VM。

- 数据库（PostgreSQL / MySQL / SQLite）：`db.query(sql, params)`、`db.execute(sql, params)` 及 `db.transaction(function(tx) ... end)`（未显式提交、抛错、超时或取消时自动回滚）。
- HTTP / GraphQL / LLM / KV / MongoDB / Storage / Mail / IMAP / AMQP / Push / CryptoKey / Library 等托管资源均提供对应 broker 方法；对象存储仅暴露托管对象操作，不暴露宿主机文件路径。
- 平台辅助：`ctx.logger.debug/info/warn/error/sensitive`、`ctx.progress`、`ctx.authz.check`、`ctx.cache.purge`、`ctx.tasks.enqueue/get/cancel`、`ctx.ws`、`ctx.platforms`、`ctx.project`。
- 共享模块：通过 `-- uses: common` 声明同语言项目脚本，在源码中 `local common = require("common")` 导入；发布冻结与 `(live)` 规则见[依赖](dependencies.md)。

## 沙箱边界与不支持项

为保障共享主进程安全，Lua VM 移除了 `io`、`os`、`package`、`debug`、`ffi`、`coroutine`、`dofile`、`loadfile`、`load`、`collectgarbage`、`warn` 和 `string.dump`，并对 Lua 原生模式匹配施加输入与量词上限以防回溯攻击（复杂正则请用 `viat.re`）。

每次执行受三道硬限制保护：VM 内存上限（`VIAT_LUA_MEMORY_LIMIT_MB`，默认 `32` MiB）、指令预算（`VIAT_LUA_MAX_INSTRUCTIONS`，默认 `50000000`）以及常规执行超时与取消；部署可通过 `VIAT_LUA_AUTHORING=0` 禁止新建或编辑 Lua 草稿（详见[运行时配置](../../configuration/runtime.md)）。

不支持第三方包安装（无 `requirements:`）、`stream: true` 流式响应或 `dedicated` 专用进程池；需要第三方生态包、流式输出或重型数值计算的场景请使用 [Python](python.md)、[TypeScript](typescript.md) 或 [Rust](rust.md)。
