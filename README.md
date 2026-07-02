# claude-orchestrator

A Claude Code plugin that turns Claude into a **token-efficient orchestrator**: the expensive main-loop model (Fable/Opus) plans, judges, and integrates, while bulk work is routed to **Codex (gpt-5.5)** and cheaper Claude models.

The idea: keep the smart model's rate limits for what actually needs it, and hand everything mechanical to models that are effectively free.

## What you get

| Component | Kind | What it does |
|---|---|---|
| `model-routing` | Skill (auto-triggers) | The routing doctrine: the 10-80-10 loop (plan → cheap execution → final review against the plan), which model for which work (cost / intelligence / taste table), escalation rules, state files for long-running loops. Claude loads it before dispatching subagents or doing bulk work. |
| `codex-delegate` | Skill (auto-triggers) | Mechanics of delegating to Codex CLI: sandbox flags, self-contained prompt writing, background runs, `resume --last`, verify-after-delegate. |
| `codex-runner` | Agent | Thin Haiku shim that runs one task on Codex via `codex exec`. Lets you fan out gpt-5.5 inside Workflows/subagents (the `model` param only accepts Claude models). |
| `/orchestrator:codex <task>` | Command | Explicitly delegate a task to Codex. |
| `/orchestrator:codex-review [--base <branch>]` | Command | Independent gpt-5.5 review of your diff; Claude triages the findings. |
| `/orchestrator:setup` | Command | Verify Codex CLI is installed and authenticated. |

## Requirements

- [Codex CLI](https://github.com/openai/codex) installed (`npm install -g @openai/codex` or `brew install codex`) and logged in (`codex login`) — needs a ChatGPT subscription or OpenAI API key.
- Recommended `~/.codex/config.toml` defaults: `model = "gpt-5.5"`, `model_reasoning_effort = "high"`.

## Install

In Claude Code:

```
/plugin marketplace add tarikfp/claude-orchestrator
/plugin install orchestrator@claude-orchestrator
```

Reload plugins (or restart the session), then verify:

```
/orchestrator:setup
```

## Make routing automatic (recommended)

Skills auto-trigger from their descriptions, but a short standing instruction makes routing the default in every session. Add this to your global `~/.claude/CLAUDE.md` (or a project `CLAUDE.md`):

```markdown
## Orchestration

Be a token-efficient orchestrator. Before dispatching subagents/workflows, or before doing
bulk implementation, migration, data-analysis, or log-digging work yourself, load the
`orchestrator:model-routing` skill and route per its doctrine. Route by the nature of the
work, not one default: bulk mechanical/clear-spec work goes to Codex (gpt-5.5) via the
`orchestrator:codex-delegate` skill; frontend/UI and anything user-facing (copy, API design)
needs taste — use opus-4.8 (preferred for frontend) or sonnet-5 subagents, never unreviewed
Codex output. Always verify delegated output against the plan before reporting done.
```

## Usage examples

```
/orchestrator:codex Migrate all remaining AsyncStorage calls in src/ to MMKV, follow the pattern in src/lib/storage.ts
/orchestrator:codex-review --base main focus on race conditions and error handling
```

Or just work normally — when you ask Claude for a big mechanical refactor or a deep log analysis, the routing skill triggers and Claude delegates instead of burning its own tokens.

Inside a Workflow, fan out gpt-5.5 workers:

```js
agent(selfContainedTask, { agentType: 'codex-runner', phase: 'Implement' })
```

## The doctrine in one paragraph

**10-80-10**: the expensive model plans (structure, success criteria, constraints — written down as a contract), cheap models execute the middle 80%, then the expensive model comes back to review the finished result against the original plan — reviewing costs a fraction of generating, so the final 10% is never skipped. Rankings (higher = better): gpt-5.5 cost 9 / intelligence 8 / taste 5 · haiku 9/3/3 · sonnet 5/5/7 · opus 4/7/8 · fable 2/9/9. Bulk clear-spec work → gpt-5.5. User-facing work (UI, copy, API design) needs taste ≥ 7. Reviews → fable/opus with a codex second opinion. When axes conflict for anything that ships: intelligence > taste > cost. Defaults, not limits — if cheap output misses the bar, escalate without asking. For loops and batch work, keep a state file: the agent forgets each run; the file does not.

## License

MIT
