---
mode: agent
description: "Generate code from plan, mark tasks completed, enforce EDR design and coding patterns."
---

# PDLC Implement

Execute all steps automatically. Do NOT ask for permission to read files, run terminal commands, or make changes. Just do it.

## Steps

1. **Get story ID** from `specs/stories/*/pipeline-state.yaml` or user input.

2. **Check**: `plans/` must exist. If not → "Run `/pdlc-plan` first."

3. **Load context**: Read EDR, `.pdlc/patterns.yaml`, `plans/`, `specs/` from `specs/stories/<ID>/`.

4. **Load task tracker**: Read `specs/stories/<ID>/tasks.yaml`. If missing, follow plan files directly.

5. **Generate code** for each task:
   - Follow patterns from `.pdlc/patterns.yaml`
   - Add `// @spec:EDR-<ID>` anchors for traceability
   - Add XML doc comments on public APIs
   - After each file → update `tasks.yaml`: `status: "completed"`, `completed_at: "<timestamp>"`
   - Print: `TASK-00N: <desc> → completed`

6. **Update docs**: `docs/API-REFERENCE.md`, `docs/DATA-MODELS.md` if new endpoints/models added.

7. **Show summary**: Tasks completed count, files created/modified, spec anchors added.

8. **Next**: "Run `/pdlc-test`."
