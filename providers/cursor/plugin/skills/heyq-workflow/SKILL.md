---
name: heyq-workflow
description: >-
  The canonical HeyQ workflow for shipping a piece of work: brief → scope →
  mission → decision → changelog. Use when the user is starting new work,
  planning a feature, deciding how to implement something, or wondering what
  to capture in HeyQ and when. Also use when proposing an end-to-end plan
  for work that should flow through HeyQ.
---

HeyQ's workflow is deliberately simple and deliberately ordered. Skipping a step is how product truth drifts. Follow this order whenever the user is shipping something non-trivial.

## The five-step flow

### 1. Ground in the brief

Read the brief first. *Every* time. Either `getProjectContext()` (cheap, one call, returns everything) or `readPage({ path: "brief" })` if you only need that page.

If the brief doesn't speak to the work being proposed, that's your first signal — the brief may need updating. Flag it; don't plow ahead.

### 2. Check scope

Read the scope page. Classify the proposed work as **in scope**, **out of scope**, or **later**.

- **In scope** → continue to step 3.
- **Out of scope** → stop. Ask the user whether to (a) drop it, (b) move it in-scope (scope update + decision), or (c) make an explicit exception (decision only).
- **Later** → confirm with the user whether they want to promote it to in-scope now.
- **Not mentioned at all** → ask. Don't assume.

Never silently expand scope on the user's behalf.

### 3. Create the mission

If the work is concrete (has a title, acceptance criteria), create a mission on the appropriate board.

```
createPage({
  type: "mission",
  board: "development",  // or "gtm" / "business" / custom
  title: "Active-voice title of the work",
  body: "## Problem\n...\n## Plan\n...\n## Acceptance\n..."
})
```

HeyQ assigns the mission number. If the work spans multiple missions that ship together, wrap them in an operation via `createOperations()`.

Do not create a mission if:

- The work is too vague — sharpen it first.
- An equivalent mission already exists — search with `listPages()` first.

### 4. Log decisions as they happen

Any non-trivial choice during the work should land in the decision log. The most valuable decisions are the ones with real alternatives weighed against each other.

Template:

```
## Context
[Why this choice needed to be made]

## Alternatives considered
- Option A — pros / cons
- Option B — pros / cons
- Option C — pros / cons

## Outcome
[What was chosen and the consequences — what becomes easier, what becomes harder, what's now off the table]
```

Create it with:

```
createPage({
  type: "decision",
  title: "Past-tense statement of the decision",
  body: "..."
})
```

Good trigger phrases to watch for in the conversation: *"let's go with…"*, *"we decided to…"*, *"from now on we'll…"*. When the user says one of these, offer to log a decision.

### 5. Ship, then write a changelog entry (when warranted)

When the mission is done:

- Update the mission: `updatePage({ status: "done" })`.
- Decide whether users would notice the change. If yes → add a changelog entry. If no (internal refactor, docs-only, etc.) → skip it.

A changelog entry is user-facing copy, not a commit message. Write for the user, not for the repo.

## What not to do

- **Don't write code before reading the brief + scope.** Every session.
- **Don't silently create missions the user didn't ask for.** Offer them, get a nod.
- **Don't treat the agent as the author of decisions.** The user decides; the agent captures.
- **Don't update the brief mid-conversation based on a stray comment.** Brief changes are a separate, deliberate act.

## When you only have the public MCP

None of the write steps (3, 4, 5) are available on the public MCP — it only exposes `getQOverview` and `getQSetupInstructions`. If the user is trying to follow this workflow, they need to install the authenticated project MCP. Load the `heyq-onboarding` skill to walk them through it.

## Relationship to other HeyQ concepts

- Brief, scope, missions, decisions, roadmap, changelog — each has its own reference in the `heyq-product-truth` skill.
- When in doubt about *which* page type something should go in, load `heyq-product-truth/SKILL.md` and use its routing table.
