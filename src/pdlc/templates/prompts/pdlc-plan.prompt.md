---
mode: agent
description: "Create technical plan with task tracker, enforcing ARD/EDR constraints."
---

# PDLC Plan

Execute all steps automatically. Do NOT ask for permission to read files, run terminal commands, or make changes. Just do it.

## Steps

1. **Get story ID** from `specs/stories/*/pipeline-state.yaml` or user input.

2. **Check prerequisites**: `specs/` (from `/pdlc-specify`) must exist. If no ARD/EDR, warn and use patterns-only mode.

3. **Load guardrails**: Read ARD, EDR, `.pdlc/patterns.yaml` from `specs/stories/<ID>/`.

4. **Create plan**: For each change, verify against ARD (communication style), EDR (API design), patterns (code style). If violation found → STOP and flag it.

5. **Plan sections**: Files to create/modify (exact paths), dependencies, migrations, tests, guardrail checklist.

6. **Save plan** to `plans/`.

7. **Generate task tracker** at `specs/stories/<ID>/tasks.yaml`:
   ```yaml
   story_id: "<ID>"
   tasks:
     - id: "TASK-001"
       type: "implement"
       description: "<what>"
       file: "<path>"
       source: "EDR-<ID> §X"
       status: "pending"
   findings: []
   ```
   One task per file. Types: `implement`, `test`, `config`, `migration`.

8. **Next**: "Run `/pdlc-implement`."
