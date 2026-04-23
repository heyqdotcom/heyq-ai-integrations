# Scope

**Scope** is HeyQ's boundary layer. It's where the project says *what's in, what's out, and what's later* — right now. The brief says what the product is; the scope says what we're building **this cycle**.

## Why scope is a first-class page

In vibe coding, scope drift is the default failure mode. AI tools are eager to help, so they happily expand into adjacent features the user never agreed to. A dedicated scope page gives the agent an explicit reference to check before proposing work.

## Scope structure

A typical HeyQ scope page has three lists:

- **In scope** — committed for this cycle. Missions can be created against these.
- **Out of scope** — explicitly deferred or rejected. Do not propose work here.
- **Later** — acknowledged but parked. Fine to reference as "future" but don't start work.

Each item is one line, referencing either a feature, a capability, or a dimension (e.g. "offline sync", "iOS app", "Spanish locale").

## How the agent uses scope

Before suggesting any piece of work or writing code for a new feature:

1. Call `readPage({ path: "scope" })` (or whatever the project's scope path is — use `listPages()` to confirm).
2. Classify the proposed work against the three lists.
3. If in-scope: proceed.
4. If out-of-scope: do **not** proceed. Surface the conflict and ask the user whether they want to (a) drop the work, (b) explicitly move it in-scope, or (c) log a decision explaining the exception.
5. If later: treat as out-of-scope for now, but mention the user has parked it.
6. If not mentioned at all: ask. Don't guess. The absence of an item is a signal that scope hasn't addressed it.

## Do not silently expand scope

This is the most important rule. If the user says "while we're at it, let's also add X" and X is out-of-scope, don't just do it. Make scope updates explicit — either the scope page changes, or a decision captures the exception.

## Relationship to missions

Missions are scoped work. A mission that doesn't fit an in-scope item is either (a) a brief/scope change, or (b) shouldn't exist.

## Relationship to decisions

When scope shifts, log a decision. "We moved `offline sync` from Later into In scope because…" is exactly the kind of context that gets lost between sessions and is worth capturing.

## Related pages

- Brief — [`briefs.md`](./briefs.md)
- Missions — [`missions.md`](./missions.md)
- Decisions — [`decisions.md`](./decisions.md)
