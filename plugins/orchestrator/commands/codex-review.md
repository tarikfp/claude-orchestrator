---
description: Independent Codex (gpt-5.5) review of your current changes — a cheap second perspective
argument-hint: [--base <branch>] [extra review focus]
---

Run an independent Codex review of the working tree.

1. Parse `$ARGUMENTS`: if it contains `--base <branch>`, review against that base branch; otherwise review uncommitted changes. Any remaining text is a custom review focus.
2. Run via Bash with `timeout: 600000`:
   - `codex review --uncommitted "<focus>"` or
   - `codex review --base <branch> "<focus>"`

   Omit the trailing prompt argument if no focus was given.
3. Triage the findings yourself: check each one against the actual code, drop false positives, rank by severity. Codex has high recall but you own precision.
4. Report confirmed findings with `file:line` references. Briefly note which Codex findings you rejected and why.
