---
model: claude-opus-5-5
effort: medium
argument-hint: [count] [model: opus|sonnet|fable] [--analysis-effort low|medium|high|xhigh] [--impl opus|sonnet|fable] [--effort low|medium|high|xhigh]
arguments: [count, model]
description: Rank 3–5 genuinely different options for an architectural or implementation decision, with a comparison table — then optionally hand the chosen one off for implementation
---

# alfy-options

Analyze the decision at hand — using the conversation, the referenced code, and the codebase
context — and produce **ranked decision options** for the architectural or implementation choice
being made.

## Arguments

- `$count` — how many options to generate. If it is a number, clamp it to **3–5** (`2` → 3, `9` → 5).
  If it is empty or not a number, use **4**.
- `$model` — which model runs the analysis: `opus` (Opus 5.5 — default), `sonnet` (Sonnet 5.5), or
  `fable` (Fable 5.2). Empty or unknown → `opus`.
- `--analysis-effort <level>` — sets only the effort the analysis runs at: `low`, `medium`, `high` or
  `xhigh`. Empty or unknown → `medium`. Read it, `--effort <level>` and `--impl <model>` from the
  invocation text, and remove all three before reading `$count` and `$model`. `--effort` and `--impl`
  do not set the analysis; they set the implementer (see the Handoff).

## Before generating anything

If you cannot identify a single, specific decision from the conversation, ask one clarifying
question and wait for the answer. Do not guess a decision and rank options for it.

## Analysis phase — no changes

Explore trade-offs at depth: edge cases, scalability, migration and rollback cost, testability.

- **Where it runs.** If `$model` is `opus` and the analysis effort is `medium` (this command's own model and
  effort), run the analysis inline. Otherwise, run it in one `Agent` call with `subagent_type:
  general-purpose`, `model` set to `$model` (`opus`, `sonnet` or `fable`), `effort` set to the analysis effort,
  and `run_in_background: false`, so it streams into this conversation. That subagent starts cold, so
  its prompt must include the decision, the referenced files, the relevant `CLAUDE.md` rules, the
  effort in words, and the output format below. Relay its output in that format.
- **Codebase reading.** For a large codebase, fan read-only exploration out to `Explore` agents on
  `model: haiku` (Haiku 5.5), then rank from their summaries. Haiku gathers context only; it does not
  rank.
- **Brief.** The brief states the decision, why it matters, the constraints and guardrails, the files
  involved, and the exact output format. Give the whole job up front in one complete brief. Do not
  write "think step by step" and do not ask for the reasoning to be shown.
- Generate exactly that many options, genuinely different in approach — not variations of one idea.
- **Ranking rule.** Rank best-to-worst by Robustness first, then Cleanliness, then lowest Effort,
  unless the user states a different priority. Say which priority you applied if it differs.
- Respect SOLID, the project's `CLAUDE.md` and whatever it imports, and the conventions already
  present in the codebase.
- **Do NOT implement code, write tests, or modify any files in this phase.**

## Output, in this order

**1. The decision**, restated in one sentence, so the framing is explicit.

**2. The comparison table.** `#` is the rank, 1 = best fit. Rate every column `Low` / `Med` / `High`.
Read each column in its own direction:
- **Robustness** and **Cleanliness**: High = better.
- **Work**: High = more effort. Low = cheapest to do.

| # | Option | Robustness | Cleanliness | Work | Key trade-off |
|---|--------|------------|-------------|------|---------------|

**3. One sentence per option**, naming its primary trade-off.

**4. `Recommended: Option N`** — one sentence justifying the pick, including its concrete impact on
this codebase.

## Handoff

Before asking, do Steps A and B of `${CLAUDE_PLUGIN_ROOT}/docs/model-effort.md` on the recommended
option: its description and the files it touches. That gives one recommended **model and effort**,
plus a cheaper and a stronger alternative.
If that path wasn't filled in (it still starts with `${`, or the file doesn't exist), Glob for `**/alfy-options/**/docs/model-effort.md` under `~/.claude/plugins` and use the newest match. `implement-option.md` sits next to it.

Skip any question that `--impl` (Model) or `--effort` (Effort) already answers, and use that flag's
value. Otherwise ask as below.

Then ask with `AskUserQuestion`, in one call:
- **Action** — "Implement Option N" (the recommended option) or "Stop here" (analysis only). A
  different option can be named through "Other".
- **Model** and **Effort** — the two questions from Step C of that file, recommended option first
  with "(Recommended)". The user may pick any model and effort.

For anything other than "Stop here", **read `${CLAUDE_PLUGIN_ROOT}/docs/implement-option.md` now and
follow it** (same path fallback as above). The model and effort are already chosen. Run the single
option as Step D of the model-effort doc: inline only if it matches this session, otherwise one
`Agent` call with that `model` and `effort`. Implement only that option.
