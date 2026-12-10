# User guide — Claude + GitHub/Confluence MCP

This repository is the lightweight entry point for Colleague Assist architecture queries. It does not contain the source repositories or connect MCP servers by itself.

## What to open

For the remote-MCP workflow, clone and open **only `workspace-demo`** in VS Code. You do not need to clone every source repository if your Claude client has working GitHub MCP access to them.

- `workspace-demo`: this guide and Claude project instructions.
- `ca-home`: central registry and workflow contracts, fetched remotely through GitHub MCP.
- `ai-diagrams`: diagram catalog and source files, fetched remotely through GitHub MCP.
- Confluence: page content fetched remotely through the configured Confluence MCP.

The `colleague-assist.code-workspace` file is an optional local multi-repository workflow. It references sibling local clones; it does not fetch remote GitHub content or connect MCP servers.

## One-time setup

1. Open a terminal in your approved GCP workstation.
2. Clone this repo:

   ```bash
   git clone https://github.com/halloshrikant/workspace-demo.git
   code workspace-demo
   ```

3. Use your approved Claude extension/client in VS Code and sign in using the approved method.
4. Check with your workstation administrator for the configured GitHub and Confluence MCP servers. Confirm they expose **read/search** tools and the authenticated identity can access the required repos/pages.
5. In Claude, check that the MCP tools are listed and available. Follow your workstation's approved MCP setup; do not paste access tokens into chat or commit credentials.
6. If using Claude Code, confirm that project instructions from `CLAUDE.md` are loaded (or explicitly ask Claude to read it). Other Claude extensions may use different instruction-file conventions; if unsure, paste the request template below.

MCP tools provide remote access; project instructions describe how to use that access. Neither one grants the other: a `CLAUDE.md` file cannot provide GitHub/Confluence permissions, and an MCP server does not automatically follow the repository registry unless the agent is instructed to consult it.

## First query: intent resolver diagram

Paste this in Claude Chat:

> Follow the workflow in this workspace's `CLAUDE.md`. Use the GitHub MCP read/search tools to read `halloshrikant/ca-home/registry/repos.yaml`, `halloshrikant/ca-home/registry/use-cases.yaml`, and `halloshrikant/ai-diagrams/catalog/diagrams.yaml`. Resolve the unique design name “intent resolver”. Then read only the selected diagram source and its adjacent README from `halloshrikant/ai-diagrams`. Explain the purpose, flow, and component one-liners. State the pattern ID, diagram ID, title, status, and source path. Do not list unrelated diagrams. Say which sources you could not access.

Expected selection with the current catalog: Pattern `PAT-006`, diagram `CA-P6-INTENT`. It is marked proposed/illustrative. It shows an AI intent resolver/router selecting among distinct external HR, Legal, or Location Strategy agents, with a clarification path. Pattern 6 has three views, so the phrase “show Pattern 6” alone should result in a short clarification question—not all three full diagrams.

## Reusable query template

> Follow this workspace's `CLAUDE.md`. Use the GitHub/Confluence MCP tools to consult the central registry and use-case definition before retrieving sources. Task: `<task>`. Scope: `<repository, diagram ID/name, ADR URL, Confluence page, or service set>`. Read only the sources required by that use case. Cite source links and access date where applicable. If a source is inaccessible or the selection is ambiguous, stop and tell me; do not guess. Do not modify or save source content unless I explicitly ask.

Examples:

- **Diagram:** “Explain the intent resolver view in Pattern 6.”
- **ADR review:** “Review `<ADR URL>` against `CA-P6-INTENT` for `<question>`. Do not edit the ADR or diagram.”
- **Team / ways of working:** “Summarize `<Confluence page URL>`. Use only the page content available through Confluence MCP, cite the page and access date, and do not copy it into a repository.”
- **Service health:** “Run the approved read-only health-check use case for `<registered service IDs>`. Use only registered endpoints, report check time and result, and do not probe unlisted hosts.” This requires an approved health-check MCP/tool and a registered service inventory; GitHub and Confluence MCP alone do not perform live health checks.
- **Domain onboarding:** “Use the registered onboarding checklist for `<domain>`. Retrieve only the checklist and explicitly named CA sources; separate confirmed items from unknowns.”

## Adding repositories and use cases

Maintain the canonical inventory and workflow definitions in `ca-home`, not by copying all source material here. For each new repository, register its purpose, type, tier, agent role, source ownership, contracts/specs, and dependencies in `ca-home/registry/repos.yaml`. For each workflow, add triggers, required inputs, source selection, ambiguity behavior, output sections, and save policy to `ca-home/registry/use-cases.yaml`.

A registry is a routing specification, not an automatic integration. The relevant MCP server must be configured, authenticated, and capable of reading the requested source. Use `workspace-demo` as the user guide and entry point; use MCP to retrieve current remote content on demand.

## Troubleshooting

- **No GitHub/Confluence tools shown:** ask the workstation admin to confirm MCP configuration and restart/reload the Claude client as their setup requires.
- **Permission denied / no page found:** check access for the MCP-authenticated identity; do not assume public links grant access to private sources.
- **Agent answers without citing sources:** ask it to list the exact files/pages read and retry with the reusable query template.
- **Diagram not visually rendered:** use a Mermaid preview for `.mmd` or a draw.io-compatible viewer for `.drawio`. MCP text retrieval is not a diagram renderer.
- **Instructions not applied:** explicitly ask the agent to read `CLAUDE.md` and `ca-home/AGENTS.md`; confirm the current extension supports those files.
