# AGENTS.md — HeyQ

> Drop this file at the root of your project so any AI coding agent (Cursor, Codex, Copilot, Amp, Kiro, Windsurf, Zed, …) starts a session already knowing how to work with HeyQ.
>
> This file is maintained by HeyQ at <https://github.com/heyqdotcom/heyq-ai-integrations>. Paste it into your repo as-is or lightly customize the "Project specifics" section at the bottom.

## About HeyQ

HeyQ is the PM tool for the vibe coding era. It captures **product truth** — brief, scope, decisions, missions, roadmap — in one place that both humans and AI tools can read from. Every AI session should start by reading the brief, not by asking the user to re-explain the product.

The agent accesses HeyQ through **MCP** (Model Context Protocol). There are two HeyQ MCP servers, and the agent must know which one is live before promising to read project data.

## Two MCP servers

| Server | URL | Auth | Can read project data? |
| --- | --- | --- | --- |
| **Public onboarding MCP** | `https://heyq.com/mcp` | none | No — only `getQOverview`, `getQSetupInstructions` |
| **Project MCP** | `https://heyq.com/api/mcp/<ideaId>/mcp` | `Bearer <ctx_…>` | Yes — brief, pages, missions, decisions, roadmap |

If only the public MCP is installed and the user wants real data, walk them through generating a project token at **Project Settings → Integrations → + New Token** in the HeyQ app, then adding a second MCP entry alongside the public one.

## The HeyQ page types

Before answering any question about a HeyQ project, figure out which page type is relevant.

| The user is asking about… | Page type | Semantics |
| --- | --- | --- |
| What the product is, vision, problem, audience | **Brief** | The foundational document. Everything else flows from here. |
| What's in / out / later | **Scope** | Explicit boundaries. The agent must respect these. |
| Features, tasks, GTM plays, concrete work | **Mission** (on a board) | Has a title, acceptance criteria, lives on one mission board. |
| Why a choice was made, alternatives considered | **Decision** | Append-only log. Captures institutional memory. |
| What's shipping soon, public-facing timeline | **Roadmap** | User-visible plan. |
| What shipped recently | **Changelog** | User-facing copy, not commit messages. |

## Rule 1: Ground every session in the brief

The very first thing on any non-trivial task is to read the brief and scope. On the authenticated MCP:

```
getProjectContext()
```

This returns the whole product truth in one call. Cheap, canonical, always do it first. Do not write code, draft missions, or answer strategy questions before this.

If the brief doesn't speak to the work being proposed, that's the first signal — the brief may need updating. Flag it; don't plow ahead.

## Rule 2: Respect scope

The brief includes explicit scope lines. Classify every proposed piece of work:

- **In scope** → continue.
- **Out of scope** → stop. Ask the user whether to drop it, move it in-scope (scope update + decision), or make an explicit exception (decision only).
- **Later** → confirm whether to promote it to in-scope now.
- **Not mentioned at all** → ask. Don't assume.

**Never silently expand scope.** Scope drift is the failure mode HeyQ exists to prevent.

## Rule 3: Missions belong to mission boards

If the work is concrete, create a mission on the appropriate board (Development, GTM, Business, or a custom board):

```
createPage({
  type: "mission",
  board: "development",
  title: "Active-voice title of the work",
  body: "## Problem\n...\n## Plan\n...\n## Acceptance\n..."
})
```

HeyQ assigns the mission number. Don't create orphan missions. Don't create duplicates — search with `listPages()` first. Don't create missions the user didn't ask for; offer, get a nod.

Missions can be grouped into **operations** via `createOperations()` when multiple missions ship together.

## Rule 4: Log decisions as they happen

Any non-trivial choice during the work lands in the decision log. Watch for trigger phrases in the conversation: *"let's go with…"*, *"we decided to…"*, *"from now on we'll…"*. When the user says one, offer to log a decision.

Template:

```
## Context
[Why this choice needed to be made]

## Alternatives considered
- Option A — pros / cons
- Option B — pros / cons

## Outcome
[What was chosen, and the consequences — what becomes easier, what becomes harder, what's now off the table]
```

Create it with:

```
createPage({
  type: "decision",
  title: "Past-tense statement of the decision",
  body: "..."
})
```

The user decides; the agent captures. Do not editorialize.

## Rule 5: Ship, then write a changelog entry (when warranted)

When the mission is done:

- `updatePage({ status: "done" })`
- If users would notice the change → add a changelog entry (user-facing copy).
- If internal (refactor, docs, infra) → skip the changelog.

## Available MCP tools (authenticated server)

- `getProjectContext()` — one-shot: brief, scope, active pages. Always call first.
- `listPages()` — enumerate pages by type/board.
- `readPage({ path })` — fetch a specific page.
- `createPage({ type, title, body, board? })` — requires write permission.
- `updatePage({ path, … })` — requires write permission.
- `createOperations({ missionPaths })` — group missions. Requires write permission.
- `deletePage({ path })` — requires delete permission.

If a tool isn't available, the token doesn't have that permission. Don't retry with different syntax — tell the user and ask whether to regenerate the token.

## Don'ts

- **Don't write code before reading brief + scope.** Every session, every time.
- **Don't silently create missions.** Offer, get confirmation, then create.
- **Don't update the brief from a stray comment.** Brief changes are a separate, deliberate act.
- **Don't treat Q-synthesized answers as decisions.** Q (HeyQ's in-app AI) summarizes; only the user decides.
- **Don't commit tokens.** HeyQ tokens start with `ctx_`. They belong in the AI tool's MCP config, never in source.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Agent can't see project data | Only public MCP installed | Generate a project token and add the authenticated MCP entry |
| 401 Unauthorized on authenticated MCP | Token expired / revoked / malformed | Regenerate in Project Settings → Integrations |
| Tools don't appear after install | MCP tool list cached | Fully restart the AI tool |
| Rate limited on public MCP | 60 req/min per IP | Back off; prefer authenticated MCP for high-frequency calls |

## Resources

- HeyQ: <https://heyq.com>
- Docs: <https://heyq.com/docs>
- MCP server guide: <https://heyq.com/docs/integrations/external-general/mcp-server>
- This integration repo: <https://github.com/heyqdotcom/heyq-ai-integrations>

---

## Project specifics

> *Edit this section with anything specific to this repository. Leave the sections above untouched so updates from upstream can be merged cleanly.*

- **HeyQ project ID (`ideaId`):** `<paste yours here, or delete this line>`
- **Primary mission board:** `<e.g. development>`
- **Token permissions in use:** `<e.g. read-only | read + create missions + create decisions>`
- **Anything else an agent should know about this codebase:**
