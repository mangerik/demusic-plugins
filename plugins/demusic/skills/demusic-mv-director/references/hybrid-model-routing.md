# Hybrid Video Model Routing & Credit Optimization

No single AI video model is optimal for every shot in a music video. DEMusic MV Creator supports **Hybrid Multi-Model Routing** on a single Node Canvas so you get crisp vocal lip-sync where it matters and cost-effective cinematic motion everywhere else.

## 1. Model Selection Matrix

| Model ID (`generate_mv_video`) | Best Shot Types | Billing Model (`feature_prices`) | Required / Recommended Node Inputs |
|---|---|---|---|
| **`omnihuman-1-5`** | Singing vocal close-ups, chorus hook performance, emotional face-to-camera delivery | Flat credit cost per clip | `firstFrameNodeKey` (clear frontal face keyframe) + **`audioSliceNodeKey`** sourced from **`stem_vocals`** (strongly recommended!) |
| **`minimax-h3`** | Cinematic B-roll, establishing landscapes, walking/driving narrative shots, Spotify Canvas loops, last-frame continuity transitions | **Per-second** (`durationSec` 4–15s) | `firstFrameNodeKey` (+ optional `lastFrameNodeKey` for smooth A→B visual morphs) |
| **`kling-3.0-motion`** | Dance choreography, stage performance body movement, rhythmic gesture transfer | Flat credit cost per clip | `firstFrameNodeKey` + **`motionVideoNodeKey`** (reference motion clip) |
| **`seedance-2`** | Stylized motion, animated/illustrated sequences, expressive camera choreography | Flat credit cost per clip | `firstFrameNodeKey` (+ optional `lastFrameNodeKey`) |

> **Pricing Rule:** Never hardcode or guess credit numbers. Always call `estimate_mv_plan_cost` to compute live prices straight from DEMusic's `feature_prices` table.

---

## 2. Recommended Budget Tiers (Approval Gate #2)

Always present these 3 options using live numbers from `estimate_mv_plan_cost`:

1. **`teaser_30s` (Viral Reels / TikTok Hook — 9:16, ~25–30s)**
   - 1 audio analysis + vocal stem split + 3–4 keyframes + 1 `omnihuman-1-5` chorus lip-sync clip + 2 `minimax-h3` cutaway clips + 1 vertical `reels_hook_9x16` render with kinetic lyrics.
   - Best for rapid social promotion or testing a visual concept cheaply.
2. **`full_balanced` (Balanced Story + Performance — 16:9, ~60s)**
   - 1 audio analysis + vocal stem split + 6 keyframes + 2 `omnihuman-1-5` chorus clips + 3 `minimax-h3` narrative/establishing clips + 1 `full_16x9` render.
   - Best default balance between cinematic variety and credit efficiency.
3. **`directors_cut` (Full Multi-Format Release — ~90s + 16:9 & 9:16)**
   - 1 audio analysis + vocal stem split + 10 keyframes + 8 hybrid clips (`omnihuman-1-5`, `minimax-h3`, optional `kling-3.0-motion`) with Last-Frame Continuity Bridges + 2 renders (`full_16x9` + `reels_hook_9x16`).
   - Best for flagship single launches delivering YouTube + Reels/Shorts simultaneously from one Node Canvas.

---

## 3. Credit-Saving Patterns

- **Reuse Ready Stems (`0 credits`)**: If `split_song_stems` was already run on the song, `analyze_mv_audio({ alsoSplitStems: true })` detects the existing vocal stem and skips stem billing automatically.
- **Reuse Studio Cast (`0 credits`)**: Check `list_artist_cast` first; attaching an existing 3-panel sheet costs 0 credits.
- **Lock Keyframes Before Video**: Keyframe images are dramatically cheaper than video clips. Always finish **Approval Gate #1** before queuing any `generate_mv_video` calls.
- **Use Last-Frame Continuity Bridge (`0 credits`)**: Calling `update_mv_node({ action: "extract_last_frame" })` extracts the exact final frame of a ready video clip at 0 credits so the next scene starts seamlessly without generating an extra transition keyframe.
- **Zero-Risk Retries**: Pass a deterministic `idempotencyKey` on every `confirm: true` call; replaying the same key never double-charges credits, and failed jobs automatically refund held credits.
