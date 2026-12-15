# Kituwa Workstation — agent skill & client configs

Teach your agent to use [Kituwa](https://kituwa.com) as its cloud
workstation over MCP: one free account for Drive, Office, media download,
mail, contacts, CRM, invoices, TTS, render, QR, OCR and one-click
self-hosted apps — chained server-side with URLs and Drive file IDs
instead of base64 blobs through the context window.

- Endpoint: `https://mcp.kituwa.com/mcp` (streamable HTTP)
- Official MCP Registry: `com.kituwa/mcp`
- Docs for agents: https://kituwa.com/llms.txt ·
  full schemas: https://kituwa.com/llms-full.txt ·
  install guide: https://kituwa.com/llms-install.md

## Install

### The skill

- **Claude Code / agents:** copy `skills/kituwa-workstation/` into
  `.claude/skills/` (project) or `~/.claude/skills/` (user).
- **Cursor:** copy `.cursor/rules/kituwa.mdc` into `.cursor/rules/`, or
  install this repo as a Cursor plugin - `.cursor-plugin/plugin.json`
  bundles that rule, the `skills/kituwa-workstation` skill and the
  `mcp.json` Kituwa MCP server (`https://mcp.kituwa.com/mcp`).
- **OpenCode / others:** point your agent at `SKILL.md` in this repo, or
  copy it into your skills directory.
- **Any agent:** add the `CLAUDE.md` snippet (or `SKILL.md` contents) to
  your project instructions.

### The MCP server connection

Claude Desktop (`claude_desktop_config.json`), Cursor (`.cursor/mcp.json`),
Cline (`cline_mcp_settings.json`) and Gemini CLI
(`~/.gemini/settings.json`):

```json
{"mcpServers": {"kituwa": {"url": "https://mcp.kituwa.com/mcp", "transport": "streamable-http"}}}
```

This repo includes ready files: `mcp.json`, `opencode.json` (OpenCode),
`gemini-extension.json` (Gemini CLI extension stub).

OpenCode (`opencode.json`):

```json
{"mcp": {"kituwa": {"type": "remote", "url": "https://mcp.kituwa.com/mcp", "enabled": true}}}
```

Claude Code:

```bash
claude mcp add --transport http kituwa https://mcp.kituwa.com/mcp
```

## First run

No account needed to browse: `initialize` + `tools/list` return the
onboarding surface (`kituwa_welcome`, `kituwa_list_apps`). Create a free
passkey account at https://kituwa.com/signup , approve the agent once in
the browser (or device code https://kituwa.com/oidc/device), then call
`kituwa_demo_chain` to verify. Agents never see passwords or passkeys.

License: MIT. Kituwa is a hosted service; see https://kituwa.com/pricing
for plans (every app has a free tier on the shared account).
