---
name: nereo-mjv9-style-explorer
description: >-
  Explore 4–6 distinct visual directions (cinematic sci-fi, editorial portrait,
  architectural visualization, stylized illustration, or poster design) in
  parallel with Midjourney V9 via Nereo MCP (`https://www.nereo.io/mcp`), then
  refine the winning direction. Use when the user wants moodboards, concept
  exploration, visual art direction, or parallel Midjourney V9 style tests.
license: CC-BY-4.0
metadata:
  homepage: https://github.com/nereo-io/awesome-midjourney-v9-prompts
  author: nereo-io
  version: "1.0.0"
  mcp: https://www.nereo.io/mcp
---

# Midjourney V9 Visual Style & Concept Explorer (via Nereo MCP)

Rapidly explore multiple distinct art directions for any product, game world, brand, or story in parallel using `generate_image_batch` on Nereo MCP, then lock and iterate on the winning look.

## 1. Connect Nereo MCP (Free Discovery)

Call `models_explore(action: "list", type: "image")` to verify the live Midjourney V9 model ID and supported aspect ratios.

If Nereo MCP is not connected yet, provide one-command setup and wait for browser OAuth sign-in:

- **Claude Code:** `claude mcp add --transport http nereo https://www.nereo.io/mcp`
- **Codex:** `codex plugin marketplace add nereo-io/marketplace --ref main && codex plugin add nereo@nereo`
- **Other clients:** Streamable HTTP `https://www.nereo.io/mcp` ([setup guide](https://www.nereo.io/plugin?utm_source=github&utm_medium=skill&utm_campaign=oss_midjourney_v9&utm_content=nereo-mjv9-style-explorer))

## 2. Design 4 Distinct Directions (Not Minor Tweaks)

For the user's subject, propose 4 genuinely contrasting visual languages (adjusting to their domain):
1. **Direction A — Tactile Realism (`--raw --thinking`):** Natural film photography, real lens optics, understated grading.
2. **Direction B — Cinema / Sci-Fi Atmosphere:** Anamorphic widescreen, volumetric lighting, vintage 70s/80s film stock or neon night rain.
3. **Direction C — Editorial Graphic / Poster:** Bold silhouette, high-contrast color blocking, sculpted studio lighting.
4. **Direction D — Hand-Crafted Illustration:** Gouache/ink brushwork, cel-shaded anime film frame, or tactile papercut/risograph print.

## 3. Quote, Run in Parallel & Iterate

1. Check `balance` and call `estimate_image_cost` for the 4 exploration frames. Show the credit cost and wait for explicit approval.
2. Submit all 4 in a single `generate_image_batch` call using the returned `quote_ref`s, then poll with `jobs_wait` (`timeout_seconds: 15`) until `all_terminal: true`.
3. Present all 4 frames side-by-side (or build a local `out/style-board/index.html` moodboard if working in a workspace) labeled A–D with the exact prompt recipe under each.
4. Once the user picks a direction (e.g., "go deeper on B"), generate follow-up angles or scenes referencing the winning `job_id` after quoting the next batch.
