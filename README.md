<div align="center">
  <a href="https://hearem.cc/en/mcp/">
    <img src="assets/hearem-icon.png" alt="Hearem" width="88" height="88" />
  </a>

  <h1>Hearem MCP Server</h1>

  <p>
    Turn text and public web pages into natural AI speech inside Claude, ChatGPT, Codex, Claude Code, Cursor, and any MCP client — with an embedded waveform player and MP3 download.
  </p>

  <p>
    <a href="https://glama.ai/mcp/connectors/io.github.zhanziyang/hearem-mcp">
      <img src="https://glama.ai/mcp/connectors/io.github.zhanziyang/hearem-mcp/badges/score.svg" alt="Hearem MCP connector on Glama" />
    </a>
  </p>

  <p>
    <a href="https://hearem.cc/en/mcp/"><strong>Docs</strong></a> ·
    <a href="https://hearem.cc/en/">Website</a> ·
    <a href="https://hearem.cc/en/text-to-speech/">Free Web TTS</a> ·
    <a href="https://apps.apple.com/app/id6742120811">iOS &amp; iPadOS App</a> ·
    <a href="https://glama.ai/mcp/connectors/io.github.zhanziyang/hearem-mcp">Glama</a> ·
    <a href="https://hearem.cc/en/materials/">Press Kit</a> ·
    <a href="./README.zh-CN.md">简体中文</a>
  </p>
</div>

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-zhanziyang-hearem-mcp-a818d291/badge.svg)](https://www.tensorblock.co/mcp/servers/github-zhanziyang-hearem-mcp-a818d291)

<p align="center">
  <img src="assets/hero-mcp-en.png" alt="Hearem MCP embedded audio player inside Claude and ChatGPT" width="820" />
</p>

---

## Remote Endpoint

Hearem MCP is an official **hosted remote MCP server** — no local installation or API key juggling required.

| Property | Value |
| --- | --- |
| **Server URL** | `https://mcp.hearem.cc/mcp` |
| **Transport** | Streamable HTTP (`streamable-http`) |
| **Authentication** | OAuth 2.1 (dynamic client registration + PKCE) |
| **Account** | Same Hearem account & allowance as the iOS / iPadOS / Mac app (free tier included, no credit card required) |
| **Official Guide** | https://hearem.cc/en/mcp/ |

---

## Quick Setup

### Claude (Web & Desktop)

1. Open **Customize → Connectors** → **+ Add** → **Add custom connector**.
2. Name it `Hearem`, paste `https://mcp.hearem.cc/mcp`, and click **Continue**.
3. Review the OAuth settings Claude detects, finish adding, and sign in with email, phone, or Apple.
4. Start a new chat and ask: *"Read this article with Hearem: https://…"*

> Team / Enterprise workspaces: ask an organization admin to add Hearem under **Organization settings → Connectors** first.

### ChatGPT (Web)

1. Open **Plugins** → **+** → **Add custom MCP server**.
2. Name it `Hearem`, paste `https://mcp.hearem.cc/mcp`, and select **OAuth**.
3. Confirm and sign in with your Hearem account, then install the plugin.
4. Type `@Hearem` in a chat and pass text or a public article URL.

### Claude Code

```bash
claude mcp add --transport http hearem https://mcp.hearem.cc/mcp
```

Then run `/mcp` inside Claude Code, pick `hearem`, and complete browser OAuth sign-in.

### OpenAI Codex CLI

```bash
codex mcp add hearem --url https://mcp.hearem.cc/mcp
codex mcp login hearem
```

### Cursor / Windsurf / VS Code

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` / `.vscode/mcp.json`):

```json
{
  "mcpServers": {
    "hearem": {
      "url": "https://mcp.hearem.cc/mcp"
    }
  }
}
```

Click **Connect** next to `hearem` in MCP settings and complete OAuth sign-in.

### Google Gemini CLI

```bash
gemini extensions install https://github.com/zhanziyang/hearem-mcp
```

Then authenticate when prompted to link your Hearem account over OAuth 2.1.

### Google Antigravity

Install directly as a plugin:

```bash
agy plugin install https://github.com/zhanziyang/hearem-mcp
```

Or add `"hearem": { "serverUrl": "https://mcp.hearem.cc/mcp" }` under `mcpServers` in `~/.gemini/config/mcp_config.json`, refresh MCP servers, and sign in via OAuth.

### Google Gemini (Web Developer Mode)

1. Open [gemini.google.com/devmode](https://gemini.google.com/devmode) (or **Settings → Gemini Apps Developer Mode**).
2. Add a custom remote MCP server with endpoint `https://mcp.hearem.cc/mcp` and sign in via OAuth 2.1.

---

## Voice Providers

Hearem MCP supports **6 voice engines** through a single account and allowance:
- **Premium voice pool:** MiniMax, HeyGen, Gemini, Doubao, and your own saved cloned voices (including Qwen Singapore clones).
- **Standard voice pool:** Azure and Qwen system voices.

---

## Interactive MCP Apps Audio Player

On MCP hosts that support interactive UI resources (such as Claude and ChatGPT), Hearem renders an embedded **voice picker & waveform player** directly in the conversation:

<p align="center">
  <img src="assets/player-prepare-en.png" alt="Choose and preview voices inside the chat" width="400" />
  <img src="assets/player-playing-en.png" alt="Play generated speech with waveform, speed controls, and MP3 download" width="400" />
</p>

- **Preview before generating** — audition voices without spending character allowance.
- **Cloned & favorite voices first** — your cloned, frequent, and favorite voices from the Hearem app appear automatically.
- **Play & download MP3** — stream with byte-range seeking, adjust playback speed, or download the MP3 file.
- **Works on text-only clients too** — clients without UI cards receive direct 24-hour play and MP3 download links.

### Example Prompts

- *"Read this article with Hearem: https://example.com/post"*
- *"Read this paragraph aloud in Ava's voice"*
- *"List English male voices available in Hearem"*
- *"Check my remaining Hearem allowance"*

---

## Tools Reference

| Tool | Description | Access |
| --- | --- | --- |
| `hearem_list_voices` | List available voices with optional `provider`, `query`, `language`, `limit`, and `include_languages` filters. Account cloned, frequent, and favorite voices appear first. | Read-only |
| `hearem_prepare_audio` | Open the embedded Hearem voice picker for `text` or a public `url`. Creates no job and uses no allowance until the user clicks **Generate**. | Read-only (UI) |
| `hearem_create_audio` | Generate speech from `text` or a public webpage `url` using a chosen `voice_ref` and idempotent `client_request_id`. | Generates audio (UI) |
| `hearem_get_audio` | Check generation progress (`job_id`) or retrieve fresh 24-hour playback and MP3 download links. | Read-only |
| `hearem_get_usage` | Inspect your current Hearem plan, remaining standard/premium character balance, and premium trials. | Read-only |
| `hearem_get_default_voice` | Read the default voice saved in your Hearem account. | Read-only |
| `hearem_cancel_audio` | Cancel an in-progress generation job (`job_id`). | Cancels job |

---

## Allowance & Limits

- **Shared account & balance:** Uses the same Hearem account as the iOS, iPadOS, and Mac apps. Free accounts start with 10,000 free cloud characters (no credit card required).
- **Per-request limit:** Up to **6,000 characters** per text or extracted webpage request.
- **Output format:** MP3 audio with HTTP Range streaming. Play & download links remain valid for **24 hours** and can be refreshed anytime via `hearem_get_audio`.
- **Rate limits:** Up to **10 generations/minute** and **3 concurrent jobs** per account; voice previews up to 20/minute and 200/day.

---

## Privacy & Security

- **OAuth 2.1 with PKCE:** Dynamic client registration, rotating refresh tokens, and revocation from your client's connector settings at any time.
- **Scoped permissions:** Connected agents can only inspect available voices, check remaining allowance, and generate audio on your behalf.
- **Audit logs without source text:** Tool activity logs are retained for 180 days for abuse prevention and record call type, status, and character count — **never** the submitted text or URLs.
- See [SECURITY.md](./SECURITY.md) and the [Hearem Privacy Policy](https://hearem.cc/en/privacy-policy/).

---

## Links & Support

- **MCP Setup Guide:** https://hearem.cc/en/mcp/
- **Hearem Website:** https://hearem.cc/en/
- **Free Online TTS Tool:** https://hearem.cc/en/text-to-speech/
- **App Store (iPhone & iPad):** https://apps.apple.com/app/id6742120811
- **Support Email:** support@sharcotech.org
- **Issues & Feedback:** [Open an issue](https://github.com/zhanziyang/hearem-mcp/issues)

---

## License

Documentation and manifest files in this repository are licensed under the [MIT License](./LICENSE). The hosted Hearem MCP service is governed by the [Hearem Terms of Service](https://hearem.cc/en/terms-of-service/).
