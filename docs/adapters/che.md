# CH.E Daemon 接线

DJ 通过 `che daemon` 暴露的本机 loopback HTTP/JSON-RPC 接口直接连接已运行的 CH.E 进程，核对 PID、监听端口与代际 `generation`，复用同一套发现、创建、改名、投递、历史分页与幂等机制。

## 启动 CH.E Daemon

```sh
che daemon start --profile default --port 0
```

启动后会在 `~/.che/profiles/<profile>/daemon.json`（权限 `0600`）写入 `host`、`port`、`url`、`cwd`、`pid`、`token`、`generation`、`profile`。

## DJ `agent_endpoints` 配置示例

推荐直接绑定 `daemon_file`（由 DJ 以 `O_NOFOLLOW` + 同 UID + `0600` 校验读取令牌）：

```json
{
  "instance_id": "che-default",
  "tool": "che",
  "native_namespace": "che",
  "ownership": "existing",
  "endpoint_ref": "che-default",
  "workspace_scope": "instance",
  "directory": "/path/to/your/workspace",
  "workspace_ref": "che-workspace-default",
  "daemon_file": "/path/to/.che/profiles/default/daemon.json"
}
```

也可以显式配置 loopback `base_url` 与 `credential_ref`：

```json
{
  "instance_id": "che-default",
  "tool": "che",
  "native_namespace": "che",
  "ownership": "existing",
  "endpoint_ref": "che-default",
  "workspace_scope": "instance",
  "directory": "/path/to/your/workspace",
  "workspace_ref": "che-workspace-default",
  "base_url": "http://127.0.0.1:<port>",
  "credential_ref": "che-daemon-token"
}
```

## 协议映射

| DJ 动作 | CH.E Daemon RPC |
| --- | --- |
| `probeInstance` | `health`（校验 `ok`、`pid`、`generation` 及监听归属） |
| `listSessions` / `discover` | `session.list`（分页返回 `runtime_state`、`active_run_id`） |
| `probe` | `session.get` |
| `create` | `session.create`（支持 `idempotency_key`、`provider`、`model`、`title`） |
| `rename` | `session.rename`（append-only label） |
| `submit`（idle） | `run.start`（支持 `idempotency_key`） |
| `submit`（busy / steer） | `run.steer`（按 `session_id` 定位活跃 run，支持 `idempotency_key`） |
| `readMessages` | `session.page`（提取 `user` / `assistant` 记录） |

写出后若发生断线或超时，DJ 按 `unknown` 登记，不会盲目重发。
