---
description: Delegate a task to Codex (gpt-5.5) — token-efficient bulk implementation, analysis, or investigation
argument-hint: <task to delegate>
---

Read `${CLAUDE_PLUGIN_ROOT}/skills/codex-delegate/SKILL.md` and follow it to delegate this task to Codex:

<task>$ARGUMENTS</task>

If the task above is empty, ask the user what to delegate. Write a fully self-contained prompt (Codex cannot see this conversation), pick the correct sandbox flag, run it, then verify the result per the skill and summarize the outcome for the user.
