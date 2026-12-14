# alfy-options

A Claude Code plugin for architectural and implementation decisions: it ranks 2–5 genuinely
different options with a comparison table, recommends one, and then — if you want — hands the pick
off to be implemented at the model and effort you choose.

## What it does

1. **Pins down the decision.** If it can't identify one specific decision, it asks one question first.
2. **Analyzes, read-only.** Explores trade-offs (edge cases, scalability, migration and rollback cost,
   testability) without changing any file.
3. **Outputs** the decision in one sentence, a comparison table (Robustness, Cleanliness, Work, key
   trade-off), one sentence per option, and a `Recommended: Option N`.
4. **Hands off.** You pick an option (or "Stop here" to end with the analysis); it recommends a model
   and effort for that option, asks you to choose, and runs it — inline, or as one subagent.

## Command

```
/alfy-options:options [count]
```

| Argument | Meaning | Default |
|---|---|---|
| `count` | Number of options, clamped to 2–5 | 3 |

The analysis model (Opus 5.5, Sonnet 5.5 or Fable 5.2) and effort are asked at the start.

Example: five options:

```
/alfy-options:options 5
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
