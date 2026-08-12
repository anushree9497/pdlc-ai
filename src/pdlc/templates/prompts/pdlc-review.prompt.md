---
mode: agent
description: "AI code review with OCR — add findings to tasks.yaml, fix each, re-review until clean."
---

# PDLC Review

Execute all steps automatically. Do NOT ask for permission to read files, run terminal commands, or make changes. Just do it.

## Steps

1. **Get story ID** from `specs/stories/*/pipeline-state.yaml`. Load `specs/stories/<ID>/tasks.yaml` (create if missing).

2. **Run OCR**: `ocr review` in terminal. If "not recognized" → skip AI review and proceed to step 6.

3. **Log findings**: Append each to `tasks.yaml` under `findings` with `type: "ocr-finding"`, severity, file, line, `status: "pending"`. Deduplicate by file+line.

4. **Fix Critical + Major**: Edit code directly. Follow `.pdlc/patterns.yaml`. Don't change business logic. After each fix → set `status: "completed"` in `tasks.yaml`. Mark Minor as `status: "skipped"`.

5. **Re-review**: Run `ocr review` again. If new Critical/Major → add to `tasks.yaml`, fix. Max 3 iterations.

6. **Report**: Show all findings with status (fixed/skipped). Print count.

7. **Next**: "Run `/pdlc-loop` for scans, or `/pdlc-pr` if ready."
