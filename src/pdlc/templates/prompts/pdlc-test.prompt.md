---
mode: agent
description: "Generate test cases from BRD acceptance criteria + EDR edge cases. Follows existing test patterns."
---

# Test Case Generator (BRD-Driven + EDR Edge Cases)

Generate structured test cases traced back to BRD acceptance criteria and EDR technical design.

## Prerequisites Check

Before starting, check what test sources are available:

1. **Get story ID** — read from `specs/stories/<story_id>/pipeline-state.yaml`, or ask the user.

2. Look for `specs/stories/<story_id>/BRD-*.md` and `specs/stories/<story_id>/EDR-*.md`.
3. **If BRD exists** → full mode: generate tests from acceptance criteria + EDR edge cases.
4. **If NO BRD exists** → ask:
   ```
   No BRD found in specs/stories/<story_id>/. Two options:
   
   A) Generate BRD first (recommended)
      → Run /pdlc-design to generate BRD with acceptance criteria.
      → Then come back to /pdlc-test.
   
   B) Generate tests from code analysis only
      → I'll read the implementation and generate tests for:
        - Every public API endpoint (happy path + error cases)
        - Every service method (unit tests)
        - Edge cases I can infer from the code
      → No BRD traceability. PR coverage gate will be skipped.
   ```
5. If user picks **B**, skip BRD-related steps. Generate tests from code analysis. No `@spec:BRD-*` anchors.

## Instructions

**IMPORTANT**: Execute all steps without asking for confirmation. Read sources, generate tests, run them, and report results. Do NOT ask "should I generate these tests?" — just do it.

1. **Read test sources** (MANDATORY if available):
   - `specs/stories/<story_id>/BRD-*.md` — acceptance criteria → each becomes at least one test
   - `specs/stories/<story_id>/EDR-*.md` — edge cases, error handling, security → additional tests
   - `.pdlc/patterns.yaml` — existing test patterns (framework, naming, structure)

2. **Read existing tests** to match conventions:
   - Find any `*Tests.cs` or `*Test.cs` file
   - Identify: framework (xUnit/NUnit/MSTest), mocking library (Moq/NSubstitute), naming pattern, folder structure
   - If `.pdlc/patterns.yaml` has a `tests` section, follow it exactly

3. **Generate a test plan** first — show it before writing code:

   ```
   Test Plan for Story #<STORY_ID>
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   
   From BRD Acceptance Criteria:
   ┌──────┬──────────────────────────────────┬──────────────┐
   │ A#   │ Criterion                         │ Test Type    │
   ├──────┼──────────────────────────────────┼──────────────┤
   │      │ (list actual criteria from BRD)   │              │
   └──────┴──────────────────────────────────┴──────────────┘
   
   From EDR Edge Cases:
   ┌──────────────────────────────────┬──────────────┐
   │ Case                             │ Test Type    │
   ├──────────────────────────────────┼──────────────┤
   │ (list actual edge cases from EDR)│              │
   └──────────────────────────────────┴──────────────┘
   
   Total: N tests (X integration, Y unit)
   ```

4. **Generate test files** following existing patterns (proceed directly after showing the plan):

   **Unit tests** — for each service/repository method:
   ```
   Tests/<ServiceName>Tests/
   ├── <Feature>ServiceTests.cs
   ├── <Feature>ControllerTests.cs
   └── <Feature>ValidatorTests.cs
   ```

   **Integration tests** — for each API endpoint:
   ```
   Tests/<ServiceName>.IntegrationTests/
   └── <Feature>ApiTests.cs
   ```

   Each test method:
   - Named per convention (e.g., `Should_ReturnOk_When_ValidEmailProvided`)
   - Has a comment linking to the source: `// Validates BRD-<STORY_ID> A1`
   - Follows Arrange-Act-Assert pattern
   - Uses the mocking library from patterns

5. **Add spec anchors** for traceability:
   ```csharp
   // @spec:BRD-<STORY_ID>#A1
   [Fact]
   public async Task Should_SendResetEmail_When_ValidEmailProvided()
   {
       // Arrange ...
       // Act ...
       // Assert ...
   }
   ```

6. **Run the tests with code coverage**:
   ```bash
   dotnet test --collect:"XPlat Code Coverage" --verbosity normal
   ```
   This generates a `coverage.cobertura.xml` file in the test results folder.

7. **Parse code coverage** — read the generated `coverage.cobertura.xml`:
   - Find it in `TestResults/*/coverage.cobertura.xml`
   - Extract the `line-rate` attribute from the root `<coverage>` element
   - Convert to percentage: `line-rate * 100`
   - Read `.pdlc/guardrails.yaml` for `testing.min_coverage` (default: 80%)
   - If coverage < threshold → WARN (not blocking at test stage, but will block at PR)

8. **Report results**:
   ```
   Test Generation Complete
   ━━━━━━━━━━━━━━━━━━━━━━━━
   Tests generated: 7
   Tests passing:   7/7
   Code coverage:   85% (threshold: 80%) ✅
   BRD criteria covered: 3/3 (100%)
   EDR edge cases covered: 4/4 (100%)
   
   Spec anchors: N (@spec:BRD-<STORY_ID>)
   ```

   If coverage is below threshold:
   ```
   Code coverage:   62% (threshold: 80%) ⚠️
   Consider adding more tests to reach 80% coverage.
   ```

9. Next: "Run `/pdlc-loop` for scan-fix cycle, then `/pdlc-pr` to create PR."

## Context Files (MANDATORY)
- `specs/stories/<story_id>/BRD-*.md` — acceptance criteria
- `specs/stories/<story_id>/EDR-*.md` — edge cases and technical design
- `.pdlc/patterns.yaml` — test patterns and conventions
- `specs/` — requirements

## Rules
- Every BRD acceptance criterion MUST have at least one test
- Every EDR edge case SHOULD have a test
- Follow existing test framework and naming — do NOT introduce a different one
- Use the mocking library already in the project
- Tests must be independent — no shared mutable state
- Include negative tests (invalid input, unauthorized, not found)
- Add @spec anchors so drift detection can track coverage
- NEVER generate tests that always pass (no empty assertions)
