# FrameMux MCP Server & Agent Skill

Official documentation, Agent Skill, and setup guide for the **FrameMux remote MCP server** (`https://api.framemux.com/mcp`).

[FrameMux](https://framemux.com) is a multi-model AI video, image, and audio generation platform on one shared credit balance (Kling, Seedance, Veo, Nano Banana, GPT Image, Wan, MiniMax / Hailuo, Grok Imagine, MAGI-2, FLUX, ElevenLabs, Suno, and more).

- **Remote MCP Endpoint:** `https://api.framemux.com/mcp`
- **Transport:** Streamable HTTP (no local server or API key required)
- **Authentication:** Public for model discovery and live estimates; OAuth 2.1 (with dynamic client registration) for creating and reading generations
- **Agent Guide:** [https://framemux.com/agents.md](https://framemux.com/agents.md)
- **For Agents:** [https://framemux.com/for-agents](https://framemux.com/for-agents)
- **LLM Summary:** [https://framemux.com/llms.txt](https://framemux.com/llms.txt)

---

## Quick Connect

### Claude Code

```bash
claude mcp add --transport http --scope user framemux https://api.framemux.com/mcp
```

### OpenAI Codex CLI

```bash
codex mcp add framemux --url https://api.framemux.com/mcp
```

### Cursor / VS Code (`mcp.json`)

```json
{
  "mcpServers": {
    "framemux": {
      "url": "https://api.framemux.com/mcp"
    }
  }
}
```

### Claude.ai / ChatGPT (Custom Connectors)

Add a new remote MCP connector using the URL:

```text
https://api.framemux.com/mcp
```

When your agent invokes a generation or account tool, your MCP client opens FrameMux OAuth authorization in your browser. You can revoke any connected agent at any time from **My Account → Connected agents** (`https://framemux.com/my/agents`).

---

## Available MCP Tools

| Tool | Auth / Scope | Description |
|---|---|---|
| `list_models` | Public | Discover currently available video, image, and audio models, optionally filtered by `kind` (`video`, `image`, `audio`) or search query. |
| `get_model` | Public | Inspect a model's supported modes, exact parameter names, allowed values, and reference requirements. |
| `estimate_generation` | Public | Return a live credit estimate for a text-only generation without creating a job or charging credits. |
| `create_generation` | OAuth (`generation:create`) | Submit a text-only generation job using the authorized user's credit balance. Supports stable idempotency keys for safe retries. |
| `get_generation` | OAuth (`generation:read`) | Poll a job's status and retrieve output URLs once complete. |
| `list_generations` | OAuth (`generation:read`) | List recent jobs owned by the authorized user. |

### Recommended Agent Workflow

1. Call `list_models` to find currently available models.
2. Call `get_model` before choosing parameters—never guess parameter names or enum values.
3. Call `estimate_generation` with the chosen model key, prompt, and parameters.
4. Show the live credit estimate and ask the user to confirm before calling `create_generation`.
5. Pass a stable idempotency key to `create_generation` and reuse it on retries.
6. Poll `get_generation` until completion and return the result URL. Failed, timed-out, or moderation-blocked jobs are refunded automatically.

---

## Install the Official FrameMux Agent Skill

This repository includes the official Agent Skill in [`skills/framemux/SKILL.md`](./skills/framemux/SKILL.md) (mirrored at [https://framemux.com/skills/framemux/SKILL.md](https://framemux.com/skills/framemux/SKILL.md)).

**macOS / Linux (Claude Code):**

```bash
mkdir -p ~/.claude/skills/framemux && \
  curl -fsSL https://framemux.com/skills/framemux/SKILL.md -o ~/.claude/skills/framemux/SKILL.md
```

**Windows (PowerShell):**

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills\framemux" | Out-Null
curl.exe -fsSL https://framemux.com/skills/framemux/SKILL.md -o "$HOME\.claude\skills\framemux\SKILL.md"
```

---

## Pricing, Refunds & Current Limitations

- **Free to try:** Eligible new accounts receive **100 free credits** with no card required, plus up to 10 daily sign-in credits while the balance is below 50.
- **Pay as you go:** One-time credit packs start at **$9.90 for 990 credits** (~$0.01/credit), with optional Monthly and Yearly plans. Unused packs can be refunded within 14 days.
- **Automatic job refunds:** Credits are held when a job starts and automatically returned if the job fails, times out, or is blocked by moderation.
- **Current MCP limitation:** MCP generation supports **text prompts only** right now. Image-to-video, first/last frame interpolation, reference-to-video, image editing, and image-to-GIF uploads are available on the [FrameMux web app](https://framemux.com/tools).
- **Retention:** Uploaded source files are retained for 7 days and generated outputs for 30 days.

---

## Links & Support

- Website: [https://framemux.com](https://framemux.com)
- Model catalog: [https://framemux.com/models](https://framemux.com/models)
- Pricing: [https://framemux.com/pricing](https://framemux.com/pricing)
- About & policies: [https://framemux.com/about](https://framemux.com/about)
- X: [https://x.com/framemux](https://x.com/framemux)
- Discord: [https://discord.gg/SME47AN9f](https://discord.gg/SME47AN9f)
- Support: [support@framemux.com](mailto:support@framemux.com)
