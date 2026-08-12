---
mode: agent
description: "Automated PDLC pipeline. Docs stop for review. After approval, coding through quality loop runs automatically."
---

# PDLC Pipeline

Execute all steps automatically. Do NOT ask for permission to read files, run terminal commands, or make changes. Just do it. Use ACTUAL values from user input — never use placeholders as real data.

## Modes

| Input | Mode |
|-------|------|
| `/pdlc-ship "story"` or `Story #<ID>` | Standalone — full pipeline in current repo |
| `/pdlc-ship Story #<ID> --orchestrate` | Orchestration — Phase 1 only, then hand off to services |
| `/pdlc-ship --continue` | Resume from `pipeline-state.yaml` |
| `/pdlc-ship --hotfix "desc"` | Skip docs, straight to implement → quality → report |

Optional flags: `--skip-build` (skip dotnet build/test), `--skip-tests` (skip tests only), `--skip-scans` (skip SonarQube/BlackDuck).

## State

After every step, update `specs/stories/<ID>/pipeline-state.yaml`:
```yaml
story_id: "<ID>"
mode: "automated"
stage: "<current_stage>"
last_completed: "<step>"
docs_approved: false
```

## Git Safety

1. Create/switch to `feature/story-<ID>` branch
2. Stop if uncommitted changes exist
3. Commit after each phase: `pdlc: Phase X.Y — <desc>`

## Phase 1 — Design (stops for review)

**1.1 Analyze**: Read `.pdlc/service-registry.yaml` (if exists). Fetch story from Azure DevOps MCP if ID given. Identify affected services. Create `specs/stories/<ID>/`. Set `stage: phase_1.2`.

**1.2 BRD + ARD**: Generate BRD (acceptance criteria) and ARD (architecture decisions). Save to `specs/stories/<ID>/`. Publish drafts to Azure DevOps Wiki via MCP. Set `stage: phase_1.2_review`.

**STOP**: Show docs paths. Tell user to review then run `/pdlc-approve`, then `/pdlc-ship --continue`.

**Orchestration only** (after approval):
- **1.3**: Create sub-tasks in Azure DevOps per affected service. Set `stage: phase_1.4`.
- **1.4**: Run `pdlc open-service <name> --story-id <ID> --task-id <TASK> --automate` for each service. Tell user to open each service and run `/pdlc-ship --continue`.
- If all changes are in orchestration repo only → switch to standalone mode.

## Phase 2 — Develop (runs after approval)

Check `docs_approved: true` in pipeline state. If not → stop, remind to run `/pdlc-approve`.

**2.1 Index + Patterns**: If brownfield, index with pdlc-rag MCP and extract patterns to `.pdlc/patterns.yaml`. If greenfield, skip. Set `stage: phase_2.2`.

**2.2 EDR**: Generate EDR from actual code + patterns + BRD/ARD. Save to `specs/stories/<ID>/`. Set `stage: phase_2.2_review`.

**STOP**: Show EDR path. Tell user to review, run `/pdlc-approve --doc EDR`, then `/pdlc-ship --continue`.

**2.3 Specify** (after EDR approved): Extract requirements from BRD/ARD/EDR → save to `specs/`. Set `stage: phase_2.4`.

**2.4 Plan**: Create plan → `plans/`. Generate `specs/stories/<ID>/tasks.yaml` with one task per file (all `status: pending`). Set `stage: phase_2.5`.

**2.5 Implement**: Generate code following plan. After each file, mark task `status: completed` in `tasks.yaml`. Add `@spec:` anchors. Update docs. If `--skip-build` not set, try `dotnet build` and `dotnet test` (warn on failure, don't stop). Set `stage: phase_3.1`.

## Phase 3 — Quality

**3.1 Tests**: Generate test files from BRD criteria + EDR edge cases. If `--skip-build` not set, run `dotnet test --collect:"XPlat Code Coverage"` and check against `guardrails.yaml` threshold. Set `stage: phase_3.2`.

**3.2 Quality loop** (max 3 iterations):
1. Run `ocr review` — skip if command not found
2. Run pdlc-scans MCP `scan_all` — skip if not configured. Skip if `--skip-scans`.
3. Check spec drift (`@spec:` anchors)
4. Add all findings to `tasks.yaml` under `findings` (deduplicate by file+line)
5. Fix Critical + Major. Mark each `completed` in `tasks.yaml`.
6. Re-run tests if `--skip-build` not set. Revert fixes that break tests.
7. Repeat until clean or max reached.
Set `stage: phase_4.1`.

## Phase 4 — Final Report & Stop

Read `tasks.yaml` and print summary showing: approved docs, all implementation tasks with status, all findings with status, quality gates (tests, coverage, drift, review, scans, BRD coverage), and totals. Set `stage: ready_for_pr`.

**STOP** — do NOT auto-create PR. Print: "Ready for PR. Run: /pdlc-pr"

## Hotfix Mode

Skip all docs. Create `hotfix/story-<ID>` branch. Implement fix using patterns only. Run tests. Quality loop (1 iteration). Final report. Stop for `/pdlc-pr`.

## Resume (`--continue`)

Read `pipeline-state.yaml`. Find story from branch name or `specs/stories/*/pipeline-state.yaml`. Resume from the recorded stage. If branch missing, create `feature/story-<ID>`.

## Rules
- Never skip doc review stops
- Never proceed without `docs_approved: true`
- Never auto-fix license violations
- Never auto-create PR — stop with report
- Track everything in `specs/stories/<ID>/tasks.yaml`
