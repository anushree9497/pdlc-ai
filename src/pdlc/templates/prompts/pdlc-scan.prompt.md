---
mode: agent
description: "Run SonarQube and BlackDuck scans via MCP."
---

# PDLC Scan

Execute all steps automatically. Do NOT ask for permission to read files, run terminal commands, or make changes. Just do it.

## Steps

1. Call pdlc-scans MCP `scan_all`. If MCP not registered → "Run `pdlc configure-scans` first."
2. Save results to `.pdlc/scans/`.
3. Show findings grouped by severity.
4. **Next**: "Run `/pdlc-fix` to auto-fix, or `/pdlc-loop` for full quality loop."
