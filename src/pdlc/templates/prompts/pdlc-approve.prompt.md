---
mode: agent
description: "Approve BRD/ARD/EDR documents and update pipeline state."
---

# PDLC Approve

Execute all steps automatically. Do NOT ask for permission to read files, run terminal commands, or make changes. Just do it. Running this command IS the approval.

## Steps

1. **Detect story**: Read `specs/stories/*/pipeline-state.yaml` or get from user.

2. **Check docs exist** in `specs/stories/<ID>/`:
   - BRD-*.md, ARD-*.md → mark `brd_approved: true`, `ard_approved: true`
   - EDR-*.md (if exists) → mark `edr_approved: true`
   - If `--doc EDR` flag → approve only EDR

3. **Update pipeline state**: Set `docs_approved: true` when all required docs are approved.

4. **Append to master docs**: Read each approved doc, extract key sections, append to `specs/BRD-master.md`, `specs/ARD-master.md`, `specs/EDR-master.md` under a `## Story #<ID>` heading.

5. **Sync to Wiki** via Azure DevOps MCP (if available): Update master wiki pages.

6. **Do NOT commit** — commits happen at `/pdlc-pr`.

7. **Next**: 
   - If all docs approved (standalone): "Run `/pdlc-specify`"
   - If BRD+ARD approved (orchestration): "Run `/pdlc-tasks` to create sub-tasks"
   - If EDR approved (service repo): "Run `/pdlc-ship --continue` or `/pdlc-specify`"
