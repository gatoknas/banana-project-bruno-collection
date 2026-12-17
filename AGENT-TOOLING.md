# Agent Tooling Layout — banana-project-bruno-collection

Used with **Antigravity**, **KiloCode**, and **OpenCode**. One source of truth with thin per-tool bridges.

## TL;DR
- **Source of truth = `AGENTS.md` + `.agents/`.** All three tools read `AGENTS.md`, and all three discover `.agents/skills/`.
- **Bridges** are `.opencode/` (OpenCode) and `.kilo/` (KiloCode).
- **Intentionally no custom subagents:** Collection `.bru` files are validated deterministically by `scripts/check-sync.ps1` and `scripts/secret_scanner.py`, so one general agent + `bruno-api-tester` skill avoids unnecessary subagent sprawl.

## Discovery matrix

| Capability | Antigravity (canonical) | OpenCode bridge | KiloCode bridge |
|---|---|---|---|
| Instructions / rules | `.agents/rules/*.md` (needs `trigger:` + `description:` frontmatter) + `AGENTS.md` | `opencode.json` → `instructions: [".agents/rules/*.md"]` | `kilo.jsonc` → `instructions: [".agents/rules/*.md"]` |
| Skills | `.agents/skills/<name>/SKILL.md` | same dir (native compat) | same dir (native compat) |
| Hooks / plugins | `.agents/hooks.json` | `.opencode/plugins/*.ts` | `.kilo/plugins/*.ts` |
| MCP servers | `.agents/mcp_config.json` | `opencode.json` → `mcp` | `kilo.jsonc` → `mcp` |

## Canonical assets (`.agents/`)
- **Skills (`.agents/skills/`):**
  - `bruno-api-tester` — create/maintain/verify `*.bru` requests in sync with `banana-project-go-api/docs/swagger.json`.
  - `github-project-manager` — GitHub Projects #6 lifecycle (issue → branch → PR).
- **Rules (`.agents/rules/`):**
  - `github-project-tracking.md` — mandatory issue-first / branch-first / PR-first gates (`repo:bruno`).
  - `secret-prevention.md` — never commit tokens, keys, or secret environment files.
- **Hooks & MCP:**
  - `hooks.json` — Antigravity `PreToolUse` secret-guard (blocks forbidden secret-file reads, `git commit --no-verify`, force-push to `main`/`master`, and staged secrets via `../scripts/secret_scanner.py --hook`) + `codegraph` auto-sync (`PostToolUse` + `Stop`).
  - `mcp_config.json` — CodeGraph + GitHub MCP servers (Antigravity).
- **Evaluations (`.agents/evals/`):**
  - `evals/README.md` — repeatable Bruno sync and secret-guard benchmark tasks.

Rules under `.agents/rules/` **must** start with YAML frontmatter (`trigger:` + `description:`), or Antigravity may ignore them.

## Bridges
- `opencode.json` — `instructions` (bridges `.agents/rules`) + `mcp` (CodeGraph + GitHub).
- `kilo.jsonc` — same.
- `.opencode/plugins/secret-guard.ts`, `.kilo/plugins/secret-guard.ts` — block forbidden secret-file reads, `git commit --no-verify`, force-push to `main`/`master`, and commits with detected secrets.

## Environment
- `GITHUB_PERSONAL_ACCESS_TOKEN` — required by the GitHub MCP server.
  - Antigravity: `${GITHUB_PERSONAL_ACCESS_TOKEN}` in `.agents/mcp_config.json`.
  - OpenCode / Kilo: `{env:GITHUB_PERSONAL_ACCESS_TOKEN}` in their config.

## Maintenance rules
- **Skill:** add once under `.agents/skills/<name>/SKILL.md` (name must match the folder). Keep descriptions crisp and aligned with actual `.bru` syntax.
- **Rule:** add `.agents/rules/<name>.md` with `trigger:` + `description:` frontmatter. Keep `always_on` rules lean.
- **MCP server:** add to `.agents/mcp_config.json`, `opencode.json`, and `kilo.jsonc`.
- **Hook/plugin:** Antigravity in `.agents/hooks.json`; OpenCode in `.opencode/plugins/`; Kilo in `.kilo/plugins/`.
- **Validation:** run `python -m unittest scripts/tests/test_secret_scanner.py -v` and `pwsh ./scripts/check-sync.ps1`.
