---
mode: agent
description: "Index codebase for RAG-powered context retrieval."
---

# PDLC Index

Execute all steps automatically. Do NOT ask for permission to read files, run terminal commands, or make changes. Just do it.

1. Call pdlc-rag MCP `index_repository` to index all `.cs`, `.csproj`, `.json`, `.yaml` files.
2. If MCP not available → "RAG server not configured. This step is optional — skip it."
3. Show indexed file count and embedding stats.
4. Re-run after major code changes to keep the index fresh.
