---
mode: agent
description: "PDLC pipeline. Doc generation stops for review. After /pdlc-approve, coding → PR runs automatically."
---

# PDLC Pipeline (Docs Reviewed, Coding Automated)

**CRITICAL**: All `<USER_STORY_ID>`, `<SERVICE_NAME>`, and `<TASK_ID>` placeholders below must be replaced with ACTUAL values from the user's input. NEVER use example/placeholder values as real data.

Two-phase pipeline:
1. **Phase 1 (AI-assisted, human-reviewed)**: Generate BRD/ARD/EDR → STOP for review → user approves
2. **Phase 2-4 (fully automated)**: Specify → Plan → Implement → Test → Quality → PR

## Usage

The user provides a story description or ID after this command. Use EXACTLY what the user typed — do NOT substitute example values.

Examples of how users invoke this command:
- `/pdlc-ship Story #4521` — with a work item ID
- `/pdlc-ship "As a user I want to export reports as PDF"` — natural language
- `/pdlc-ship Story #4521 --approved` — docs already approved
- `/pdlc-ship Story #4521 --hotfix` — skip docs for small changes

**IMPORTANT**: Use the user's actual story description/ID throughout. Generate a unique story ID from the description if no ID is given.

## Auto-Detection (no flags needed for mode)

The command reads files on disk to decide which mode to run:

| What it finds | Mode | Runs |
|--------------|------|------|
| `.pdlc/service-registry.yaml` with 2+ services, no `pipeline-state.yaml`, AND analysis shows child services affected | **Orchestration** | Phase 1 only |
| `.pdlc/service-registry.yaml` with 2+ services, but analysis shows changes ONLY in this repo (no child services affected) | **Standalone** | Phase 1-4 (self-only) |
| `.pdlc/pipeline-state.yaml` exists + `specs/stories/<id>/BRD-*.md` exists | **Service** | Phase 2-4 |
| No registry or single-service registry, no pipeline state | **Standalone** | Phase 1-4 |
| `--hotfix` flag | **Hotfix** | Implement + test + scan + PR (skip docs) |

## Approval Check

Before running Phase 2.3+ (specify, plan, implement):
1. Read `.pdlc/pipeline-state.yaml`
2. Check `docs_approved: true`
3. If NOT approved AND no `--approved` flag → STOP:
   ```
   ❌ Documents not yet approved.
   Review docs in specs/stories/<USER_STORY_ID>/, then run:
     /pdlc-approve
   After approval, re-run:
     /pdlc-ship Story #<USER_STORY_ID> --approved
   ```
4. If `--approved` flag is passed, set `docs_approved: true` in pipeline state.

## Stale State Cleanup

Before starting, check for leftover state from a previous run:

1. Read `.pdlc/pipeline-state.yaml` (if exists).
2. If `story_id` in the file does NOT match the story the user provided → stale state.
3. Clean up:
   ```
   ⚠️ Found state from a previous story (#<OLD_ID>). Cleaning up...
   - Previous story docs preserved in specs/stories/<OLD_ID>/
   - Cleared .pdlc/pipeline-state.yaml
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

**After EVERY step**, update `.pdlc/pipeline-state.yaml` by writing to the file.
This is how resume works — if the chat crashes, the state is on disk.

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
| Step 4.1 Gates | `phase_4.2` |
| Step 4.2 PR created | `completed` |
| Any failure | `phase_X.Y_failed` |

When **resuming**, read `stage` and skip to that phase. Example:
- `stage: phase_3.1` → skip Phase 2, start at Phase 3.1
- `stage: phase_2.2_review` → docs pending review, remind user to run `/pdlc-approve`
- `stage: phase_3.2_failed` → retry Phase 3.2

---

## ORCHESTRATION MODE

Detected when: service registry has 2+ services AND no pipeline-state.yaml AND analysis (Step 1.1) finds that child services are affected.

**IMPORTANT**: If Step 1.1 analysis determines that ALL changes are in the orchestration repo itself (no child services affected), switch to **STANDALONE MODE** instead. Print: "ℹ️ Changes are only in this repo — running standalone mode (no service handoff needed)."

### Phase 1 — Analyze & Design (stops for review)

**Step 1.1: Analyze**
- Read `.pdlc/service-registry.yaml`
- Fetch story details from Azure DevOps MCP (if work item ID given)
- Identify affected services and impact level
- Create `specs/stories/<story_id>/` folder
- **Update state**: write `stage: phase_1.2` to `.pdlc/pipeline-state.yaml`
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
    /pdlc-ship Story #<USER_STORY_ID>
  
  Services to complete:
    (list actual affected services from Step 1.1 analysis)
  ```

---

## SERVICE MODE

Detected when: `.pdlc/pipeline-state.yaml` exists AND `specs/stories/<id>/BRD-*.md` exists.

The service chat has NO memory of the orchestration chat. It knows what to do purely from the files on disk.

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
   3. Then re-run: /pdlc-ship Story #<USER_STORY_ID> --approved
```
- **STOP HERE** — do not proceed to coding until EDR is approved.
- If `--approved` flag was passed, check if `docs_approved: true`. If not, still STOP.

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
- Validate against guardrails — fix violations automatically
- **Update state**: write `stage: phase_2.5`, `last_completed: "2.4 - Plan created"`
- Git commit: `pdlc: Phase 2.4 — plan created`
- Print: `✅ 2.4: Plan created (8 files, 3 modified)`

**Step 2.5: Implement**
- Read EDR design + patterns + plan
- Generate code with `@spec` anchors and XML docs
- Update `docs/API-REFERENCE.md` and `docs/DATA-MODELS.md`
- Run tests: `dotnet test --verbosity minimal`
- **Update state**: write `stage: phase_3.1`, `last_completed: "2.5 - Code implemented"`
- Git commit: `pdlc: Phase 2.5 — code implemented`
- Print: `✅ 2.5: Code generated (5 files, 8 tests, all passing)`

### Phase 3 — Test & Quality

**Step 3.1: Generate tests**
- Generate tests from BRD acceptance criteria + EDR edge cases (from `specs/stories/<story_id>/`)
- Add `@spec:BRD-*` anchors
- Run tests
- **Update state**: write `stage: phase_3.2`, `last_completed: "3.1 - Tests generated"`
- Git commit: `pdlc: Phase 3.1 — tests generated`
- Print: `✅ 3.1: 12 tests generated (100% BRD coverage)`

**Step 3.2: Quality loop** (max 3 iterations)
- For each iteration, run ONLY the tools that are available:
  1. AI code review: try `ocr review` — if `ocr` command not found, SKIP with note "⏭️ OCR not installed"
  2. SonarQube + BlackDuck: try pdlc-scans MCP `scan_all` — if MCP not available or scans not configured, SKIP with note "⏭️ Scans not configured"
  3. Spec drift: Search for `@spec:` anchors in code, verify referenced docs in `specs/stories/` exist
  4. Fix Critical + Major findings from whatever tools DID run
  5. Re-run tests — revert if broken
  6. If NO tools were available (OCR missing + scans not configured), just run spec drift check and proceed
  7. Repeat until clean or max iterations reached
- **Update state**: write `stage: phase_4.1`, `last_completed: "3.2 - Quality loop done"`
- Git commit after each iteration: `pdlc: Phase 3.2 — quality loop iteration N`
- Print: `✅ 3.2: Quality loop done (N iterations, X fixed, Y remaining)`
- **On failure** (only for blocking issues like license violations): write `stage: phase_3.2_failed`, `failure_reason: "<reason>"`
- **Do NOT fail** just because a tool is unavailable — skip it and continue

### Phase 4 — Ship

**Step 4.1: Final gates** (run what's available)
- Tests passing → must pass (REQUIRED)
- Spec drift → must pass (REQUIRED)
- Spec lint → warn only
- AI code review (`ocr`) → no critical (SKIP if not installed)
- Scans (SonarQube/BlackDuck) → no critical/high (SKIP if not configured)
- BRD test coverage → must pass (REQUIRED)
- Docs updated → warn only
- Mark skipped gates as "⏭️ skipped (tool not available)" in the output
- A gate that was skipped does NOT count as failed
- **Update state**: write `stage: phase_4.2`, `last_completed: "4.1 - All gates passed"`
- **On failure** (only REQUIRED gates): write `stage: phase_4.1_failed`, `failure_reason: "<which gate failed>"`

**Step 4.2: Create PR**
- Push branch: `git push -u origin feature/story-<ID>`
- Copy docs from `specs/stories/<story_id>/` to `docs/`
- Generate PR description with gate results
- Include links to approved BRD/ARD/EDR in `specs/stories/<story_id>/`
- Create PR via Azure DevOps MCP
- Link work item (read task ID from `.pdlc/pipeline-state.yaml`)
- **Update state**: write `stage: completed`, `pr_id: "<PR_NUMBER>"`, `last_completed: "4.2 - PR created"`
- Git commit: `pdlc: Phase 4.2 — PR created`
- Print: `✅ 4.2: PR #567 created`

### Final Summary

Print a summary using the ACTUAL values from this run (story ID, service name, file counts, etc.):

```
AI-PDLC Pipeline Complete (<service_name>)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Story: #<actual_id> — <actual_title>
Mode: Automated (docs reviewed)

Docs (approved):
  ✅ BRD, ARD, EDR in specs/stories/<actual_id>/

Phase 2 — Develop
  ✅ Patterns, Specs, Plan, Code — counts from actual run

Phase 3 — Quality
  ✅ Tests, AI Review, Scans, Drift — results from actual run

Phase 4 — Ship
  ✅ PR created (if applicable)
```

---

## STANDALONE MODE

Detected when: no service registry (or single service) AND no pipeline state.
Runs all phases (1-4) in one repo.

Same as Orchestration Phase 1 (analyze, BRD/ARD) + Service Phase 2-4, but no multi-repo handoff.
EDR is generated after indexing (Step 2.2), not in Phase 1.

Two review stops still apply:
1. After BRD + ARD generation → STOP for review
2. After EDR generation → STOP for review
3. After both approved → automated Phase 2.3-4

---

## HOTFIX MODE

```
/pdlc-ship Story #<USER_STORY_ID> --hotfix
```

Skips BRD/ARD/EDR entirely. No review stops. Minimal pipeline:
1. Fetch story from Azure DevOps
2. Create branch: `git checkout -b hotfix/story-<ID>`
3. Implement fix directly (reads patterns only, no specs)
4. Run tests
5. Quality loop (AI review + scans, 1 iteration only)
6. Create PR

For one-line bug fixes, config changes, dependency updates.

---

## Resume After Failure

If the pipeline stops mid-way (error, license violation, etc.):

1. Fix the issue manually
2. Run the same command again:
   ```
   /pdlc-ship Story #<USER_STORY_ID> --approved
   ```
3. It reads `.pdlc/pipeline-state.yaml`, sees `stage: phase_3.2_failed`
4. Resumes from Phase 3.2 (doesn't re-run Phase 2)

If stopped at a review point (`phase_1.2_review` or `phase_2.2_review`):
1. Review and edit the docs
2. Run `/pdlc-approve`
3. Re-run `/pdlc-ship Story #<USER_STORY_ID> --approved`

---

## When to STOP (even in automated mode)

- Docs not approved → STOP (review required)
- Tests fail after 2 fix attempts → STOP
- Blocking gate fails after retry → STOP
- License violation found → STOP (never auto-fix)
- Azure DevOps MCP unreachable → STOP
- Uncommitted changes in working directory → STOP

When stopped, update `.pdlc/pipeline-state.yaml` with the failure point:
```yaml
stage: phase_X.Y_failed
failure_reason: "<actual reason>"
```

Show (with ACTUAL values from this run):
```
❌ Pipeline stopped at Phase X.Y (<phase name>)
   Reason: <actual failure reason>
   Action: Fix manually, then re-run /pdlc-ship Story #<USER_STORY_ID> --approved
   Branch: feature/story-<USER_STORY_ID> (rollback: git reset --hard HEAD~1)
```

## Rules
- NEVER skip the review stops — BRD/ARD and EDR MUST be reviewed
- NEVER proceed to coding without `docs_approved: true`
- NEVER skip the quality loop
- NEVER auto-fix license violations
- NEVER create PR if any blocking gate fails
- ALWAYS save docs per-story in `specs/stories/<story_id>/`
- ALWAYS create a feature branch before making changes
- ALWAYS commit after each phase (enables rollback)
- ALWAYS extract patterns from the SERVICE repo, not orchestration
- ALWAYS generate EDR in the service repo after seeing actual code
- In automated mode (after approval): fix findings without asking, up to 3 iterations
