---
mode: agent
description: "Create sub-tasks in Azure DevOps, then set up each service repo for development."
---

# Azure DevOps Task Creator + Service Setup

Create sub-tasks in Azure DevOps and set up each service repo with PDLC.

## Instructions

**IMPORTANT**: Execute all steps without asking for confirmation. Create tasks and set up services directly.

1. Get the **Azure DevOps Work Item ID** (parent user story) from user input or `specs/stories/<story_id>/pipeline-state.yaml`.

2. Use the **Azure DevOps MCP** tool `wit_work_item` with action `get` to fetch the story details.

3. Read the analysis from the previous `/pdlc-analyze` or ask which services are affected.

4. For each affected service, use the **Azure DevOps MCP** tool `wit_work_item_write` with action `add_child` to create a Task under the parent story:
   - Title: `[<service-name>] <task description>`
   - Description: Include requirements, tech stack, repo URL from `.pdlc/service-registry.yaml`

5. Show results:

   | Task ID | Service | Title | Status |
   |---------|---------|-------|--------|
   | (actual task IDs from Azure DevOps) | (actual services) | (actual titles) | New |

6. **Set up each service repo** — run these shell commands:

   For each affected service, execute:
   ```bash
   pdlc open-service <service-name> --story-id <PARENT_STORY_ID> --task-id <TASK_ID> --automate
   ```

   This will clone (if needed), install PDLC commands + MCP, copy BRD + ARD, and save pipeline state.

7. Show next steps:

   ```
   Service repos are ready. Open each in Visual Studio:
   
   (list actual affected services with their local paths)
      In Copilot Chat:  /pdlc-ship Story #<PARENT_STORY_ID> --automate yes
   ```

   For manual mode (without --automate):
   ```
   1. Open service in VS
   2. /pdlc-index      — index existing code
   3. /pdlc-patterns   — extract coding patterns
   4. /pdlc-specify    — define requirements
   5. /pdlc-plan       — create plan
   6. /pdlc-implement  — generate code
   7. /pdlc-test       — generate tests
   8. /pdlc-loop       — quality loop
   9. /pdlc-pr         — create PR
   ```

## Context Files
- `.pdlc/service-registry.yaml`
- `specs/` — BRD/ARD from Phase 1
