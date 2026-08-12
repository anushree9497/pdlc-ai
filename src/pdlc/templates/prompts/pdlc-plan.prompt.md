---
mode: agent
description: "Create a technical plan enforcing ARD/EDR constraints and coding patterns as guardrails."
---

# PDLC-Aware Technical Plan (Feed-Forward + Guardrails)

Create a technical plan that respects architecture decisions and enforces coding patterns.

## Prerequisites Check

Before starting, verify:

1. **Get story ID** — read from `specs/stories/<story_id>/pipeline-state.yaml`, or ask the user.

2. Look for `specs/stories/<story_id>/ARD-*.md` and `specs/stories/<story_id>/EDR-*.md`.
3. Look for `specs/` (requirements from `/pdlc-specify`).
4. If **requirements exist but no ARD/EDR** → warn:
   ```
   ⚠️ No ARD/EDR found. The plan won't have architecture/design guardrails.
   Run /pdlc-design to generate them, or continue with patterns-only mode.
   ```
   If user continues, skip ARD/EDR checks. Use only `.pdlc/patterns.yaml` as guardrails.
5. If **no requirements exist** → stop:
   ```
   ❌ No specifications found in specs/.
   Run /pdlc-specify first to define requirements.
   ```

## Instructions

**IMPORTANT**: Execute all steps without asking for confirmation. Read context, create the plan, and save it directly.

1. **Load design context**:
   - Read the story docs from `specs/stories/<story_id>/` directly.
   - Extract acceptance criteria from BRD, constraints from ARD, design from EDR.

2. **Read guardrails** (MANDATORY):
   - `specs/stories/<story_id>/ARD-*.md` — architecture decisions (MUST follow these)
   - `specs/stories/<story_id>/EDR-*.md` — engineering design (MUST match this design)
   - `.pdlc/patterns.yaml` — coding patterns extracted from codebase

3. **Read specifications**:
   - `specs/` — requirements from `/pdlc-specify`

4. **Create the plan with guardrail checks**:

   For each planned change, verify:

   | Change | ARD Check | EDR Check | Pattern Check |
   |--------|-----------|-----------|---------------|
   | New endpoint | Matches ARD communication style | Matches EDR API design | Follows controller pattern |
   | New service | Matches ARD service boundary | Matches EDR class design | Follows DI pattern |
   | Data model | Matches ARD data strategy | Matches EDR schema | Follows EF Core pattern |

   If a planned change **contradicts** a guardrail:
   - **STOP** and flag it: "⚠️ GUARDRAIL VIOLATION: Plan proposes <X> but ARD-<STORY_ID> requires <Y>."
   - STOP and show the violation. Do not continue until user resolves it.

5. **Technical plan sections**:
   - Files to create/modify (with exact paths)
   - Dependencies to add (NuGet packages)
   - Database migrations needed
   - Tests to write
   - Guardrail compliance checklist

6. Save plan narrative to `plans/`.

7. **Generate task tracker** — save to `specs/stories/<story_id>/tasks.yaml`:
   ```yaml
   story_id: "<STORY_ID>"
   generated_at: "<TIMESTAMP>"
   tasks:
     - id: "TASK-001"
       type: "implement"
       description: "Create UserController with CRUD endpoints"
       file: "src/Controllers/UserController.cs"
       source: "EDR-<STORY_ID> §3.1"
       status: "pending"
       completed_at: ""
     - id: "TASK-002"
       type: "implement"
       description: "Add UserService with business logic"
       file: "src/Services/UserService.cs"
       source: "EDR-<STORY_ID> §3.2"
       status: "pending"
       completed_at: ""
     - id: "TASK-003"
       type: "test"
       description: "Unit tests for UserService"
       file: "tests/UserServiceTests.cs"
       source: "BRD-<STORY_ID> AC-1"
       status: "pending"
       completed_at: ""
     # ... one task per file/change from the plan
   findings: []
   ```
   
   Rules for task generation:
   - One task per file to create or modify
   - `type` is one of: `implement`, `test`, `config`, `migration`, `dependency`
   - `source` references the BRD/ARD/EDR section that drives this task
   - All tasks start as `pending`
   - Test tasks reference BRD acceptance criteria

8. Next: "Run `/pdlc-implement` to generate code."

## Context Files (MANDATORY)
- `specs/stories/<story_id>/` — BRD/ARD/EDR for this story
- `.pdlc/patterns.yaml` — coding patterns
- `specs/` — requirements
- `.pdlc/service-registry.yaml` — service dependencies

## Rules
- A plan that violates an ARD decision MUST be flagged — never silently ignore
- Every file path must use real .NET conventions from this repo
- Include test files for every new service/controller
