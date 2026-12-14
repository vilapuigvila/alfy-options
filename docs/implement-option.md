# Implement a chosen option

Used by `commands/options.md` after the user picks an option, a model and an effort.

---

## Running the option

- **Same model and effort as the current session** → implement inline. No subagent.
- **Anything else** → one `Agent` call, `subagent_type: general-purpose`, with the chosen `model` and
  `effort`. `run_in_background: true` for Haiku (fire-and-forget; relay its report); `false` for the
  others, so the work streams into the conversation and you can redirect it.

The subagent starts **cold** — it does not see this conversation. Its prompt must be
self-contained: the option's full description, the affected files, the implementation approach, the
scope rule below, and the effort in words as well as in the `effort` parameter.

## Scope discipline

Apply only what the chosen option describes — no extra features, refactoring, or cleanup. If
implementing it turns out to require diverging from an established convention in the codebase,
stop and ask rather than doing it.
