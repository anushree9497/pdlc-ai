---
mode: agent
description: "Auto-fix SonarQube and BlackDuck findings from scan results."
---

# Scan Finding Fixer

Execute all steps automatically. Do NOT ask for permission to read files, run terminal commands, or make changes. Just do it.

## Steps

1. **Read scan results**: `.pdlc/scans/sonarqube-results.json` and `.pdlc/scans/blackduck-results.json`.

2. **Categorize**: Group by severity (Critical, Major, Minor). Show summary table.

3. **Fix Critical + Major**:
   - Follow `.pdlc/patterns.yaml` patterns
   - SonarQube: code smells, bugs, vulnerabilities → edit code
   - BlackDuck CVEs → update NuGet package versions in `.csproj`
   - Never auto-fix license violations — flag only

4. **Run tests** after each fix: `dotnet test --no-build`. Revert if broken.

5. **Report**: Show fixed count, skipped count, remaining issues.

6. **Next**: "Run `/pdlc-loop` to re-scan, or `/pdlc-pr` if clean."
