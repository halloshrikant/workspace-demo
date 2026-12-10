# Colleague Assist multi-repository workspace

This repository is the lightweight user entry point for Colleague Assist architecture queries using Claude and approved GitHub/Confluence MCP servers.

- [`USER-GUIDE.md`](USER-GUIDE.md) — setup, first query, reusable prompt, scaling, and troubleshooting.
- [`CLAUDE.md`](CLAUDE.md) — project instructions for Claude Code; explicitly load the guide if your Claude extension does not auto-load it.
- [`ca-home`](https://github.com/halloshrikant/ca-home) — central repository registry, use cases, contracts, and workflows; retrieve remotely via GitHub MCP when available.
- [`ai-diagrams`](https://github.com/halloshrikant/ai-diagrams) — diagram catalog and source files; retrieve remotely via GitHub MCP when available.

The optional `colleague-assist.code-workspace` is for users who choose to clone both source repos locally. It does not provide remote access. MCP configuration, authentication, and permissions are managed by the user's approved workstation setup.
