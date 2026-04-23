---
description: Draft a new HeyQ mission from the current conversation context
argument-hint: [board]
---

# Draft a HeyQ Mission

Draft a new HeyQ mission based on the current conversation. If a board argument is provided (e.g. `development`, `gtm`, `business`), target that board; otherwise infer the most likely board from context and state your guess.

## Steps

1. **Ground in the brief and scope.** If the HeyQ authenticated MCP is available, call `getProjectContext()` first. Summarize the brief's one-liner and confirm the scope position of the proposed mission:
   - In scope → proceed.
   - Out of scope / later → stop and ask the user whether to promote it, log an exception decision, or drop it. Do not quietly create the mission.
   - Not mentioned → ask.

2. **Search for duplicates.** Call `listPages()` filtered to the target board and scan titles. If a similar mission exists, surface it instead of creating a new one.

3. **Draft the mission body in markdown.** Use this structure:

   ```
   ## Problem
   [What's broken, missing, or worth building — 1–3 sentences]

   ## Plan
   [Bullet list of the main steps]

   ## Acceptance
   [Bullet list of what "done" looks like from the user's point of view]

   ## Links / Context
   [Any files, missions, or external references worth preserving]
   ```

4. **Propose, don't create.** Show the user the drafted title + body and the target board. Ask: "Ready to create this mission in HeyQ?"

5. **On confirmation, call `createPage`:**

   ```
   createPage({
     type: "mission",
     board: "<board>",
     title: "<active-voice title>",
     body: "<markdown body from step 3>"
   })
   ```

   HeyQ assigns the mission number automatically. Include the assigned number and URL in your reply.

## If only the public HeyQ MCP is installed

`createPage` won't be available. Instead:

- Produce the drafted mission in a code block.
- Tell the user it's ready to paste into HeyQ manually.
- Offer to walk them through installing the authenticated per-project MCP (see the `heyq-onboarding` skill).

## Guardrails

- Do not create missions that silently expand scope.
- Do not invent acceptance criteria. If the user hasn't given you enough to write useful ones, ask.
- Keep titles short and in active voice (e.g. "Add OAuth to MCP server" — not "OAuth" or "We should add OAuth to the MCP server").
