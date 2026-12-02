---
description: Create an AI song on DEMusic with upfront credit preview, explicit confirmation, and live status tracking
argument-hint: "<song idea, mood, genre, or custom lyrics> [optional: model V6/V5_5/V6_MINI, instrumental]"
---

Create an original AI song on **DEMusic** using the `demusic` MCP server based on the user's request: `$ARGUMENTS`

Follow this exact safe workflow:

1. **Gather the brief:**
   - If `$ARGUMENTS` is empty, ask the user concisely for the song idea (or custom title + lyrics), preferred style/genre, language, and whether it should be vocal or instrumental.
   - Choose `mode: "simple"` for a general description (`prompt`) or `mode: "custom"` when the user provides or wants control over `title`, `lyrics`, and `style`.
   - Optionally call `list_style_presets` if the user wants inspiration for official genre or mood tags.
   - Ensure no real artist names or copyrighted song titles appear in the prompt/style/lyrics.
2. **Preview cost first (`confirm: false`):**
   - Call `generate_song` with `confirm: false` and the prepared parameters.
   - If `canAfford` is `false`, clearly inform the user of the required credits vs. their current balance and stop without charging.
3. **Ask for explicit confirmation:**
   - Present a crisp summary: **mode**, **model**, **title / style / instrumental**, **estimated credits** (note that it produces 2 variants), **current balance**, and the reminder that **MCP-generated songs are public by default** (can be switched to `private` or `unlisted` anytime right here via `update_song` / `/manage-song` or on `demusic.si`).
   - Wait for the user to confirm before proceeding.
4. **Generate & track (`confirm: true`):**
   - Call `generate_song` with the exact same parameters, `confirm: true`, and a unique `idempotencyKey`.
   - Poll `get_generation_status({ generationId })` every **5–10 seconds** until `isFinal` is `true`.
   - If `status === "failed"`, explain `failReason`, whether `creditsRefunded` is `true`, and whether `retryable` is `true`.
   - When `succeeded`, present each generated song's title, duration, public `shareUrl`, and `songPageUrl`.
