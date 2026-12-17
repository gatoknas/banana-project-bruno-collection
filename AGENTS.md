# Project Instructions

## Agent Tooling & Workflow
- Shared skills, rules, and hooks live in `.agents/` with thin bridges in `.opencode/` and `.kilo/` (see `AGENT-TOOLING.md`).
- Follow `.agents/rules/github-project-tracking.md` (`repo:bruno` on GitHub Projects #6) and `.agents/rules/secret-prevention.md`. Do **not** bypass pre-commit hooks with `git commit --no-verify` (enforced by hooks).

## Validation
Run before completing changes (matches `.github/workflows/bruno-ci.yml`):

```powershell
pwsh ./scripts/check-sync.ps1
python ./scripts/secret_scanner.py
```
