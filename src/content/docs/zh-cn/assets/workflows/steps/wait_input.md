---
title: 'wait_input 步骤'
description: '在工作流中插入人工确认、审批或结构化选择节点，经 Schema 校验后恢复执行。'
doc_id: workflow.step.wait_input
verified_release: '1.1.0'
channel: stable
---

# wait_input 步骤

`wait_input` 复用了统一回调表与持久重放机制，用于在工作流中暂停并等待人工确认、审批或表单选择。响应提交后会按声明的 JSON Schema 校验，并由服务端写入不可伪造的响应者审计信息 `_responded_by`，随后自动唤醒工作流继续执行。

| 字段 | 必填、默认与合法值 |
| --- | --- |
| `id` | 必填字符串 `[a-z][a-z0-9_]*`，整份定义全局唯一。 |
| `wait_input.title` | 必填非空字符串或工作流表达式（如 `"审核报告"` 或 `$prepare.output.title`），展示在控制台审批卡片与待办列表中。 |
| `wait_input.description` | 可选字符串或工作流表达式，用于展示待确认上下文摘要。 |
| `wait_input.timeout` | 必填等待超时时长字符串（`10s` 至 `VIAT_MAX_CALLBACK_TIMEOUT_SECS`，默认上限 7 天）。超时未响应触发 `callback_timeout`。 |
| `wait_input.schema` | 可选 Draft-7 JSON Schema，顶层必须声明 `type: object`。解析工作流时即编译校验；提交响应不符合 Schema 时返回 `400 schema_validation_failed`，运行保持 `waiting`。 |
| `wait_input.approvers.roles` | 可选项目角色名列表。项目终端用户轨道仅允许角色命中列表（或 `is_admin`）的用户查看和响应；为空时任意已认证项目用户可响应。 |
| `wait_input.notify` | 可选通知脚本资产引用（如发送飞书/企微/邮件卡片）。声明后先创建回调并注入 `ctx.callback`（含 `respond_url` 与单次能力令牌）执行通知脚本，再挂起为 `waiting`。 |
| `wait_input.hold_concurrency` | 可选布尔值，默认 **`false`**——人工等待通常持续数小时至数天，默认立即释放 `concurrency_key` 槽位，不阻塞后续计算任务。 |
| `args` | 可选映射，默认 `{}`；仅在声明 `notify` 时传给通知脚本。 |
| `retry` | 可选重试策略（作用于 `notify` 脚本）。 |
| `on_error` | 默认 `fail`；支持 `fail`、`continue` 或 `{catch: [...]}`，可捕获驳回（`human_rejected`）与超时（`callback_timeout`）。 |

> [!NOTE]
> 与 [wait_callback](wait_callback.md) 相同，`wait_input` 仅支持在**异步运行**的顶层步骤、`if` 分支或 `catch` 分支中使用，不可置于 `parallel`、`for_each`、`while`、`until` 或嵌套子工作流中。

## 双轨响应接口与鉴权

人工响应支持三条互补路径，共享同一套 Schema 校验、2 MiB 负载上限与原子唤醒逻辑：

| 轨道 | 端点 | 鉴权与适用场景 |
| --- | --- | --- |
| 控制台轨道 | `GET /projects/{slug}/callbacks`、`POST /projects/{slug}/callbacks/{id}/respond` | 平台成员凭据；列表需要项目成员资格，响应需要 **Owner/Admin/Developer**。控制台运行详情抽屉在运行处于 `waiting` 时自动按 `schema` 渲染审批表单。 |
| 项目用户轨道 | `GET /p/{slug}/_callbacks/pending`、`POST /p/{slug}/_callbacks/{id}/respond` | 项目终端用户会话令牌（`Authorization: Bearer <user_token>`）；严格校验 `approver_roles` / `is_admin`，无权限角色响应返回 `403`。适用于业务方自建审批前端。 |
| 能力令牌轨道 | `POST /p/{slug}/_callbacks/{id}/complete` | `notify` 脚本拿到的单次回调令牌；适用于 IM 交互卡片或邮件一键审批回调，同样强制执行 `schema` 校验。 |

响应请求体示例（确认提交）：

```json
{
  "input": {
    "decision": "approve",
    "comment": "已复核阴性对照"
  }
}
```

驳回请求体示例（触发 `human_rejected` 错误并交由 `on_error` 处理）：

```json
{
  "reject": true,
  "reason": "样本质控不通过，需要复测"
}
```

## 服务端审计字段 `_responded_by`

无论通过哪条轨道提交，服务端都会在 Schema 校验**之前**剥离客户端传入的 `_responded_by`（防止伪造并兼容 `additionalProperties: false`），校验通过后由服务端强制写入：

```json
{
  "decision": "approve",
  "comment": "已复核阴性对照",
  "_responded_by": {
    "kind": "project_user",
    "id": "0194b1c2-...",
    "identity": "dr.zhang@hospital.org",
    "role": "clinician",
    "at": "2026-12-01T10:30:00Z"
  }
}
```

`kind` 取值为 `platform_user`、`project_user` 或 `callback_token`。后续步骤可通过 `$review.output.decision` 与 `$review.output._responded_by.identity` 直接引用决策与真实审批人。

## 完整示例与清理

保存 `workflows/clinical_review.yaml`：

```yaml
inputs:
  sample_id: string
steps:
  - id: review_report
    wait_input:
      title: "审核复核报告"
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

绑定端点并以 `X-Viat-Async: true` 调用后，可在控制台「运行」页打开该 `waiting` 运行直接填写动态生成的单选/备注表单并点击确认或驳回，或由具有 `clinician` 角色的项目用户调用 `POST /p/{slug}/_callbacks/{id}/respond`。清理一次性示例时先取消发布并删除端点，再删除工作流。参见[工作流参考](../overview.md)、[wait_callback 步骤](wait_callback.md)与[运行检查与取消](../../../operations/runs.md)。
