---
mode: agent
description: "Generate tests from BRD criteria, run with coverage, check threshold."
---

# PDLC Test

Execute all steps automatically. Do NOT ask for permission to read files, run terminal commands, or make changes. Just do it.

## Steps

1. **Get story ID** from `specs/stories/*/pipeline-state.yaml` or user input.

2. **Check for BRD** in `specs/stories/<ID>/`. If missing → generate tests from code analysis only (no BRD traceability).

3. **Generate tests**: From BRD acceptance criteria + EDR edge cases. Add `@spec:BRD-<ID>` anchors. Follow test patterns from `.pdlc/patterns.yaml` (naming: `Should_X_When_Y`, framework: xUnit + Moq, etc.).

4. **Run tests**: `dotnet test --collect:"XPlat Code Coverage" --verbosity normal`

5. **Check coverage**: Parse `TestResults/*/coverage.cobertura.xml`. Compare against `.pdlc/guardrails.yaml` → `testing.min_coverage` (default 80%). If below, generate more tests.

6. **Show summary**: Test count, pass/fail, BRD criteria coverage %, code coverage %.

7. **Next**: "Run `/pdlc-review` for AI code review."
