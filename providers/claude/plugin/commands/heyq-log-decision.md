---
description: Log a decision into the HeyQ decision log with context, alternatives, and consequences
argument-hint: [title]
---

# Log a HeyQ Decision

Capture a decision made in the current conversation (or an earlier one the user recalls) into the HeyQ decision log. If a title argument is provided, use it as the starting point.

Decisions are institutional memory. The goal is that a future AI session — or a new team member — can read this entry six months from now and understand not just *what* was decided but *why*, *against what alternatives*, and *with what consequences*.

## Steps

1. **Extract the decision from context.** From the conversation so far, identify:

   - **What** was decided (state it in the past tense — "we chose X", not "should we choose X?").
   - **Why it had to be decided** (the triggering constraint or problem).
   - **Alternatives considered** — at least the top 2–3 options, with brief pros/cons. This is the part that is most often lost and most valuable to capture.
   - **Consequences** — what becomes easier, what becomes harder, what's now off the table.
   - **Who decided** — the user, optionally with others involved.

2. **Draft the decision body.** Use this structure:

   ```
   ## Context
   [Why this choice needed to be made — 2–4 sentences]

   ## Alternatives considered
   - **Option A** — pros / cons
   - **Option B** — pros / cons
   - **Option C** — pros / cons

   ## Outcome
   [What was chosen and the consequences — what becomes easier, what becomes harder, what's now off the table]

   ## Decided by
   [User, optionally plus others]
   ```

3. **Propose the draft to the user.** Show the title and full body. Ask: "Log this to HeyQ?"

4. **On confirmation, create the decision via the authenticated HeyQ MCP:**

   ```
   createPage({
     type: "decision",
     title: "<past-tense title>",
     body: "<markdown body from step 2>"
   })
   ```

   Include the resulting page URL in your reply.

5. **Related items.** If this decision supersedes a prior decision (the user is reversing course), reference the earlier one in the body. Do not silently overwrite the old entry — decisions are (mostly) immutable.

## If only the public HeyQ MCP is installed

`createPage` won't be available. Instead:

- Produce the drafted decision in a code block.
- Tell the user to paste it into HeyQ manually, or offer to walk them through installing the authenticated per-project MCP (see the `heyq-onboarding` skill).

## Guardrails

- Do not log routine implementation choices ("used `fetch` instead of `axios`"). Log only decisions with non-trivial alternatives or binding downstream implications.
- Do not invent alternatives the user didn't actually weigh. If only one option was considered, say so — capturing that *itself* is useful.
- Keep the title specific and past-tense.
