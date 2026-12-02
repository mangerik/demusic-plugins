# Cinematography, BPM Pacing & Musical Section Mapping

Use this reference when planning shots, camera movement, cut pacing, and render transitions on DEMusic MV Creator.

## 1. BPM-to-Cut Pacing Guide

| Song Tempo (BPM) | Feel / Genre Examples | Target Clip Length | Recommended Transition |
|---|---|---|---|
| **60–85 BPM** | Slow Ballad, Ambient, Lo-Fi, Acoustic Folk | **6–10 seconds** (long, contemplative takes) | `xfade_dissolve` |
| **86–115 BPM** | R&B, Indie Pop, City Pop, Hip-Hop Groove | **4–6 seconds** (rhythmic medium cuts) | `cut_on_beat` |
| **116–135 BPM** | Pop, Synth-Pop, House, Modern Dangdut | **3–5 seconds** (snappy cuts on downbeats) | `cut_on_beat` / `flash_on_drop` |
| **136+ BPM** | EDM, Drum & Bass, Rock Anthem, Koplo Drop | **2–4 seconds** (high-energy beat-drop cuts) | `flash_on_drop` / `hard_cut` |

> **Beat-Snap Rule:** Always keep `beatSnap: true` in `render_mv_output` so FFmpeg Render v2 snaps clip boundaries cleanly to detected beat timestamps from `analyze_mv_audio`.

---

## 2. Musical Section-to-Visual Arc Blueprint

| Musical Section | Typical Energy | Framing & Subject Strategy | Camera Motion Prompt Keywords |
|---|---|---|---|
| **Intro** | Low–Medium (0.2–0.5) | Wide establishing environment shot; introduce location & lighting mood before revealing the artist's face. | `slow aerial push-in`, `gentle atmospheric drift`, `shallow focus rack` |
| **Verse 1** | Medium (0.4–0.65) | Medium narrative shots + first vocal close-up; establish protagonist wardrobe and story tension. | `steady 35mm tracking shot`, `intimate handheld sway`, `subtle dolly in` |
| **Pre-Chorus** | Rising (0.65–0.8) | Tighter framing, rising lighting intensity, anticipation movement building toward the drop. | `accelerating push-in`, `low-angle slow tilt up`, `lens flare build` |
| **Chorus (Peak)** | High (0.8–1.0) | Signature vocal lip-sync hero close-up (`omnihuman-1-5` + `stem_vocals`) intercut with dynamic B-roll or stage lights. | `expressive close-up`, `dynamic orbit arc`, `rim-lit stage strobe` |
| **Verse 2** | Medium (0.45–0.7) | Deepen story or shift time-of-day/location while preserving protagonist continuity via `character_ref`. | `lateral trucking shot`, `over-the-shoulder reveal`, `mirror reflection` |
| **Bridge** | Contrast / Shift | Visual palette contrast (monochrome moment, silhouette, slow-motion dreamscape, or intimate acoustic close-up). | `slow-motion 120fps feel`, `overhead top-down drift`, `dramatic silhouette` |
| **Final Chorus & Outro** | Peak → Resolve | Emotional climax + last-frame continuity bridge resolving into a calm wide pull-back shot. | `epic crane pull-back`, `warm fade into bokeh lights`, `still final frame` |

---

## 3. Aspect Ratio & Lyric Safe Zones

- **Full MV (`16:9` — `full_16x9`)**:
  - Compose with cinematic rule-of-thirds and horizontal headroom.
  - Pair with `lyricStyle: "minimal_bottom"` or `"none"`; leave clean visual breathing room in the bottom 12% of the frame.
- **Vertical Reels / TikTok / Shorts (`9:16` — `reels_hook_9x16`)**:
  - Center the artist vertically in the middle 60% safe zone (avoid critical eyes/hands in the bottom 20% UI caption area or right-edge social buttons).
  - Pair with `lyricStyle: "kinetic_center"` or `"karaoke_highlight"` and keep background behind mid/lower-center uncluttered for instant legibility.
- **Spotify Canvas (`9:16` — `spotify_canvas_8s`)**:
  - Always use `lyricStyle: "none"` (no text overlays).
  - Design calm, hypnotic looping motion with consistent start/end lighting and minimal sudden camera pans.

---

## 4. Prompt Craft Rules for Consistent Keyframes

1. Keep a **Visual Bible** (`prompt_note` node) defining 3 locked anchors: **Color Palette** (2 dominant hues + 1 accent), **Lighting Quality** (e.g., nocturnal wet neon / golden hour tungsten / soft cel-shaded twilight), and **Lens/Texture** (e.g., 35mm anamorphic film grain / 90s hand-painted anime).
2. Avoid text, watermarks, logos, and real celebrity names in prompts.
3. For every `generate_mv_image` call, wire `characterNodeKeys` (and optionally `locationNodeKey`, `motifNodeKey`) instead of re-describing the artist's face from scratch in prose—let DEMusic's Node Canvas lineage lock visual identity cleanly.
