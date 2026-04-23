---
description: Summarize the current HeyQ project's brief and scope
argument-hint: [section]
---

# Pull HeyQ Brief

Read the active HeyQ project's brief and scope and present a concise summary. If a section argument is provided (e.g. `vision`, `audience`, `solution`, `scope`, `anti-goals`), focus on that section.

## Steps

1. **Pull the full project context** via the authenticated HeyQ MCP:

   ```
   getProjectContext()
   ```

   This returns the brief, scope, and top-level pages in one call.

2. **Summarize, don't dump.** The raw brief can be long. Produce a short, skimmable version:

   - **One-liner:** the product's vision in one sentence.
   - **Problem & audience:** who hurts, and why.
   - **Solution (shape):** high-level approach — no implementation detail.
   - **In scope right now:** bullet list from the scope page.
   - **Out of scope / later:** bullet list, so the user can see the boundaries.
   - **Anti-goals:** if present, list them. They are load-bearing.

3. **If a section argument is provided**, show that section's content verbatim (or near-verbatim) with a short framing note. Skip the summary of the other sections.

4. **Flag gaps.** If the brief is missing a canonical section (vision, problem, audience, solution, anti-goals), note it explicitly: "The brief doesn't currently address X." Offer to help fill it in.

5. **Surface tensions with current conversation.** If there's recent conversation context (e.g. the user was about to ask you to build something), mention whether that work fits the brief's scope. Do not silently act on the tension — surface and let the user decide.

## If only the public HeyQ MCP is installed

`getProjectContext()` won't be available. Instead:

- Tell the user you can't read their project without the authenticated per-project MCP.
- Offer to walk them through installing it (see the `heyq-onboarding` skill).
- Do not fabricate brief content.

## Guardrails

- Never invent brief content. If a section is empty, say so.
- Do not modify the brief as a side effect of reading it. This command is read-only.
