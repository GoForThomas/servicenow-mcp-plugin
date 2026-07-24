# servicenow-mcp-plugin

Claude Code plugin for the `servicenow-mcp` server: an MCP server definition plus a skill that
teaches Claude which corpus answers which question. (The server itself is a private local repo —
this plugin only needs its deployed endpoint.)

## Install

```
/plugin marketplace add TWalkerVeracity/servicenow-mcp-plugin
/plugin install servicenow@twalker-servicenow
```

First tool call triggers the OAuth flow in a browser — the server supports dynamic client
registration, so there's nothing to configure and no secret to paste.

## What's in it

- `plugin/.mcp.json` — points at the deployed MCP endpoint over HTTP.
- `plugin/skills/servicenow/SKILL.md` — corpus routing (instance code vs docs vs knowledge vs
  community) and the multi-step workflows worth remembering.
- `plugin/skills/servicenow/reference/mcp-tools.md` — **generated**. Do not hand-edit; it is
  produced by `scripts/check-docs.ts` in the server repo and copied here by `pnpm plugin:sync`.

## Why this is a separate repo

A plugin marketplace has to be reachable by URL. The server repo stays private; nothing in these
few files is secret, so they can live in the open — the endpoint URL is OAuth-protected.
