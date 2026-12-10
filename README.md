# Colleague Assist workspace

This is the single local entry point for Claude Code users. Clone this repo, open it in VS Code with Claude Code, and use the root `CLAUDE.md` instructions. It directs Claude to retrieve the current registry and relevant sources via configured GitHub/Confluence MCP tools; you do not need to clone every source repository for that workflow.

- [`USER-GUIDE.md`](USER-GUIDE.md) — setup, queries, and troubleshooting.
- [`CLAUDE.md`](CLAUDE.md) — local Claude Code instructions and remote source bootstrap.
- [`ca-home`](https://github.com/halloshrikant/ca-home) — repository registry, use cases, and contracts, read remotely via GitHub MCP.
- [`ai-diagrams`](https://github.com/halloshrikant/ai-diagrams) — diagram catalog and sources, read remotely via GitHub MCP.

The optional `colleague-assist.code-workspace` is only for users who choose to clone both source repos locally. It does not configure MCP. The active Claude Code client must have authenticated GitHub and, for relevant use cases, Confluence MCP servers.
