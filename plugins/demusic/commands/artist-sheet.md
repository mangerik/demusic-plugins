---
description: Create a reusable 3-panel single-face Artist Persona Reference Sheet in DEMusic Studio Cast
argument-hint: "<artist name> <appearance & wardrobe> [optional: live_action or animation]"
---

Create a reusable **16:9 3-Panel Single-Face Artist Persona Reference Sheet** in the user's **DEMusic Studio Cast** library: `$ARGUMENTS`

Follow this exact safe workflow:

1. **Check existing Studio Cast first (avoid duplicates):**
   - Call `list_artist_cast` to check if a matching persona already exists that can be reused at 0 credits.
   - If `$ARGUMENTS` is incomplete, concisely ask for **artist name**, **visual style** (`live_action` or `animation`), **appearance** (age range, hairstyle, facial features, build), and **signature wardrobe** (distinct outfit + accent color). Never use real celebrity names or copyrighted characters.
2. **Preview credit cost (`confirm: false`):**
   - Call `generate_mv_character_sheet` with `confirm: false` and the prepared parameters (plus `projectId` if the user wants it auto-attached to an active MV project).
   - Report `estimatedCredits`, `currentBalance`, and `canAfford` (stop if insufficient without fabricating checkout links).
3. **Generate after explicit approval (`confirm: true`):**
   - Only after the user confirms, call `generate_mv_character_sheet` with `confirm: true` and a deterministic `idempotencyKey`.
4. **3-Panel QA & Reuse Handoff:**
   - Remind the user to verify the standardized 3-panel single-face layout (left: headless full-body front, center: 180° back view, right: 0° frontal portrait) before wiring it into multi-scene music videos via `generate_mv_image({ characterNodeKeys })` or `/create-mv`.
