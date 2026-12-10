# Workspace instructions for Claude Code

This repository is the user-facing entry point for Colleague Assist architecture questions. Read `USER-GUIDE.md` for setup, use cases, and query examples.

## Source discovery
- Use GitHub MCP to consult `halloshrikant/ca-home/registry/repos.yaml` and `registry/use-cases.yaml` before cross-repository tasks.
- Use GitHub MCP to fetch only the repositories/files selected by the registered use case. Repository links do not grant permissions; report inaccessible sources.
- Use Confluence MCP only for the specific page supplied or uniquely identified by the use case. Never copy team or ways-of-working content into public repositories.
- MCP server availability and permissions are external prerequisites. Do not claim a source was read unless a tool actually returned its content.

## Diagram selection
- Read `halloshrikant/ai-diagrams/catalog/diagrams.yaml` first.
- Resolve an exact diagram ID or unique design name, then read only that diagram and its adjacent README.
- Pattern 5 and Pattern 6 each have multiple views. If the user names only the pattern, ask which view; do not return all diagrams.
- Pattern 6 has external-agent views and does not include DFCX. Pattern 5 has the two DFCX flows documented in the catalog.
- Report ID/title/status/path and cite sources. Sample designs are proposed/illustrative, not verified production architecture.

## General rules
- Separate decisions, design intent, implementation evidence, and generated analysis.
- Never invent missing sources, system behavior, owners, status, or team details.
- Use read-only access by default. Do not edit repositories or Confluence pages unless explicitly asked.
- Follow `USER-GUIDE.md` for use-case inputs, output behavior, and health-check limitations.
