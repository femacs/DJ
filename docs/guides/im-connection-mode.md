# 设置 IM 账号的收件模式

每条 IM 连接有一个收件模式，适用于平台支持的机器人或本人账号。订阅仍决定哪些消息会通知 AI。

| 模式 | 何时收件 | 默认使用场景 |
| --- | --- | --- |
| `persistent` 持续连接 | DJ 运行期间持续接收消息，包括没有有效订阅时 | 静态连接省略 `connection_mode` |
| `on_demand` 按需连接 | 第一条有效订阅启用时开始收件，最后一条暂停或删除时停止 | 动态接入的国内飞书机器人 |

按需账号闲置时，获准调用方仍可主动查询、发送或回复。Slack 同一应用下的账号共用一条 Socket Mode 连接，停止其中一个账号的收件时，其他仍在收件的账号会继续使用该连接。外部程序接管的收件入口由外部程序维护。

## 从配置或接口切换

管理员可以在 `service.json` 对应的 `connections[]` 条目中设置 `"connection_mode": "on_demand"` 或 `"connection_mode": "persistent"`，然后重载配置。动态接入的飞书账号也可修改其私有配置，并在服务重启时加载。

运行中的账号可通过 `connection.set_mode` 切换。先读连接，取返回的 `data.revision`，再用自己的客户端身份提交变更。将示例中的 `lark-main` 和修订号 `4` 换成读回的实际值。

```sh
dj connection get --connection lark-main --json

dj connection set_mode --json --input - <<'JSON'
{
  "connection_id": "lark-main",
  "connection_mode": "on_demand",
  "expected_revision": 4,
  "idempotency_key": "lark-main-on-demand-1"
}
JSON

dj connection probe --connection lark-main --json
```

创建或修改订阅时，也可在 `subscription.preview` 的 `spec.connection_modes` 数组中加入 `{"connection_id":"lark-main","connection_mode":"persistent","expected_revision":4}`。该账号须是启用规则的来源。预览只校验，`subscription.set` 提交时才一起保存。

两种接口都需要该连接上的 `connection.mode.manage` 权限。模式是账号配置，影响使用此账号的所有订阅。配置会持久保存，后续订阅省略该字段即可沿用。若连接修订号已变化，重新读取后再提交或预览。

## 断线补收与排查

两种模式都会保留断点，网络重连或 DJ 重启后续接订阅有效期间的消息。按需订阅从启用或恢复时开始，停订期间的历史不会作为新订阅通知。飞书和 Slack 从有权访问的会话历史补收，Telegram 从原生更新队列续接。可补收范围取决于平台的消息权限、历史接口和保留期限。

查看 `connection.probe` 中的 `connection_mode`、`intake_requested` 和 `event_source`。如果按需账号显示 `intake_requested: false`，确认至少有一条启用的规则订阅了当前账号身份。为动态接入的飞书机器人建立第一条有效订阅后，再检查事件连接是否已接通。若 `intake_requested: true` 但收件异常，按[故障排查](troubleshooting.md#断线和客户端重启)核对平台权限和补收状态。

完整行为见[收件模式规格](../specs/0040-im-connection-mode.md)，动态接入步骤见[国内飞书应用机器人接入](../../skills/dj/references/clients.md#国内飞书应用机器人接入)。
