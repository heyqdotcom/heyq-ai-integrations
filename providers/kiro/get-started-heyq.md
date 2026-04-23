---
name: "heyq"
displayName: "HeyQ Product Truth"
description: "Connect your AI tools to HeyQ — the PM tool for the vibe coding era. Access your product brief, scope, decisions, missions, and roadmap via MCP."
keywords:
  [
    "heyq",
    "product-management",
    "product-truth",
    "mcp",
    "missions",
    "decisions",
    "brief",
    "roadmap",
    "vibe-coding"
  ]
author: "HeyQ"
---

# HeyQ Power

## Overview

HeyQ captures your product truth — vision, scope, decisions, roadmap — in one place that both humans and AI tools can read from. Every AI session starts informed instead of cold.

This power connects Kiro to HeyQ's MCP server so the agent can read (and, with the right token, write) your project's brief, mission board, decision log, and roadmap.

**Key capabilities:**

- **Product Brief** — structured vision, problem, audience, solution, for every project
- **Scope Boundaries** — what's in, what's out, what's later; AI respects the lines
- **Decision Log** — the *why* behind choices, persisted across sessions
- **Mission Boards** — work organized by area (Development, GTM, Business) downstream of product truth
- **Roadmap** — public and private views, with changelog support
- **Q** — your AI product partner, available inside HeyQ with full workspace context

**Authentication:** The public MCP server requires no credentials. The per-project MCP server requires a HeyQ account and a project-scoped bearer token (generated inside the HeyQ app). Never commit tokens.

## Available MCP Servers

### heyq (public onboarding)

**Connection:** HTTPS streamable MCP endpoint at `https://heyq.com/mcp`
**Authorization:** None
**Use it for:** First-time discovery, reading the HeyQ overview, getting setup instructions. Cannot access any user workspace data.

### heyq (per-project, authenticated)

**Connection:** HTTPS streamable MCP endpoint at `https://heyq.com/api/mcp/<ideaId>/mcp`
**Authorization:** `Bearer <ctx_...>` token, generated per project in HeyQ → Project Settings → Integrations
**Use it for:** Real work. Reads and (with the right permissions) writes brief, pages, missions, decisions, and roadmap.

## Best Practices

### Start with product truth, not tasks

In HeyQ, everything flows downstream of the brief. Before spinning up a mission or a decision, confirm what the brief says — use `getProjectContext()` (authenticated MCP) to pull the current state in one call.

### Respect scope boundaries

HeyQ's brief includes explicit scope lines: in-scope, out-of-scope, later. When proposing work, check the scope first. Do not quietly drift across the boundary — surface the conflict and let the user decide.

### Log decisions with enough context for future-you

A good decision entry captures: *what* was decided, *why* (alternatives considered), *consequences*, and *who decided*. Decisions persist across sessions; treat them like institutional memory.

### Missions sit on mission boards, not floating around

Every mission belongs to one mission board (Development, GTM, Business, or a custom board). Missions can be grouped into *operations* when multiple missions share a theme. Don't create orphan missions.

### Use Q for synthesis, not just retrieval

Q (the in-app AI partner) knows the full project. For "what should I work on next?" or "what do we actually know about X?", Q is stronger than pulling raw pages out and asking the agent to synthesize.

### Public onboarding MCP ≠ project MCP

If only the public MCP is installed, the agent cannot read project data — at most two static tools (`getQOverview`, `getQSetupInstructions`) are available. Always check which servers are live before promising the user you can read their work.

## Common Workflows

### Workflow 1: First time connecting an AI tool

```
1. Agent asks: "How do I connect you to HeyQ?"
2. Call getQSetupInstructions() (public MCP)
3. User signs up at https://heyq.com and opens a project
4. User generates a token: Project Settings → Integrations → + New Token
5. User adds the authenticated MCP entry to the AI tool's MCP config
6. Restart the AI tool; the agent should now see listPages / readPage / getProjectContext
```

### Workflow 2: Reading the current project state

```
1. Call getProjectContext() (authenticated MCP) — returns the brief, scope, and active pages
2. If a specific page is needed, call listPages() then readPage(path)
3. For mission board items, readPage() returns both metadata and body
```

### Workflow 3: Logging a decision from the current conversation

```
1. Summarize: what, why (alternatives), consequences, who
2. Call createPage() with the decision template (authenticated MCP, requires write permission)
3. The decision will appear in the project's decision log page
```

### Workflow 4: Starting a new mission

```
1. Confirm the mission fits the brief's in-scope list
2. Call createPage() with type=mission, board=<target-board>
3. HeyQ assigns the mission number automatically
4. Optionally createOperations() to group related missions
```

## Configuration

**MCP Configuration — public onboarding server:**

```json
{
  "mcpServers": {
    "heyq": {
      "httpUrl": "https://heyq.com/mcp"
    }
  }
}
```

**MCP Configuration — authenticated project server (recommended for real work):**

```json
{
  "mcpServers": {
    "heyq-<project-name>": {
      "httpUrl": "https://heyq.com/api/mcp/<ideaId>/mcp",
      "headers": {
        "Authorization": "Bearer ctx_..."
      }
    }
  }
}
```

Keep both installed. The public server is harmless and provides an onboarding fallback if the token ever expires.

## Troubleshooting

### Agent says "I can't access your HeyQ data"

**Cause:** Only the public MCP is installed; the authenticated per-project MCP isn't.
**Solution:** Call `getQSetupInstructions()` and follow the steps to generate a token and add the second MCP entry.

### 401 Unauthorized on the authenticated MCP

**Cause:** Token expired, revoked, or malformed.
**Solution:** Open the project in HeyQ → Integrations → regenerate the token. Paste the new token into the AI tool's MCP config. Tokens start with `ctx_`.

### Tools don't appear after install

**Cause:** The AI tool caches the MCP tool list at startup.
**Solution:** Fully restart the AI tool. If that fails, check the tool's MCP log for connection errors.

### Rate limited

**Cause:** HeyQ rate-limits public MCP endpoints at 60 requests / minute per IP.
**Solution:** Back off. Authenticated MCP has higher per-user limits; prefer it for high-frequency workflows.

## Alternative: AGENTS.md

If you'd rather not install this power, Kiro also reads a standard `AGENTS.md` at your project root. The HeyQ integrations repo ships a ready-to-use template that covers the same product-truth conventions (brief-first, scope rules, decision-log template, mission creation guardrails) in a tool-agnostic format — useful if you use Kiro alongside Cursor, Codex, or Copilot on the same project.

Grab it from [`templates/AGENTS.md`](https://github.com/heyqdotcom/heyq-ai-integrations/blob/main/templates/AGENTS.md) and drop it at the root of your repo. You can keep this power installed at the same time — the two complement each other (power = installation walkthrough; `AGENTS.md` = ongoing session behavior).

## Resources

- [HeyQ](https://heyq.com) — sign up and open your workspace
- [Docs](https://heyq.com/docs) — full documentation
- [MCP Server Docs](https://heyq.com/docs/integrations/external-general/mcp-server) — authentication, tools, setup walkthroughs
- [GitHub: heyq-ai-integrations](https://github.com/heyqdotcom/heyq-ai-integrations) — issues and contributions
- [AGENTS.md template](https://github.com/heyqdotcom/heyq-ai-integrations/blob/main/templates/AGENTS.md) — drop-in cross-vendor agent guidance

---

**License:** MIT
