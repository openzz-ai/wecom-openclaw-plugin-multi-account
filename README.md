# WeCom OpenClaw Plugin - Multi Account Support

## 简介

本项目是基于官方 @wecom/wecom-openclaw-plugin 的多账号支持修改版本，允许在单个 OpenClaw 实例中配置多个企业微信机器人，每个机器人可以绑定到不同的 Agent。

## 原版 vs 修改版

| 功能 | 原版 (官方) | 修改版 |
|------|------------|--------|
| 多 Bot 支持 | 只支持单个 bot | 支持多个 bot |
| 多 Agent 路由 | 不支持 | 支持按 bot → agent 路由 |
| 独立 WebSocket 连接 | 单连接 | 每个 bot 独立连接 |

## 安装

### 方式一：从本仓库安装

```bash
# 克隆仓库
git clone https://github.com/openzz-ai/wecom-openclaw-plugin-multi-account.git

# 复制到 OpenClaw 扩展目录
cp -r wecom-openclaw-plugin-multi-account /path/to/openclaw/extensions/

# 修改配置（见下方配置部分）
```

### 方式二：直接替换官方插件文件

```bash
# 备份原文件
cp /path/to/openclaw/extensions/wecom-openclaw-plugin/dist/index.esm.js ./index.esm.js.bak
cp /path/to/openclaw/extensions/wecom-openclaw-plugin/dist/index.cjs.js ./index.cjs.js.bak

# 替换文件
cp index.esm.js /path/to/openclaw/extensions/wecom-openclaw-plugin/dist/
cp index.cjs.js /path/to/openclaw/extensions/wecom-openclaw-plugin/dist/

# 重启 OpenClaw
docker restart OpenClaw
```

## 配置

### OpenClaw 配置示例 (openclaw.json)

```json
{
  "channels": {
    "wecom": {
      "enabled": true,
      "defaultAccount": "default",
      "accounts": {
        "default": {
          "enabled": true,
          "botId": "你的第一个机器人BotID",
          "secret": "你的第一个机器人Secret",
          "dmPolicy": "open",
          "groupPolicy": "allowlist",
          "allowFrom": ["*"]
        },
        "bot2": {
          "enabled": true,
          "botId": "你的第二个机器人BotID",
          "secret": "你的第二个机器人Secret"
        }
      }
    }
  },
  "bindings": [
    {
      "type": "route",
      "agentId": "main",
      "match": {
        "channel": "wecom",
        "accountId": "default"
      }
    },
    {
      "type": "route",
      "agentId": "personal-secretary",
      "match": {
        "channel": "wecom",
        "accountId": "bot2"
      }
    }
  ]
}
```

### 配置说明

#### channels.wecom.accounts

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| accountId | string | 是 | 账号标识符，自定义名称 |
| botId | string | 是 | 企业微信机器人的 Bot ID |
| secret | string | 是 | 企业微信机器人的 Secret |
| enabled | boolean | 否 | 是否启用，默认 true |
| dmPolicy | string | 否 | DM 策略: open/allowlist/pairing/disabled |
| groupPolicy | string | 否 | 群组策略: open/allowlist/disabled |
| allowFrom | array | 否 | 允许的用户 ID 列表 |
| sendThinkingMessage | boolean | 否 | 是否发送思考中消息 |

#### channels.wecom.defaultAccount

指定默认账号 ID，当消息无法匹配到具体账号时使用。

#### bindings

定义消息路由规则：

| 字段 | 说明 |
|------|------|
| type | 固定为 "route" |
| agentId | Agent ID（在 agents.list 中定义） |
| match.channel | 固定为 "wecom" |
| match.accountId | 要匹配的账号 ID |

## 工作原理

每个企业微信机器人通过独立的 WebSocket 连接与 OpenClaw 通信，消息根据发送到的机器人自动路由到对应的 Agent。

## 企业微信后台配置

每个机器人都需要在企业微信管理后台单独配置：

1. 登录企业微信管理后台
2. 进入「应用管理」→「应用」→ 创建/选择机器人
3. 获取应用的 AgentId（Bot ID）和 Secret
4. 配置接收消息模式为「使用 Stream API 接收消息」
5. WebSocket 地址: wss://openws.work.weixin.qq.com

## 验证

重启 OpenClaw 后，检查状态：

```bash
openclaw status --all
```

应该看到类似输出：

```
企业微信 accounts
┌────────────────────┬──────────┬────────────────────────────────┐
│ Account            │ Status   │ Notes                          │
├────────────────────┼──────────┼────────────────────────────────┤
│ default (企业微信) │ OK       │ configured                     │
│ bot2 (企业微信)    │ OK       │ configured                     │
└────────────────────┴──────────┴────────────────────────────────┘
```

## 故障排查

### 问题：只看到一个账号

原因：插件文件未正确更新

解决：
1. 确保同时更新了 index.esm.js 和 index.cjs.js
2. 重启 OpenClaw 容器
3. 检查配置格式是否正确

### 问题：账号状态不是 OK

解决：
1. 检查 botId 和 secret 是否正确
2. 检查企业微信后台应用是否启用
3. 检查网络连接是否正常

## 文件修改说明

主要修改了两个函数：

### 1. listAccountIds 函数
从配置中读取所有 accounts，返回账号列表而非固定的 DEFAULT_ACCOUNT_ID

### 2. resolveWeComAccount 函数
支持按 accountId 读取对应的账号配置，并合并到主配置中

## License

MIT

## 参考

- 官方插件: https://github.com/WecomTeam/wecom-openclaw-plugin
- OpenClaw: https://github.com/nicktorn/openclaw
