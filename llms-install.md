# Installing BuzzyAI.app MCP Server

BuzzyAI.app provides a hosted remote MCP server over Streamable HTTP with OAuth 2.1. No local installation or API key is required.

- Endpoint: `https://api.buzzyai.app/mcp`
- Docs: `https://buzzyai.app/mcp`
- Pricing: `https://buzzyai.app/pricing` (1,000 free starter credits on signup, no card required)

## Claude Code

```bash
claude mcp add --transport http --scope user buzzyai https://api.buzzyai.app/mcp
```

## Codex CLI

```bash
codex mcp add buzzyai --url https://api.buzzyai.app/mcp
codex mcp login buzzyai
```

## Gemini CLI

```bash
gemini mcp add --transport http --scope user buzzyai https://api.buzzyai.app/mcp
```

## Cursor / Claude Desktop / Cline / Windsurf

Add the following server under `mcpServers` in your client's MCP configuration file:

```json
{
  "mcpServers": {
    "buzzyai": {
      "type": "http",
      "url": "https://api.buzzyai.app/mcp"
    }
  }
}
```
