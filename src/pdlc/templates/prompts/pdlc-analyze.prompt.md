---
mode: agent
description: "Identify which microservices are affected by a user story and start a feature flow."
---

# Multi-Service Story Analyzer

Analyze a user story to identify which microservices need changes and start a structured feature flow.

## Instructions

**IMPORTANT**: Execute all steps without asking for confirmation. Read the registry, analyze the story, and show results directly.

1. Read the **service registry** from `.pdlc/service-registry.yaml`.
   If missing, tell the user: "Run `pdlc discover --auto` first to register your services."

2. If the user gave an Azure DevOps work item ID, use the **Azure DevOps MCP** tool `wit_work_item` with action `get` to fetch the story details.

3. For each service in the registry, determine:
   - Is this service affected? (YES/NO)
   - Impact: **PRIMARY** (core logic), **SECONDARY** (supporting), **MINOR** (config/routing only)
   - What changes are needed (new endpoints, modified logic, new entities, config)
   - Which files/folders would be created or modified (use .NET conventions: Controllers/, Services/, Repositories/, Models/)

4. Present results:

   | Service | Impact | Changes Needed |
   |---------|--------|---------------|
   | (actual services from registry) | PRIMARY/SECONDARY/MINOR | (actual changes needed) |

5. **Start a feature flow** for this story:
   - Create `specs/stories/<story_id>/` folder
   - This creates the feature structure in `specs/` with a unique feature ID.

6. Show the analysis results and suggest next step:
   "Run `/pdlc-design` to generate BRD/ARD, or `/pdlc-tasks` to create sub-tasks."

7. If user asks, use the **Azure DevOps MCP** tool `wit_work_item_write` with action `add_child` to create sub-tasks under the parent story for each affected service.

8. Recommend next: "Run `/pdlc-design` to generate BRD/ARD/EDR, then open the primary service and run `/pdlc-specify`."

## Context Files
- `.pdlc/service-registry.yaml`

## Rules
- Only identify services in the registry
- Be specific about file paths using .NET conventions
- PRIMARY = business logic changes, SECONDARY = supporting, MINOR = config only
