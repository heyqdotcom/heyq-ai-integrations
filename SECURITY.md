# Security Policy

## Reporting a Vulnerability

If you discover a potential security issue in this repository or in the HeyQ
platform, please do **not** open a public GitHub issue or pull request — this
makes the problem immediately visible to everyone, including malicious actors.

Instead, please report it privately by emailing **support@heyq.com** with the
subject line `SECURITY:` and a description of the issue.

We will acknowledge your report and work with you on responsible disclosure.

## Scope

This repository distributes:

- Marketplace manifests for Cursor, Claude Code, and Gemini CLI
- Plugin metadata and agent skills (markdown) for those clients
- An unauthenticated pointer to the HeyQ public MCP server at
  `https://heyq.com/mcp`

No secrets, tokens, or authenticated endpoints live in this repository. If you
find one, treat it as a high-severity incident and contact us immediately.

## Out of Scope

- Vulnerabilities in third-party AI clients (Cursor, Claude, Gemini). Please
  report those to the respective vendors.
- The HeyQ application itself — for platform vulnerabilities, see the same
  email above.
