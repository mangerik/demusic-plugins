# DEMusic Plugins for Claude

Official Claude Plugin Marketplace for **[DEMusic](https://demusic.si)** — create, extend, manage, export AI music, and direct beat-synced **Music Videos** directly from **Claude Code**, **Claude Desktop**, and **Cowork** using DEMusic Remote MCP (`https://demusic.si/api/mcp`) with 1-click OAuth 2.1.

## Included Plugin

- **`demusic`** (`./plugins/demusic`)
  - **Remote MCP Server:** `https://demusic.si/api/mcp` (`35` tools, `7` prompts, `11` resources/templates, embedded MCP Apps audio & MV Studio preview players, OAuth 2.1 with PKCE & RFC 9728/8414 discovery)
  - **Agent Skills (2):** `demusic-song-creator` (credit estimation, mandatory 2-step confirmation, async polling, WAV/stems/MP4 export, copyright guardrails) & `demusic-mv-director` (5-stage AI Music Video Director workflow, Music DNA + vocal-stem lip-sync, 3-panel artist lock, transparent RAB tiers, hybrid video routing, beat-snapped FFmpeg Render v2)
  - **Slash Commands (12):** `/generate-song`, `/write-lyrics`, `/extend-song`, `/export-media`, `/manage-song`, `/explore-music`, `/my-songs`, `/check-credits`, `/create-mv`, `/mv-canvas`, `/reels-hook`, `/artist-sheet`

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
- MCP Guide: [https://demusic.si/mcp](https://demusic.si/mcp)
- Connected Apps & API Keys: [https://demusic.si/settings/api-keys](https://demusic.si/settings/api-keys)
- Support: [https://demusic.si/support](https://demusic.si/support) (`support@demusic.si`)
- License: MIT
