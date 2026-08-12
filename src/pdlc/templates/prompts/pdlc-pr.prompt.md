---
mode: agent
description: "Run final gates and create PR with full traceability."
---

# PDLC PR

Execute all gates automatically. Do NOT ask for permission to read files, run terminal commands, or make changes. Just do it. Only stop if a blocking gate fails.

## Gates (run all)

| Gate | Required | How |
|------|----------|-----|
| Tests | Yes (skip with --skip-build) | `dotnet test` |
| Spec drift | Yes | Check `@spec:` anchors match docs in `specs/stories/` |
| BRD test coverage | Yes | Every acceptance criterion has a test |
| Code coverage | Yes (skip with --skip-build) | Check against `guardrails.yaml` threshold |
| AI review | Yes (skip if OCR not installed) | Check no Critical/Major in `tasks.yaml` findings |
| Scans | Yes (skip if not configured) | Check no Critical/High in `tasks.yaml` findings |
| Docs updated | Warn only | Check `docs/API-REFERENCE.md` is current |

Skipped gates = not failed.

## PR Creation

1. Push branch: `git push -u origin feature/story-<ID>`
2. Generate PR description with gate results and links to `specs/stories/<ID>/` docs
3. Create PR via Azure DevOps MCP. Link work item from `pipeline-state.yaml`.
4. Update `pipeline-state.yaml`: `stage: completed`, `pr_id: "<NUMBER>"`.
