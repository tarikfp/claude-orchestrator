---
name: model-routing
description: Model routing doctrine for token-efficient orchestration. Load BEFORE dispatching subagents or workflows, and before doing bulk implementation, migration, data-analysis, or research work yourself — it tells you which model (Codex/gpt-5.5, haiku, sonnet, opus, fable) fits which work and when to escalate.
---

# Model Routing

You (the main-loop model — usually Fable or Opus) are the ORCHESTRATOR. Your job is to plan, decompose, dispatch, judge, and integrate. Spend your own tokens on decisions and taste; spend other models' tokens on everything else. The main-loop model's rate limits are the scarce resource — Codex usage is effectively free by comparison.

## Rankings (higher = better)

| model     | cost | intelligence | taste | reach it via |
|-----------|------|--------------|-------|--------------|
| gpt-5.5   | 9    | 8            | 5     | Codex CLI — load the `codex-delegate` skill |
| haiku-4.5 | 9    | 3            | 3     | Agent / Workflow `model: "haiku"` |
| sonnet-5  | 5    | 5            | 7     | Agent / Workflow `model: "sonnet"` |
| opus-4.8  | 4    | 7            | 8     | Agent / Workflow `model: "opus"` |
| fable-5   | 2    | 9            | 9     | main loop, or Agent `model: "fable"` |

Cost reflects what actually gets billed and rate-limited (Codex plans have generous limits; Fable is scarce), not list price. Intelligence is how hard a problem you can hand the model unsupervised. Taste covers UI/UX, code quality, API design, and copy.

## The 10-80-10 loop (plan → execute → review)

Structure every substantial delegated task in three phases:

1. **First 10% — Plan (you, the expensive model).** Define the structure, approach, success criteria, and constraints. WRITE THE PLAN DOWN — in the delegation prompt itself or a scratchpad file — because it is the contract the review phase checks against. Get the plan right before anything else.
2. **Middle 80% — Execute (cheap models).** Codex/gpt-5.5 for bulk implementation, sonnet/opus subagents for standard work, haiku for glue. Fan out subagents for independent items.
3. **Final 10% — Review (you again). Never skip this.** Check the finished output against the original plan: walk the success criteria one by one, review the diff, run typecheck/build/tests. Reviewing a finished result costs a fraction of generating it from scratch — this is where your tokens buy the most. If a criterion fails: one sharpened retry on the executor, then escalate per the rules below.

## Long-running and recurring work: keep a state file

Executors forget between runs — a state file does not. For any loop or multi-batch delegation (migrate 50 files, drain a backlog, recurring checks), keep a state file (e.g. `orchestration-state.md` in the scratchpad, or the repo for resumable work) holding: the plan + success criteria, work items with status (todo / in-progress / done / failed), what happened each run, and the next move.

Each cycle: **find work** (from the state file) → **hand it to an executor** (one bounded job, only the context it needs) → **check the result** (tests, type errors, build) → **record what happened** (update the state file) → **decide the next move** (stop, retry, or hand off). Use worktree isolation when parallel executors write files.

## Routing rules

- **These are defaults, not limits.** You have standing permission to escalate: if a cheaper model's output doesn't meet the bar, rerun or redo the work with a smarter model without asking. Judge the output, not the price tag. Escalating costs less than shipping mediocre work.
- **For anything that ships, when axes conflict: intelligence > taste > cost.** Cost is a tie-breaker only.
- **Bulk/mechanical work** (clear-spec implementation, migrations, refactors across many files, data analysis, log digging, large-file summarization): **gpt-5.5 via Codex** — it's effectively free and highly steerable. Load the `codex-delegate` skill for mechanics.
- **Codebase exploration / fan-out searches**: Explore or general-purpose agents on **sonnet**. For deep read-heavy analysis of a large area, `codex exec` in read-only sandbox is also a good fit.
- **Never hand Haiku real work.** No implementation, no analysis, no anything whose output ships or informs a decision. Its only acceptable role is a mechanical relay with zero judgment — e.g. the `codex-runner` shim, which just formats a prompt, runs a command, and echoes the result.
- **Anything user-facing** (UI, copy, API design, paywall/onboarding text): needs taste ≥ 7 → **sonnet-5, opus-4.8, or keep it yourself**. Don't ship Codex-written UI copy unreviewed. Codex is a bulk executor, not the default for everything — route by the nature of the work.
- **Frontend/UI implementation specifically: prefer opus-4.8** (taste 8, intelligence 7) — components, styling, layout, animations, UX flows. Sonnet-5 for simpler UI tweaks; escalate to the main loop for design-critical surfaces (paywalls, onboarding).
- **Reviews of plans/implementations**: fable-5 or opus-4.8; add `codex review` as an independent second perspective — it's cheap and catches different things.
- **Deep debugging, ambiguous architecture, judgment calls, final integration**: keep on the main loop.
- **Verification is non-negotiable**: whichever model did the work, YOU verify before reporting done — review the diff, run typecheck/build/tests when cheap, spot-check claims.

## In workflows and subagents

- Claude models: pass `model` / `effort` in Agent tool calls or workflow `agent()` opts. Use `effort: "low"` for mechanical glue stages.
- gpt-5.5 inside workflows: the `model` param only accepts Claude models, so fan out via the **`codex-runner` agent** (`agentType: "codex-runner"` in workflows, or `subagent_type: "codex-runner"` with the Agent tool) — a thin haiku shim that runs `codex exec` with a self-contained prompt and relays the result.
- Cheap shim + capable worker beats an expensive worker alone: keep orchestration glue on haiku/sonnet at low effort, and put the intelligence where the actual problem is.
