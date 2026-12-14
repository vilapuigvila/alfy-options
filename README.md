# alfy-options

A Claude Code plugin for architectural and implementation decisions: it ranks 3–5 genuinely
different options with a comparison table, recommends one, and then — if you want — hands the pick
off to be implemented at the model and effort you choose.

## What it does

1. **Pins down the decision.** If it can't identify one specific decision, it asks one question first.
2. **Analyzes, read-only.** Explores trade-offs (edge cases, scalability, migration and rollback cost,
   testability) without changing any file.
3. **Outputs** the decision in one sentence, a comparison table (Robustness, Cleanliness, Work, key
   trade-off), one sentence per option, and a `Recommended: Option N`.
4. **Hands off.** Recommends a model and effort, asks what to do, and runs your pick — inline, or as
   one subagent. Choosing "Stop here" ends with the analysis.

## Command

```
/alfy-options:options [count] [opus|sonnet|fable] [--analysis-effort …] [--impl …] [--effort …]
```

| Argument | Meaning | Default |
|---|---|---|
| `count` | Number of options, clamped to 3–5 | 4 |
| `opus` / `sonnet` / `fable` | Model that runs the analysis | `opus` |
| `--analysis-effort low\|medium\|high\|xhigh` | Effort of the analysis only | `medium` |
| `--impl opus\|sonnet\|fable` | Implementer model; skips that question | asked |
| `--effort low\|medium\|high\|xhigh` | Implementer effort; skips that question | asked |

Example: five options, analyzed on Sonnet, implemented on Opus at high effort:

```
/alfy-options:options 5 sonnet --impl opus --effort high
```

Describe the decision in the conversation first (or reference the code involved).

## Install

From GitHub:

```
/plugin marketplace add vilapuigvila/alfy-options
/plugin install alfy-options@alfy-options
```

Or, to try it locally: `/plugin marketplace add /path/to/alfy-options`.

## Requirements and assumptions

- **Claude Code, interactive.** The handoff uses `AskUserQuestion`, so it does not work in
  non-interactive runs (`claude -p`, CI).
- **Claude 5 models.** The command pins `claude-opus-5-5` in its frontmatter and offers Sonnet 5.5,
  Opus 5.5, Fable 5.2 and Haiku 5.5. If your plan or provider uses other model IDs, edit `model:` in
  `commands/options.md`.
- **Your project's `CLAUDE.md`** is the source of project rules; the analysis respects it.

## Customizing

- `commands/options.md` — arguments, ranking rule and output format.
- `docs/model-effort.md` — the table that recommends a model and effort. Update it when models or
  prices change.
- `docs/implement-option.md` — how the chosen option is run and the scope rule.

## License

MIT — see [LICENSE](LICENSE).
