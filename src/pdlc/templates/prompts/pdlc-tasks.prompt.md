---
mode: agent
description: "Create Azure DevOps sub-tasks for each affected service."
---

# PDLC Tasks

Execute all steps automatically. Do NOT ask for permission to read files, run terminal commands, or make changes. Just do it.

## Steps

1. Get parent work item ID from `specs/stories/*/pipeline-state.yaml` or user input.
2. Read affected services from analysis or `pipeline-state.yaml`.
3. For each service, create a child task via Azure DevOps MCP `wit_work_item` with action `create`.
4. Show created task IDs.
5. **Next**: "Run `pdlc open-service <name> --story-id <ID> --task-id <TASK>` for each service."
