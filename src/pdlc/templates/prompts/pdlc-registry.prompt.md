---
mode: agent
description: "Show or manage the service registry."
---

# PDLC Registry

Execute all steps automatically. Do NOT ask for permission to read files, run terminal commands, or make changes. Just do it.

1. Read `.pdlc/service-registry.yaml`. If missing → "Run `pdlc discover --auto` to detect services."
2. Show all registered services: name, repo URL, local path, status.
3. If user provides a service to add/remove, update the registry file.
