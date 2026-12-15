# AI Agent & LLM Integration Guide (`llms-install.md`)

This repository contains **47** structured **Midjourney v9** prompts in machine-readable JSON at [`data/cases.json`](data/cases.json).

## 1. Read Prompts Programmatically

Each entry in `data/cases.json` provides:
- `id`, `title`, `category`, `model`
- `prompt`: complete copy-ready prompt text
- `placeholders`: list of customizable template variables (`{{VAR}}`)
- `media_local`: relative path to compressed WebP preview (`<=960px`, `<=250KB`)
- `author_handle` & `tweet_url`: original creator attribution

## 2. Generate Images Online via Nereo

- Web workspace for **Midjourney v9**: [https://www.nereo.io/midjourney-v9?utm_source=github&utm_medium=llms&utm_campaign=oss_midjourney_v9](https://www.nereo.io/midjourney-v9?utm_source=github&utm_medium=llms&utm_campaign=oss_midjourney_v9)
- Nereo Agent Plugin & MCP Guide: [https://www.nereo.io/plugin?utm_source=github&utm_medium=llms&utm_campaign=oss_midjourney_v9](https://www.nereo.io/plugin?utm_source=github&utm_medium=llms&utm_campaign=oss_midjourney_v9) · [https://www.nereo.io/ai-video-mcp?utm_source=github&utm_medium=llms&utm_campaign=oss_midjourney_v9](https://www.nereo.io/ai-video-mcp?utm_source=github&utm_medium=llms&utm_campaign=oss_midjourney_v9)
- Pay-per-use Developer API: [https://api.nereo.io/?utm_source=github&utm_medium=llms&utm_campaign=oss_midjourney_v9](https://api.nereo.io/?utm_source=github&utm_medium=llms&utm_campaign=oss_midjourney_v9)

## 3. Connect Nereo MCP in Claude / Cursor / Codex

Configure the Nereo Streamable HTTP MCP endpoint inside your agent client (authenticate with your Nereo account in the browser when prompted):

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

> Note: `https://www.nereo.io/mcp` is a Streamable HTTP MCP protocol endpoint (not a browser webpage). For setup docs and supported models, visit [https://www.nereo.io/plugin?utm_source=github&utm_medium=llms&utm_campaign=oss_midjourney_v9](https://www.nereo.io/plugin?utm_source=github&utm_medium=llms&utm_campaign=oss_midjourney_v9).
