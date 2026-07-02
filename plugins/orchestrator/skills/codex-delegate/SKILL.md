---
name: codex-delegate
description: Delegate a self-contained task to Codex CLI (gpt-5.5) via `codex exec` — bulk implementation, refactors, migrations, data analysis, log digging, or an independent second opinion. Load this before running any `codex` command; it covers sandbox flags, prompt writing, background execution, resume, and verifying results.
---

# Delegating to Codex (gpt-5.5)

Codex CLI runs gpt-5.5 non-interactively in this repo. It does NOT see your conversation — every prompt must be fully self-contained.

## Command patterns

Investigation / analysis / research over the repo (no writes):

    codex exec -s read-only "<prompt>"

Implementation (writes inside the workspace):

    codex exec --full-auto "<prompt>"

Useful flags:

- `-o <file>` — write Codex's final message to a file (use your scratchpad dir); stdout streams progress
- `-C <dir>` — working root (defaults to cwd)
- `-m <model>` — override model (user config already defaults to gpt-5.5)
- `--skip-git-repo-check` — needed outside a git repo
- `codex exec resume --last "<follow-up>"` — continue the most recent Codex session with context intact
- `codex review --uncommitted` / `codex review --base <branch>` — dedicated review mode over a diff

SAFETY: never pass `--dangerously-bypass-approvals-and-sandbox`. Always pass an explicit sandbox flag (`-s read-only` or `--full-auto`) so a permissive user config default can't silently grant full access.

## Writing the prompt

The prompt is the first 10% of the 10-80-10 loop (see the `model-routing` skill): you plan, Codex executes, you review against this plan. Always include:

1. **Task statement + acceptance criteria** — what "done" looks like, concretely. These same criteria are your review checklist afterward.
2. **Exact file paths** and pointers to relevant context. Codex reads files itself, but aim it at the right ones.
3. **Constraints** — code style, patterns to follow (mirror the surrounding code), what NOT to touch.
4. **Output contract** — for implementation: "End with a summary of every file you changed and why." For analysis: "End with findings as a list: `file:line — issue — evidence`."

Multi-line prompts via heredoc:

    codex exec --full-auto "$(cat <<'EOF'
    <prompt>
    EOF
    )"

## Execution

- Expect minutes, not seconds. For anything non-trivial run the Bash call with `run_in_background: true` (or foreground with `timeout: 600000` for quick tasks), continue other work, and read the output when it completes.
- Parallel fan-out: multiple background `codex exec` calls are fine for disjoint file sets — give each a distinct `-o` file. If tasks would touch overlapping files, serialize them or use worktree-isolated `codex-runner` agents instead.

- Batch/recurring delegation (many files, a backlog): track progress in a state file per the `model-routing` skill — Codex forgets each run; the file does not.

## After Codex finishes — the final 10%

- Implementation: run `git diff --stat`, review the diff yourself against the acceptance criteria you wrote (walk them one by one), and run the project's typecheck/build/tests when cheap. Reviewing a finished result costs a fraction of generating it — never skip this. Codex output is a draft until you've verified it.
- If the output misses the bar: one retry with a sharper prompt via `codex exec resume --last "<what's wrong and what to fix>"`, then escalate — do it yourself or hand it to an opus subagent.
- Report to the user what Codex did and what you verified, in your own words.
