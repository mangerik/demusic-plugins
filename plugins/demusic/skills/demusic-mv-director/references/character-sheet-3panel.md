# 3-Panel Single-Face Artist Character Sheet Guide

DEMusic MV Creator locks cross-scene and cross-song artist identity using a standardized **16:9 3-Panel Single-Face Reference Sheet** stored in the user's reusable **Studio Cast Library** (`list_artist_cast` / `demusic://mv/cast`).

## 1. Why the 3-Panel Single-Face Layout Works Best

Multi-face character turnarounds (showing 3–4 copies of the same face at different angles) often confuse image-to-image and video models, causing duplicate faces or inconsistent facial geometry. DEMusic's standardized 3-panel single-face layout solves this:

| Panel | Position | Content | Purpose |
|---|---|---|---|
| **Panel 1 (Left)** | Left third | **Headless full-body front view** (neck-down to shoes) | Locks silhouette, body proportions, and full outfit/wardrobe details without duplicating the face |
| **Panel 2 (Center)** | Middle third | **180° full-body back view** | Locks hairstyle from behind, jacket back design, and rear posture for over-the-shoulder & walking shots |
| **Panel 3 (Right)** | Right third | **0° frontal close-up portrait** (neutral expression, even studio light) | Single authoritative facial identity anchor for `seedream-5.5` keyframes and `omnihuman-1-5` vocal lip-sync |

---

## 2. How to Author High-Consistency Cast Inputs

When calling `generate_mv_character_sheet`:

- **`name`**: Short persona or character name (e.g., `Kira Nova`, `Raka Senja`). Never use real living artists or copyrighted characters.
- **`role`**: Concise role in the MV (e.g., `Lead Vocalist`, `Guitarist`, `Protagonist`).
- **`visualType`**: Match the MV project (`live_action` for photorealistic photography, `animation` for stylized/anime illustration).
- **`appearance`**: Specify age range, ethnicity/features, hairstyle & hair color, eye expression, and build clearly (avoid vague adjectives like "attractive" or "cool").
- **`wardrobe`**: Specify 2–3 distinct, memorable garment elements + 1 signature color accent so every scene stays recognizable (e.g., *matte charcoal cropped trench coat with electric lime cuff piping, black ribbed turtleneck, silver hoop earrings, combat boots*).

---

## 3. Quality Assurance Checklist Before Wiring to Scenes

Before proceeding past **Approval Gate #1**, verify the generated sheet with the user:

1. **Single clear frontal face** in Panel 3 (no extra faces, no sunglasses covering eyes if the artist will sing lip-sync close-ups with `omnihuman-1-5`).
2. **Clean neutral studio backdrop** so lighting doesn't bleed unwanted background colors into new locations.
3. **Wardrobe details match** between Panel 1 (front) and Panel 2 (back).
4. **Reuse across projects**: Once approved, the persona lives in `list_artist_cast`. On future songs for the same virtual artist, attach the existing cast entry via `add_mv_node(kind="character_sheet")` at **0 credits** instead of regenerating a new sheet.
