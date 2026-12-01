---
description: Generate AI song lyrics on DEMusic with credit preview and confirmation
argument-hint: "<theme, story, mood, or language for the lyrics>"
---

Generate song lyrics on **DEMusic** using the `demusic` MCP server for: `$ARGUMENTS`

Follow this safe 2-step workflow:

1. If `$ARGUMENTS` is empty, ask the user for the song theme, mood, and preferred language.
2. Call `write_lyrics({ prompt, confirm: false })` first to check `estimatedCredits` and `currentBalance` without spending credits.
3. If `canAfford` is `false`, tell the user their balance is too low and stop.
4. Show the user the exact credit cost and current balance, and ask for confirmation.
5. Once confirmed, call `write_lyrics({ prompt, confirm: true, idempotencyKey })` with a unique `idempotencyKey`.
6. Display all returned lyric options (`title` and `text`) cleanly, and ask if the user would like to refine them or turn one into a full song using `/generate-song`.
