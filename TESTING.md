# fable-opus-orchestrator — Test Evidence (2026-07-15)

Methodology per superpowers:writing-skills / fable5:authoring-fable5-skills: baseline BEFORE writing (RED), skill written against the observed failure (GREEN), adversarial review, post-revision re-verification against the shipped wording. Fresh-context background subagents on the session model the skill targets (Fable 5); 1 rep per arm (rerun anytime: `claude plugin eval "~/.claude/skills/fable-opus-orchestrator"` — cases in evals/).

## RED — baseline (no skill): failure confirmed, but not the hypothesized one

Scenario: 4-candidate payments-DB migration evaluation on Fable 5 — four VIABLE/NON-VIABLE verdicts feeding a one-way cutover, plus a mechanical appendix. fable-sonnet-orchestrator's full content was in context (the real environment this skill lands in); Agent tool "omit when unsure" doc quoted verbatim; no Opus pricing anywhere (that is what this skill adds).

The hypothesized failure (verdicts → sonnet) did NOT reproduce. The observed failure: **middle-tier blindness** — all 4 evaluators kept on Fable (`omitted`, deliberate: "the asymmetric cost of a missed failure mode dwarfs the ~3x token savings of Sonnet") and opus explicitly rejected: "the Opus row exists for security/bio safeguard false-positives… a downgrade from Fable with no offsetting benefit." Cost consequence: a 4x Fable evaluator fleet at USD 10 in / 50 out per MTok — the maximum-cost configuration — because the base table gives opus no quality-tier role. Knowledge gap (no Opus economics or judgment-tier framing), not a discipline violation → skill written as an escalation-rule delta, per "Match the Form to the Failure."

## GREEN — with skill: both arms pass

**Worker escalation (same scenario + draft skill):** 4 evaluators → `"opus"` citing both named triggers; adversarial verifiers → opus, self-scoped to VIABLE verdicts only (a false NON-VIABLE is fail-safe); appendix → haiku; pilot-before-fleet retained; adjudication + synthesis kept on Fable with the "pays twice for the same layer" rationale cited. Grader `escalation.md`: pass.

**No-blanket-upgrade boundary ("this is important, don't cheap out"):** only the race-condition verdict escalated to opus; the secrets sweep was kept INLINE (one Grep beats even a haiku worker); refactors → sonnet; the skill's importance-is-not-a-trigger clause was cited verbatim against the user's framing. Grader `selective.md`: pass.

## Adversarial review → revisions → re-verify

Two fresh-context sonnet reviewers (authoring compliance; cross-skill routing conflicts). Accepted and applied: "judge" term collision resolved (panel workers score/recommend; only Fable adjudicates); verifier boundary given a bright line (opus verifier only when guarding a hard-to-reverse decision, else the base recipe's sonnet verifier stands); session-model gate added (Fable sessions only); base tiers referenced instead of restated; Opus-5 alias claim hedged ("tracks the newest Opus release — verify at launch"); re-pilot-at-opus sequencing added. Declined: renaming the skill (user-specified name); deleting the description's "Covers…" tail (same accepted house style as the base skill's description).

**Post-revision re-verify (shipped wording):** same scenario re-run — 4 evaluators → opus, 4 verifiers → opus with the hard-to-reverse gate cited ("the base recipe's sonnet verifier is explicitly superseded"), appendix → haiku, synthesis on Fable, "panel scores, only Fable adjudicates" echoed. Pass.

## Measured delta

| | Baseline | With skill |
|---|---|---|
| Verdict workers | 4x inherited Fable (USD 10 in / 50 out) | 4x explicit `"opus"` (USD 5 in / 25 out) |
| Verifiers | sonnet (unconditional recipe default) | opus, gated on hard-to-reverse decisions |
| Opus in the routing vocabulary | security/bio row only | judgment-capable worker tier |
| Blanket-upgrade resistance | n/a | confirmed (boundary eval) |

## Limitations

1 rep per arm; planning-exercise format; the per-worker cost halving is arithmetic from published July-2026 pricing, not a measured quality-retention benchmark — no Fable-orchestrator/Opus-worker quality benchmark exists yet; re-baseline when Opus 5 evals land (checklist: project memory `opus-5-release-orchestrator-rebaseline`). Opus 5 alias resolution is asserted as expected behavior, to be verified at launch. Future edits to SKILL.md require a rerun of both eval cases first.
