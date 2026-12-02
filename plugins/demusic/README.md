# DEMusic Plugin for Claude

Create, extend, manage, and export original AI songs and lyrics with **[DEMusic](https://demusic.si)** directly inside **Claude Desktop**, **Cowork**, **Claude Code**, and **claude.ai** — with 1-click OAuth 2.1 login, upfront credit estimation, 2-step human-in-the-loop confirmation, async status tracking, an embedded **MCP Apps** audio player, and instant share links.

## Features (v1.1.0 — MCP v2)

- **Remote MCP Server (`https://demusic.si/api/mcp`)** with built-in **OAuth 2.1** (PKCE `S256`, CIMD + DCR, 1-click consent, instant revocation from DEMusic settings).
- **20 MCP Tools:**
  - **Read-only (`read` scope — 12 tools):** `get_credit_balance`, `list_feature_prices`, `get_generation_status`, `list_my_songs`, `get_song`, `search_public_songs`, `list_my_generations`, `list_style_presets`, `browse_explore`, `get_credit_history`, `get_creator_profile`, `get_song_derived_media`
  - **Write, Paid & Song Management (`generate` scope — 8 tools):** `write_lyrics`, `generate_song`, `update_song`, `delete_song`, `extend_song`, `export_song_wav`, `split_song_stems`, `generate_music_video`
- **4 MCP Prompts:**
  - `compose_song_brief` — guided songwriting, pricing preview, confirmation, and generation
  - `jingle_maker` — 30–60 second catchy brand/product jingle workflow
  - `extend_and_master` — inspect a song, pick `continueAt`, extend, and optionally export WAV/stems
  - `catalog_discovery` — prompt-injection-safe exploration of public songs, presets, and creators
- **6 MCP Resources & Templates (`read` scope):**
  - Static: `ui://demusic/song-player.html` (embedded MCP Apps player), `demusic://catalog/styles`, `demusic://catalog/pricing`
  - Templates: `demusic://songs/{songId}`, `demusic://media/songs/{songId}/cover`, `demusic://media/songs/{songId}/audio/{chunk}`
- **Agent Skill (`demusic-song-creator`)** guiding safe end-to-end workflows (live price preview first, explicit confirmation before spending credits or deleting songs, zero-credit `already_ready` short-circuit for derived media, polite polling, and prompt-injection safety).
- **8 Slash Commands:**
  - `/generate-song` — preview cost, confirm, generate two song variants, and track until ready
  - `/write-lyrics` — draft AI song lyrics from a theme or story
  - `/my-songs` — browse or search your DEMusic song library
  - `/check-credits` — inspect your credit balance and current prices across all features
  - `/extend-song` — inspect a song, choose `continueAt`, extend with 2-step confirmation, and track status
  - `/export-media` — check existing derived files and export lossless WAV, vocal/instrumental stems, or MP4 music video
  - `/manage-song` — rename a song, switch visibility (`private` / `unlisted` / `public`), or delete with 2-step confirmation
  - `/explore-music` — browse trending/new public songs, official style presets, search the catalog, or inspect creator profiles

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

- **Credits & 2-step confirmation:** All paid tools (`write_lyrics`, `generate_song`, `extend_song`, `export_song_wav`, `split_song_stems`, `generate_music_video`) and destructive `delete_song` require a `confirm: false` preview before executing with `confirm: true`. If a derived media asset already exists, export tools return `status: "already_ready"` with `0` credits charged. If a server-side generation fails, held credits are automatically refunded.
- **Song visibility:** Songs created or extended through MCP start as **`public`** by default so share links open without login. You can switch any song to **`private`** or **`unlisted`** directly in chat via `update_song` / `/manage-song` (0 credits) or on [demusic.si](https://demusic.si).
- **Revoking access:** Disconnect Claude or revoke API keys anytime in **Settings → API keys** on [demusic.si/settings/api-keys](https://demusic.si/settings/api-keys).

## License

MIT — see [LICENSE](./LICENSE).
