# Providers

This directory holds per-client plugin assets. Each subfolder maps to one AI client and bundles everything that client needs to install the HeyQ integration.

## Layout

```
providers/
├── cursor/plugin/
│   ├── .cursor-plugin/plugin.json     Per-client plugin metadata
│   ├── mcp.json                        MCP server config (public HeyQ MCP)
│   ├── logo.svg                        Plugin icon
│   └── skills/                         Agent skills bundled with the plugin
│       └── <skill-name>/
│           ├── SKILL.md                Lightweight routing / trigger doc
│           └── references/*.md         Deep content loaded on demand
├── claude/plugin/
│   ├── .claude-plugin/plugin.json
│   ├── .mcp.json                       Dot-prefixed (Claude convention)
│   ├── skills/                         Same content as cursor (manually kept in sync)
│   └── commands/<command>.md           Claude-only slash commands
└── kiro/
    └── get-started-heyq.md             Single-file Kiro "power" document
```

The top-level marketplace manifests (`.cursor-plugin/marketplace.json`, `.claude-plugin/marketplace.json`) point at the folders under `providers/*/plugin/` via their `source` property.

## Skill authoring conventions

### SKILL.md frontmatter

Every `SKILL.md` must have YAML frontmatter with:

- `name` — kebab-case, must match the enclosing folder name
- `description` — one paragraph describing *when* the client should load this skill. Be specific about triggers ("use when the user is building a new feature", "use when the user asks about decisions") — this is what the agent reads to decide whether to pull the skill in.

```markdown
---
name: heyq-product-truth
description: >-
  Guides HeyQ product-truth reasoning — when to create missions vs. briefs vs.
  decisions, how scope boundaries work, and how HeyQ's pieces fit together.
  Use when the user mentions HeyQ, product truth, missions, briefs, decisions,
  roadmap, or scope.
---
```

### Keep SKILL.md small

Copy the Stripe pattern: the top-level `SKILL.md` is a routing table. Deep content lives under `references/` and is loaded only when needed. Rule of thumb: if your `SKILL.md` is > 60 lines, consider splitting.

### References are loaded on demand

Link into references like plain markdown: `<references/missions.md>`. The agent only loads them when the task warrants it.

### Cursor and Claude skills are duplicated

The Cursor and Claude plugins each have their own `skills/` folder with the same content. We keep them in sync manually for now. When either set drifts, copy the canonical content across both folders in the same PR.

_(Stripe automates this with a GitHub Action. We may do the same later once the skill content stabilises and originates from a single source in the main HeyQ app.)_

## Claude slash commands

Claude Code supports custom slash commands as markdown files under `commands/`. Frontmatter:

- `description` — shown in the Claude Code UI
- `argument-hint` — placeholder hint for the command's argument

The body is the prompt template that gets expanded when the user invokes the command. Reference arguments with the `[placeholder]` shown in `argument-hint`.

See `claude/plugin/commands/*.md` for examples.

## Kiro

Kiro doesn't use a plugin folder structure — instead, each integration is a single markdown "power" document with frontmatter. See [`kiro/get-started-heyq.md`](./kiro/get-started-heyq.md).

### Why no `.kiro/steering/` files?

Kiro also supports workspace-level [steering files](https://kiro.dev/docs/steering/) (markdown in `.kiro/steering/` with `always|fileMatch|manual` inclusion modes). We intentionally don't ship Kiro-specific steering files here because:

1. **Kiro reads `AGENTS.md`** natively as a standard project context file. The cross-vendor [`templates/AGENTS.md`](../templates/AGENTS.md) covers Kiro users along with Cursor, Codex, Copilot, Amp, Windsurf, Zed, and others — one file, many tools.
2. **Lower maintenance.** Steering files are tool-specific; `AGENTS.md` is a standard. Shipping both would double the sync burden for no added benefit to Kiro users.
3. **The Kiro "power" format already serves the marketplace install path.** Users who install the HeyQ power get the full setup document inline.

If a future Kiro-only need emerges (e.g. `fileMatch` steering rules that don't translate to `AGENTS.md`), add a `kiro/steering/` subfolder here and document it. Until then, `AGENTS.md` is the recommended path for Kiro users who aren't using the power.

## Adding a new provider

1. Create `providers/<client>/` with whatever structure that client expects.
2. If the client uses a marketplace, add a top-level manifest at the repo root (e.g. `.<client>-plugin/marketplace.json`) that points at `./providers/<client>/plugin/`.
3. If the client uses a single-file manifest, add it at the repo root (see `gemini-extension.json` as an example).
4. Update the main [`README.md`](../README.md) "Install" section with the new client.
