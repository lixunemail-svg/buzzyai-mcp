# BuzzyAI.app MCP Server

Remote OAuth [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server for **[BuzzyAI.app](https://buzzyai.app)** — an independent multi-model AI video, image, voice, and music studio with upfront credit pricing and automatic refunds on failed runs.

- **Website:** https://buzzyai.app
- **MCP Guide:** https://buzzyai.app/mcp
- **Remote Endpoint (Streamable HTTP + OAuth 2.1):** `https://api.buzzyai.app/mcp`
- **Pricing:** https://buzzyai.app/pricing (1,000 free starter credits on signup, no card needed; never-expiring credit packs from $9.99; plans from $19/mo)

> **Note:** BuzzyAI.app is an independent platform and is not affiliated with `buzzy.now` or any other product named Buzzy.

## Quick Connect

No API keys to copy or manage—your assistant opens your browser once to approve access via OAuth 2.1.

### Claude Code

```bash
claude mcp add --transport http --scope user buzzyai https://api.buzzyai.app/mcp
```

### Codex CLI

```bash
codex mcp add buzzyai --url https://api.buzzyai.app/mcp
codex mcp login buzzyai
```

### Gemini CLI

```bash
gemini mcp add --transport http --scope user buzzyai https://api.buzzyai.app/mcp
# Then inside Gemini CLI:
/mcp auth buzzyai
```

### Claude Web / ChatGPT / Cursor / VS Code / Zed

Add a remote Streamable HTTP MCP server pointing to:

```text
https://api.buzzyai.app/mcp
```

Full one-click install links and client walkthroughs are available at **[buzzyai.app/mcp](https://buzzyai.app/mcp)**.

## Available Tools (15)

Paid tools return an exact credit quote first (`confirm: false`) and only charge your balance when you confirm (`confirm: true`). Failed or refused renders are automatically refunded.

| Tool | Description |
| --- | --- |
| `get_credits` | Check your current credit balance |
| `list_models` | List available video, image, and voice models |
| `create_image` | Generate images (Nano Banana 3, up to 4K) |
| `create_character` | Save a reusable character reference sheet |
| `list_characters` | List saved characters in your library |
| `create_video` | Generate videos across 12 models (Seedance 2.6 Flash & 2.5, Kling 4.0, Veo 3.1 Lite, MAGI-2, MiniMax H3, Wan 3.0, HappyWan, PixVerse V7, Grok Video 1.5) |
| `create_voiceover` | Generate narration and voiceovers |
| `create_music` | Compose full music tracks |
| `change_voice` | Revoice an existing audio track |
| `dub` | Dub video/audio into another language |
| `split_stems` | Separate vocals and instrumentals |
| `upscale` | Upscale images or video up to 4K/8K |
| `edit_video` | Cut and join video clips |
| `check_job` | Poll background render status and fetch output links |
| `list_creations` | Browse recent generated results |

## License

MIT
