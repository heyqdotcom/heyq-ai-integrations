# Roadmap and Changelog

HeyQ has two adjacent but distinct public-facing pages: the **roadmap** (what's coming) and the **changelog** (what shipped).

## Roadmap

The roadmap shows items planned for near-term release. It's typically grouped into:

- **Now** — actively being built this cycle.
- **Next** — committed for the following cycle.
- **Later** — acknowledged and queued, not yet committed.

Roadmap items can have upvotes from the public (if the project's roadmap is public-facing) and can be linked to internal missions.

### When to use the roadmap

- **Reading:** answer user questions like "what's next?" or "when is X shipping?" from the roadmap.
- **Creating/updating:** the roadmap is a communication surface. Update it when commitments change, not every time an internal mission moves.

### Public vs. private

Each project chooses whether the roadmap is public. If it is, anything written there is visible externally — treat it like marketing copy, not internal notes. If the roadmap is private, it's still more polished than the raw mission board.

## Changelog

The changelog is a permanent, public-facing record of what shipped. Each entry is one release unit (a feature, a batch of fixes, an improvement) with:

- **Title** — user-facing name of what changed.
- **Date** — when it shipped.
- **Body** — what the user should know, in their language. Not the commit message.
- **Type** — feature / improvement / fix (project-configurable).

### When to add a changelog entry

Add one when:

- A user-visible feature ships.
- A notable improvement lands that users might notice.
- A bug got squashed that users were hitting.

Do not add one for:

- Internal refactors users won't notice.
- Documentation-only changes.
- Each individual commit. Group them.

### Changelog vs. mission done

Marking a mission `done` does not automatically create a changelog entry. The two serve different audiences — the mission is internal progress, the changelog is the public story. After shipping a notable mission, consider whether it warrants a changelog entry and ask the user.

## Reading roadmap and changelog

- Public pages are readable without a token (they're on `heyq.com/roadmap/<project>` and `heyq.com/changelog/<project>`).
- Via the authenticated MCP: `readPage({ path: "roadmap" })` and `readPage({ path: "changelog" })` — paths may differ; use `listPages()` to confirm.

## Relationship to other pages

- **Missions** (`missions.md`) — the internal execution layer. Roadmap items reference them, but the two are separate concerns.
- **Brief** (`briefs.md`) — roadmap should reflect what the brief promises. Don't let the roadmap drift from the brief.
- **Decisions** (`decisions.md`) — when roadmap commitments change, log a decision explaining why.
