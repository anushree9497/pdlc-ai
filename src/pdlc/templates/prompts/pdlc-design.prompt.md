---
mode: agent
description: "Analyze story impact, select services, generate BRD/ARD/EDR design documents. First command for any story."
---

# Design Phase — Analyze + Generate Documents

The first command you run for any user story. Analyzes impact, lets you select services (if microservices), and generates BRD/ARD/EDR.

## Usage

```
/pdlc-design "user story description"    ← analyze + generate docs
/pdlc-design Story #<ID>                 ← fetch story from Azure DevOps, then analyze + generate
/pdlc-design --doc EDR                   ← generate only EDR (in service repo, after BRD/ARD approved)
```

## Instructions

**IMPORTANT**: Execute all steps without asking for confirmation. Analyze the story, generate docs, and save files directly. The only place to pause is the service selection prompt in microservices mode (step 5).

1. **Get story input** — use EXACTLY what the user typed. If a work item ID is given, fetch details from Azure DevOps MCP.

2. **Create feature branch** (if not already on one):
   ```bash
   git checkout -b feature/story-<STORY_ID>
   ```
   If already on a `feature/` branch, stay on it.

3. **Create story folder**: `specs/stories/<story_id>/`

4. **If `--doc EDR` flag** — generate only EDR (skip to step 10):
   - Check for BRD + ARD in `specs/stories/<story_id>/`:
     - If found → use them as context for EDR
     - If NOT found → ask: "BRD/ARD not found. Provide the path to the orchestration repo, or should I generate all docs?"
       If user provides path, copy BRD + ARD from `<orchestration_path>/specs/stories/<story_id>/` to this repo's `specs/stories/<story_id>/`.
   - Read existing code (`*.csproj`, `Program.cs`, Controllers/, Services/)
   - Read `.pdlc/patterns.yaml` or `.pdlc/guardrails.yaml` if exists
   - Generate EDR only → save as `specs/stories/<story_id>/EDR-<story_id>-<service-name>.md`
   - Skip to step 13.

5. **Analyze impact** — check if `.pdlc/service-registry.yaml` exists and has multiple services:

   **If YES (microservices repo)**:
   - For each service in the registry, determine:
     - Is this service affected? (YES/NO)
     - Impact: **PRIMARY** (core logic), **SECONDARY** (supporting), **MINOR** (config only)
     - What changes are needed
   - Show the analysis:
     ```
     Story Impact Analysis
     ━━━━━━━━━━━━━━━━━━━━━
     
     | Service | Impact | Changes Needed |
     |---------|--------|---------------|
     | (actual services from registry analysis) |
     
     Proceed with all services? Or select specific ones:
       A) All affected services
       B) Let me pick
     ```
   - If user picks **B**, let them select which services to include.
   - If NO services are affected (changes only in this repo), print:
     ```
     ℹ️ Changes are only in this repo — no child services affected.
     ```
     Proceed as standalone.
   - Save selected services to `specs/stories/<story_id>/pipeline-state.yaml`:
     ```yaml
     affected_services:
       - name: "<service>"
         impact: "PRIMARY"
     ```
   - Generate **BRD + ARD only** (EDR comes later per service).

   **If NO (standalone/single repo)**:
   - Check for existing code (`.cs` files)
   - Generate **BRD + ARD + EDR** all together.

6. **Generate BRD**:
   - Sections: Executive Summary, Business Requirements, Acceptance Criteria (A1, A2...), Impacted Services, Dependencies, Success Metrics.

7. **Generate ARD**:
   - Sections: Decision Title, Status (Proposed/Accepted), Context, Decision, Alternatives Considered, Consequences.

8. **Generate EDR** (only in standalone/service repo, NOT in orchestration):
   - Read existing code first: `*.csproj`, `Program.cs`, Controllers/, Services/
   - Read `.pdlc/patterns.yaml` or `.pdlc/guardrails.yaml` if exists
   - Sections: Overview, Technical Requirements, Architecture (matching existing patterns), Data Model Changes, API Changes, Security Considerations, Testing Strategy.
   - Reference actual file paths and patterns from this repo.

9. **Initialize pipeline state** — write `specs/stories/<story_id>/pipeline-state.yaml`:
   ```yaml
   story_id: "<STORY_ID>"
   story_title: "<actual title>"
   mode: "<standalone|orchestration>"
   stage: "<current stage>"
   docs_approved: false
   ```

10. **Save to story folder**:
    - `specs/stories/<story_id>/BRD-<story_id>.md`
    - `specs/stories/<story_id>/ARD-<story_id>.md`
    - `specs/stories/<story_id>/EDR-<story_id>-<service-name>.md` (if standalone/service)

11. **Publish to Azure DevOps Wiki** via MCP tool `wiki_upsert_page`:
    - path: `PDLC/<STORY_ID>/<DOC_TYPE>`
    - content: exported markdown

12. **Git commit**:
    ```bash
    git add specs/ .pdlc/
    git commit -m "pdlc: design docs generated for story #<STORY_ID>"
    ```

13. **Print next steps**:

    If standalone (all docs generated):
    ```
    📄 Design docs generated for Story #<STORY_ID>:
       specs/stories/<STORY_ID>/BRD-<STORY_ID>.md
       specs/stories/<STORY_ID>/ARD-<STORY_ID>.md
       specs/stories/<STORY_ID>/EDR-<STORY_ID>.md

    ⚠️ These are DRAFTS — review before approving.
    Next: Review the docs, then run /pdlc-approve
    ```

    If orchestration (BRD + ARD only):
    ```
    📄 Design docs generated for Story #<STORY_ID>:
       specs/stories/<STORY_ID>/BRD-<STORY_ID>.md
       specs/stories/<STORY_ID>/ARD-<STORY_ID>.md

    Affected services:
       (list from step 5)

    ⚠️ These are DRAFTS — review before approving.
    Next:
      1. Review the docs above
      2. Run /pdlc-approve
      3. Run /pdlc-tasks              → create sub-tasks in Azure DevOps
      4. Open each service repo and run /pdlc-design --doc EDR
    ```

    If EDR only (service repo):
    ```
    📄 EDR generated for Story #<STORY_ID> (<service_name>):
       specs/stories/<STORY_ID>/EDR-<STORY_ID>-<service>.md

    ⚠️ This is a DRAFT — review before approving.
    Next: Review the EDR, then run /pdlc-approve --doc EDR
    ```

## Where Documents Live

| Location | Purpose |
|----------|---------|
| `specs/stories/<id>/` (Git) | Per-story docs — source of truth for that story |
| `specs/BRD-master.md` (Git) | Living master doc — approved stories appended here |
| `specs/ARD-master.md` (Git) | Living master doc — all architecture decisions |
| `specs/EDR-master.md` (Git) | Living master doc — all engineering designs |
| Azure DevOps Wiki | Published for PMs/BAs to read (synced via MCP) |

## Context Files
- `.pdlc/service-registry.yaml` — determines orchestration vs standalone mode
- `.pdlc/patterns.yaml` — coding patterns (for EDR generation)
- `.pdlc/guardrails.yaml` — coding guardrails (for EDR generation)
- `specs/` — existing specification documents

## Rules
- ALWAYS save per-story, NEVER overwrite another story's docs
- ALWAYS mark generated docs as DRAFTS until approved via /pdlc-approve
- NEVER append to master docs here — that happens only on approval
- NEVER generate EDR in orchestration repo — it needs to see actual service code
- ALWAYS let user select services in microservices mode — don't auto-proceed
