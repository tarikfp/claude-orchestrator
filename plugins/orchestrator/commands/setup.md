---
description: Verify Codex CLI is installed and authenticated for orchestrator delegation
---

Verify the orchestrator's Codex dependency and report each check:

1. `codex --version` — if missing, tell the user to install it: `npm install -g @openai/codex` (or `brew install codex`).
2. `codex login status` — if not logged in, the user must run `codex login` in a terminal (requires a ChatGPT subscription or OpenAI API key).
3. Smoke test (Bash `timeout: 120000`): `codex exec -s read-only --skip-git-repo-check "Reply with exactly: OK"` — confirm it returns OK.

Finish with a one-line verdict: ready or not, and what to fix if not. Suggest trying `/orchestrator:codex <task>` once ready.
