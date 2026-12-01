# DEMusic Models, Modes & Input Limits

Reference guide for the `generate_song` and `write_lyrics` tools on the DEMusic MCP server (`https://demusic.si/api/mcp`).

## Generation Modes (`generate_song`)

Every successful `generate_song` run produces **two song variants**.

| Mode | Required Fields | Best For |
|---|---|---|
| `simple` (default) | `prompt` | Fast creation from a single description of mood, genre, story, or language. |
| `custom` (vocal, `instrumental: false`) | `title`, `lyrics` | Full creative control over exact song structure (`[Verse]`, `[Chorus]`, `[Bridge]`), title, and `style`. |
| `custom` (`instrumental: true`) | `title`, `style` | Instrumental tracks (lo-fi, cinematic, acoustic, EDM) with no vocals. |

## Available Models (`model`)

Always call `list_feature_prices` to inspect live credit costs for each model (never hardcode prices).

- **`V6`** *(default)* — Flagship quality, best overall musicality, arrangement, and vocal fidelity.
- **`V5_5`** — Balanced alternate generation model with a distinct sonic character.
- **`V6_MINI`** — Lightweight, lower-cost option ideal for rapid drafts and experimentation.

## Input Field Limits & Optional Controls

| Parameter | Limit / Values | Notes |
|---|---|---|
| `prompt` | 1–3000 chars | Used in `simple` mode. Describe genre, tempo, mood, language, and theme. |
| `title` | 1–80 chars | Required in `custom` mode. |
| `lyrics` | 1–5000 chars | Required in `custom` mode when `instrumental: false`. Supports section tags like `[Intro]`, `[Verse 1]`, `[Chorus]`, `[Bridge]`, `[Outro]`. |
| `style` | 1–1000 chars | Comma-separated genres, instruments, tempo, vocal tone, and production cues (required in `custom` instrumental mode). |
| `negativeStyle` | max 1000 chars | Elements or genres to avoid (e.g., `"heavy metal, distorted scream"`). |
| `instrumental` | `boolean` (default `false`) | Set `true` for tracks without vocals. |
| `vocalGender` | `"m"` \| `"f"` | Optional preferred lead vocal gender (`"m"` male, `"f"` female). |
| `weirdness` | `0` – `1` | Controls experimental/unusual musical choices. |
| `styleWeight` | `0` – `1` | Controls how strictly the model adheres to `style` tags. |
| `confirm` | `boolean` (default `false`) | Always preview with `false` first; pass `true` only after explicit user confirmation. |
| `idempotencyKey` | 1–120 chars | Reuse the same key if retrying a confirmed request so credits are never double-charged. |

## Lyrics Tool (`write_lyrics`)

| Parameter | Limit / Values | Notes |
|---|---|---|
| `prompt` | 1–2000 chars | Theme, story, mood, or language for the lyrics. |
| `confirm` | `boolean` (default `false`) | Preview credit cost with `false`, charge only with `true` after user approval. |
| `idempotencyKey` | 1–120 chars | Safe retry key. |

## Moderation & Visibility Notes

- **Moderation:** Prompts, titles, lyrics, or styles referencing real artist names, copyrighted songs, or prohibited content are rejected (`PROMPT_BLOCKED`). Replace artist references with musical descriptions (instruments, era, tempo, vocal timbre).
- **Visibility:** Songs created through MCP start as `public` so `shareUrl` works immediately for anyone without login. Users can change visibility to `private` anytime on `https://demusic.si`.
