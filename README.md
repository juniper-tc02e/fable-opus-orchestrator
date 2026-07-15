# fable-opus-orchestrator

> **Now bundled:** this skill ships alongside its two siblings in the
> [claude-orchestration](https://github.com/juniper-tc02e/claude-orchestration) plugin —
> one install, all three skills, same content. Prefer that for new installs. This repo
> stays up and works fine if you only want this one skill.

Escalation delta on [fable-sonnet-orchestrator](https://github.com/juniper-tc02e/fable-sonnet-orchestrator): when a
Fable 5 session fans out **judgment-heavy** worker tasks, route those workers to
`model: "opus"` — the judgment-capable tier at half Fable's price — instead of the
two options the base table leaves you with (Sonnet, or inheriting Fable at full price).

## The gap it closes

Baseline-tested (2026-07-15): given four load-bearing viability verdicts to fan out, a
Fable 5 session with only the base skill kept all four evaluators on Fable
(USD 10 in / 50 out per MTok) and **explicitly rejected Opus as "the security/bio row
only"** — middle-tier blindness. Opus 4.8 (USD 5 in / 25 out) exists precisely for
judgment-shaped worker output, and the Fable orchestrator still adjudicates and
synthesizes, so the frontier backstop is never lost.

## Escalation rules

| Worker profile | Route |
|---|---|
| Verdict/evaluation feeding a hard-to-reverse decision | `"opus"` |
| Adversarial verifier of subtle correctness claims | `"opus"` |
| Sonnet pilot showed quality gaps | escalate that class to `"opus"` before pulling inline |
| Security/bio-adjacent | `"opus"` (unchanged from base table) |
| Execution / mechanical / synthesis | `"sonnet"` / `"haiku"` / Fable main loop (unchanged) |

Escalation is per-worker. "This is important" alone is not a trigger.

## Opus 5 readiness

`model: "opus"` is an alias that resolves to Opus 5 automatically at release — the
skill needs no edits. On release day: re-run `evals/`, re-verify pricing, and expect
the escalation boundary to widen (Opus 5 workers absorbing judgment profiles that
today stay inline on Fable).

## Install

Clone into your skills directory:

```bash
git clone https://github.com/juniper-tc02e/fable-opus-orchestrator \
  ~/.claude/skills/fable-opus-orchestrator
```

Restart Claude Code and it loads as `fable-opus-orchestrator@skills-dir`. Pair it with
[fable-sonnet-orchestrator](https://github.com/juniper-tc02e/fable-sonnet-orchestrator) —
this skill is a delta on it and assumes it is installed.

This is a skill directory, not a plugin: `SKILL.md` sits at the repo root, so there
is no `.claude-plugin/plugin.json` and `claude plugin validate` does not apply to it.

## Testing

[TESTING.md](TESTING.md) has the red/green evidence. Eval cases live in `evals/`:

```bash
claude plugin eval ~/.claude/skills/fable-opus-orchestrator
```

## Pricing note

Prices are USD per million tokens, verified against Anthropic's published model
reference in July 2026 (Fable 5: 10 in / 50 out; Opus 4.8: 5 in / 25 out; Sonnet 5:
3 in / 15 out, intro 2/10 through 2026-08-31). Prices change — re-check before relying on them.

## Author

Ong Jun Kai — [LinkedIn](https://www.linkedin.com/in/jun-kai-ong-/)

## Licence

Apache 2.0. See [LICENSE](LICENSE).
