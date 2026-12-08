---
name: hearem-tts
description: Turn text or public web pages into natural AI speech with Hearem MCP across MiniMax, Azure, HeyGen, Gemini, Doubao, and Qwen voices. Use when the user asks to read text or a webpage aloud, generate voiceovers or MP3 audio, browse or preview Hearem voices, or check Hearem speech allowance.
---

# Hearem Text-to-Speech (MCP)

Use the connected `hearem` MCP server (`https://mcp.hearem.cc/mcp`) to browse voices, check allowance, and generate downloadable MP3 speech from text or public URLs.

## Workflow

1. **When the user has NOT specified a voice**
   - Call `hearem_prepare_audio` with the exact `text` or public `url` (never rewrite, punctuate, or summarize the source text).
   - This opens the embedded Hearem voice picker without creating a job or spending allowance.
   - If the host does not render interactive MCP App UI, call `hearem_list_voices`, ask the user to choose a `voice_ref`, and then call `hearem_create_audio`.

2. **When the user HAS named a voice or provider**
   - Supported providers: `minimax`, `azure`, `heygen`, `gemini`, `doubao`, `qwen`.
   - Call `hearem_list_voices` (filtering by `provider`, `language`, and/or `query`) to resolve an exact `voice_ref` (account `cloned`, `frequent`, and `favorite` voices appear first).
   - Call `hearem_create_audio` with `voice_ref`, the exact `text` or `url`, and a fresh `client_request_id` (reuse the same `client_request_id` only when retrying the same request after a transport error).

3. **Retrieving playback and MP3 links**
   - On hosts with the embedded player, let the player card track progress instead of polling repeatedly.
   - On text-only hosts (or when the user asks for fresh links after 24 hours), call `hearem_get_audio` with `job_id` and share both the play and MP3 download links.

4. **Checking quota or cancelling**
   - Call `hearem_get_usage` to inspect remaining standard characters, premium characters, and free premium trials (`premium: true` voices use premium allowance; `premium: false` voices such as Azure and Qwen system voices use standard allowance).
   - Call `hearem_cancel_audio` with `job_id` to stop an in-progress generation.
