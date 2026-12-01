# DEMusic Plugin for Claude

Create original AI songs and lyrics with **[DEMusic](https://demusic.si)** directly inside **Claude Desktop**, **Cowork**, **Claude Code**, and **claude.ai** — with 1-click OAuth 2.1 login, upfront credit estimation, human-in-the-loop confirmation, async status tracking, and instant public share links.

## Features

- **Remote MCP Server (`https://demusic.si/api/mcp`)** with built-in **OAuth 2.1** (PKCE `S256`, CIMD + DCR, 1-click consent, instant revocation from DEMusic settings).
- **8 MCP Tools:**
  - Read-only: `get_credit_balance`, `list_feature_prices`, `get_generation_status`, `list_my_songs`, `get_song`, `search_public_songs`
  - Paid (2-step confirm): `write_lyrics`, `generate_song`
- **Agent Skill (`demusic-song-creator`)** guiding safe song & lyrics workflows (price preview first, explicit user confirmation before spending credits, polite polling, and clear shareable links).
- **4 Slash Commands:**
  - `/generate-song` — preview cost, confirm, generate two song variants, and track until ready
  - `/write-lyrics` — draft AI song lyrics from a theme or story
  - `/my-songs` — browse or search your DEMusic song library
  - `/check-credits` — inspect your credit balance and current feature prices

---

## Installation

### Option 1 — Claude Desktop & Cowork (Recommended, 1-Click OAuth)

1. Open **Plugins → Add marketplace → Add from a repository**.
2. Enter **`mangerik/demusic-plugins`**.
3. Install **`demusic`** and click **Connect**.
4. Sign in to your **DEMusic** account in the browser and click **Allow access**.

### Option 2 — Claude Code CLI

**Via Claude Plugin Marketplace (OAuth 2.1):**
```bash
claude plugin marketplace add mangerik/demusic-plugins
claude plugin install demusic@demusic-plugins
```

**Or direct Remote MCP with a personal API key** (from [demusic.si/settings/api-keys](https://demusic.si/settings/api-keys)):
```bash
claude mcp add --transport http demusic https://demusic.si/api/mcp \
  --header "Authorization: Bearer ${DEMUSIC_API_KEY}"
```

### Option 3 — claude.ai (Web & Mobile)

1. Go to **Settings → Connectors → Add custom connector**.
2. Set Name to **`DEMusic`** and URL to **`https://demusic.si/api/mcp`** (leave Client ID / Secret empty).
3. Click **Connect**, sign in to DEMusic, and approve access.

---

## Important Notes

- **Credits & confirmation:** `write_lyrics` and `generate_song` always preview their exact credit cost and your balance before charging. Credits are only held after you explicitly confirm (`confirm: true`). If a generation fails on the server, held credits are automatically refunded.
- **Public song visibility:** Songs generated through MCP are published as **public** by default so share links open without login. You can switch any song to private anytime on [demusic.si](https://demusic.si).
- **Revoking access:** Disconnect Claude or revoke API keys anytime in **Settings → API keys** on [demusic.si/settings/api-keys](https://demusic.si/settings/api-keys).

## License

MIT — see [LICENSE](./LICENSE).
