# AI-PDLC

Automated product development lifecycle for .NET microservices with Azure DevOps.

Generates BRD/ARD/EDR documents, enforces coding guardrails, writes code, runs tests, reviews and fixes findings, and stops with a final report for PR — all from GitHub Copilot Chat in Visual Studio.

## How It Works

```
User Story → BRD/ARD/EDR (reviewed) → Code → Tests → Quality Loop → Final Report → PR
```

1. You provide a user story
2. AI generates design docs (BRD, ARD, EDR) — **you review and approve**
3. AI creates a plan with tracked tasks (`tasks.yaml`)
4. AI writes code, marking each task completed
5. AI reviews code (OCR), runs scans, fixes findings — tracked in `tasks.yaml`
6. AI produces a final report — **you review and run `/pdlc-pr`**

## Quick Start

```bash
# Install (one time)
cd pdlc
pip install -e .
pdlc setup

# Set up a project
cd your-service-repo
pdlc init --project MyProject --org-url https://dev.azure.com/ORG
pdlc install-commands
pdlc check                   # verify everything is ready
```

> Windows: if `pdlc` is not recognized, use `python -m pdlc` everywhere.

### First-time brownfield setup (in Copilot Chat)

```
/pdlc-guardrails       → extract coding rules from existing code
/pdlc-docs             → generate code documentation
/pdlc-onboard          → generate onboarding guide
/pdlc-index            → index code for RAG (optional, needs Ollama)
```

### Start a user story

```
/pdlc-design "your user story"     → manual, step by step
/pdlc-ship "your user story"       → automated pipeline
```

## Commands

### Copilot Chat (type `/` in Visual Studio)

| Command | Description |
|---------|-------------|
| `/pdlc-ship "story"` | Automated pipeline (stops for doc review + final report) |
| `/pdlc-ship --continue` | Resume from pipeline state |
| `/pdlc-ship --hotfix "desc"` | Quick fix: skip docs |
| `/pdlc-design` | Analyze story + generate BRD/ARD/EDR |
| `/pdlc-approve` | Approve docs → unlocks coding |
| `/pdlc-specify` | Extract requirements from BRD |
| `/pdlc-plan` | Technical plan + tasks.yaml |
| `/pdlc-implement` | Generate code, mark tasks done |
| `/pdlc-test` | Generate tests with coverage |
| `/pdlc-review` | AI code review (OCR) + fix findings |
| `/pdlc-loop` | Full quality loop → final report |
| `/pdlc-pr` | Run gates + create PR |
| `/pdlc-guardrails` | Define coding rules |
| `/pdlc-docs` | Generate code documentation |
| `/pdlc-onboard` | New developer guide |
| `/pdlc-index` | Index code for RAG |

**Optional flags**: `--skip-build`, `--skip-tests`, `--skip-scans`

### CLI

```bash
pdlc init                 # initialize PDLC in a project
pdlc setup                # install OCR + Ollama
pdlc install-commands     # copy prompts to .github/prompts/
pdlc check                # verify setup (tools, config, index)
pdlc configure-scans      # set SonarQube/BlackDuck credentials
pdlc discover --auto      # find repos from Azure DevOps
pdlc open-service         # clone + set up a service repo
pdlc compile              # compile story context (token optimization)
pdlc status               # show config + active pipelines
```

## File Structure

```
your-project/
├── .github/prompts/           ← 21 Copilot slash commands
├── .pdlc/
│   ├── config.yaml            ← project config
│   ├── guardrails.yaml        ← coding rules + thresholds
│   ├── patterns.yaml          ← extracted code patterns
│   └── service-registry.yaml  ← microservices registry
├── specs/
│   ├── stories/<id>/          ← per-story folder
│   │   ├── BRD-<id>.md        ← business requirements
│   │   ├── ARD-<id>.md        ← architecture decisions
│   │   ├── EDR-<id>.md        ← engineering design
│   │   ├── tasks.yaml         ← task + finding tracker
│   │   └── pipeline-state.yaml ← pipeline state
│   ├── BRD-master.md          ← aggregated master docs
│   ├── ARD-master.md
│   └── EDR-master.md
├── plans/                     ← technical plans
├── docs/                      ← generated documentation
├── .mcp.json                  ← MCP server config
└── .env                       ← secrets (git-ignored)
```

## Architecture

```
Visual Studio + GitHub Copilot
    ├── .github/prompts/pdlc-*.prompt.md  ← slash commands
    ├── Azure DevOps MCP (existing)       ← boards, wiki, PRs
    ├── pdlc-scans MCP                    ← SonarQube + BlackDuck
    └── pdlc-rag MCP (optional)           ← code indexing + search
```

## Documentation

- [EXECUTION-GUIDE.md](EXECUTION-GUIDE.md) — Step-by-step for all scenarios
- [demo/ai-pdlc-demo.html](demo/ai-pdlc-demo.html) — Interactive one-pager (open in browser)

## License

MIT
