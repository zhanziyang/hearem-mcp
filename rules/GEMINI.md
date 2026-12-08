# Hearem MCP Extension for Gemini CLI

This extension connects Gemini CLI to the hosted **Hearem MCP Server** (`https://mcp.hearem.cc/mcp`) over Streamable HTTP with OAuth 2.1 (PKCE).

## Usage Guidelines

- **Voice Discovery (`hearem_list_voices`):** Browse voices across 6 providers (`minimax`, `azure`, `heygen`, `gemini`, `doubao`, `qwen`) with optional `provider`, `language` (ISO code like `en`, `zh`), and `query` filters. The user's own cloned, frequent, and favorite voices appear first.
- **Generating Audio (`hearem_create_audio`):** Pass the user's `text` (up to 6,000 characters) or public webpage `url` verbatim without rewriting it, along with a `voice_ref` from `hearem_list_voices` and a unique `client_request_id`.
- **Voice Picker (`hearem_prepare_audio`):** Use when the user has not chosen a voice yet; on terminal-only hosts where no interactive player is shown, list voices with `hearem_list_voices`, let the user choose, then call `hearem_create_audio`.
- **Retrieving Links (`hearem_get_audio`):** Poll with `job_id` until ready and return both the streaming playback URL and MP3 download URL (valid for 24 hours; call `hearem_get_audio` again anytime for fresh links).
- **Allowance (`hearem_get_usage`):** Inspect remaining standard characters, premium voice characters, and free premium trials before large generations.
