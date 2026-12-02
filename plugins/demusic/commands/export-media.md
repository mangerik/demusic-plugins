---
description: Export lossless WAV audio, separated vocal/instrumental stems, or an MP4 music video for a DEMusic song
argument-hint: "<songId or title> [wav | stems | video]"
---

Export derived media for a finished song on **DEMusic** using the `demusic` MCP server based on the user's request: `$ARGUMENTS`

Follow this exact safe workflow:

1. **Locate the song and check existing derived media (`get_song_derived_media`):**
   - If `$ARGUMENTS` does not include a UUID `songId`, locate the user's song via `list_my_songs`.
   - Call `get_song_derived_media({ songId })` first to inspect `availableKinds` (`wav`, `vocals`, `instrumental`, `video`) and any already-ready signed download URLs (`expiresInSeconds: 3600`).
2. **Choose the requested export tool & handle `already_ready` short-circuit:**
   - Lossless WAV audio → `export_song_wav`
   - Separated vocals & instrumental stems → `split_song_stems`
   - MP4 music video → `generate_music_video`
   - If the requested asset is already present in `get_song_derived_media` (or if the export tool returns `status: "already_ready"` with `creditsCharged: 0`), return the existing signed download link(s) immediately without charging credits.
3. **Preview cost first (`confirm: false`):**
   - For any asset that is not yet generated, call the selected export tool with `{ songId, confirm: false }`.
   - Check `estimatedCredits`, `currentBalance`, and `canAfford`. If `canAfford` is `false`, clearly tell the user their balance is too low and stop without charging.
4. **Ask for explicit confirmation:**
   - Summarize the target song, requested export format(s), exact credit cost, and current balance.
   - Wait for explicit user approval before spending credits.
5. **Run export & track (`confirm: true`):**
   - Call the tool with `{ songId, confirm: true, idempotencyKey }` using a unique `idempotencyKey`.
   - If `status === "already_ready"`, deliver the returned signed URLs immediately (`creditsCharged: 0`).
   - Otherwise, poll `get_generation_status({ generationId })` every **5–10 seconds** until `isFinal` is `true`.
   - If `status === "failed"`, share `failReason`, whether `creditsRefunded` is `true`, and whether `retryable` is `true`.
   - When `succeeded`, call `get_song_derived_media({ songId })` to deliver fresh signed download links and note that links expire in 1 hour (`expiresInSeconds: 3600`).
