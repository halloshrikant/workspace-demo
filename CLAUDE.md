# Workspace instructions for Claude Code

This cloned repository is the **single local entry point** for Colleague Assist queries. Claude Code loads this root `CLAUDE.md` for the local project. Remote repositories' instruction files are not automatically loaded just because they are named here; fetch and read them through GitHub MCP as instructed below.

## Required remote bootstrap for CA work
For a Colleague Assist architecture or information query:

1. Use the configured GitHub MCP read tools to fetch `CLAUDE.md`, `registry/repos.yaml`, and `registry/use-cases.yaml` from `halloshrikant/ca-home` (branch `main`). Read the remote `CLAUDE.md` as task guidance; do not assume Claude Code auto-discovered it.
2. Select the matching use case and collect required inputs. If the task or source is ambiguous, ask a concise clarification.
3. Fetch only the registered source files needed for that use case. For diagram queries, fetch `CLAUDE.md` and `catalog/diagrams.yaml` from `halloshrikant/ai-diagrams`, resolve one diagram, then fetch only its source and adjacent README.
4. For Confluence workflows, use the configured Confluence MCP tools and only the user-supplied or uniquely registered page. GitHub MCP does not provide Confluence access.
5. Cite the source URL/path and state any inaccessible sources. Never claim to have read material unless a tool returned it.

If the relevant MCP server/tool is unavailable, stop and explain that requirement; do not silently substitute guesses or dump local registry summaries as if remote sources were checked.

## Diagram selection and evidence
- Pattern 5 and Pattern 6 each contain multiple views. A pattern-only query must ask the user which view. A unique view name such as `intent resolver` selects one diagram.
- Pattern 6 is external-agent routing/orchestration and has no DFCX. Pattern 5 contains the two DFCX patterns documented in the remote catalog.
- State pattern ID, diagram ID/title/status/path. Use component summaries from the selected sidecar only.
- Samples are proposed/illustrative, not validated production architecture.
- Separate ADR decisions, design intent, inspected implementation, and generated RepoSwarm analysis.
- Default to read-only. Do not edit GitHub or Confluence sources unless explicitly requested.
- Do not copy Confluence team or ways-of-working content into public repositories.

## MCP and access boundary
`CLAUDE.md` provides instructions; MCP servers provide tools and authenticated access. Instructions do not configure MCP, grant permissions, or guarantee a tool exists. Confirm GitHub and Confluence read tools are available in the active Claude Code session. Use only least-privilege, approved access.
