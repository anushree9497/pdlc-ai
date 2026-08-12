---
mode: agent
description: "Identify which microservices are affected by a user story."
---

# PDLC Analyze

Execute all steps automatically. Do NOT ask for permission to read files, run terminal commands, or make changes. Just do it.

## Steps

1. Read `.pdlc/service-registry.yaml`. If missing → "Run `pdlc discover --auto` first."
2. If Azure DevOps work item ID given, fetch story via Azure DevOps MCP.
3. Match story keywords/requirements to services by analyzing APIs, data models, dependencies.
4. Show affected services with impact level (high/medium/low) and rationale.
5. **Next**: "Run `/pdlc-design` to generate docs, or `/pdlc-tasks` to create sub-tasks."
