<div align="left">
  <img src="assets/heyq-icon.svg" alt="HeyQ" width="120" height="60">

  # HeyQ — AI Integrations

  One repo, many AI clients. Connect Cursor, Claude Code, Gemini CLI, Kiro, and any other MCP-aware tool to your HeyQ product truth — briefs, decisions, missions, roadmap — so every AI session starts informed, not cold.
</div>

---

## What's in this repo

This is the public distribution channel for HeyQ's AI-client integrations. It contains:

- **Marketplace manifests** for Cursor, Claude Code, and Gemini CLI — one-click install of the HeyQ plugin.
- **Per-client plugin metadata** (logo, keywords, license, MCP server URL).
- **Agent skills** — opinionated markdown that teaches each client *how to think* about HeyQ concepts (missions, briefs, decisions, roadmap, scope).
- **Slash commands** (Claude Code) — quick actions like logging a decision or starting a new mission from the current context.
- **Onboarding docs** for single-file clients (Kiro).
- **`AGENTS.md` template** ([`templates/AGENTS.md`](./templates/AGENTS.md)) — a drop-in file you can copy into your own repo so any AI agent (Cursor, Codex, Copilot, Amp, Kiro, Windsurf, Zed, …) picks up HeyQ conventions without installing a plugin.

The actual MCP server (`https://heyq.com/mcp`) lives inside the main HeyQ application and is **not** in this repo.

## Two MCP servers, one plugin

HeyQ exposes two distinct MCP servers. Understanding the split helps decide which to install.

| Server | URL | Auth | Can access project data? | Use it for |
| --- | --- | --- | --- | --- |
| **Public onboarding MCP** (this plugin) | `https://heyq.com/mcp` | none | No | First-time discovery: "what is HeyQ?", "how do I set it up?" |
| **Project MCP** (generated per project) | `https://heyq.com/api/mcp/<ideaId>/mcp` | `Bearer <token>` | Yes | Real work: briefs, scope, decisions, mission boards, roadmap |

Installing this plugin connects you to the **public onboarding MCP**. It's safe to leave installed forever — it never reads private data. For real project context, generate a per-project token inside HeyQ and add a second MCP entry (see [Upgrade to project MCP](#upgrade-to-project-mcp) below).

## Install

### Cursor

This repo is a Cursor Marketplace. The Cursor team's official marketplace-install flow is the recommended path once HeyQ ships there.

For direct install in the meantime, add the following to your MCP config (Cursor → Settings → MCP):

```json
{
  "mcpServers": {
    "heyq": {
      "type": "http",
      "url": "https://heyq.com/mcp"
    }
  }
}
```

To pick up the bundled agent skills, check out this repo and point Cursor at `providers/cursor/plugin/`.

### Claude Code

This repo is a Claude Code plugin marketplace. The plugin ships the same MCP URL plus slash commands:

- `/heyq-new-mission` — brainstorm a new mission from current context
- `/heyq-pull-brief` — summarize the HeyQ brief for the active project
- `/heyq-log-decision` — log a decision into the HeyQ decision log
- `/heyq-upgrade-mcp` — walk through installing the authenticated project MCP

To install manually, add to your Claude Code config:

```json
{
  "mcpServers": {
    "heyq": {
      "type": "http",
      "url": "https://heyq.com/mcp"
    }
  }
}
```

### Gemini CLI

Add `gemini-extension.json` from this repo, or reference the same contents directly:

```json
{
  "name": "heyq",
  "version": "0.1.0",
  "mcpServers": {
    "heyq": {
      "httpUrl": "https://heyq.com/mcp",
      "oauth": {
        "enabled": false
      }
    }
  }
}
```

### Kiro

See [`providers/kiro/get-started-heyq.md`](./providers/kiro/get-started-heyq.md) for the full single-file "power" document.

### Any other MCP-aware tool

The HeyQ public MCP is a plain HTTP MCP server. Point any client at:

```
https://heyq.com/mcp
```

No headers, no tokens. It exposes two tools: `getQOverview` and `getQSetupInstructions`.

### `AGENTS.md` — no plugin required

If your AI tool reads [`AGENTS.md`](https://agents.md) (Cursor, OpenAI Codex, GitHub Copilot, Amp, Kiro, Windsurf, Zed, Gemini CLI, and more), you can skip the marketplace install entirely. Copy [`templates/AGENTS.md`](./templates/AGENTS.md) into the root of your own repository and any agent that supports the standard will start each session already knowing:

- What HeyQ is and which MCP server is live
- How to ground in the brief before writing code
- How to respect scope, create missions, log decisions, and ship with a changelog entry
- Which MCP tools are available and what each does

The template is intentionally short and tool-agnostic — no Cursor-specific rules, no Claude-only commands. A "Project specifics" section at the bottom is the only place you customise. The rest can be pulled from upstream whenever we update it.

Combine it with the plugin for best results: the plugin installs the MCP server connection, `AGENTS.md` teaches the agent how to use it.

## Upgrade to project MCP

Once you want your AI tool to read or write real HeyQ project data, add a second MCP entry alongside this one:

1. Sign up / log in at [heyq.com](https://heyq.com) and open a project.
2. Open the project settings → **Integrations** → **+ New Token**.
3. Choose the read/write/delete permissions you want the AI tool to have.
4. Copy the generated URL and token. The URL looks like `https://heyq.com/api/mcp/<ideaId>/mcp`.
5. Add it to your client's MCP config as a second server:

```json
{
  "mcpServers": {
    "heyq": {
      "type": "http",
      "url": "https://heyq.com/mcp"
    },
    "heyq-<project-name>": {
      "url": "https://heyq.com/api/mcp/<ideaId>/mcp",
      "headers": {
        "Authorization": "Bearer ctx_..."
      }
    }
  }
}
```

Leaving the public server installed is recommended — it serves as a permanent "help me re-set up HeyQ" entry point for the agent.

Full docs: [heyq.com/docs/integrations/external-general/mcp-server](https://heyq.com/docs/integrations/external-general/mcp-server).

## Repo layout

```
.
├── .cursor-plugin/marketplace.json        Cursor marketplace manifest
├── .claude-plugin/marketplace.json        Claude Code marketplace manifest
├── gemini-extension.json                  Gemini CLI extension manifest
├── .vscode/extensions.json                Editor recommendations for contributors
├── providers/
│   ├── README.md                          Explains the provider layout
│   ├── cursor/plugin/                     Cursor plugin (metadata + mcp.json + skills)
│   ├── claude/plugin/                     Claude Code plugin (metadata + .mcp.json + skills + commands)
│   └── kiro/get-started-heyq.md           Kiro single-file power
├── templates/
│   └── AGENTS.md                          User-facing AGENTS.md to drop into any project
├── assets/
│   └── heyq-icon.svg                      HeyQ wordmark
├── AGENTS.md                              Contributor guide for this repo (for AI agents)
├── README.md                              You are here
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
└── LICENSE
```

## Available agent skills

Skills shipped with the Cursor and Claude Code plugins:

| Skill | What it does |
| --- | --- |
| `heyq-product-truth` | Routing table for HeyQ concepts. Loads `references/{missions,briefs,decisions,roadmap,scope}.md` on demand. Use when the agent needs to reason about what HeyQ *is* and how its pieces fit together. |
| `heyq-onboarding` | Walks the user through creating a HeyQ account and installing the authenticated project MCP. Triggered when the user wants real project access. |
| `heyq-workflow` | The end-to-end HeyQ workflow: brief → mission → decision → changelog. Use when building a feature or starting a new piece of work. |

See [`providers/README.md`](./providers/README.md) for the provider/skill layout and authoring conventions.

## Available slash commands (Claude Code only)

| Command | Purpose |
| --- | --- |
| `/heyq-new-mission` | Draft a new mission from current conversation context. |
| `/heyq-pull-brief` | Summarize the HeyQ brief and current scope for the active project. |
| `/heyq-log-decision` | Log a decision (title, context, outcome, consequences) into HeyQ's decision log. |
| `/heyq-upgrade-mcp` | Walk through upgrading from the public MCP to the authenticated per-project MCP. |

All commands require the authenticated project MCP to be installed to actually write data. With only the public MCP, they'll instead produce the draft and ask the user to paste it.

## Issue reporting

Please use this repo to:

- Report bugs in the plugin, manifests, or skills
- Request new skills or commands
- Share feedback on what's unclear for the agent
- Suggest new providers (e.g. "add support for X")

Before opening an issue, please search existing ones to avoid duplicates.

## Support

- **Email:** [support@heyq.com](mailto:support@heyq.com) — official support for paying customers (billing, account issues, platform bugs)
- **Docs:** [heyq.com/docs](https://heyq.com/docs)

## Security

See [SECURITY.md](./SECURITY.md). Do not report security issues publicly.

## License

[MIT](./LICENSE)

---

© 2026 HeyQ. All rights reserved.
