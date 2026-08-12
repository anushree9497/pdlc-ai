---
mode: agent
description: "Full quality loop — OCR + SonarQube + BlackDuck + drift → fix → repeat until clean → final report."
---

# PDLC Quality Loop

Execute all steps automatically. Do NOT ask for permission to read files, run terminal commands, or make changes. Just do it. Do NOT auto-create PR.

## Steps

1. **Get story ID** from `specs/stories/*/pipeline-state.yaml`. Load `specs/stories/<ID>/tasks.yaml`.

2. **Loop** (max 3 iterations):

   a. **OCR**: Run `ocr review`. Skip if command not found.
   b. **Scans**: Call pdlc-scans MCP `scan_all`. Skip if not configured.
   c. **Spec drift**: Verify `@spec:` anchors reference existing docs.
   d. **Log findings**: Append to `tasks.yaml` → `findings` section. Deduplicate by file+line.
   e. **Fix**: Critical + Major only. Follow `.pdlc/patterns.yaml`. Update `tasks.yaml` status after each fix.
   f. **Test**: `dotnet test --no-build`. Revert fixes that break tests (mark `status: "reverted"`).
   g. **Check**: If zero pending Critical/Major → done.

3. **Final Report**: Show all tasks + findings with status, quality gates (tests, coverage, drift, review, scans), totals.

**STOP** — do NOT create PR. Print: "Ready for PR. Run `/pdlc-pr`."

## Rules
- Never auto-fix license violations — flag only
- Never auto-create PR
- Max 3 iterations
- Revert fixes that break tests
