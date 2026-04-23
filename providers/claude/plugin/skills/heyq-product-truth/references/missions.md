# Missions and Mission Boards

**Missions** are units of work in HeyQ. **Mission boards** are the containers that hold them. Together they replace the generic task list / kanban pattern with something that stays tied to product truth.

## Mission boards

A HeyQ project has one or more mission boards, each representing an area of work:

- **Development** — engineering work
- **GTM** — go-to-market, marketing, launches
- **Business** — ops, legal, finance, hiring
- Custom boards — any theme the user wants (e.g. "Research", "Design System")

Missions on a board are downstream of the brief + scope. If a mission doesn't fit scope, it shouldn't be on the board.

## Mission structure

Every mission has:

- **Number** — auto-assigned by HeyQ (e.g. `DEV-0142`). Stable, referenceable across sessions.
- **Title** — short, active voice ("Add OAuth to MCP server", not "OAuth").
- **Body** — markdown. Problem, plan, acceptance criteria, links. No fixed template; keep it proportional to the mission.
- **Board** — which board it belongs to.
- **Status** — typically `backlog`, `in-progress`, `done` (exact statuses are project-configurable).
- **Priority** — `must`, `should`, or `nice-to-have` (naming may vary).

Some missions belong to an **operation** — a grouping used when multiple missions share a theme or need to ship together.

## When to create a mission

Create a mission when:

- The work is concrete enough to have a title and acceptance criteria.
- It fits an **in-scope** item (see [`scope.md`](./scope.md)).
- It's bigger than a one-line fix but smaller than a multi-month initiative. For bigger things, use an operation.

Do **not** create a mission when:

- Scope doesn't cover it. Update scope first (with the user's explicit OK).
- It's vague ("improve performance"). Narrow it first.
- It duplicates an existing mission — search first.

## Creating a mission via MCP

With the authenticated project MCP and a token that has write permission:

```
createPage({
  type: "mission",
  board: "development",
  title: "Add rate limiting to /api/chat",
  body: "## Problem\n...\n## Plan\n...\n## Acceptance\n..."
})
```

HeyQ assigns the mission number automatically. The response includes the assigned number and the URL.

## Reading missions

- `listPages()` returns mission metadata (number, title, status, board) alongside other pages.
- `readPage({ path: "missions/DEV-0142" })` returns the full body plus metadata.

Exact paths vary — check `listPages()` first if unsure of the shape.

## Operations

Operations group missions that belong together. Create one with `createOperations()` when proposing a multi-mission initiative (e.g. "Launch v2" containing five missions across Dev, GTM, and Business boards).

Operations are optional. For isolated missions, skip them.

## Updating missions

Use `updatePage()` to edit the body or status. Prefer targeted patches over wholesale rewrites — missions often have comments, links, and attachments that get disrupted by a full overwrite.

## Related pages

- Brief — [`briefs.md`](./briefs.md)
- Scope — [`scope.md`](./scope.md)
- Decisions — [`decisions.md`](./decisions.md)
- Roadmap & Changelog — [`roadmap.md`](./roadmap.md)
