---
mode: agent
description: "Generate coding guardrails from existing codebase patterns."
---

# PDLC Guardrails

Execute all steps automatically. Do NOT ask for permission to read files, run terminal commands, or make changes. Just do it.

## Steps

1. **Check** `.pdlc/guardrails.yaml` — if exists, show current and update. If not, generate from code.

2. **Read code** (brownfield): `Program.cs`/`Startup.cs`, any `*Controller.cs`, `*Repository.cs`, `*Test*.cs`.

3. **Generate** `.pdlc/guardrails.yaml` covering: architecture (DI, communication), API (routes, response format), data (ORM, pattern), errors, testing (framework, naming, `min_coverage: 80`), security, naming, custom rules.

4. **Save** also to `.pdlc/patterns.yaml` for backward compatibility.

5. **Next**: "/pdlc-docs, /pdlc-onboard, or /pdlc-design to start a story."

## Rules
- Only suggest guardrails matching EXISTING patterns in the codebase
- For greenfield, use .NET best practices as defaults
