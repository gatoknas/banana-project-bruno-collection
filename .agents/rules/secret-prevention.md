---
trigger: always_on
description: Prevent real API tokens, credentials, and secret environment files from being committed in Bruno collections.
---

# Sensitive Data & Secret Prevention (Bruno Collection)

- **Zero hardcoded secrets:** Never commit real bearer tokens, JWTs, API keys, or production passwords in `*.bru`, `environments/`, issues, or PRs.
- **Dynamic placeholders:** Use runtime variables (`{{base_url}}`, `{{token}}`) and placeholder values only; keep real `.env*` files git-ignored.
- **Deterministic enforcement:** Secret scanning runs via `scripts/secret_scanner.py` in pre-commit (`lefthook`) and agent `PreToolUse` hooks/plugins. If blocked, unstage with `git restore --staged <file>` and remove the secret.
