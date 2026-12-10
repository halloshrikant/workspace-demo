# User guide — Claude Code with GitHub and Confluence MCP

## User flow

1. Configure approved GitHub and Confluence MCP servers in Claude Code on the workstation (one-time, typically admin/platform-provided).
2. Clone only this repository:

   ```bash
   git clone https://github.com/halloshrikant/workspace-demo.git
   cd workspace-demo
   code .
   ```

3. Start Claude Code in this project. It reads the local root `CLAUDE.md`.
4. Ask a task in natural language, naming a unique diagram/view, ADR, page, or registered service/use case.
5. Claude uses MCP to retrieve only the sources required by the selected use case, then cites them.

You do not need to clone `ca-home` or `ai-diagrams` when GitHub MCP can read them. The root `CLAUDE.md` explicitly tells Claude to fetch their remote `CLAUDE.md` guidance and registry/catalog. This is an instructed tool workflow, not an automatic chain of nested instruction files. If GitHub MCP is unavailable or lacks permission, this workflow cannot fetch those repositories.

## Verify MCP once

Ask Claude:

> List the GitHub and Confluence MCP tools available in this session. Do not access any content yet.

If the needed read/search tools are not listed, ask your workstation administrator to configure them. Never put tokens in this repo or a prompt.

## First query: intent resolver

> Follow this workspace's `CLAUDE.md`. Use GitHub MCP to fetch and read `CLAUDE.md` and `registry/use-cases.yaml` from `halloshrikant/ca-home`, then fetch `CLAUDE.md` and `catalog/diagrams.yaml` from `halloshrikant/ai-diagrams`. Resolve the unique view name `intent resolver`; read only its diagram source and adjacent README. Explain purpose, flow, and component descriptions. Report IDs, status, path, source links, and access limitations. Do not include unrelated diagrams.

Expected selection: `PAT-006` / `CA-P6-INTENT`, proposed/illustrative. Pattern 6 uses an AI intent resolver/router to direct a request to distinct external HR, Legal, or Location Strategy agents, with a clarification path. It does not include DFCX. Verify against the live sources rather than treating this expected result as a substitute for tool access.

## Pattern-only ambiguity

> Show Pattern 6.

Expected behavior: ask which view—steering agent, intent resolver, or cross-agent orchestration. Do not return all diagrams. The same applies to Pattern 5, which has two views.

## Common tasks

- **ADR review:** “Review `<ADR URL>` against `<unique diagram ID/view>` for `<question>`. Retrieve the ADR and selected diagram only, cite sources, separate design intent from implementation, and do not edit.”
- **Team / ways of working:** “Summarize `<Confluence page URL>` using Confluence MCP. Cite page and access date. Do not copy content into a repo or infer missing roles.”
- **Health check:** “Run the approved read-only check for `<registered service IDs>`.” Requires a dedicated authorized health-check MCP/tool and registered endpoints; GitHub/Confluence MCP do not perform live health checks. Never probe arbitrary hosts.
- **Domain onboarding:** “Use the registered onboarding checklist for `<domain>`, retrieve only that checklist and explicitly scoped CA sources, and distinguish complete from unknown.”

## Scaling

Register each verified repository and ownership boundary in `ca-home/registry/repos.yaml`. Add each workflow's triggers, required inputs, source selection, ambiguity handling, outputs, and save policy to `ca-home/registry/use-cases.yaml`. Put specific source guidance in that source repo's `CLAUDE.md`. The local root `CLAUDE.md` remains the entry point and tells Claude which remote guidance/registry to retrieve via MCP.

A registry is a routing specification, not an MCP server. Every source still requires an appropriate configured server, authenticated identity, permission, and read/search tools.
