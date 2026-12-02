---
description: Check your DEMusic credit balance and current feature credit prices
---

Call `get_credit_balance({})` and `list_feature_prices({})` on the `demusic` MCP server and summarize the results clearly:

1. **Current Balance:** Available DEMusic credits.
2. **Feature Prices:**
   - Song generation (produces 2 variants) per model: **`V6`**, **`V5_5`**, **`V6_MINI`** (note if any model is currently unavailable/`null`).
   - Song extension (`extendSong`) per model: **`V6`**, **`V5_5`**, **`V6_MINI`**.
   - AI lyrics generation (`writeLyrics`).
   - Derived media exports (`derivedMedia`): lossless WAV (`wav`), stem separation (`stemSplit`), and MP4 music video (`musicVideo`).
3. **Creation Status:** Mention clearly if `createEnabled` is `false` (song creation temporarily paused).
4. Briefly estimate how many songs the user can create with their current balance at each available model price, and offer to inspect recent credit ledger entries via `get_credit_history` if requested.
