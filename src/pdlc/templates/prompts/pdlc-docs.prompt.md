---
mode: agent
description: "Generate code documentation: API reference, data models, architecture overview."
---

# PDLC Docs

Execute all steps automatically. Do NOT ask for permission to read files, run terminal commands, or make changes. Just do it.

## Steps

1. **Scan codebase**: Read all `.cs` files. Identify controllers, services, repositories, models, middleware.
2. **Generate** `docs/API-REFERENCE.md`: All endpoints with methods, routes, request/response types.
3. **Generate** `docs/DATA-MODELS.md`: All entity classes with properties and relationships.
4. **Generate** `docs/ARCHITECTURE.md`: Service layers, DI registrations, middleware pipeline.
5. **Update** existing docs if they already exist (merge, don't overwrite).

## Follow-ups
- `/pdlc-guardrails` — generate quality guardrails
- `/pdlc-onboard` — generate onboarding guide
