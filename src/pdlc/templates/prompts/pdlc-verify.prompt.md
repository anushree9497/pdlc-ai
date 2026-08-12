---
mode: agent
description: "Check spec drift and document quality."
---

# PDLC Verify

Execute all steps automatically. Do NOT ask for permission to read files, run terminal commands, or make changes. Just do it.

## Steps

1. **Spec drift**: Search for `@spec:` anchors in code. Verify each references an existing doc in `specs/stories/`.
2. **Orphaned specs**: Check for docs in `specs/` not referenced by any code anchor.
3. **Doc quality**: Verify BRD has acceptance criteria, ARD has decisions, EDR has API/data model sections.
4. **Report**: Show drift count, orphans, quality warnings.
