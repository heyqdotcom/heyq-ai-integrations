---
description: Walk through upgrading from the public HeyQ MCP to the authenticated per-project MCP
---

# Upgrade to the Authenticated HeyQ MCP

Guide the user from "the public HeyQ MCP is installed" to "the authenticated per-project MCP is installed and reading real project data."

This is the same territory as the `heyq-onboarding` skill, but packaged as a one-shot command for users who know exactly what they want.

## Steps

1. **Check what's currently installed.** If you can already call `getProjectContext()` or `listPages()`, the authenticated MCP is live. Tell the user they're good and skip the rest of this walk-through.

2. **Sign up / sign in.** Direct the user to **https://heyq.com** if they don't have an account yet.

3. **Open the target project.** Every MCP token is scoped to one project. Ask which project they want the AI tool connected to.

4. **Generate a token inside HeyQ:**

   1. Open **Project Settings** (bottom of the file tree on the left).
   2. Click **Integrations**.
   3. Click **+ New Token**.
   4. Give it a name and set the permissions. Recommend starting **read-only** unless the user specifically wants the agent to write missions, decisions, or pages.
   5. Copy the token (starts with `ctx_`) and the generated URL. They're shown only once.

5. **Add the authenticated server to the Claude Code MCP config.** Show the user the exact JSON to paste:

   ```json
   {
     "mcpServers": {
       "heyq": {
         "type": "http",
         "url": "https://heyq.com/mcp"
       },
       "heyq-<project-name>": {
         "url": "https://heyq.com/api/mcp/<ideaId>/mcp",
         "headers": {
           "Authorization": "Bearer ctx_..."
         }
       }
     }
   }
   ```

   Replace `<ideaId>` with the project ID from the URL HeyQ provided, and replace the token.

   For Claude Code CLI, the one-liner is:

   ```bash
   claude mcp add heyq-<project-name> --transport http --scope user https://heyq.com/api/mcp/<ideaId>/mcp --header "Authorization: Bearer ctx_..."
   ```

6. **Restart Claude Code.** Without a restart, the new MCP won't appear.

7. **Verify.** Ask the user to run `/heyq-pull-brief` or simply ask *"what's the current brief for this project?"*. If the reply uses real content from HeyQ, the upgrade worked.

## Keep the public MCP installed

Recommend leaving the public `heyq` server entry in place. It costs nothing, never reads private data, and acts as a permanent fallback that keeps `getQSetupInstructions` available — which is how agents self-recover if the token ever breaks.

## Common failures

- **Token starts with something other than `ctx_`** — wrong field copied. Regenerate.
- **401 Unauthorized after install** — token expired, revoked, or malformed. Regenerate.
- **Tools don't appear** — Claude Code is still caching the old tool list. Fully restart.
- **"I can't access HeyQ"** — confirm the *authenticated* server is being called, not the public one. Check Claude Code's MCP log.

## Guardrails

- Do not ask the user to share their token with you in the chat — they paste it into their MCP config directly.
- Do not offer to write the token into a file unless the user explicitly asks. MCP configs live outside this repo.
