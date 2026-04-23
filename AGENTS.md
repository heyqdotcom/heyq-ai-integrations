# AGENTS.md — contributor guide for `heyq-ai-integrations`

This file is for AI coding agents (Codex, Cursor, Copilot, Amp, Kiro, Windsurf, Zed, …) working *on* this repository. If you're a HeyQ **user** looking for the template to drop into your own project, see [`templates/AGENTS.md`](./templates/AGENTS.md) instead.

## What this repo is

`heyq-ai-integrations` is HeyQ's public distribution channel for AI-client plugins. It's a **content repo**, not a codebase:

- Markdown files (skills, commands, docs, README)
- JSON manifests (marketplace descriptors, plugin metadata, MCP configs)
- SVG logos

There is **no build step, no test suite, no dependency graph**. Do not introduce any of those without an explicit discussion in an issue first.

## Rules of the road

### 1. Cursor and Claude skills are duplicated — keep them in sync

Skills live in:

- `providers/cursor/plugin/skills/<name>/`
- `providers/claude/plugin/skills/<name>/`

The same content must appear in both. If a PR touches one skill folder, it must touch the other. When Cursor and Claude diverge in a subtle way (e.g. slash-command references), note the difference explicitly in the file.

Rationale: a future GitHub Action may automate this (see Stripe's `ai-main-stripe` for the pattern) but for now it's manual.

### 2. `templates/AGENTS.md` is user-facing — treat it as public API

`templates/AGENTS.md` is shipped *to HeyQ users* to drop into their own projects. It must:

- Stay under ~6 KB (Codex loads up to 32 KiB total across all AGENTS.md chains; we should leave room)
- Use no tool-specific syntax (no `#[[file:…]]`, no Cursor rule frontmatter, no Claude `commands/*` references)
- Mirror the canonical content of the `heyq-product-truth`, `heyq-workflow`, and `heyq-onboarding` skills in compressed form

If you edit `templates/AGENTS.md`, consider whether the source skills also need updating (and vice versa).

### 3. Marketplace manifests must point at existing folders

- `.cursor-plugin/marketplace.json` → must reference folders that exist under `providers/cursor/plugin/`
- `.claude-plugin/marketplace.json` → same for `providers/claude/plugin/`
- `gemini-extension.json` → standalone, lives at repo root

Before merging any PR that moves or renames a provider folder, search for its path in the marketplace manifests and update both sides.

### 4. JSON must parse

Every `*.json` file in this repo must be valid JSON (no comments, no trailing commas). Run a mental parser or use `jq empty <file>` before committing.

### 5. URLs must be real

Do not invent links. Canonical URLs:

- Website: `https://heyq.com`
- Docs: `https://heyq.com/docs`
- MCP server docs: `https://heyq.com/docs/integrations/external-general/mcp-server`
- Public MCP: `https://heyq.com/mcp`
- Authenticated project MCP: `https://heyq.com/api/mcp/<ideaId>/mcp`
- This repo: `https://github.com/heyqdotcom/heyq-ai-integrations`
- Support: `support@heyq.com`

If you need a URL that isn't in this list, stop and ask.

### 6. Two MCP servers — respect the split

HeyQ has two MCP servers. Any documentation you write must preserve the distinction:

- **Public MCP** (`https://heyq.com/mcp`) — unauthenticated, informational only (`getQOverview`, `getQSetupInstructions`). Cannot access project data.
- **Authenticated project MCP** — bearer-token scoped to a single HeyQ project. Exposes real tools.

Never describe the public MCP as if it could read project data. Never describe the authenticated MCP as free of setup.

### 7. Skill frontmatter rules

Every `SKILL.md` must have YAML frontmatter with:

- `name` — kebab-case, must match the folder name
- `description` — specifies *when* the client should load this skill, with concrete trigger phrases

Keep `SKILL.md` files under ~60 lines. Deep content goes in `references/*.md` and loads on demand.

### 8. Licensing

Everything in this repo is MIT. New files must be compatible. Logos and brand assets are HeyQ's — don't relicense them, don't modify them to imply endorsement of third parties.

## What to do when adding a new provider

1. Create `providers/<client>/` with whatever shape that client expects.
2. If the client has a marketplace, add a manifest at the repo root (e.g. `.<client>-plugin/marketplace.json`).
3. If the client has a single-file manifest, add it at the repo root (like `gemini-extension.json`).
4. Update `README.md` → Install section.
5. Update `providers/README.md` → Layout section.
6. If the client reads `AGENTS.md`, no extra work is needed — the template already covers them.

## What to do when adding a new skill

1. Add the skill to **both** `providers/cursor/plugin/skills/<name>/` and `providers/claude/plugin/skills/<name>/`.
2. Update `README.md` → "Available agent skills" table.
3. Consider whether the skill's content should also land in `templates/AGENTS.md` for cross-vendor reach.

## Out of scope for this repo

Do not add here:

- Actual MCP server code — lives in the main HeyQ application.
- Authentication or token-management code — the HeyQ app handles that.
- Tests, CI configs, or automation — keep the surface area small.
- New HeyQ product features or marketing copy — those live at `heyq.com`.

## Questions to ask before committing

- Did I update both Cursor and Claude skill folders?
- Do all marketplace `source` paths resolve to existing directories?
- Does every JSON file parse?
- Are all URLs real?
- Is `templates/AGENTS.md` still in sync with the canonical skills?
