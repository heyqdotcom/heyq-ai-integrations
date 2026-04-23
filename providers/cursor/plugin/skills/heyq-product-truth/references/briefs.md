# Briefs

The **brief** is the top-of-truth page for every HeyQ project. Everything else — scope, missions, decisions, roadmap — is downstream of the brief.

## What a brief contains

A HeyQ brief is structured, not a blank doc. The canonical sections are:

- **Vision / one-liner** — what this product is, in one sentence a stranger could understand.
- **Problem** — the concrete pain the product solves and for whom.
- **Audience** — who specifically uses this, what they do today, why that's bad.
- **Solution** — the shape of the solution at a high level. Not implementation detail.
- **Why now** — what's changed in the world that makes this the right product at the right time.
- **Anti-goals** — things the product explicitly is *not* trying to do.

Briefs can be extended with custom sections per project (market, competition, monetization, etc.) but these six are the common core.

## How the agent should read briefs

Treat the brief as authoritative. If the user asks a question about their product (*"who are we building for?"*, *"what's the core problem?"*), answer from the brief, not from your own guess.

If the brief is ambiguous or missing a section, say so — and offer to help the user fill it in. Do not invent content.

## How the agent should update briefs

Updating the brief is a high-stakes edit — many downstream pages depend on it. When proposing changes:

1. Call `readPage({ path: "brief" })` (or the project's equivalent path — check `listPages()` first) to get the current state.
2. Propose the diff in natural language before writing.
3. Only call `updatePage()` after the user explicitly confirms.

Never rewrite the entire brief on the back of a single conversational hint. Prefer small, targeted updates.

## Relationship to scope

The brief says *what* the product is. The scope says *what's in/out/later right now*. A brief can stay stable for months while the scope shifts every sprint. If the user asks "is X in scope?", the answer lives in the scope page, not the brief.

## Relationship to missions

Missions are downstream of the brief. A mission that contradicts the brief either (a) needs the brief updated first, or (b) is out of scope and should not be created. Surface this tension instead of quietly creating the mission.

## Where it lives

- In the HeyQ app: top of the file tree, usually named after the project.
- Via MCP (authenticated): `readPage({ path: "brief" })` — exact path varies per project; use `listPages()` if unsure.

## Related pages

- Scope — [`scope.md`](./scope.md)
- Missions — [`missions.md`](./missions.md)
- Decisions — [`decisions.md`](./decisions.md)
