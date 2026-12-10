# Colleague Assist multi-repository workspace

This repository provides a VS Code workspace configuration for the independent Colleague Assist architecture repositories:

- [`ca-home`](https://github.com/halloshrikant/ca-home) — repository registry, use-case routing, contracts, and agent workflows.
- [`ai-diagrams`](https://github.com/halloshrikant/ai-diagrams) — diagram catalog, metadata, and architect-owned diagram sources.

## Setup

Clone these repositories into sibling folders, then open the workspace file:

```bash
mkdir ca-workspace && cd ca-workspace
git clone https://github.com/halloshrikant/ca-home.git
git clone https://github.com/halloshrikant/ai-diagrams.git
git clone https://github.com/halloshrikant/workspace-demo.git
code workspace-demo/colleague-assist.code-workspace
```

Expected local folders:

```text
ca-workspace/
├── ca-home/
├── ai-diagrams/
└── workspace-demo/
```

## Notes

- The workspace file opens local folders; it does not clone repositories, grant permissions, or synchronize them.
- Copilot can use content from folders open in the workspace, subject to your account, access, and active Copilot features. A GitHub link alone does not make repository files available in chat.
- Install a Mermaid preview extension for `.mmd` and a draw.io-compatible extension for `.drawio` files. Extensions render the diagrams; the catalog and agent instructions guide selection and explanation.
- Start diagram and ADR tasks from `ca-home/registry/use-cases.yaml` and follow `ca-home/AGENTS.md`.
- Add implementation repositories to this workspace only when needed and authorized. Update this workspace file and setup steps together.
