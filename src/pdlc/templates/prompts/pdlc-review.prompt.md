---
mode: agent
description: "Run AI code review (Open Code Review), add findings to task tracker, fix each one, re-review until clean."
---

# AI Code Review (Review → Fix → Re-review Loop)

Run Open Code Review, log findings to `tasks.yaml`, fix them one by one, then re-review. Repeats until no Critical/Major findings remain.

## Instructions

**IMPORTANT**: Execute all steps without asking for confirmation. Run the review, add findings, fix them, and re-review automatically.

1. **Get story context** — read `specs/stories/<story_id>/pipeline-state.yaml` to get the story ID. Read `specs/stories/<story_id>/tasks.yaml` (create it if missing with empty `tasks: []` and `findings: []`).

2. **Run AI code review** — execute in terminal:
   ```bash
   ocr review
   ```
   Only if the terminal returns "not recognized" or "command not found", stop:
   ```
   ❌ OCR not installed. Install: npm install -g @alibaba-group/open-code-review
   ```

3. **Parse and log findings** — for each finding from OCR output:
   - Append to `specs/stories/<story_id>/tasks.yaml` under `findings`:
     ```yaml
     findings:
       - id: "FIX-001"
         type: "ocr-finding"
         severity: "critical"
         category: "Security"
         description: "SQL injection via string concatenation"
         file: "src/Controllers/UserController.cs"
         line: 45
         status: "pending"
         completed_at: ""
     ```
   - Use incrementing IDs (FIX-001, FIX-002, etc.). If findings already exist, continue from the last ID.
   - Deduplicate: skip if same file+line+description already exists.

4. **Show findings summary**:
   ```
   AI Code Review — Findings Added to tasks.yaml
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   🔴 Critical (1):  FIX-001: SQL injection (UserController.cs:45)
   🟠 Major (2):     FIX-002: Missing CancellationToken (AuthService.cs:112)
                      FIX-003: Null reference (PaymentService.cs:78)
   🟡 Minor (1):     FIX-004: Magic number (OrderRepository.cs:23)
   
   Fixing Critical + Major findings...
   ```

5. **Fix each Critical + Major finding** — process one at a time:
   - Read the finding from `tasks.yaml`
   - Edit the code to fix it
   - Follow `.pdlc/patterns.yaml` patterns
   - Read `specs/stories/<story_id>/EDR-*.md` to ensure fix doesn't violate design
   - Do NOT change business logic — only fix the flagged issue
   - Update `tasks.yaml`: set `status: "completed"`, `completed_at: "<TIMESTAMP>"`
   - Print: `✅ FIX-00N: <description> → fixed`
   - Mark Minor/Info findings as `status: "skipped"` (not auto-fixed)

6. **Re-review** — after all fixes applied, run `ocr review` again:
   - If NEW Critical/Major findings appear → add them to `tasks.yaml` with new IDs, fix them
   - Repeat this loop (max 3 iterations total)
   - If no new Critical/Major findings → loop complete

7. **Final report**:
   ```
   AI Review Complete
   ━━━━━━━━━━━━━━━━━━
   Iterations: 2
   Total findings: 6
   
   Fixed (4):
     ✅ FIX-001: SQL injection → fixed
     ✅ FIX-002: Missing CancellationToken → fixed
     ✅ FIX-003: Null reference → fixed
     ✅ FIX-005: New finding from fix → fixed
   
   Skipped (2 minor):
     ⏭️ FIX-004: Magic number
     ⏭️ FIX-006: Naming convention
   
   All Critical/Major findings resolved.
   ```

8. Next: "Run `/pdlc-scan` for SonarQube/BlackDuck, or `/pdlc-pr` to create PR."

## Context Files
- `specs/stories/<story_id>/tasks.yaml` — task tracker (findings added here)
- `.pdlc/patterns.yaml` — coding patterns (fixes must follow)
- `specs/stories/<story_id>/EDR-*.md` — design (fixes must not violate)

## Rules
- Critical findings MUST be fixed before PR
- NEVER change business logic while fixing review findings
- NEVER suppress warnings without user approval
- License/legal findings: flag only, never auto-fix
- Max 3 review-fix iterations to prevent infinite loops
- ONE `tasks.yaml` per story — all findings go into the same file
