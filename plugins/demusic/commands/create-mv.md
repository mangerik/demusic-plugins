---
description: Direct a full Music Video on DEMusic MV Creator Node Canvas with 2-stage visual & credit approval
argument-hint: "<songId or song title> <visual concept> [optional: 16:9 or 9:16, budget tier]"
---

Direct a complete Music Video on **DEMusic MV Creator** using the `demusic` MCP server based on the user's request: `$ARGUMENTS`

Follow the **5-Stage AI Music Video Director** workflow strictly:

1. **Stage 0 — Song & Music DNA:**
   - If `$ARGUMENTS` is missing a `songId` or concept, call `list_my_songs` to let the user pick a track and ask concisely for their visual concept, aspect ratio (`16:9` or `9:16`), and preferred budget tier.
   - Check `list_mv_templates` and `list_artist_cast` to offer matching blueprints and reusable personas.
   - Create the project with `create_mv_project` (0 credits), then preview `analyze_mv_audio({ projectId, alsoSplitStems: true, confirm: false })`. Only after explicit user confirmation, run `confirm: true` with a deterministic `idempotencyKey` and poll `get_mv_project_graph` until musical sections and vocal stems are ready.
2. **Stage 1 — Artist Lock & Keyframes (Approval Gate #1):**
   - Reuse an existing persona from `list_artist_cast` (`add_mv_node`, 0 credits) or preview & generate a new 3-panel single-face artist sheet via `generate_mv_character_sheet` (`confirm: false` → approve → `confirm: true`).
   - Generate storyboard keyframes via `generate_mv_image` (`confirm: false` → approve → `confirm: true`), wiring `characterNodeKeys` and `musicAnchor` so canvas lineage is automatic.
   - **STOP** and show the character sheet, keyframes, and Web Node Canvas URL (`canvasUrl`) for user approval before moving to video.
3. **Stage 2 — Transparent Credit RAB (Approval Gate #2):**
   - Call `estimate_mv_plan_cost` comparing `teaser_30s`, `full_balanced`, and `directors_cut`, and propose hybrid video model routing (`omnihuman-1-5` + `stem_vocals` `audio_slice` for singing close-ups, `minimax-h3` for cinematic B-roll/transitions, `kling-3.0-motion` for choreography).
   - **STOP** and wait for explicit user approval of the credit breakdown.
4. **Stage 3 — Wave-Based Video Execution:**
   - Slice `stem_vocals` with `add_mv_node(kind="audio_slice", sliceSourceNodeKey="stem_vocals")` for every singing scene.
   - Submit `generate_mv_video` in waves of 2–3 clips (`confirm: false` → approve → `confirm: true` with deterministic `idempotencyKey`). Use `update_mv_node(action="extract_last_frame")` whenever consecutive scenes need seamless continuity.
5. **Stage 4 — Multi-Format Beat-Synced Render & Handoff:**
   - Preview and run `render_mv_output` (`beatSnap: true`, appropriate `preset`, `transitionStyle`, and `lyricStyle`).
   - Poll `get_mv_project_graph` until ready, then present the final MP4 preview alongside the DEMusic Web Node Canvas link.
