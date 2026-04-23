# Decision Log

The **decision log** captures the *why* behind product choices. It's what makes HeyQ feel like institutional memory instead of a fancy to-do list.

## Why decisions are a first-class page type

In fast-moving projects, the *what* gets captured (code, features shipped) but the *why* gets lost. Six weeks later, someone — human or AI — asks "why did we do it this way?" and nobody remembers. The HeyQ decision log exists to prevent that.

Every AI tool connected via MCP can read decisions, which means future sessions reason from the same context that produced the current state.

## Decision structure

A good decision entry has four parts:

- **Title** — one line stating what was decided, in the past tense. *"Use Upstash for rate limiting"*, not *"Should we use Upstash for rate limiting?"*.
- **Context** — the problem, constraints, and what prompted the decision.
- **Alternatives considered** — the options that were weighed, with a brief pro/con for each. This is the part that gets lost most often and is the most valuable.
- **Outcome / consequences** — what the decision implies going forward. What becomes easier. What becomes harder. What's now off the table.

Optionally: **decided by** (person or group), **date**, **related missions / pages**.

## When to log a decision

Log a decision when:

- A trade-off was made between non-trivial alternatives.
- Scope shifted (something moved in, out, or later).
- An architectural or process choice was made that will bind future work.
- The user says something like *"from now on we…"* — that's a decision.

Do **not** log routine implementation choices ("used `fetch` instead of `axios`") unless they have downstream implications.

## Creating a decision via MCP

With the authenticated project MCP and write permission:

```
createPage({
  type: "decision",
  title: "Use Upstash for rate limiting",
  body: "## Context\n...\n## Alternatives\n- Redis in-house: pro/con...\n- In-memory: pro/con...\n## Outcome\n..."
})
```

The decision appears on the project's decision log page in chronological order.

## Reading decisions

`getProjectContext()` includes the decision log as part of the full truth. For targeted reads, `listPages()` + `readPage({ path: "decisions" })` (or whatever the project's path is) returns the full list.

## Updating a decision vs. logging a new one

Decisions are (mostly) immutable. If a decision turns out to be wrong or context shifted:

- **Don't silently overwrite the old decision.** That erases institutional memory.
- **Log a new decision** that references and supersedes the old one.

Example: *"Switch from Upstash to in-house Redis — supersedes the 2026-02 decision because our scale now exceeds Upstash's free tier."*

## Related pages

- Brief — [`briefs.md`](./briefs.md)
- Scope — [`scope.md`](./scope.md)
- Missions — [`missions.md`](./missions.md)
