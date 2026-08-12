---
mode: agent
description: "Extract requirements from BRD/ARD/EDR into structured specifications."
---

# PDLC Specify

Execute all steps automatically. Do NOT ask for permission to read files, run terminal commands, or make changes. Just do it.

## Steps

1. **Get story ID** from `specs/stories/*/pipeline-state.yaml` or user input.

2. **Check for BRD** in `specs/stories/<ID>/`:
   - Found → full feed-forward mode
   - Not found → warn "No BRD. Run `/pdlc-design` first, or continue with story text only (no traceability)."

3. **Load context**: Read BRD (acceptance criteria), ARD (constraints), EDR (design) from `specs/stories/<ID>/`. Also read `.pdlc/patterns.yaml`.

4. **Extract requirements**: For each BRD acceptance criterion, create a specification referencing the source: "Per BRD-<ID> criterion A3...". Note ARD/EDR constraints.

5. **Save** to `specs/`.

6. **Next**: "Run `/pdlc-plan`."
