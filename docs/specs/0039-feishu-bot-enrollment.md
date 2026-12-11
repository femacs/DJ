# 0039 国内飞书机器人动态接入

`connection.enroll_feishu` 允许获准的本机 DJ 调用主体按 App ID 接入国内飞书自建应用机器人。操作独立于接收对话登记和订阅。它通过私有 Unix socket 接收 `app_id` 和可选的 `app_secret`，用于本机 CLI，不在 MCP 和 GEPO 中发布。调用权限是 `connection.enroll`，可按稳定连接 ID `feishu-<app_id>` 授予。接入后沿用已配置 IM 账号的访问规则。

DJ 用提交的凭据请求国内飞书的应用访问令牌并读取机器人 Open ID。只有两步都成功才保存。每次提供 Secret 都重新校验，包括原值重提和轮换。只传 App ID 时，复用已保存条目。应用身份不符或与显式配置冲突时拒绝。飞书无法验证的请求及错误凭据不覆盖旧配置。该命令按所请求的配置收敛，无需出站幂等键。

DJ 在配置目录的 `managed-feishu/` 下按 App ID 原子保存私有凭据，目录权限为 `0700`，文件权限为 `0600`。常规连接记录只保存凭据引用和连接元数据。Secret 不进入订阅、操作账本、MCP 或结果。服务在本机热挂载账号配置，按 [0040 收件模式](0040-im-connection-mode.md) 启动事件连接，重启时从私有目录恢复，轮换 Secret 复用同一个连接和身份版本。

接入成功说明身份校验和配置保存完成。使用相同 App ID 的外部接收程序应按用户确认的时点切换。接收目标和来源仍由调用方明确选择，然后执行既有 `subscription.preview` / `subscription.set`。按需机器人在首条有效订阅提交后启动，以 `connection.probe` 的 `event_source` 判断事件接通情况。具体操作见 [DJ Skill](../../skills/dj/references/clients.md#国内飞书应用机器人接入)。
