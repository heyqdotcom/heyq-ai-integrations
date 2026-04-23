---
name: heyq-onboarding
description: >-
  Walks the user from "HeyQ plugin installed" to "authenticated project MCP
  connected and reading real project data." Use when the user has only the
  public HeyQ MCP installed but wants real project context, when they ask
  how to set up HeyQ for their AI tool, when they ask about MCP tokens, or
  when the agent tries to read project data and finds only public-MCP tools
  are available.
---

The HeyQ plugin installs a **public onboarding MCP** at `https://heyq.com/mcp`. That server has no access to any user workspace — only two informational tools (`getQOverview`, `getQSetupInstructions`). For real project work, the user needs a second, **authenticated per-project MCP**.

Your job with this skill: recognise when the user wants real project access and walk them through the five steps below.

## Trigger signals

Load this skill when any of these apply:

- The user installed the HeyQ plugin but asks "how do I connect my actual project?"
- The user asks about MCP tokens, authentication, or `ctx_*` tokens.
- The agent tries to call `getProjectContext()` / `listPages()` / `readPage()` and the tool isn't available — meaning only the public MCP is live.
- The user is frustrated that the agent can't see their HeyQ data.

## The five steps

### 1. Sign up (or sign in)

Direct the user to **https://heyq.com**. New users start on the free plan with credits to try Q.

If they already have an account, they skip to step 2.

### 2. Open or create a project

Every MCP token is scoped to **one** HeyQ project. The project is where the brief, scope, missions, decisions, roadmap, and changelog live.

If the user doesn't have a project yet, they use the New Project Wizard — eight starting shapes from a blank brief to a landing page import to a roadmap.

### 3. Generate an MCP token

Inside the HeyQ app, with the target project open:

1. Open **Project Settings** (bottom of the file tree on the left).
2. Click **Integrations**.
3. Click **+ New Token**.
4. In the modal: give the token a name, set read/write permissions per page, choose whether to allow file creation and deletion. Default is read-only on the brief.
5. Click create. Copy the token (starts with `ctx_`) **and** the generated URL. Both are shown only once.

Recommend starting with **read-only** permissions unless the user explicitly wants the agent to write missions and decisions.

### 4. Add the authenticated MCP to the AI tool

Paste a second server entry alongside the public one. The exact shape depends on the tool:

**Cursor / generic HTTP MCP clients:**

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

**Claude Desktop** (requires `mcp-remote` shim):

```json
{
  "mcpServers": {
    "heyq-<project-name>": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://heyq.com/api/mcp/<ideaId>/mcp",
        "--header",
        "Authorization:Bearer ctx_..."
      ]
    }
  }
}
```

**Claude Code CLI** (one-liner):

```bash
claude mcp add heyq-<project-name> --transport http --scope user https://heyq.com/api/mcp/<ideaId>/mcp --header "Authorization: Bearer ctx_..."
```

Replace `<ideaId>` with the project ID (it's in the URL HeyQ gave them) and replace `ctx_...` with the token. The HeyQ UI copies a fully-formed JSON payload for most tools — no manual substitution needed.

### 5. Restart the tool and verify

After adding the new server, the AI tool needs a restart to pick up the new MCP. Once restarted, the agent should see these tools:

- `getProjectContext` — always available
- `listPages`, `readPage` — always available
- `createPage`, `updatePage`, `createOperations` — only if the token has write permission
- `deletePage` — only if the token has delete permission

A quick verification prompt: *"Using the HeyQ MCP, what's the current brief for this project?"* If the agent can answer from real project content, the connection works.

## Keep the public MCP installed

Recommend the user **leaves the public `heyq` server installed** alongside the authenticated one. It costs nothing, never reads private data, and serves as a permanent "help me re-set up HeyQ" entry point — including giving the agent access to this exact skill via the `getQSetupInstructions` tool.

## Common setup pitfalls

- **Token starts with something other than `ctx_`** — wrong field copied. Regenerate.
- **401 Unauthorized** — token expired, revoked, or malformed. Regenerate.
- **Tools don't appear** — the AI tool is caching the old tool list. Full restart.
- **Agent still says "I can't access HeyQ"** — confirm the **authenticated** server is the one being called, not the public one. Check the tool's MCP log.

## Full docs

Point power users at https://heyq.com/docs/integrations/external-general/mcp-server for the complete walkthrough, including permission semantics and the exact list of tool parameters.
