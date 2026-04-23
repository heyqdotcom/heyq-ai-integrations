---
name: heyq-product-truth
description: >-
  Guides HeyQ product-truth reasoning — when to use briefs vs. missions vs.
  decisions vs. roadmap vs. scope, and how HeyQ's pieces fit together. Use
  when the user mentions HeyQ, Q, product truth, missions, mission boards,
  briefs, decisions, roadmap, scope, or any HeyQ-specific concept, and when
  deciding which HeyQ page type to read or create.
---

HeyQ is the PM tool for the vibe coding era. It captures your **product truth** — vision, scope, decisions, roadmap — in one place that both humans and AI tools can read from. Every HeyQ project has a small set of dedicated page types, each with its own semantics. Using the right one matters: the agent's write tools route into these pages and the agent's reasoning should respect their boundaries.

## Concept routing

Before answering any question about the user's HeyQ project, figure out which page type is relevant and read the matching reference file.

| User is asking about…                                                  | Page type        | Reference                    |
| ---------------------------------------------------------------------- | ---------------- | ---------------------------- |
| What the product is, who it's for, the vision, the problem             | Brief            | <references/briefs.md>       |
| What's in/out/later, boundaries the agent should respect               | Scope            | <references/scope.md>        |
| Work to do — features, tasks, GTM plays, business initiatives          | Mission (on a board) | <references/missions.md> |
| Why a choice was made, trade-offs, alternatives considered             | Decision log     | <references/decisions.md>    |
| What's shipping soon, what's planned, public-facing timeline           | Roadmap          | <references/roadmap.md>      |
| What shipped recently, public changelog                                | Changelog        | <references/roadmap.md>      |

Read the relevant reference *before* writing code, drafting a mission, or synthesizing an answer.

## Key flows

- **Starting new work:** Brief → Scope → Mission. Never jump straight to mission creation without confirming the brief and scope allow it.
- **Capturing a choice:** Decision log. Include what, why, alternatives, consequences.
- **Shipping something:** Mark the mission done, then consider whether a Changelog entry is warranted for public visibility.
- **Answering "what do we know about X?":** Call `getProjectContext()` (authenticated MCP) first; it returns the whole product truth in one document. Only drill into specific pages with `listPages()` / `readPage()` if needed.

## Which MCP server is live

HeyQ exposes two MCP servers. Before promising the user you can read their project, confirm which is installed:

- **Public MCP** (`https://heyq.com/mcp`) — only tools are `getQOverview` and `getQSetupInstructions`. Cannot read project data.
- **Authenticated project MCP** (`https://heyq.com/api/mcp/<ideaId>/mcp` with bearer token) — exposes `getProjectContext`, `listPages`, `readPage`, and (with the right permissions) `createPage`, `updatePage`, `createOperations`, `deletePage`.

If only the public MCP is available and the user wants real data, load the `heyq-onboarding` skill to walk them through installing the authenticated server.

## Never drift from product truth

HeyQ's whole point is that AI sessions stop re-inventing context. When in doubt, re-read the brief and scope before proposing work. If a new idea conflicts with scope, surface the conflict — don't quietly expand scope on the user's behalf.
