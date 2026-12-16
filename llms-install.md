# AI Agent & LLM Installation Guide (`llms-install.md`)

This repository ships **3 installable Agent Skills** (`skills/`) and **60 structured Midjourney v9 prompts** in machine-readable JSON (`data/cases.json`).

---

## Step 1: Pick & Install Agent Skills

| Skill | Use it when the user asks for |
| --- | --- |
| `nereo-mjv9-commercial-shoot` | Cohesive commercial photography campaigns, lookbooks, magazine editorials, or `--thinking --raw` optical film sets |
| `nereo-mjv9-keyframe-to-video` | Midjourney V9 keyframes animated with Kling / Seedance 2.5 and assembled with audio on Nereo Canvas at **0 credits** |
| `nereo-mjv9-style-explorer` | Parallel 4-direction visual moodboards and concept exploration before locking a winning style |

Install all three skills in one command (works with Claude Code, Codex, Cursor, OpenCode, and other compatible agents):

```bash
npx skills add nereo-io/awesome-midjourney-v9-prompts --skill '*' -g -y
```

Or install a single skill:

```bash
npx skills add nereo-io/awesome-midjourney-v9-prompts --skill nereo-mjv9-keyframe-to-video
```

Manual fallback (sparse checkout):

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/nereo-io/awesome-midjourney-v9-prompts.git /tmp/nereo-mjv9-skills
git -C /tmp/nereo-mjv9-skills sparse-checkout set skills
cp -R /tmp/nereo-mjv9-skills/skills/* ~/.agents/skills/
```

---

## Step 2: Connect Nereo MCP Once (OAuth — No API Key Required)

All three skills run through Nereo's Streamable HTTP MCP server (`https://www.nereo.io/mcp`). Connecting is free; every paid generation quotes credits first and waits for your explicit approval. Multi-shot rendering on Nereo Canvas costs **0 credits**.

- **Claude Code:**
  ```bash
  claude mcp add --transport http nereo https://www.nereo.io/mcp
  ```
- **Codex (Plugin + MCP + Live Skills):**
  ```bash
  codex plugin marketplace add nereo-io/marketplace --ref main
  codex plugin add nereo@nereo
  ```
- **Cursor / Claude / ChatGPT / Custom MCP Client:**
  ```json
  {
    "mcpServers": {
      "nereo": {
        "type": "http",
        "url": "https://www.nereo.io/mcp"
      }
    }
  }
  ```

Setup guides & live model catalog:
- Web workspace for **Midjourney v9**: [https://www.nereo.io/midjourney-v9?utm_source=github&utm_medium=llms&utm_campaign=oss_midjourney_v9](https://www.nereo.io/midjourney-v9?utm_source=github&utm_medium=llms&utm_campaign=oss_midjourney_v9)
- Nereo Agent Plugin & MCP Guide: [https://www.nereo.io/plugin?utm_source=github&utm_medium=llms&utm_campaign=oss_midjourney_v9](https://www.nereo.io/plugin?utm_source=github&utm_medium=llms&utm_campaign=oss_midjourney_v9) · [https://www.nereo.io/ai-video-mcp?utm_source=github&utm_medium=llms&utm_campaign=oss_midjourney_v9](https://www.nereo.io/ai-video-mcp?utm_source=github&utm_medium=llms&utm_campaign=oss_midjourney_v9)
- Pay-per-use Developer API: [https://api.nereo.io/?utm_source=github&utm_medium=llms&utm_campaign=oss_midjourney_v9](https://api.nereo.io/?utm_source=github&utm_medium=llms&utm_campaign=oss_midjourney_v9)

---

## Step 3: Read Prompts Programmatically (`data/cases.json`)

Each entry in [`data/cases.json`](data/cases.json) includes:
- `id`, `title`, `category`, `model`
- `prompt`: complete copy-ready prompt text
- `placeholders`: list of customizable template variables (`{{VAR}}`)
- `media_local`: relative path to compressed WebP preview (`<=960px`, `<=250KB`)
- `author_handle` & `tweet_url`: original creator attribution
