# DEMusic Plugin for Claude

Create, extend, manage, and export original AI songs, lyrics, and beat-synced **Music Videos** with **[DEMusic](https://demusic.si)** directly inside **Claude Desktop**, **Cowork**, **Claude Code**, and **claude.ai** — with 1-click OAuth 2.1 login, upfront credit estimation, 2-step human-in-the-loop confirmation, async status tracking, a persistent **MV Creator Node Canvas** synced with the DEMusic web studio, embedded **MCP Apps** audio & MV preview players, and instant share links.

## Features (v2.0.0 — MCP v3 + MV Creator)

- **Remote MCP Server (`https://demusic.si/api/mcp`)** with built-in **OAuth 2.1** (PKCE `S256`, CIMD + DCR, 1-click consent, instant revocation from DEMusic settings).
- **35 MCP Tools (4 Scopes):**
  - **Music Read-only (`read` scope — 12 tools):** `get_credit_balance`, `list_feature_prices`, `get_generation_status`, `list_my_songs`, `get_song`, `search_public_songs`, `list_my_generations`, `list_style_presets`, `browse_explore`, `get_credit_history`, `get_creator_profile`, `get_song_derived_media`
  - **Music Write & Export (`generate` scope — 8 tools):** `write_lyrics`, `generate_song`, `update_song`, `delete_song`, `extend_song`, `export_song_wav`, `split_song_stems`, `generate_music_video`
  - **MV Creator Read & Planning (`studio:read` scope — 5 tools):** `list_mv_templates`, `list_mv_projects`, `get_mv_project_graph`, `list_artist_cast`, `estimate_mv_plan_cost`
  - **MV Creator Canvas & Production (`studio:write` scope — 10 tools):** `create_mv_project`, `add_mv_node`, `connect_mv_nodes`, `update_mv_node`, `analyze_mv_audio`, `generate_mv_character_sheet`, `generate_mv_image`, `generate_mv_video`, `render_mv_output`, `share_mv_project`
- **7 MCP Prompts:**
  - `compose_song_brief` — guided songwriting, pricing preview, confirmation, and generation
  - `jingle_maker` — 30–60 second catchy brand/product jingle workflow
  - `extend_and_master` — inspect a song, pick `continueAt`, extend, and optionally export WAV/stems
  - `catalog_discovery` — prompt-injection-safe exploration of public songs, presets, and creators
  - `direct_music_video` — full 5-stage AI Music Video Director workflow from song DNA to multi-format rendered MP4
  - `create_reels_hook_mv` — fast-track 20–30s vertical 9:16 chorus hook MV with vocal-stem lip-sync & kinetic lyrics
  - `create_artist_persona_sheet` — reusable 3-panel single-face Artist Persona Reference Sheet for consistent cast identity
- **11 MCP Resources & Templates:**
  - Static (`read` / `studio:read`): `ui://demusic/song-player.html` (MCP Apps audio player), `ui://demusic/mv-studio-preview.html` (MCP Apps MV Studio Canvas preview), `demusic://catalog/styles`, `demusic://catalog/pricing`, `demusic://mv/templates`, `demusic://mv/projects`, `demusic://mv/cast`
  - Templates (`read` / `studio:read`): `demusic://songs/{songId}`, `demusic://media/songs/{songId}/cover`, `demusic://media/songs/{songId}/audio/{chunk}`, `demusic://mv/projects/{projectId}`
- **2 Agent Skills:**
  - **`demusic-song-creator`** — safe end-to-end music workflows (live pricing, 2-step confirmation, zero-credit `already_ready` short-circuit, polite polling, prompt-injection safety)
  - **`demusic-mv-director`** — 5-stage AI Music Video production discipline (Music DNA + vocal-stem slicing for `omnihuman-1-5`, 3-panel character lock, transparent RAB tiers, hybrid model routing, frame-chaining, beat-snapped FFmpeg Render v2, Web Canvas handoff)
- **12 Slash Commands:**
  - Music (8): `/generate-song`, `/write-lyrics`, `/my-songs`, `/check-credits`, `/extend-song`, `/export-media`, `/manage-song`, `/explore-music`
  - MV Creator (4): `/create-mv`, `/mv-canvas`, `/reels-hook`, `/artist-sheet`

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

- **Credits & 2-step confirmation:** All paid music tools (`write_lyrics`, `generate_song`, `extend_song`, `export_song_wav`, `split_song_stems`, `generate_music_video`), destructive `delete_song`, and paid MV Creator production tools (`analyze_mv_audio`, `generate_mv_character_sheet`, `generate_mv_image`, `generate_mv_video`, `render_mv_output`) require a `confirm: false` preview before executing with `confirm: true`. If a derived media asset already exists, export tools return `status: "already_ready"` with `0` credits charged. If a server-side generation fails, held credits are automatically refunded.
- **Persistent MV Creator Node Canvas:** Every MV project, node (`audio_master`, `stem_vocals`, `audio_slice`, `character`, `image`, `video`, `render_output`), and typed edge created in chat is stored in your DEMusic account so you can inspect or tweak the live node graph anytime on [demusic.si/ai-studio](https://demusic.si/ai-studio).
- **Song visibility:** Songs created or extended through MCP start as **`public`** by default so share links open without login. You can switch any song to **`private`** or **`unlisted`** directly in chat via `update_song` / `/manage-song` (0 credits) or on [demusic.si](https://demusic.si).
- **Revoking access:** Disconnect Claude or revoke API keys anytime in **Settings → API keys** on [demusic.si/settings/api-keys](https://demusic.si/settings/api-keys).

## License

MIT — see [LICENSE](./LICENSE).
