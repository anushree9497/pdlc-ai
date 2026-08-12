---
mode: agent
description: "Full quality loop — AI review + scans → add to tasks → fix each → re-run until clean → final report."
---

# Quality Loop (Review + Scan + Fix + Repeat)

Run AI code review + SonarQube/BlackDuck scans, log all findings to `tasks.yaml`, fix them one by one, re-run until clean. Stops with a final report — does NOT auto-create PR.

## Instructions

**IMPORTANT**: Execute all steps without asking for confirmation. Run reviews, scans, fix findings, and re-run automatically. Do NOT ask "should I fix this?" — fix all Critical + Major findings directly.

1. **Get story context** — read `specs/stories/<story_id>/pipeline-state.yaml` to get the story ID. Read `specs/stories/<story_id>/tasks.yaml` (create it if missing with empty `tasks: []` and `findings: []`).

2. **Iteration loop** (max 3 iterations):

   For each iteration:

   ### Step A: Run all review tools

   a. **AI Code Review** — run in terminal:
   ```bash
   ocr review
   ```
   Process output. Only if terminal returns "not recognized" or "command not found", skip: `⏭️ OCR not installed`

   b. **SonarQube + BlackDuck** — call **pdlc-scans MCP** tool `scan_all`.
   Only if MCP server not registered or returns connection error, skip: `⏭️ Scans not configured`

   c. **Spec drift** — search for `@spec:` anchors in code, verify referenced docs in `specs/stories/` exist.

   If BOTH OCR and scans failed to run, just do spec drift check and proceed to final report.

   ### Step B: Log all findings to tasks.yaml

   Append each finding to `specs/stories/<story_id>/tasks.yaml` under `findings`:
   ```yaml
   findings:
     - id: "FIX-001"
       type: "ocr-finding"
       severity: "critical"
       description: "SQL injection"
       file: "src/Controllers/UserController.cs"
       line: 45
       status: "pending"
     - id: "FIX-002"
       type: "sonarqube-finding"
       severity: "major"
       description: "Code smell: method too long"
       file: "src/Services/OrderService.cs"
       line: 89
       status: "pending"
     - id: "FIX-003"
       type: "blackduck-finding"
       severity: "critical"
       description: "CVE-2024-1234 in Newtonsoft.Json 12.0.1"
       file: "*.csproj"
       status: "pending"
   ```
   - `type`: `ocr-finding`, `sonarqube-finding`, `blackduck-finding`, or `drift-finding`
   - Deduplicate: skip if same file+line+description already exists in `tasks.yaml`
   - Continue IDs from last existing finding

   ### Step C: Show combined findings

   ```
   Iteration 1/3 — Combined Findings
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   Source         Critical  Major  Minor
   AI Review (OCR)     1      2      1
   SonarQube           0      1      3
   BlackDuck           1      0      0
   Spec drift          0      0      0
   ─────────────────────────────────────
   Total               2      3      4
   
   Fixing Critical + Major findings...
   ```

   ### Step D: Fix each Critical + Major finding (one by one)

   For each finding with severity Critical or Major and status `pending`:
   - Read the finding details from `tasks.yaml`
   - Edit the code to fix it
   - Follow `.pdlc/patterns.yaml` patterns
   - Read `specs/stories/<story_id>/EDR-*.md` — fix must not violate design
   - Do NOT change business logic
   - For BlackDuck CVE findings: update NuGet package version in `.csproj`
   - Update `tasks.yaml`: set `status: "completed"`, `completed_at: "<TIMESTAMP>"`
   - Print: `✅ FIX-00N: <description> → fixed`

   For Minor/Info findings: set `status: "skipped"` in `tasks.yaml`
   For License violations: set `status: "flagged"` — NEVER auto-fix

   ### Step E: Verify fixes

   - If `--skip-build` NOT specified: run `dotnet test --no-build --verbosity minimal`
     - If tests fail from a fix → revert that fix, set `status: "reverted"` in `tasks.yaml`, continue
   - Re-check spec drift after fixes

   ### Step F: Check if clean

   - If zero pending Critical/Major findings → DONE, exit loop
   - Otherwise → next iteration (go back to Step A)

   ```
   Iteration 1/3 complete:
     Fixed: FIX-001, FIX-002, FIX-003
     Skipped: FIX-004, FIX-005 (minor)
     Remaining Critical/Major: 0
   ```

3. **Final Report** — show complete summary with all task details:

   ```
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   Quality Loop Complete — Story #<STORY_ID>
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   
   Iterations: 2/3
   
   Implementation Tasks (from /pdlc-plan):
     ✅ TASK-001: Create UserController → completed
     ✅ TASK-002: Add UserService → completed
     ✅ TASK-003: Unit tests → completed
   
   Findings (from reviews + scans):
     ✅ FIX-001: SQL injection [critical/ocr] → fixed
     ✅ FIX-002: Missing CancellationToken [major/ocr] → fixed
     ✅ FIX-003: CVE in Newtonsoft.Json [critical/blackduck] → fixed
     ✅ FIX-004: Method too long [major/sonarqube] → fixed
     ⏭️ FIX-005: Magic number [minor/ocr] → skipped
     ⏭️ FIX-006: Naming convention [minor/sonarqube] → skipped
   
   Summary:
     Tasks completed:    3/3
     Findings fixed:     4
     Findings skipped:   2 (minor)
     Tests:              All passing (or ⏭️ skipped with --skip-build)
     Spec drift:         None
   
   ✅ Ready for PR
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   
   Next: Run /pdlc-pr to create the pull request.
   ```

**STOP HERE** — do NOT auto-create PR. The user will run `/pdlc-pr` manually.

## Context Files
- `specs/stories/<story_id>/tasks.yaml` — single task tracker per story
- `.pdlc/patterns.yaml` — coding patterns (fixes must follow)
- `specs/stories/<story_id>/EDR-*.md` — design (fixes must not violate)
- `.pdlc/guardrails.yaml` — quality thresholds

## Rules
- Critical findings MUST be fixed
- NEVER change business logic while fixing
- NEVER auto-fix license violations — flag only
- NEVER auto-create PR — stop with final report
- Max 3 iterations to prevent infinite loops
- ONE `tasks.yaml` per story — all tasks + findings in one file
- Deduplicate findings by file+line+description
- After loop, revert fixes that break tests
