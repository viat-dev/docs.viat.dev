---
title: "CLI：im"
description: "Viat 1.1.0 im 的完整语法、逐命令权限、输出、副作用与恢复。"
doc_id: cli.im
verified_release: '1.1.0'
channel: stable
contract_ids: ["cli.im.account.bind","cli.im.account.create","cli.im.account.delete","cli.im.account.disable","cli.im.account.enable","cli.im.account.groups","cli.im.account.health","cli.im.account.list","cli.im.account.messages","cli.im.account.show","cli.im.bind-link.create","cli.im.bind-link.list","cli.im.bind-link.revoke","cli.im.bind-link.uses","cli.im.identity.bind","cli.im.identity.list","cli.im.identity.unbind","cli.im.trigger.create","cli.im.trigger.delete","cli.im.trigger.disable","cli.im.trigger.enable","cli.im.trigger.list","cli.im.trigger.show"]
---

# CLI：im

先读 [CLI 总览](overview.md)：会话/目录、退出约定、角色边界、合成占位 ID 和执行授权规则在其中统一定义。本页逐叶补充例外；以下命令不是按顺序执行的脚本。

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

**前提与权限。** 平台登录、已选择项目，有效项目角色为 Owner/Admin/Developer。Operator 不可用，包括只读形式。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im account bind [OPTIONS] <NAME>
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `invert`: `--invert` | `bool`, 0, `SetTrue` | 否；条件必填见行为; `false` | — | 原始帮助：Invert QR dark/light blocks (helpful on some dark terminal themes) |
| `json`: `--json` | `bool`, 0, `SetTrue` | 否；条件必填见行为; `false` | — | — |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | — |
| `timeout_secs`: `--timeout-secs` | `u64`, 1, `Set` | 否；条件必填见行为; `300` | — | 原始帮助：Overall wait timeout in seconds before giving up |

Clap 参数组（literal metadata）：`{"arguments":["invert","json","name","timeout_secs"],"id":"Bind","multiple":true,"required":false}`

**输入、行为与副作用。** 调用 POST /bind/start 启动微信扫码绑定（要求项目 editor 角色），在终端渲染紧凑 UTF-8 二维码（并附 QR URL 备用），随后每 2 秒自动轮询 POST /bind/poll 直至 confirmed、expired 或报错。绝不打印或落盘 poll_handle 与 token。

**实际输出与退出。** 打印二维码与 QR URL，stderr 输出扫码进度，最终打印绑定结果（--json 时 stdout 仅输出确认 JSON）。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im account bind demo_bot --timeout-secs 300
```

**失败处理、验证与清理。** 超时、二维码过期或 409 重复绑定冲突均退出 1，不会影响其他账号。深色终端识别困难时可加 --invert。

## viat im account create

**前提与权限。** 平台登录、已选择项目，有效项目角色为 Owner/Admin/Developer。Operator 不可用，包括只读形式。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im account create [OPTIONS] --name <NAME> --platform <PLATFORM>
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `app_id`: `--app-id` | `String`, 1, `Set` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Inline application / bot ID (WeCom bot_id, Feishu/Lark app_id, DingTalk clientId) |
| `app_secret`: `--app-secret` | `String`, 1, `Set` | 否；条件必填见行为; Clap 无显式默认 | — | 冲突 ID：app_secret_stdin; 原始帮助：Inline application secret. Pass `-` or omit it (with --app-id) to read from stdin or a hidden terminal prompt so the secret stays out of shell history |
| `app_secret_stdin`: `--app-secret-stdin` | `bool`, 0, `SetTrue` | 否；条件必填见行为; `false` | — | 原始帮助：Read `--app-secret` from stdin (or a hidden terminal prompt when interactive) |
| `enabled`: `--enabled` | `bool`, 1, `Set` | 否；条件必填见行为; `true` | `{"aliases":[],"help":null,"hidden":false,"name":"false"}` / `{"aliases":[],"help":null,"hidden":false,"name":"true"}` | 原始帮助：Whether the account starts enabled (e.g. `--enabled=false`) |
| `groups`: `--group` | `String`, 1, `Append` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Account population group(s); repeatable |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | 否；条件必填见行为; `false` | — | — |
| `meta`: `--meta` | `String`, 1, `Set` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Optional JSON object of custom account metadata |
| `name`: `--name` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | 原始帮助：Account name (unique within the project) |
| `platform`: `--platform` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | 原始帮助：Platform: weixin &#124; feishu &#124; lark &#124; wecom &#124; dingtalk |
| `resource`: `--resource` | `String`, 1, `Set` | 否；条件必填见行为; Clap 无显式默认 | — | 冲突 ID：app_id, app_secret, app_secret_stdin; 原始帮助：Name of a resource holding this bot's credentials (mutually exclusive with --app-id/--app-secret) |

Clap 参数组（literal metadata）：`{"arguments":["app_id","app_secret","app_secret_stdin","enabled","groups","json","meta","name","platform","resource"],"id":"Create","multiple":true,"required":false}`

**输入、行为与副作用。** POST /projects/{slug}/im/accounts 创建聊天账号（要求项目 editor 角色）。weixin 省略静态凭据，CLI 自动写入待扫码占位并提示运行 viat im account bind；feishu/lark/wecom/dingtalk 需提供 --resource，或提供 --app-id 加 --app-secret / --app-secret-stdin（省略 --app-secret 时在终端无回显提示输入）。

**实际输出与退出。** 文本输出 created chat account &lt;name&gt; (&lt;platform&gt;)（微信附扫码提示）；--json 输出不含秘密的 AccountPublic。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im account create --name demo_bot --platform weixin --enabled=false
```

**失败处理、验证与清理。** 优先用 --resource 或 --app-secret-stdin 避免秘密落入 shell 历史。重名、参数冲突或触及上限退出 1。清理演示账号请用 im account delete。

## viat im account delete

**前提与权限。** 平台登录、已选择项目，有效项目角色为 Owner/Admin/Developer。Operator 不可用，包括只读形式。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im account delete <NAME>
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | — |

Clap 参数组（literal metadata）：`{"arguments":["name"],"id":"Delete","multiple":true,"required":false}`

**输入、行为与副作用。** DELETE /projects/{slug}/im/accounts/{name} 删除账号（要求项目 editor 角色）；若仍有聊天触发器或告警规则指向该账号会返回 400 拒绝。

**实际输出与退出。** stdout: deleted chat account &lt;name&gt;；成功退出 0。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im account delete demo_bot
```

**失败处理、验证与清理。** 删除扫码绑定的微信账号会永久丢失其 token，删除前请确认。

## viat im account disable

**前提与权限。** 平台登录、已选择项目，有效项目角色为 Owner/Admin/Developer。Operator 不可用，包括只读形式。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im account disable <NAME>
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | — |

Clap 参数组（literal metadata）：`{"arguments":["name"],"id":"Disable","multiple":true,"required":false}`

**输入、行为与副作用。** 先 GET 当前账号再以 enabled=false 发 PUT，刻意省略 resource 与 credentials 以保留既有凭据（要求项目 editor 角色）。

**实际输出与退出。** stdout: disabled chat account &lt;name&gt;；成功退出 0。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im account disable demo_bot
```

**失败处理、验证与清理。** 用 im account show 或 health 核查；执行 im account enable 可反转。

## viat im account enable

**前提与权限。** 平台登录、已选择项目，有效项目角色为 Owner/Admin/Developer。Operator 不可用，包括只读形式。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im account enable <NAME>
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | — |

Clap 参数组（literal metadata）：`{"arguments":["name"],"id":"Enable","multiple":true,"required":false}`

**输入、行为与副作用。** 先 GET 当前账号再以 enabled=true 发 PUT，刻意省略 resource 与 credentials 以保留既有凭据（要求项目 editor 角色）。

**实际输出与退出。** stdout: enabled chat account &lt;name&gt;；成功退出 0。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im account enable demo_bot
```

**失败处理、验证与清理。** 用 im account show 或 health 核查；执行 im account disable 可反转。

## viat im account groups

**前提与权限。** 平台登录、已选择项目，有效项目角色为 Owner/Admin/Developer。Operator 不可用，包括只读形式。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im account groups [OPTIONS] <NAME>
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `groups`: `--group` | `String`, 1, `Append` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Population group name(s); omit all to clear |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | 否；条件必填见行为; `false` | — | — |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | — |

Clap 参数组（literal metadata）：`{"arguments":["groups","json","name"],"id":"Groups","multiple":true,"required":false}`

**输入、行为与副作用。** PUT /projects/{slug}/im/accounts/{name}/groups 替换账号所属分组而不触碰凭据（要求项目 editor 角色）；省略 --group 表示清空分组。

**实际输出与退出。** 文本输出更新后的分组列表；--json 输出 {"groups":[...]}。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im account groups demo_bot --group demo-team
```

**失败处理、验证与清理。** 传入原 --group 值重跑即可恢复分组。

## viat im account health

**前提与权限。** 平台登录、已选择项目，并且是该项目成员（包括 Operator）。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im account health [OPTIONS] <NAME>
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | 否；条件必填见行为; `false` | — | — |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | — |

Clap 参数组（literal metadata）：`{"arguments":["json","name"],"id":"Health","multiple":true,"required":false}`

**输入、行为与副作用。** GET /projects/{slug}/im/accounts/{name}/health 返回账号健康状态、status_message 及当前持有连接租约的服务端实例 ID。

**实际输出与退出。** 文本输出 name、platform、enabled、status、message、held_by 与 peer；--json 输出 AccountHealth。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im account health demo_bot --json
```

**失败处理、验证与清理。** 若为 needs_reauth 需重新扫码（微信）或更新凭据。只读，无需清理。

## viat im account list

**前提与权限。** 平台登录、已选择项目，并且是该项目成员（包括 Operator）。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im account list [OPTIONS]
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | 否；条件必填见行为; `false` | — | — |

Clap 参数组（literal metadata）：`{"arguments":["json"],"id":"List","multiple":true,"required":false}`

**输入、行为与副作用。** GET /projects/{slug}/im/accounts 列出所选项目的全部聊天平台账号，绝不返回凭据。

**实际输出与退出。** 文本表显示名称、平台、启用态、显示状态（未扫码微信为 awaiting_binding）、凭据来源与分组；--json 输出原始数组。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im account list --json
```

**失败处理、验证与清理。** 空列表退出 0。只读，无需清理。

## viat im account messages

**前提与权限。** 平台登录、已选择项目，并且是该项目成员（包括 Operator）。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im account messages [OPTIONS] <NAME>
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | 否；条件必填见行为; `false` | — | — |
| `limit`: `--limit` | `i64`, 1, `Set` | 否；条件必填见行为; `20` | — | 原始帮助：Maximum number of messages to return (1-1000) |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | — |

Clap 参数组（literal metadata）：`{"arguments":["json","limit","name"],"id":"Messages","multiple":true,"required":false}`

**输入、行为与副作用。** GET /projects/{slug}/im/accounts/{name}/messages?limit=&lt;n&gt; 查看账号近期入站消息与去重账本（limit 限 1–1000，默认 20）。

**实际输出与退出。** 文本打印时间、状态、聊天类型、发送者、消息 ID、错误、request_id 与重试次数；--json 输出 MessagePublic 数组。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im account messages demo_bot --limit 20 --json
```

**失败处理、验证与清理。** 可凭 request_id 进一步执行 viat logs show 排查脚本报错。只读，无需清理。

## viat im account show

**前提与权限。** 平台登录、已选择项目，并且是该项目成员（包括 Operator）。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im account show [OPTIONS] <NAME>
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | 否；条件必填见行为; `false` | — | — |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | — |

Clap 参数组（literal metadata）：`{"arguments":["json","name"],"id":"Show","multiple":true,"required":false}`

**输入、行为与副作用。** GET /projects/{slug}/im/accounts/{name} 读取单个聊天账号的公开元数据与状态，不暴露秘密。

**实际输出与退出。** 文本打印元数据、凭据模式、分组、peer 标识与时间戳；--json 输出 AccountPublic。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im account show demo_bot --json
```

**失败处理、验证与清理。** 404 表示账号名不存在，请先用 im account list 核对。只读，无需清理。

## viat im bind-link create

**前提与权限。** 平台登录、已选择项目，有效项目角色为 Owner/Admin/Developer。Operator 不可用，包括只读形式。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im bind-link create [OPTIONS] --platform <PLATFORM>
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `groups`: `--group` | `String`, 1, `Append` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Population group(s) stamped onto accounts admitted by this link; repeatable |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | 否；条件必填见行为; `false` | — | — |
| `label`: `--label` | `String`, 1, `Set` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Optional operator label for auditing |
| `max_uses`: `--max-uses` | `i32`, 1, `Set` | 否；条件必填见行为; `1` | — | 原始帮助：Maximum successful bindings allowed (default 1) |
| `meta`: `--meta` | `String`, 1, `Set` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Optional JSON object merged into resulting accounts' metadata |
| `platform`: `--platform` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | 原始帮助：Platform (currently `weixin`) |
| `ttl_hours`: `--ttl-hours` | `i64`, 1, `Set` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Lifetime in hours (default 24, clamped by server max) |

Clap 参数组（literal metadata）：`{"arguments":["groups","json","label","max_uses","meta","platform","ttl_hours"],"id":"Create","multiple":true,"required":false}`

**输入、行为与副作用。** POST /projects/{slug}/im/bind-links 生成仅展示一次的自助绑定链接（--max-uses 默认为 1）。要求服务端配置了 VIAT_IM_BIND_BASE_URL 且调用者具备项目 editor 角色。

**实际输出与退出。** 文本打印 ID、一次性 URL、到期时间与最大使用次数；--json 输出 MintResp。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im bind-link create --platform weixin --ttl-hours 24 --max-uses 1
```

**失败处理、验证与清理。** 该 URL 即能力令牌，请妥善保管；泄露或不再使用时立即执行 im bind-link revoke &lt;id&gt; 吊销。

## viat im bind-link list

**前提与权限。** 平台登录、已选择项目，并且是该项目成员（包括 Operator）。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im bind-link list [OPTIONS]
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | 否；条件必填见行为; `false` | — | — |

Clap 参数组（literal metadata）：`{"arguments":["json"],"id":"List","multiple":true,"required":false}`

**输入、行为与副作用。** GET /projects/{slug}/im/bind-links 列出自助绑定链接及其使用次数，不暴露原始链接 token。

**实际输出与退出。** 文本表显示 ID、平台、状态（active/exhausted/expired/revoked）、已用/上限、到期时间与标签/分组；--json 输出 BindLinkPublic 数组。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im bind-link list --json
```

**失败处理、验证与清理。** 只读，无需清理。

## viat im bind-link revoke

**前提与权限。** 平台登录、已选择项目，有效项目角色为 Owner/Admin/Developer。Operator 不可用，包括只读形式。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im bind-link revoke <ID>
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `id`: `<ID> (#1)` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | — |

Clap 参数组（literal metadata）：`{"arguments":["id"],"id":"Revoke","multiple":true,"required":false}`

**输入、行为与副作用。** DELETE /projects/{slug}/im/bind-links/{id} 吊销自助绑定链接以阻止继续使用；已通过该链接绑定的账号不受影响。

**实际输出与退出。** stdout: revoked bind link &lt;id&gt;；成功退出 0。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im bind-link revoke 00000000-0000-4000-8000-000000000001
```

**失败处理、验证与清理。** 404 表示链接不存在或已吊销，可用 im bind-link list 核查。

## viat im bind-link uses

**前提与权限。** 平台登录、已选择项目，并且是该项目成员（包括 Operator）。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im bind-link uses [OPTIONS] <ID>
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `id`: `<ID> (#1)` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | — |
| `json`: `--json` | `bool`, 0, `SetTrue` | 否；条件必填见行为; `false` | — | — |

Clap 参数组（literal metadata）：`{"arguments":["id","json"],"id":"Uses","multiple":true,"required":false}`

**输入、行为与副作用。** GET /projects/{slug}/im/bind-links/{id}/uses 审计通过该绑定链接创建了哪些账号与 peer 标识。

**实际输出与退出。** 文本表显示绑定时间、账号 ID 与 peer 标识；--json 输出 BindLinkUse 数组。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im bind-link uses 00000000-0000-4000-8000-000000000001 --json
```

**失败处理、验证与清理。** 只读审计查询，无需清理。

## viat im identity bind

**前提与权限。** 平台登录、已选择项目，有效项目角色为 Owner/Admin/Developer。Operator 不可用，包括只读形式。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im identity bind [OPTIONS] --platform <PLATFORM> --sender-key <SENDER_KEY> --user <USER>
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | 否；条件必填见行为; `false` | — | — |
| `platform`: `--platform` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | 原始帮助：Platform: weixin &#124; feishu &#124; lark &#124; wecom &#124; dingtalk |
| `sender_key`: `--sender-key` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | 原始帮助：Platform-side sender identifier |
| `user`: `--user` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | 原始帮助：Project user identity |

Clap 参数组（literal metadata）：`{"arguments":["json","platform","sender_key","user"],"id":"Bind","multiple":true,"required":false}`

**输入、行为与副作用。** POST /projects/{slug}/im/identities 将平台发送者键绑定到既有项目用户（bound_via=admin），要求项目 editor 角色。

**实际输出与退出。** 文本输出 bound &lt;platform&gt;:<sender_key> -> &lt;user&gt; (id &lt;UUID&gt;)；--json 输出 IdentityPublic。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im identity bind --platform weixin --sender-key demo-sender --user demo_user
```

**失败处理、验证与清理。** 项目用户不存在或权限不足退出 1。解绑请用 im identity unbind &lt;id&gt;。

## viat im identity list

**前提与权限。** 平台登录、已选择项目，并且是该项目成员（包括 Operator）。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im identity list [OPTIONS]
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | 否；条件必填见行为; `false` | — | — |
| `platform`: `--platform` | `String`, 1, `Set` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Filter by platform |
| `user`: `--user` | `String`, 1, `Set` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Filter by project user identity |

Clap 参数组（literal metadata）：`{"arguments":["json","platform","user"],"id":"List","multiple":true,"required":false}`

**输入、行为与副作用。** GET /projects/{slug}/im/identities 列出聊天发送者到项目用户的身份映射，可按 --platform 与 --user 筛选。

**实际输出与退出。** 文本表显示绑定 UUID、平台、发送者键、用户、绑定来源与时间；--json 输出 IdentityPublic 数组。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im identity list --json
```

**失败处理、验证与清理。** --user 不存在时返回 404。只读，无需清理。

## viat im identity unbind

**前提与权限。** 平台登录、已选择项目，有效项目角色为 Owner/Admin/Developer。Operator 不可用，包括只读形式。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im identity unbind <ID>
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `id`: `<ID> (#1)` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | — |

Clap 参数组（literal metadata）：`{"arguments":["id"],"id":"Unbind","multiple":true,"required":false}`

**输入、行为与副作用。** DELETE /projects/{slug}/im/identities/{id} 按 UUID 解除单个发送者与项目用户的绑定，要求项目 editor 角色。

**实际输出与退出。** stdout: unbound chat identity &lt;id&gt;；成功退出 0。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im identity unbind 00000000-0000-4000-8000-000000000001
```

**失败处理、验证与清理。** 404 表示 UUID 不存在，请查 im identity list；需要时可用 im identity bind 重新绑定。

## viat im trigger create

**前提与权限。** 平台登录、已选择项目，有效项目角色为 Owner/Admin/Developer。Operator 不可用，包括只读形式。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im trigger create [OPTIONS] --name <NAME> --platform <PLATFORM> --target <TARGET>
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `account`: `--account` | `String`, 1, `Set` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Pin this trigger to one chat account by name (omit to fan in across accounts) |
| `account_groups`: `--account-group` | `String`, 1, `Append` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Restrict fan-in to accounts in these population groups; repeatable |
| `ack_after_ms`: `--ack-after-ms` | `u64`, 1, `Set` | 否；条件必填见行为; `1500` | — | 原始帮助：Delay in milliseconds before showing in-flight feedback (0–60000) |
| `ack_text`: `--ack-text` | `String`, 1, `Set` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Optional delayed acknowledgement text sent after `--ack-after-ms` |
| `chat_type`: `--chat-type` | `String`, 1, `Set` | 否；条件必填见行为; `any` | — | 原始帮助：Chat scope: any &#124; direct &#124; group |
| `enabled`: `--enabled` | `bool`, 1, `Set` | 否；条件必填见行为; `true` | `{"aliases":[],"help":null,"hidden":false,"name":"false"}` / `{"aliases":[],"help":null,"hidden":false,"name":"true"}` | 原始帮助：Whether the trigger starts enabled (e.g. `--enabled=false`) |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `identity_key`: `--identity-key` | `String`, 1, `Set` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Dotted envelope path for sender identity key (default `message.sender_id`) |
| `identity_mode`: `--identity-mode` | `String`, 1, `Set` | 否；条件必填见行为; `off` | — | 原始帮助：Sender identity resolution mode: off &#124; optional &#124; required |
| `identity_prompt`: `--identity-prompt` | `String`, 1, `Set` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Reply message for unbound senders in `required` mode containing `{url}` |
| `identity_rule`: `--identity-rule` | `String`, 1, `Set` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Auto-bind rule template containing `{key}` |
| `inputs`: `--inputs` | `String`, 1, `Set` | 否；条件必填见行为; `{}` | — | 原始帮助：Static JSON object merged into trigger inputs |
| `json`: `--json` | `bool`, 0, `SetTrue` | 否；条件必填见行为; `false` | — | — |
| `keyword`: `--keyword` | `String`, 1, `Set` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Optional keyword prefix/substring filter |
| `max_concurrent_runs`: `--max-concurrent-runs` | `i32`, 1, `Set` | 否；条件必填见行为; `4` | — | 原始帮助：Maximum concurrent runs allowed for this trigger |
| `name`: `--name` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | 原始帮助：Trigger name (unique within the project) |
| `on_error_reply`: `--on-error-reply` | `String`, 1, `Set` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Optional error fallback reply template (supports `{request_id}` and `{error_kind}`) |
| `platform`: `--platform` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | 原始帮助：Platform: weixin &#124; feishu &#124; lark &#124; wecom &#124; dingtalk |
| `require_mention`: `--require-mention` | `bool`, 0, `SetTrue` | 否；条件必填见行为; `false` | — | 原始帮助：Require an @-mention in group chats (Feishu / Lark only) |
| `target`: `--target` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | 原始帮助：Target to run: `script:<name>` or `workflow:<name>` |
| `typing`: `--typing` | `bool`, 1, `Set` | 否；条件必填见行为; `true` | `{"aliases":[],"help":null,"hidden":false,"name":"false"}` / `{"aliases":[],"help":null,"hidden":false,"name":"true"}` | 原始帮助：Enable native in-flight feedback (WeChat typing, Feishu reaction, WeCom stream placeholder) |

Clap 参数组（literal metadata）：`{"arguments":["account","account_groups","ack_after_ms","ack_text","chat_type","enabled","identity_key","identity_mode","identity_prompt","identity_rule","inputs","json","keyword","max_concurrent_runs","name","on_error_reply","platform","require_mention","target","typing"],"id":"Create","multiple":true,"required":false}`

**输入、行为与副作用。** POST /projects/{slug}/im/triggers 创建指向 script:&lt;name&gt; 或 workflow:&lt;name&gt; 的聊天触发器（要求项目 editor 角色）。服务端校验平台、聊天类型、目标存在性、require_mention 平台支持、并发上限（1–256）、params 结构、feedback 配置（--typing、--ack-after-ms、--ack-text、--on-error-reply）与身份模式组合。

**实际输出与退出。** 文本输出 created chat trigger &lt;name&gt; (&lt;platform&gt; -> &lt;target&gt;)；--json 输出 TriggerPublic。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im trigger create --name demo_trigger --platform weixin --target script:demo_echo --chat-type direct --enabled=false
```

**失败处理、验证与清理。** 目标不存在、账号平台不匹配或无效 --require-mention 会退出 1。清理演示触发器请用 im trigger delete。

## viat im trigger delete

**前提与权限。** 平台登录、已选择项目，有效项目角色为 Owner/Admin/Developer。Operator 不可用，包括只读形式。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im trigger delete <NAME>
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | — |

Clap 参数组（literal metadata）：`{"arguments":["name"],"id":"Delete","multiple":true,"required":false}`

**输入、行为与副作用。** DELETE /projects/{slug}/im/triggers/{name} 删除路由规则（要求项目 editor 角色），不影响目标脚本、工作流或聊天账号。

**实际输出与退出。** stdout: deleted chat trigger &lt;name&gt;；成功退出 0。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im trigger delete demo_trigger
```

**失败处理、验证与清理。** 用 im trigger list 确认已删除；需要时可用 im trigger create 或 viat push --only chat 重建。

## viat im trigger disable

**前提与权限。** 平台登录、已选择项目，有效项目角色为 Owner/Admin/Developer。Operator 不可用，包括只读形式。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im trigger disable <NAME>
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | — |

Clap 参数组（literal metadata）：`{"arguments":["name"],"id":"Disable","multiple":true,"required":false}`

**输入、行为与副作用。** 先 GET 完整触发器并将 account_id 还原为账号名，再完整 PUT 回写并翻转 enabled=false（要求项目 editor 角色），完整保留 params、feedback、身份规则、inputs、require_mention 与 max_concurrent_runs。

**实际输出与退出。** stdout: disabled chat trigger &lt;name&gt;；成功退出 0。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im trigger disable demo_trigger
```

**失败处理、验证与清理。** 用 im trigger show 核查；执行 im trigger enable 可反转。

## viat im trigger enable

**前提与权限。** 平台登录、已选择项目，有效项目角色为 Owner/Admin/Developer。Operator 不可用，包括只读形式。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im trigger enable <NAME>
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | — |

Clap 参数组（literal metadata）：`{"arguments":["name"],"id":"Enable","multiple":true,"required":false}`

**输入、行为与副作用。** 先 GET 完整触发器并将 account_id 还原为账号名，再完整 PUT 回写并翻转 enabled=true（要求项目 editor 角色），完整保留 params、feedback、身份规则、inputs、require_mention 与 max_concurrent_runs。

**实际输出与退出。** stdout: enabled chat trigger &lt;name&gt;；成功退出 0。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im trigger enable demo_trigger
```

**失败处理、验证与清理。** 用 im trigger show 核查；执行 im trigger disable 可反转。

## viat im trigger list

**前提与权限。** 平台登录、已选择项目，并且是该项目成员（包括 Operator）。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im trigger list [OPTIONS]
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | 否；条件必填见行为; `false` | — | — |

Clap 参数组（literal metadata）：`{"arguments":["json"],"id":"List","multiple":true,"required":false}`

**输入、行为与副作用。** GET /projects/{slug}/im/triggers 列出所选项目的聊天触发器，文本视图自动把 pinned account_id 解析为账号名。

**实际输出与退出。** 文本表显示名称、启用态、平台、账号/分组、聊天类型、关键字与目标；--json 输出 TriggerPublic 数组。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im trigger list --json
```

**失败处理、验证与清理。** 空列表退出 0。只读，无需清理。

## viat im trigger show

**前提与权限。** 平台登录、已选择项目，并且是该项目成员（包括 Operator）。 以下合成名称仅用于隔离演示项目；标识符请替换成该项目 list/create 返回的值。

```text
Usage: viat im trigger show [OPTIONS] <NAME>
```

**命令别名：** 无。

| 参数 ID / 完整拼写 | 类型、消费值数量、action | 必填 / 默认 | 允许值 | 冲突、别名、解析与原始 Clap 帮助 |
| --- | --- | --- | --- | --- |
| `help`: `--help` / `-h` | `String`, 0, `Help` | 否；条件必填见行为; Clap 无显式默认 | — | 原始帮助：Print help |
| `json`: `--json` | `bool`, 0, `SetTrue` | 否；条件必填见行为; `false` | — | — |
| `name`: `<NAME> (#1)` | `String`, 1, `Set` | 是; Clap 无显式默认 | — | — |

Clap 参数组（literal metadata）：`{"arguments":["json","name"],"id":"Show","multiple":true,"required":false}`

**输入、行为与副作用。** GET /projects/{slug}/im/triggers/{name} 读取单个触发器的完整路由、并发、params 与身份绑定配置。

**实际输出与退出。** 文本输出触发器全部字段；--json 输出 TriggerPublic。 除本节例外外，正常完成为 0，参数/文件/HTTP/运行错误为非零（解析错误通常 2，运行错误通常 1）。

**合成调用示例（只校验语法，不执行）。**

```sh
viat im trigger show demo_trigger --json
```

**失败处理、验证与清理。** 404 表示触发器不存在，请查 im trigger list。只读，无需清理。

## 核验依据

语法来自固定 Clap 合同与 main.rs；行为/权限核对以下源文件，路径相对产品仓库根。

- `crates/viat-cli/src/commands/im.rs`
- `crates/viat-api/src/handlers/im.rs`
- `crates/viat-api/src/handlers/im_identities.rs`
- `crates/viat-api/src/handlers/im_bind.rs`
