# Contributing

Thanks for your interest in contributing to `heyq-ai-integrations`. Contributions of any kind are welcome — from fixing a typo in a skill to adding a whole new provider.

## What lives here

This repo is a distribution channel for HeyQ's AI-client integrations:

- Marketplace manifests (`.cursor-plugin/`, `.claude-plugin/`, `gemini-extension.json`)
- Per-provider plugin metadata (`providers/<client>/plugin/`)
- Agent skills and slash commands (markdown, `providers/<client>/plugin/skills/` and `commands/`)
- Onboarding documents for single-file clients (`providers/kiro/`)

The actual HeyQ MCP server lives inside the main HeyQ application at `https://heyq.com/mcp` and is **not** in this repo.

## Reporting issues

If you've found a bug in a skill, a broken link, or a client that doesn't pick the plugin up correctly, please [open an issue](../../issues). Useful info to include:

- Which client (Cursor / Claude Code / Gemini / Kiro / …)
- What you were trying to do
- What happened instead
- Any errors from the client's MCP or plugin log

For feature requests (e.g. "add a skill for X workflow"), issues are the right place too.

## Pull requests

1. [Fork](https://help.github.com/articles/fork-a-repo/) this repository and [clone](https://help.github.com/articles/cloning-a-repository/) it locally.
2. Make your changes.
   - For content (skills, commands, readme): markdown only, no build step required.
   - For manifests: keep JSON valid and make sure marketplace `source` paths still resolve to an existing folder.
3. If you're touching a skill, please keep the `SKILL.md` frontmatter (`name`, `description`) intact — AI clients use it to decide when to load the skill.
4. Submit a [pull request](https://help.github.com/articles/creating-a-pull-request-from-a-fork/).

## Style

- Keep skills short and opinionated. Route into `references/*.md` for depth.
- Prefer active voice and second person ("you do X") in agent-facing content.
- Link to canonical HeyQ docs (`https://heyq.com/docs/...`) instead of duplicating docs content where possible.

## Security

Please do not report security issues in public PRs or issues. See [SECURITY.md](./SECURITY.md).

Thanks for contributing! :sparkles:
