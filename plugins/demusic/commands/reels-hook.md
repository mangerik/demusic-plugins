---
description: Fast-track a 20–30s vertical 9:16 Reels/TikTok/Shorts Hook MV synced to vocal stems and kinetic lyrics
argument-hint: "<songId or song title> <visual style> [optional: lyrics on/off]"
---

Create a high-impact **20–30 second vertical 9:16 Reels / TikTok / Shorts Hook MV** on **DEMusic MV Creator** based on: `$ARGUMENTS`

Follow this fast-track, budget-friendly workflow:

1. **Pick song & initialize vertical blueprint:**
   - If `$ARGUMENTS` lacks a `songId`, call `list_my_songs` to pick the track. Inspect it with `get_song`.
   - Create the project using `create_mv_project` with `templateId: "viral-chorus-reels"` and `aspectRatio: "9:16"` (0 credits).
2. **Locate peak chorus & isolate vocal stem:**
   - Preview `analyze_mv_audio({ projectId, alsoSplitStems: true, confirm: false })`, get approval, then run `confirm: true` with a deterministic `idempotencyKey`.
   - Poll `get_mv_project_graph` to identify the highest-energy Chorus section timestamps and verify `stem_vocals` is ready.
   - Create an `audio_slice` node sourced from `stem_vocals` (`add_mv_node`, 0 credits) covering the 8-second vocal hook.
3. **Lock artist & 3–4 vertical keyframes (Approval Gate #1):**
   - Reuse an existing persona via `list_artist_cast` or preview & create a 3-panel artist sheet (`generate_mv_character_sheet`).
   - Preview & generate 3–4 punchy vertical keyframes (`generate_mv_image`) keeping the center/lower-third clean for kinetic lyrics. Wait for user visual approval.
4. **Present live RAB & produce 3 hybrid clips (Approval Gate #2):**
   - Call `estimate_mv_plan_cost` for 1 `omnihuman-1-5` vocal-stem lip-sync clip + 2 `minimax-h3` cutaway clips + 1 vertical render.
   - After explicit approval, preview & execute `generate_mv_video` (`confirm: true` + deterministic `idempotencyKey`).
5. **Render beat-synced 9:16 Reels MP4:**
   - Preview and execute `render_mv_output` with `preset: "reels_hook_9x16"`, `beatSnap: true`, `transitionStyle: "flash_on_drop"`, and `lyricStyle: "kinetic_center"` (or `"none"` if requested).
   - Deliver the final vertical video preview and Web Node Canvas URL.
