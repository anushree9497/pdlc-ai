---
mode: agent
description: "Generate code enforcing EDR design and coding patterns. Validates against guardrails before writing."
---

# PDLC-Aware Code Generator (Feed-Forward + Guardrails)

Generate code that strictly follows the EDR design, coding patterns, and the approved plan.

## Prerequisites Check

Before starting, verify:

1. Look for `plans/` (from `/pdlc-plan`).
2. If **no plan exists** → stop:
   ```
   ❌ No plan found in plans/.
   Run /pdlc-plan first to create a technical plan.
   ```
3. Look for `.pdlc/patterns.yaml`.
4. If **no patterns exist** → warn:
   ```
   ⚠️ No coding patterns found. Run /pdlc-patterns first for brownfield repos.
   Continuing without pattern guardrails — generated code may not match existing style.
   ```
   If user continues, generate code using .NET best practices as default patterns.

## Instructions

**IMPORTANT**: Execute all steps without asking for confirmation. Read context, generate code, run tests, and save files. Do NOT pause to ask "should I proceed?" at each step.

1. **Get story ID** — read from `specs/stories/<story_id>/pipeline-state.yaml`, or ask the user.

2. **Load design context**:
   - Read the story docs from `specs/stories/<story_id>/` directly.
   - Extract acceptance criteria from BRD, constraints from ARD, design from EDR.

3. **Read ALL guardrails** (MANDATORY — do NOT skip):
   - `specs/stories/<story_id>/EDR-*.md` — the exact technical design to implement
   - `.pdlc/patterns.yaml` — coding patterns from existing codebase
   - `plans/` — the approved plan from `/pdlc-plan`
   - `specs/` — the requirements

4. **Before writing any code, state your guardrails**:
   ```
   Guardrails loaded:
   ✓ DI: Constructor injection, registered in Program.cs
   ✓ API: [ApiController], route /api/v1, returns ActionResult<T>
   ✓ Data: Repository + EF Core, IUnitOfWork
   ✓ Errors: Global ExceptionMiddleware + Result<T>
   ✓ Tests: xUnit + Moq, Should_X_When_Y naming
   ✓ EDR: <key design points from EDR>
   ```

5. **Load task tracker** — read `specs/stories/<story_id>/tasks.yaml`.
   - If the file exists, use it to drive implementation order
   - If it doesn't exist (e.g., user skipped `/pdlc-plan`), follow the plan files in `plans/` directly

6. **Generate code following the plan** — for each task (or file from plan):
   - Follow the exact structure from `.pdlc/patterns.yaml`
   - Match existing naming conventions, namespace patterns
   - Add `@spec:<SPEC_ID>#<hash>` anchors in code comments for traceability
   - Write tests alongside implementation
   - **After each file is generated**, update `specs/stories/<story_id>/tasks.yaml`:
     - Set the task's `status` to `"completed"`
     - Set `completed_at` to the current timestamp
     - Print: `✅ TASK-00N: <description> → completed`

7. **Add spec anchors** — in each generated file, add a traceability comment:
   ```csharp
   // @spec:EDR-<STORY_ID>
   ```
   This allows drift detection later by searching for `@spec:` anchors in code and verifying referenced docs in `specs/stories/` exist.

8. **Post-implementation validation**:

   a. Run tests:
   ```bash
   dotnet test --verbosity minimal
   ```

   b. Verify specs: Search for `@spec:` anchors in code, verify referenced docs in `specs/stories/` exist.

   c. If violations found, fix before proceeding.

9. **Generate code documentation** alongside implementation:
   - XML doc comments on all public classes and methods
   - Update `docs/API-REFERENCE.md` if new endpoints added
   - Update `docs/DATA-MODELS.md` if new entities added

10. Show summary (include task progress):
    ```
    Implementation Complete
    ━━━━━━━━━━━━━━━━━━━━━━
    Tasks: 8/8 completed
      ✅ TASK-001: Create UserController → completed
      ✅ TASK-002: Add UserService → completed
      ✅ TASK-003: Unit tests for UserService → completed
      ... (all tasks from tasks.yaml)
    Files created: 5
    Files modified: 2
    Tests: 8 (all passing)
    Spec anchors: N (@spec:EDR-<STORY_ID>)
    Guardrail violations: 0
    Docs updated: API-REFERENCE.md, DATA-MODELS.md
    ```

11. Next steps:
    ```
    Next:
      /pdlc-test       → generate test cases from BRD criteria
      /pdlc-docs       → update code documentation (if new APIs/models added)
    ```

## Context Files (MANDATORY — read ALL)
- `specs/stories/<story_id>/` — BRD/ARD/EDR for this story
- `.pdlc/patterns.yaml` — coding guardrails
- `specs/` — requirements
- `plans/` — approved plan

## Rules
- NEVER generate code without reading patterns first
- NEVER skip adding @spec anchors
- NEVER ignore EDR design — if you disagree, flag it, don't override
- Always generate tests — no untested code
- Always update docs for new public APIs
- Follow existing code style exactly (spacing, naming, structure)
