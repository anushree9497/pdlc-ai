---
mode: agent
description: "Show or manage the service registry."
---

# PDLC Registry

Execute all steps without asking for confirmation.

1. Read `.pdlc/service-registry.yaml`. If missing → "Run `pdlc discover --auto` to detect services."
2. Show all registered services: name, repo URL, local path, status.
3. If user provides a service to add/remove, update the registry file.
