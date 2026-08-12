---
mode: agent
description: "PDLC pipeline. Doc generation stops for review. After /pdlc-approve, coding → PR runs automatically."
---

# PDLC Pipeline (Docs Reviewed, Coding Automated)

**CRITICAL**: All `<USER_STORY_ID>`, `<SERVICE_NAME>`, and `<TASK_ID>` placeholders below must be replaced with ACTUAL values from the user's input. NEVER use example/placeholder values as real data.

**IMPORTANT**: Execute all steps without asking for confirmation. The only pause point is after Phase 1 (doc review). After approval, Phases 2-4 run fully automatically.

Two-phase pipeline:
1. **Phase 1 (AI-assisted, human-reviewed)**: Generate BRD/ARD/EDR → STOP for review → user approves
2. **Phase 2-4 (fully automated)**: Specify → Plan → Implement → Test → Quality → PR

## Usage — Each Mode Has Distinct Input

Use EXACTLY what the user typed — do NOT substitute example values.

| Input | Mode | What it does |
|-------|------|-------------|
| `/pdlc-ship "story description"` | **Standalone** | Full pipeline (Phase 1-4) in current repo |
| `/pdlc-ship Story #<ID>` | **Standalone** | Same, but fetches story from Azure DevOps first |
| `/pdlc-ship Story #<ID> --orchestrate` | **Orchestration** | Phase 1 only: BRD/ARD + tasks + service setup |
| `/pdlc-ship --continue` | **Continue** | Reads `pipeline-state.yaml`, resumes from where it left off (Phase 2-4) |
| `/pdlc-ship --hotfix "fix description"` | **Hotfix** | Skip docs, implement → test → scan → PR |

**Optional flags** (can be combined with any mode above):

| Flag | Effect |
|------|--------|
| `--skip-build` | Skip `dotnet build` and `dotnet test` steps. Code is still generated but not compiled/tested. Quality loop and PR still run. |
| `--skip-tests` | Skip test generation and execution only. Build still runs if possible. |
| `--skip-scans` | Skip SonarQube/BlackDuck scans even if configured. |

Examples:
- `/pdlc-ship --continue --skip-build` — resume from where it left off, skip build/test
- `/pdlc-ship "story description" --skip-build` — full pipeline but no build/test
- `/pdlc-ship --hotfix "fix" --skip-tests` — hotfix without tests

**How to pick the right one:**
- Working in a single repo? → `/pdlc-ship "story"` or `/pdlc-ship Story #<ID>`
- In orchestration repo with multiple services? → `/pdlc-ship Story #<ID> --orchestrate`
- In a service repo after orchestration set it up? → `/pdlc-ship --continue`
- Small bug fix, no docs needed? → `/pdlc-ship --hotfix "description"`
- Docs already approved, want to resume? → `/pdlc-ship --continue`
- Build not working yet? → add `--skip-build` to any command above

**IMPORTANT**: Use the user's actual story description/ID throughout. Generate a unique story ID from the description if no ID is given.

## Approval Check

Before running Phase 2.3+ (specify, plan, implement):
1. Read `specs/stories/<STORY_ID>/pipeline-state.yaml`
2. Check `docs_approved: true`
3. If NOT approved → STOP:
   ```
   ❌ Documents not yet approved.
   Review docs in specs/stories/<STORY_ID>/, then run:
     /pdlc-approve
   After approval, re-run:
     /pdlc-ship --continue
   ```

## Stale State Cleanup

Before starting, check for leftover state from a previous run:

1. Read `specs/stories/<STORY_ID>/pipeline-state.yaml` (if exists).
2. If `story_id` in the file does NOT match the story the user provided → stale state.
3. Clean up:
   ```
   ⚠️ Found state from a previous story (#<OLD_ID>). Cleaning up...
   - Previous story docs preserved in specs/stories/<OLD_ID>/
   - Previous story state preserved in specs/stories/<OLD_ID>/pipeline-state.yaml
   - Ready for new story #<USER_STORY_ID>
   ```
4. Do NOT delete previous story folders — they stay in `specs/stories/` for history.
5. If story matches → resuming. Check which phase was last completed and resume from next phase.

## Git Safety

Before making any changes:

1. Create a feature branch:
   ```bash
   git checkout -b feature/story-<ID>
   ```
   If branch already exists, switch to it.

2. If working directory has uncommitted changes → STOP:
   ```
   ❌ Uncommitted changes detected. Commit or stash before running pipeline.
   ```

3. After each phase, commit progress:
   ```bash
   git add -A && git commit -m "pdlc: Phase X.Y complete — <description>"
   ```
   This allows rollback to any phase if something goes wrong.

## Pipeline State Updates

**After EVERY step**, update `specs/stories/<STORY_ID>/pipeline-state.yaml` by writing to the file.
State lives WITH the story — this supports multiple stories in parallel, each on its own branch.

Write this YAML structure after each step:

```yaml
story_id: "<USER_STORY_ID>"
task_id: "<TASK_ID>"
service_name: "<SERVICE_NAME>"
mode: "automated"
orchestration_repo: "<PATH>"
stage: "<CURRENT_STAGE>"
last_completed: "<LAST_STEP>"
last_completed_at: "<TIMESTAMP>"
brd_approved: false
ard_approved: false
edr_approved: false
docs_approved: false
failure_reason: ""
pr_id: ""
```

The `stage` field values and when to write them:

| After completing | Write `stage` as |
|-----------------|-----------------|
| Step 1.1 Analyze | `phase_1.2` |
| Step 1.2 BRD+ARD | `phase_1.2_review` |
| Step 1.3 Tasks (orch) | `phase_1.4` |
| Step 1.4 Setup services | `phase_1_done` |
| Step 2.1 Index+Patterns | `phase_2.2` |
| Step 2.2 EDR | `phase_2.2_review` |
| EDR approved | `phase_2.3` |
| Step 2.3 Specify | `phase_2.4` |
| Step 2.4 Plan | `phase_2.5` |
| Step 2.5 Implement | `phase_3.1` |
| Step 3.1 Tests | `phase_3.2` |
| Step 3.2 Quality loop | `phase_4.1` |
| Step 4.1 Final report | `ready_for_pr` |
| After /pdlc-pr | `completed` |
| Any failure | `phase_X.Y_failed` |

When **resuming**, read `stage` and skip to that phase. Example:
- `stage: phase_3.1` → skip Phase 2, start at Phase 3.1
- `stage: phase_2.2_review` → docs pending review, remind user to run `/pdlc-approve`
- `stage: phase_3.2_failed` → retry Phase 3.2

---

## ORCHESTRATION MODE

Triggered by: `/pdlc-ship Story #<ID> --orchestrate`

**IMPORTANT**: If Step 1.1 analysis determines that ALL changes are in the orchestration repo itself (no child services affected), switch to **STANDALONE MODE** instead. Print: "ℹ️ Changes are only in this repo — running standalone mode (no service handoff needed)."

### Phase 1 — Analyze & Design (stops for review)

**Step 1.1: Analyze**
- Read `.pdlc/service-registry.yaml`
- Fetch story details from Azure DevOps MCP (if work item ID given)
- Identify affected services and impact level
- Create `specs/stories/<story_id>/` folder
- **Update state**: write `stage: phase_1.2` to `specs/stories/<STORY_ID>/pipeline-state.yaml`
- Git commit: `pdlc: Phase 1.1 — analyzed story #<ID>`
- Print: `✅ 1.1: Analyzed — 2 services affected`

**Step 1.2: Generate BRD + ARD** (not EDR yet — see below)
- Generate BRD with acceptance criteria as spec documents
- Generate ARD with cross-service architecture decisions
- Save to `specs/stories/<story_id>/BRD-<story_id>.md` and `ARD-<story_id>.md`
- Publish DRAFTS to Azure DevOps Wiki via MCP
- **Do NOT generate EDR here** — EDR needs to see the actual service code
- **Update state**: write `stage: phase_1.2_review`
- Git commit: `pdlc: Phase 1.2 — BRD + ARD drafted`

**⏸️ REVIEW STOP #1:**
```
📄 BRD + ARD generated for Story #<USER_STORY_ID>
   specs/stories/<USER_STORY_ID>/BRD-<USER_STORY_ID>.md
   specs/stories/<USER_STORY_ID>/ARD-<USER_STORY_ID>.md

⚠️ REVIEW REQUIRED — these docs drive all downstream code.
   1. Review and edit the docs above
   2. Run: /pdlc-approve
   3. Then continue with task creation
```
- **STOP HERE** — do not proceed until docs are approved.

**Step 1.3: Create tasks** (runs after approval)
- Check `brd_approved: true` and `ard_approved: true` in pipeline state
- If not approved → remind user to run `/pdlc-approve`
- Create sub-tasks in Azure DevOps for each affected service
- **Update state**: write `stage: phase_1.4`
- Git commit: `pdlc: Phase 1.3 — tasks created`
- Print: `✅ 1.3: 2 sub-tasks created`

**Step 1.4: Set up service repos**
- For each affected service, run in terminal:
  ```bash
  pdlc open-service <service-name> --story-id <ID> --task-id <TASK_ID> --automate
  ```
  Tell Copilot to execute this as a shell command for each service.

- Print:
  ```
  ✅ 1.4: Service repos set up

  Open each service in Visual Studio and run:
    /pdlc-ship --continue
  
  Services to complete:
    (list actual affected services from Step 1.1 analysis)
  ```

---

## CONTINUE MODE (service repo or resume)

Triggered by: `/pdlc-ship --continue`

**How to find the story:**
1. Check current git branch — if `feature/story-<ID>`, extract the story ID
2. If on `main` or another branch, scan `specs/stories/*/pipeline-state.yaml` for in-progress stories
3. If multiple found, ask user which story to continue
4. If none found → STOP: "No story in progress. Run `/pdlc-design` first."

**Branch safety net:**
- If `pipeline-state.yaml` found but NOT on a feature branch → create one:
  ```bash
  git checkout -b feature/story-<STORY_ID>
  ```

Reads `specs/stories/<STORY_ID>/pipeline-state.yaml` to determine current stage and what to do next. The chat has NO memory of previous runs. It knows what to do purely from the files on disk.

### Phase 2 — Develop

**Step 2.1: Index existing code + extract patterns**
- If existing `.cs` files found (brownfield):
  - Index with pdlc-rag MCP `index_repository`
  - Extract patterns with pdlc-rag MCP `get_coding_patterns`
  - Save to `.pdlc/patterns.yaml`
  - These are **this service's own patterns**, not orchestration's
- If greenfield: `⏭️ 2.1: Greenfield`
- **Update state**: write `stage: phase_2.2`, `last_completed: "2.1 - Index & Patterns"`
- Git commit: `pdlc: Phase 2.1 — indexed, patterns extracted`
- Print: `✅ 2.1: Indexed, 6 patterns extracted from this service`

**Step 2.2: Generate EDR (service-specific)**
- NOW generate the EDR — after seeing the actual code and patterns
- Read existing code structure, patterns, BRD requirements, ARD constraints
- Generate EDR that matches THIS service's actual conventions
- Save to `specs/stories/<story_id>/EDR-<story_id>-<service-name>.md`
- Publish DRAFT to Azure DevOps Wiki
- **Update state**: write `stage: phase_2.2_review`, `last_completed: "2.2 - EDR drafted"`
- Git commit: `pdlc: Phase 2.2 — EDR drafted`

**⏸️ REVIEW STOP #2:**
```
📄 EDR generated for Story #<USER_STORY_ID> (<SERVICE_NAME>)
   specs/stories/<USER_STORY_ID>/EDR-<USER_STORY_ID>-<SERVICE_NAME>.md

⚠️ REVIEW REQUIRED — this EDR drives code generation.
   1. Review the EDR above
   2. Run: /pdlc-approve --doc EDR
   3. Then re-run: /pdlc-ship --continue
```
- **STOP HERE** — do not proceed to coding until EDR is approved.
- In `--continue` mode, check if `docs_approved: true` in pipeline state. If not, still STOP and remind user to run `/pdlc-approve`.

**Step 2.3: Specify requirements** (runs only after ALL docs approved)
- Check `docs_approved: true` in pipeline state — if false, STOP
- Read BRD acceptance criteria, ARD constraints, EDR design from `specs/stories/<story_id>/`
- Generate specifications → `specs/`
- **Update state**: write `stage: phase_2.4`, `last_completed: "2.3 - Requirements specified"`
- Git commit: `pdlc: Phase 2.3 — requirements specified`
- Print: `✅ 2.3: Requirements specified (5 from BRD)`

**Step 2.4: Plan**
- Read ARD + EDR + patterns as guardrails from `specs/stories/<story_id>/`
- Create technical plan → `plans/`
- Generate task tracker → `specs/stories/<story_id>/tasks.yaml` (one task per file to create/modify, each with `status: pending`)
- Validate against guardrails — fix violations automatically
- **Update state**: write `stage: phase_2.5`, `last_completed: "2.4 - Plan created"`
- Git commit: `pdlc: Phase 2.4 — plan created`
- Print: `✅ 2.4: Plan created (N tasks in tasks.yaml)`

**Step 2.5: Implement**
- Read EDR design + patterns + plan
- Read `specs/stories/<story_id>/tasks.yaml` for the task list
- Generate code with `@spec` anchors and XML docs
- **After each file is generated**, update `tasks.yaml`: set task `status: "completed"`, `completed_at: "<TIMESTAMP>"`
- Update `docs/API-REFERENCE.md` and `docs/DATA-MODELS.md`
- If `--skip-build` was NOT specified:
  - Run: `dotnet build --verbosity minimal`
  - If build succeeds, run: `dotnet test --verbosity minimal`
  - If build fails, print: `⚠️ Build failed. Consider re-running with --skip-build. Continuing without test validation.`
- If `--skip-build` was specified:
  - Print: `⏭️ 2.5: Build/test skipped (--skip-build)`
- **Update state**: write `stage: phase_3.1`, `last_completed: "2.5 - Code implemented"`
- Git commit: `pdlc: Phase 2.5 — code implemented`
- Print: `✅ 2.5: Code generated — N/N tasks completed`

### Phase 3 — Test & Quality

**Step 3.1: Generate tests**
- If `--skip-build` or `--skip-tests` was specified:
  - Still generate test files from BRD acceptance criteria + EDR edge cases (from `specs/stories/<story_id>/`)
  - Add `@spec:BRD-*` anchors
  - Do NOT run `dotnet test` — just save the test files
  - Print: `⏭️ 3.1: Tests generated but not executed (--skip-build)`
- Otherwise:
  - Generate tests from BRD acceptance criteria + EDR edge cases (from `specs/stories/<story_id>/`)
  - Add `@spec:BRD-*` anchors
  - Run tests with coverage: `dotnet test --collect:"XPlat Code Coverage" --verbosity normal`
  - Parse `TestResults/*/coverage.cobertura.xml` for line-rate percentage
  - Read threshold from `.pdlc/guardrails.yaml` → `testing.min_coverage` (default: 80%)
  - If coverage < threshold, generate additional tests to improve coverage
  - Print: `✅ 3.1: N tests generated (X% BRD coverage, Y% code coverage)`
- **Update state**: write `stage: phase_3.2`, `last_completed: "3.1 - Tests generated"`
- Git commit: `pdlc: Phase 3.1 — tests generated`

**Step 3.2: Quality loop** (max 3 iterations)
- For each iteration, run ONLY the tools that are available:
  1. AI code review: Run `ocr review` in the terminal. If the command fails with "not recognized" or "not found" error, SKIP and note "⏭️ OCR not installed". Otherwise process the output normally.
  2. SonarQube + BlackDuck: Call pdlc-scans MCP `scan_all`. If the MCP server is not registered or returns connection error, SKIP and note "⏭️ Scans not configured". Otherwise process results normally.
  3. If `--skip-scans` specified, skip step 2
  4. Spec drift: Search for `@spec:` anchors in code, verify referenced docs in `specs/stories/` exist
  5. **Add all findings to `specs/stories/<story_id>/tasks.yaml`** under `findings` section (deduplicate by file+line)
  6. Fix Critical + Major findings. **After each fix**, update `tasks.yaml`: set `status: "completed"`, `completed_at`
  7. If `--skip-build` NOT specified: re-run tests — revert if broken, mark reverted findings as `status: "reverted"`
  8. If NO tools were available (OCR missing + scans not configured), just run spec drift check and proceed
  9. Repeat until clean or max iterations reached
- **Update state**: write `stage: phase_4.1`, `last_completed: "3.2 - Quality loop done"`
- Git commit after each iteration: `pdlc: Phase 3.2 — quality loop iteration N`
- Print: `✅ 3.2: Quality loop done (N iterations, X findings fixed, Y skipped) — see tasks.yaml`
- **On failure** (only for blocking issues like license violations): write `stage: phase_3.2_failed`, `failure_reason: "<reason>"`
- **Do NOT fail** just because a tool is unavailable — skip it and continue

### Phase 4 — Final Report & Stop

**Step 4.1: Final Report**

Read `specs/stories/<story_id>/tasks.yaml` and print a complete summary:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
AI-PDLC Pipeline Complete — Story #<STORY_ID>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Docs (approved):
  ✅ BRD: specs/stories/<ID>/BRD-<ID>.md
  ✅ ARD: specs/stories/<ID>/ARD-<ID>.md
  ✅ EDR: specs/stories/<ID>/EDR-<ID>.md

Implementation Tasks:
  ✅ TASK-001: <description> → completed
  ✅ TASK-002: <description> → completed
  ✅ TASK-003: <description> → completed
  (list all from tasks.yaml → tasks section)

Findings (AI Review + Scans):
  ✅ FIX-001: <desc> [critical/ocr] → fixed
  ✅ FIX-002: <desc> [major/sonarqube] → fixed
  ⏭️ FIX-003: <desc> [minor/ocr] → skipped
  (list all from tasks.yaml → findings section)

Quality Gates:
  Tests:          ✅ passing (or ⏭️ --skip-build)
  Code coverage:  ✅ 85% (or ⏭️ --skip-build)
  Spec drift:     ✅ none
  AI review:      ✅ 0 critical/major remaining
  Scans:          ✅ 0 critical/high remaining (or ⏭️ not configured)
  BRD coverage:   ✅ all acceptance criteria have tests

Summary:
  Tasks:     N/N completed
  Fixed:     X findings
  Skipped:   Y findings (minor)
  Branch:    feature/story-<ID>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ Ready for PR. Run: /pdlc-pr
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

- **Update state**: write `stage: ready_for_pr`, `last_completed: "4.1 - Final report"`
- Git commit: `pdlc: Phase 4.1 — quality complete, ready for PR`
- **STOP HERE** — do NOT auto-create PR. User runs `/pdlc-pr` manually.

---

## STANDALONE MODE

Triggered by: `/pdlc-ship "story description"` or `/pdlc-ship Story #<ID>` (no `--orchestrate` flag).
Runs all phases (1-4) in one repo.

Same as Orchestration Phase 1 (analyze, BRD/ARD) + Service Phase 2-4, but no multi-repo handoff.
EDR is generated after indexing (Step 2.2), not in Phase 1.

Three stop points:
1. After BRD + ARD generation → STOP for review
2. After EDR generation → STOP for review
3. After quality loop → STOP with final report (user runs `/pdlc-pr`)
After both docs approved → automated Phase 2.3 through 4.1 (final report)

---

## HOTFIX MODE

Triggered by: `/pdlc-ship --hotfix "fix description"` or `/pdlc-ship --hotfix Story #<ID>`

Skips BRD/ARD/EDR entirely. No doc review stops. Minimal pipeline:
1. Fetch story from Azure DevOps
2. Create branch: `git checkout -b hotfix/story-<ID>`
3. Implement fix directly (reads patterns only, no specs)
4. Run tests
5. Quality loop (AI review + scans, 1 iteration only)
6. STOP with final report — user runs `/pdlc-pr`

For one-line bug fixes, config changes, dependency updates.

---

## Resume After Failure

If the pipeline stops mid-way (error, license violation, etc.):

1. Fix the issue manually
2. Run:
   ```
   /pdlc-ship --continue
   ```
3. It reads `specs/stories/<STORY_ID>/pipeline-state.yaml`, sees `stage: phase_3.2_failed`
4. Resumes from Phase 3.2 (doesn't re-run Phase 2)

If stopped at a review point (`phase_1.2_review` or `phase_2.2_review`):
1. Review and edit the docs
2. Run `/pdlc-approve`
3. Run `/pdlc-ship --continue`

---

## When to STOP (even in automated mode)

- Docs not approved → STOP (review required)
- Quality loop complete → STOP with final report (user runs `/pdlc-pr`)
- Tests fail after 2 fix attempts → STOP
- License violation found → STOP (never auto-fix)
- Azure DevOps MCP unreachable → STOP
- Uncommitted changes in working directory → STOP

When stopped, update `specs/stories/<STORY_ID>/pipeline-state.yaml` with the failure point:
```yaml
stage: phase_X.Y_failed
failure_reason: "<actual reason>"
```

Show (with ACTUAL values from this run):
```
❌ Pipeline stopped at Phase X.Y (<phase name>)
   Reason: <actual failure reason>
   Action: Fix manually, then re-run /pdlc-ship --continue
   Branch: feature/story-<USER_STORY_ID> (rollback: git reset --hard HEAD~1)
```

## Rules
- NEVER skip the review stops — BRD/ARD and EDR MUST be reviewed
- NEVER proceed to coding without `docs_approved: true`
- NEVER skip the quality loop
- NEVER auto-fix license violations
- NEVER auto-create PR — always stop with final report, user runs `/pdlc-pr`
- ALWAYS save docs per-story in `specs/stories/<story_id>/`
- ALWAYS track tasks and findings in `specs/stories/<story_id>/tasks.yaml`
- ALWAYS create a feature branch before making changes
- ALWAYS commit after each phase (enables rollback)
- ALWAYS extract patterns from the SERVICE repo, not orchestration
- ALWAYS generate EDR in the service repo after seeing actual code
- In automated mode (after approval): fix findings without asking, up to 3 iterations
