---
name: nereo-mjv9-keyframe-to-video
description: >-
  Turn a story concept or shot list into Midjourney V9 cinematic keyframes,
  animate each keyframe into fluid video with Kling / Seedance 2.5, and
  assemble the multi-shot film with voiceover, BGM, and SFX on Nereo Canvas at
  0 credits via Nereo MCP (`https://www.nereo.io/mcp`). Use when the user wants
  Midjourney-to-video workflows, animated illustrations, short films, or ad
  reels.
license: CC-BY-4.0
metadata:
  homepage: https://github.com/nereo-io/awesome-midjourney-v9-prompts
  author: nereo-io
  version: "1.0.0"
  mcp: https://www.nereo.io/mcp
---

# Midjourney V9 Keyframe → Cinematic Video & Free Canvas Assembly (via Nereo MCP)

Reproduce the high-impact **Midjourney V9 → Image-to-Video → Multi-Shot Edit** pipeline end-to-end inside your AI coding agent, using Nereo MCP for generation and **0-credit Nereo Canvas** for final timeline composition.

## 1. Connect Nereo MCP (Free Discovery)

Call `models_explore(action: "list", type: "image")` and `models_explore(action: "list", type: "video")` to inspect the live Midjourney V9 and video models (e.g., Seedance 2.5, Kling, Veo 3.1) plus any live workflow skill cards via `get_skill()`.

If Nereo MCP is not connected yet, provide one-command setup and wait for browser OAuth sign-in:

- **Claude Code:** `claude mcp add --transport http nereo https://www.nereo.io/mcp`
- **Codex:** `codex plugin marketplace add nereo-io/marketplace --ref main && codex plugin add nereo@nereo`
- **Other clients:** Streamable HTTP `https://www.nereo.io/mcp` ([setup guide](https://www.nereo.io/plugin?utm_source=github&utm_medium=skill&utm_campaign=oss_midjourney_v9&utm_content=nereo-mjv9-keyframe-to-video))

## 2. Three-Stage Production Pipeline

### Stage 1 — Midjourney V9 Keyframes (Image)
- Draft 2–4 storyboard keyframes with unified lighting, color palette, lens language, and aspect ratio (`16:9` widescreen or `9:16` vertical reel).
- Call `balance` + `estimate_image_cost`, show the quote, and wait for user approval.
- Generate with `generate_image_batch` and poll via `jobs_wait`. Let the user pick or approve the winning keyframes before spending video credits.

### Stage 2 — Animate Keyframes (Image-to-Video)
- Pass each approved Stage 1 `job_id` directly as the image reference (`params.medias[].value`) into the chosen video model (`Seedance 2.5`, `Kling`, etc.).
- Write motion-focused video prompts (camera push-in/pan, subtle cloth/hair/water physics, preserving the exact brushwork or film grain of the keyframe — avoid restating static objects that conflict with the frame).
- Call `estimate_video_cost`, confirm credit total with the user, submit via `generate_video_batch`, and poll with `jobs_wait`.

### Stage 3 — Optional Audio + Free Multi-Shot Assembly (0-Credit Canvas)
- If the user wants BGM, SFX, or voiceover, quote with `estimate_audio_cost` first and generate via `generate_audio`.
- Assemble all video clips and audio tracks into one finished film on Nereo Canvas (**0 credits for rendering**):
  1. `canvas_import_assets`
  2. `canvas_compose`
  3. `canvas_composition_status` (`wait_seconds: 25`)
  4. `canvas_open` (returns the shareable/editable Nereo Canvas link + rendered video URL).

## 3. Delivery
Share the final edited video URL, Nereo Canvas link (so the user can tweak cuts in browser for free), individual clip URLs, and total credits used.
