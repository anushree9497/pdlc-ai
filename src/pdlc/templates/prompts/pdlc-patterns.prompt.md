---
mode: agent
description: "Extract coding patterns from existing codebase into patterns.yaml."
---

# PDLC Patterns

Execute all steps without asking for confirmation.

## Steps

1. **Scan** all `.cs` files for recurring patterns: DI registration, controller structure, repository pattern, test naming, error handling, middleware.
2. **Extract** naming conventions, namespace patterns, file organization.
3. **Save** to `.pdlc/patterns.yaml`.
4. **Next**: "Patterns will be enforced by `/pdlc-plan` and `/pdlc-implement`."
