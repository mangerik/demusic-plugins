---
description: Inspect, resume, or edit an existing DEMusic MV Creator Node Canvas project graph
argument-hint: "[optional: projectId or project title] [optional: edit or render instruction]"
---

Inspect, resume, or edit an existing **DEMusic MV Creator** project on the `demusic` MCP server: `$ARGUMENTS`

Follow this exact safe workflow:

1. **Locate & read the live graph first (never guess node keys):**
   - If no `projectId` was provided, call `list_mv_projects` and let the user select the project (or pick the uniquely matching title).
   - Immediately call `get_mv_project_graph({ projectId })` to inspect live `musicalSections`, `nodes`, `edges`, `renderTargets`, `creditSummary`, and `canvasUrl`.
2. **Summarize current state clearly:**
   - Report project title, BPM, aspect ratio, node status counts (`ready` / `running` / `failed` / `stale`), existing lineage links, credits spent so far, and the direct **DEMusic Web Node Canvas** link (`canvasUrl`).
3. **Execute requested graph edits safely:**
   - **0-credit mutations** (`add_mv_node`, `connect_mv_nodes`, `update_mv_node` with `action: "update"` or `"extract_last_frame"`): execute cleanly and confirm updated lineage or extracted continuity frame.
   - **Destructive node deletion** (`update_mv_node` with `action: "delete"`): always call `confirm: false` first, show the target node, and wait for explicit approval before `confirm: true`.
   - **Paid generation or re-render** (`analyze_mv_audio`, `generate_mv_character_sheet`, `generate_mv_image`, `generate_mv_video`, `render_mv_output`): ALWAYS preview with `confirm: false` first, state exact `estimatedCredits` and `currentBalance`, and only run `confirm: true` with a deterministic `idempotencyKey` after explicit user approval.
4. **Handoff:**
   - After edits or renders finish, call `get_mv_project_graph({ projectId })` to present the updated state and Web Node Canvas URL.
