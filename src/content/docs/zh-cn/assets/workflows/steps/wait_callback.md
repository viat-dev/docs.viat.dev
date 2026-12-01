---
title: 'wait_callback 步骤'
description: '提交外部长时作业并挂起工作流，等待进度心跳与最终回调后恢复执行。'
doc_id: workflow.step.wait_callback
verified_release: '1.1.0'
channel: stable
---

# wait_callback 步骤

`wait_callback` 把长时计算交给外部调度系统（如 Slurm、Nextflow、Kubernetes Job 或远程计算服务），随后释放本机 worker 并将工作流挂起为 `waiting` 状态；待外部作业通过能力令牌回调结果后，引擎从持久化检查点确定性重放并继续执行后续步骤。

| 字段 | 必填、默认与合法值 |
| --- | --- |
| `id` | 必填字符串 `[a-z][a-z0-9_]*`，整份定义全局唯一。 |
| `wait_callback.submit` | 必填项目脚本资产引用（裸名或 `folder/name`），用于向外部系统提交作业。 |
| `wait_callback.on_cancel` | 可选项目脚本资产引用；当处于 `waiting` 的运行被取消时，平台在后台以 30 秒上限调用该脚本执行外部取消。 |
| `wait_callback.timeout` | 必填等待超时时长字符串，支持 `s`/`m`/`h`/`d`（如 `30m`、`24h`、`7d`），范围 `10s` 至 `VIAT_MAX_CALLBACK_TIMEOUT_SECS`（默认 7 天）。 |
| `wait_callback.heartbeat_timeout` | 可选心跳超时时长字符串，范围与格式同 `timeout`，且不得大于 `timeout`。超时未收到进度心跳时触发 `callback_heartbeat_timeout`。 |
| `wait_callback.hold_concurrency` | 可选布尔值，默认 `true`。为 `true` 时，运行在 `waiting` 期间继续占用所属 `concurrency_key` 的并发名额；设为 `false` 则在挂起期间释放槽位。 |
| `args` | 可选映射，默认 `{}`；传给 `submit` 脚本的解析参数，并作为 `args` 字段透传给 `on_cancel`。 |
| `retry` | 可选重试策略，语义同 [错误与重试](../error-handling.md)。 |
| `on_error` | 默认 `fail`；支持 `fail`、`continue` 或 `{catch: [...]}`。 |

> [!NOTE]
> `wait_callback` 只能在**异步运行**（如 `X-Viat-Async: true`、always-async 端点、`ctx.tasks.enqueue` 或后台测试运行）的顶层步骤、`if` 分支或 `catch` 分支中使用。解析器会拒绝将 `wait_callback` 放在 `parallel`、`for_each`、`while`、`until` 或嵌套子工作流内；同步 HTTP 调用执行到该步骤会返回失败。

## 提交脚本与回调上下文

执行 `submit` 脚本时，平台自动注入单次随机 256 位能力令牌与回调地址：

- Python / TypeScript / Lua：`ctx.callback` 包含 `id`、`token`、`progress_url`、`complete_url`、`fail_url`（若部署设置了 `VIAT_PUBLIC_URL`，地址为完整 URL，否则为以 `/p/{slug}/_callbacks/...` 开头的相对路径）。
- Shell：环境变量 `VIAT_CALLBACK` 为上述字段的 JSON 对象。

令牌在日志接收器中自动脱敏。外部作业调用回调端点时，通过 `Authorization: Bearer <token>` 或 `X-Viat-Callback-Token: <token>` 携带令牌；缺失、错误令牌或未知回调 ID 一律返回 `404`。

## 外部回调协议

| 端点 | 请求体 | 行为与幂等性 |
| --- | --- | --- |
| `POST /p/{slug}/_callbacks/{id}/progress` | `{"percent": 45, "message": "aligning", "logs": ["line 1"]}`（字段均可选；`percent` 范围 `0..=100`，单次 `logs` 最多 100 行 / 64 KiB） | 刷新 `last_heartbeat_at`，更新运行进度，并将 `logs` 追加到当前步骤的实时日志。已终结回调返回 `409 conflict`。 |
| `POST /p/{slug}/_callbacks/{id}/complete` | `{"output": {...}}`（序列化上限 2 MiB；大数据请存对象存储后传 key） | 写入步骤检查点并将工作流重新入队唤醒。成功值绑定为 `$id.output`。重复调用幂等返回 `200 already_completed`；与失败/取消冲突返回 `409 conflict`。 |
| `POST /p/{slug}/_callbacks/{id}/fail` | `{"code": "oom", "message": "killed", "retryable": false}`（字段均可选） | 写入失败检查点并唤醒工作流走 `retry` / `on_error` 策略。重复调用幂等返回 `200 already_failed`。 |

平台先以 `pending` 创建回调行再执行 `submit` 脚本：即使外部系统在 `submit` 返回之前就回调了 `/complete`，引擎也会直接接收结果而不会丢信号。

## 取消与反向控制

当运维人员或 `ctx.tasks.cancel` 取消处于 `waiting` 的工作流时，平台原子将运行与回调标记为 `cancelled`；若声明了 `on_cancel`，后台会启动一次最长 30 秒的清理脚本调用，传入参数：

```json
{
  "run_id": "0194b1c2-...",
  "step_id": "run_pipeline",
  "submit_output": {"job_id": "slurm-4821"},
  "args": {"sample_id": "S-001"}
}
```

`on_cancel` 失败或超时只记录警告，不会撤销取消状态。

## 完整示例与清理

创建提交脚本 `scripts/submit_job.py`（演示模式仅返回模拟作业号，不触发真实外部集群）：

```python
from viat import ctx

def main(sample_id: str):
    cb = ctx.callback
    return {
        "job_id": f"sim-{sample_id}",
        "complete_url": cb.complete_url,
    }
```

保存工作流 `workflows/external_pipeline.yaml`：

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

将该工作流绑定到端点并发布后，以 `X-Viat-Async: true` 调用端点，运行进入 `waiting`；向回调 `complete_url` 提交 `{"output":{"variants":42}}` 后，工作流自动恢复并输出 `{"result":{"variants":42}}`。清理一次性示例时先取消发布并删除端点，再删除工作流与脚本。参见[工作流参考](../overview.md)、[限制与快照](../limits.md)与[运行检查与取消](../../../operations/runs.md)。
