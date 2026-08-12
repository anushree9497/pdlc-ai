---
mode: agent
description: "Review and approve BRD/ARD/EDR docs. Sets docs_approved in pipeline state. Appends to master docs."
---

# Approve Design Documents

Mark story-level BRD/ARD/EDR as reviewed and approved. This unlocks the automated pipeline (Phase 2-4).

## Usage

```
/pdlc-approve                    ← approve all docs for current story
/pdlc-approve --doc BRD          ← approve only BRD
/pdlc-approve --doc EDR          ← approve only EDR (after Phase 2.2)
```

## Instructions

**IMPORTANT**: Execute all steps without asking for confirmation. Approve the docs, update state, and commit directly.

1. **Detect story ID** — read from `specs/stories/<story_id>/pipeline-state.yaml` or ask the user.

2. **Find story docs** — look in `specs/stories/<story_id>/`:
   - `BRD-<story_id>.md`
   - `ARD-<story_id>.md`
   - `EDR-<story_id>-<service-name>.md` (may not exist yet in orchestration)

3. **Show document summary**:

   ```
   Documents for Story #<STORY_ID>
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

   📄 BRD-<STORY_ID>.md (Business Requirements)
      Acceptance Criteria: <list from actual doc>
      Impacted Services: <from actual doc>

   📄 ARD-<STORY_ID>.md (Architecture Decisions)
      Decisions: <count and list from actual doc>

   📄 EDR-<STORY_ID>-<SERVICE>.md (Engineering Design)
      <status: found or ⏳ Not yet generated>

   Status: BRD ⬜  ARD ⬜  EDR ⏳
   ```

4. **Approve immediately** — the user explicitly ran `/pdlc-approve`, so this IS their approval. Do NOT ask "Have you reviewed?" or present A/B/C options. Just approve and continue.

   If `--doc` flag was passed (e.g., `--doc BRD`), approve only that doc.
   If no flag, approve all available docs.

5. **On approval** — update `specs/stories/<story_id>/pipeline-state.yaml`:

   For BRD + ARD approval (orchestration/standalone):
   ```yaml
   brd_approved: true
   ard_approved: true
   brd_approved_at: "2026-08-08T09:00:00"
   ard_approved_at: "2026-08-08T09:00:00"
   docs_approved: false          # true only when ALL docs (incl EDR) are approved
   ```

   For EDR approval (service repo, after Phase 2.2):
   ```yaml
   edr_approved: true
   edr_approved_at: "2026-08-08T09:30:00"
   docs_approved: true           # now ALL docs are approved
   ```

6. **Append to master docs** — after approval, append a section to the master:

   For **BRD**: append to `specs/BRD-master.md`:
   ```markdown
   ---
   ## Story #<STORY_ID> — <actual story title>
   *Approved: <today's date> | Source: specs/stories/<STORY_ID>/BRD-<STORY_ID>.md*

   <content from actual BRD file>
   ```

   For **ARD**: append to `specs/ARD-master.md`:
   ```markdown
   ---
   ## ADR: <actual decision title> (Story #<STORY_ID>)
   *Approved: <today's date> | Source: specs/stories/<STORY_ID>/ARD-<STORY_ID>.md*

   <content from actual ARD file>
   ```

   For **EDR**: append to `specs/EDR-master.md`:
   ```markdown
   ---
   ## Story #<STORY_ID> — <service name> Design
   *Approved: <today's date> | Source: specs/stories/<STORY_ID>/EDR-<STORY_ID>-<service>.md*

   <content from actual EDR file>
   ```

   If master files don't exist, create them with a header:
   ```markdown
   # Business Requirements Document (Master)
   
   Living document — each approved story's requirements are appended below.
   Individual story docs: `specs/stories/<story_id>/`
   ```

7. **Publish approved docs to wiki** via Azure DevOps MCP `wiki_upsert_page`:
   - path: `PDLC/<STORY_ID>/BRD` (individual)
   - path: `PDLC/Master/BRD` (master, updated)

8. **Git commit**:
   ```bash
   git add specs/ specs/stories/<story_id>/pipeline-state.yaml
   git commit -m "pdlc: docs approved for story #<ID>"
   ```

9. **Print next step** (use actual story ID and service name):

    If BRD + ARD approved (orchestration — multiple services):
    ```
    ✅ BRD + ARD approved for Story #<STORY_ID>
       Master docs updated: specs/BRD-master.md, specs/ARD-master.md
       Wiki synced.

       Next steps:
         Manual:    /pdlc-tasks              → create sub-tasks, then open each service
         Automated: /pdlc-ship Story #<STORY_ID> --orchestrate
    ```

    If BRD + ARD + EDR approved (standalone — single repo):
    ```
    ✅ All docs approved for Story #<STORY_ID>
       Master docs updated.
       Wiki synced.

       Next steps:
         Manual:    /pdlc-specify            → define requirements from approved docs
         Automated: /pdlc-ship Story #<STORY_ID> --continue
    ```

    If EDR approved (service repo):
    ```
    ✅ EDR approved for Story #<STORY_ID> (<service_name>)
       Master docs updated: specs/EDR-master.md
       Wiki synced.

       Next steps:
         Manual:    /pdlc-specify            → define requirements from approved docs
         Automated: /pdlc-ship --continue    → runs specify → plan → implement → test → PR
    ```

## Rules
- Running /pdlc-approve IS the explicit approval — do NOT ask for additional confirmation
- NEVER modify the content of docs during approval — only set status flags
- ALWAYS append to master docs on approval
- ALWAYS publish to wiki on approval
- ALWAYS commit the approval state to git
