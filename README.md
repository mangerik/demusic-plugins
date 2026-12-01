# DEMusic Plugins for Claude

Official Claude Plugin Marketplace for **[DEMusic](https://demusic.si)** — create AI songs and lyrics directly from **Claude Code**, **Claude Desktop**, and **Cowork** using DEMusic Remote MCP (`https://demusic.si/api/mcp`) with 1-click OAuth 2.1.

## Included Plugin

- **`demusic`** (`./plugins/demusic`)
  - **Remote MCP Server:** `https://demusic.si/api/mcp` (OAuth 2.1 with PKCE, RFC 9728/8414 discovery)
  - **Agent Skill:** `demusic-song-creator` (credit estimation, mandatory confirmation before paid generation, async polling, copyright guardrails)
  - **Slash Commands:** `/generate-song`, `/write-lyrics`, `/my-songs`, `/check-credits`

## Install

### Claude Desktop & Cowork (Recommended — 1-Click OAuth 2.1)

1. Open **Plugins → Add marketplace → Add from a repository**.
2. Enter `mangerik/demusic-plugins`.
3. Install **`demusic`** and click **Connect**.
4. Sign in to your DEMusic account and click **Allow**.

### Claude Code (CLI)

```bash
claude plugin marketplace add mangerik/demusic-plugins
claude plugin install demusic@demusic-plugins
```

Or connect directly with a personal API key from [demusic.si/settings/api-keys](https://demusic.si/settings/api-keys):

```bash
claude mcp add --transport http demusic https://demusic.si/api/mcp \
  --header "Authorization: Bearer ${DEMUSIC_API_KEY}"
```

### claude.ai (Web & Mobile)

1. Open **Settings → Connectors → Add custom connector**.
2. Name: **`DEMusic`**, URL: **`https://demusic.si/api/mcp`** (leave Client ID & Secret blank).
3. Click **Connect** and approve access at `https://demusic.si/oauth/authorize`.

## Links

- Website: [https://demusic.si](https://demusic.si)
- Connected Apps & API Keys: [https://demusic.si/settings/api-keys](https://demusic.si/settings/api-keys)
- Support: `support@demusic.si`
- License: MIT
