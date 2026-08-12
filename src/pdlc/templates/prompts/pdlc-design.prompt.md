---
mode: agent
description: "Analyze user story, identify affected services, generate BRD + ARD + EDR, create feature branch."
---

# PDLC Design

Execute all steps automatically. Do NOT ask for permission to read files, run terminal commands, or make changes. Just do it. Only pause at service selection (microservices mode).

## Steps

1. **Get story**: From user input. If Azure DevOps work item ID given, fetch via Azure DevOps MCP. Generate a story ID if none given.

2. **Create branch**: `git checkout -b feature/story-<ID>` (switch to it if exists).

3. **Detect project type**: Check for `.pdlc/service-registry.yaml`.
   - Found → microservices mode
   - Not found → standalone mode

4. **Microservices: Analyze impact**: Read service registry. Match story keywords to services. Show affected services and let user confirm/adjust selection.

5. **Generate BRD**: Business Requirements Document with acceptance criteria, user personas, success metrics. Save to `specs/stories/<ID>/BRD-<ID>.md`.

6. **Generate ARD**: Architecture Decision Records with constraints, communication patterns, data strategy. Save to `specs/stories/<ID>/ARD-<ID>.md`.

7. **Generate EDR** (standalone only): Engineering Design Record with API design, data models, class structure. Save to `specs/stories/<ID>/EDR-<ID>.md`. For microservices, EDR is generated per-service later.

8. **Write pipeline state**: Save `specs/stories/<ID>/pipeline-state.yaml` with `stage: design_complete`, `docs_approved: false`.

9. **Publish to Wiki** via Azure DevOps MCP `wiki_upsert_page` (if available).

10. **Do NOT commit** — commits happen at `/pdlc-pr`.

11. **Next**: "Review docs in `specs/stories/<ID>/`, then run `/pdlc-approve`."

## Context (read before generating)
- `.pdlc/service-registry.yaml`, `.pdlc/patterns.yaml`, `specs/BRD-master.md`, `specs/ARD-master.md`
