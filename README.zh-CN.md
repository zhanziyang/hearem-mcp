<div align="center">
  <a href="https://hearem.cc/zh/mcp/">
    <img src="assets/hearem-icon.png" alt="Hearem" width="88" height="88" />
  </a>

  <h1>Hearem MCP Server</h1>

  <p>
    在 Claude、ChatGPT、Codex、Claude Code、Cursor 等支持 MCP 的 AI 客户端中，直接把文字或公开网页转换成自然语音，支持对话内波形试听播放与 MP3 下载。
  </p>

  <p>
    <a href="https://glama.ai/mcp/connectors/io.github.zhanziyang/hearem-mcp">
      <img src="https://glama.ai/mcp/connectors/io.github.zhanziyang/hearem-mcp/badges/score.svg" alt="Hearem MCP connector on Glama" />
    </a>
  </p>

  <p>
    <a href="https://hearem.cc/zh/mcp/"><strong>官方文档</strong></a> ·
    <a href="https://hearem.cc/zh/">官网</a> ·
    <a href="https://hearem.cc/zh/text-to-speech/">免费在线配音</a> ·
    <a href="https://apps.apple.com/app/id6742120811">iOS / iPadOS App</a> ·
    <a href="https://glama.ai/mcp/connectors/io.github.zhanziyang/hearem-mcp">Glama</a> ·
    <a href="https://hearem.cc/zh/materials/">媒体素材包</a> ·
    <a href="./README.md">English</a>
  </p>
</div>

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-zhanziyang-hearem-mcp-a818d291/badge.svg)](https://www.tensorblock.co/mcp/servers/github-zhanziyang-hearem-mcp-a818d291)

<p align="center">
  <img src="assets/hero-mcp-zh.png" alt="Hearem MCP 对话内嵌波形播放器" width="820" />
</p>

---

## 远程接入地址

Hearem MCP 是官方托管的**远程 MCP 服务（Streamable HTTP）**，无需本地部署或手动填写 API Key。

| 项目 | 说明 |
| --- | --- |
| **MCP 地址** | `https://mcp.hearem.cc/mcp` |
| **传输协议** | Streamable HTTP (`streamable-http`) |
| **认证方式** | OAuth 2.1（支持动态客户端注册与 PKCE） |
| **账号额度** | 与 Hearem iOS / iPadOS / Mac App 共用账号与额度（新账号免费赠送 1 万字云端额度，无需绑卡） |
| **中文接入文档** | https://hearem.cc/zh/mcp/ |

---

## 快速接入

### Claude（网页版 / 桌面端）
1. 打开 **Customize → Connectors**，点击 **+ Add → Add custom connector**。
2. 名称填 `Hearem`，粘贴 `https://mcp.hearem.cc/mcp` 并点击 **Continue**。
3. 确认自动识别的 OAuth 配置后，使用邮箱、手机号或 Apple 账号登录授权。

### ChatGPT（网页版）
1. 打开 **Plugins**，点击加号选择 **Add custom MCP server**。
2. 名称填 `Hearem`，地址粘贴 `https://mcp.hearem.cc/mcp`，认证方式选 **OAuth**，登录授权后安装即可。

### Claude Code
```bash
claude mcp add --transport http hearem https://mcp.hearem.cc/mcp
```
随后在 Claude Code 中输入 `/mcp`，选择 `hearem` 完成浏览器授权。

### Codex CLI
```bash
codex mcp add hearem --url https://mcp.hearem.cc/mcp
codex mcp login hearem
```

### Cursor / VS Code
在 `~/.cursor/mcp.json`（或项目 `.cursor/mcp.json`）中添加：
```json
{
  "mcpServers": {
    "hearem": {
      "url": "https://mcp.hearem.cc/mcp"
    }
  }
}
```

### Google Gemini CLI
```bash
gemini extensions install https://github.com/zhanziyang/hearem-mcp
```
安装后按提示完成 OAuth 2.1 登录授权即可。

### Google Antigravity
直接安装插件：
```bash
agy plugin install https://github.com/zhanziyang/hearem-mcp
```
或在 `~/.gemini/config/mcp_config.json` 的 `mcpServers` 中添加 `"hearem": { "serverUrl": "https://mcp.hearem.cc/mcp" }`，刷新 MCP 列表并完成 OAuth 登录。

### Google Gemini（网页版 Developer Mode）
打开 [gemini.google.com/devmode](https://gemini.google.com/devmode)，添加远程 MCP 地址 `https://mcp.hearem.cc/mcp` 并通过 OAuth 2.1 登录授权。

---

## 支持的 6 大音色引擎
- **高级音色额度**：MiniMax、HeyGen、Gemini、豆包（Doubao）及你的自有克隆音色（含 Qwen 新加坡克隆音色）。
- **基础音色额度**：Azure 与通义千问（Qwen）系统音色。

---

## 对话内嵌播放器

<p align="center">
  <img src="assets/player-prepare-zh.png" alt="在对话中选音色与免费试听" width="400" />
  <img src="assets/player-playing-zh.png" alt="生成后直接播放、调速并下载 MP3" width="400" />
</p>

---

## 工具列表

| 工具名 | 说明 |
| --- | --- |
| `hearem_list_voices` | 列出可用音色（克隆、常用、收藏音色排在前面），支持按语言、厂商和关键词筛选 |
| `hearem_prepare_audio` | 在对话内打开选音色与试听卡片，不创建任务、不扣额度 |
| `hearem_create_audio` | 使用指定音色将文字或公开网页合成为 MP3 语音 |
| `hearem_get_audio` | 查询任务进度，或刷新 24 小时有效的播放与下载链接 |
| `hearem_get_usage` | 查看当前套餐与剩余额度 |
| `hearem_get_default_voice` | 读取你在 Hearem App 中设置的默认音色 |
| `hearem_cancel_audio` | 取消正在生成的任务 |

---

## 额度、限制与隐私

- 单次请求最多 **6,000 字**，输出为 **MP3**；播放与下载链接 24 小时有效，过期可随时刷新。
- 每分钟最多 10 次生成、同时最多 3 个任务；音色试听免费，每分钟最多 20 次、每天 200 次。
- 用于防滥用的 MCP 调用日志保留 180 天，仅包含调用类型、状态与字数，**不保存朗读原文**。
- 隐私政策：https://hearem.cc/zh/privacy-policy/ ｜ 技术支持：`support@sharcotech.org`
