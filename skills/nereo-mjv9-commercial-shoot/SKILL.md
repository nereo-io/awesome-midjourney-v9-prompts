---
name: nereo-mjv9-commercial-shoot
description: >-
  Turn a brand, product, or fashion brief into a cohesive Midjourney V9
  editorial & commercial photography campaign using `--thinking`, `--raw`, and
  camera/lens recipes via Nereo MCP (`https://www.nereo.io/mcp`). Use when the
  user asks for commercial photography, lookbooks, magazine editorials, product
  campaigns, or Midjourney V9 prompts run end-to-end.
license: CC-BY-4.0
metadata:
  homepage: https://github.com/nereo-io/awesome-midjourney-v9-prompts
  author: nereo-io
  version: "1.0.0"
  mcp: https://www.nereo.io/mcp
---

# Midjourney V9 Commercial & Editorial Campaign Shoot (via Nereo MCP)

Produce a cohesive multi-shot photography campaign with authentic film grain, optical lens depth, and consistent color grading using Midjourney V9 on Nereo MCP.

## 1. Connect Nereo MCP (Free Check)

Call `models_explore(action: "list", type: "image")` to verify the Nereo MCP connection and locate the active Midjourney V9 model ID and supported parameters (`models_explore(action: "get", ...)`). Also call `get_skill({ params: { name } })` if the model exposes a live prompt card.

If Nereo MCP is not connected yet, guide the user to connect once (browser OAuth, no API key needed) and pause paid calls:

- **Claude Code:** `claude mcp add --transport http nereo https://www.nereo.io/mcp`
- **Codex:** `codex plugin marketplace add nereo-io/marketplace --ref main && codex plugin add nereo@nereo`
- **Other clients:** Streamable HTTP `https://www.nereo.io/mcp` ([setup guide](https://www.nereo.io/plugin?utm_source=github&utm_medium=skill&utm_campaign=oss_midjourney_v9&utm_content=nereo-mjv9-commercial-shoot))

## 2. Build a Cohesive Art Direction Bible

Lock these visual anchors across every shot in the campaign:
- **Camera & Glass:** e.g. `medium format Phase One 80mm f/2.8`, `Canon full-frame 85mm f/1.4`, or `Fujifilm X100V 35mm`.
- **Lighting & Film Stock:** e.g. `direct afternoon golden sunlight, crisp natural shadows, subtle 35mm Kodak Portra grain` or `soft studio cyclorama with rim key light`.
- **Midjourney V9 Controls:** Use `--raw` for photographic realism, `--thinking` for complex anatomy/skin pores/spatial logic, and consistent aspect ratios (`4:5` editorial, `3:2` lookbook spread, `16:9` hero banner).
- **Reference Lock (Optional):** If the user supplied a brand/product/style image, upload with `media_upload` + `media_confirm` (or `media_import_url`) and bind its `media_id`.

## 3. Quote Credits & Run Campaign Batch

1. Propose 4–6 campaign frames (Hero Cover, Close-Up Detail, Wide Environmental Shot, Candid Lifestyle Moment).
2. Check `balance` and call `estimate_image_cost` for the full set. Show the credit cost and wait for explicit approval.
3. Submit approved shots via `generate_image_batch` using the returned `quote_ref`s and poll with `jobs_wait` until `all_terminal: true`.
4. Present the finished campaign URLs (and download into `out/mjv9-campaign/` if requested) with the exact prompts used so the user can iterate on any frame.
