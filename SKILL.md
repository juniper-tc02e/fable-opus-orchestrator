---
name: fable-opus-orchestrator
description: Use when a Fable 5 session fans out worker tasks that are judgment-heavy — verdicts, viability or architecture evaluations, adversarial verification guarding hard-to-reverse decisions, deep-debugging analysis, judge panels — and the choice looks like "sonnet is too weak" vs "inherit Fable at full price"; also when a Sonnet pilot worker underperformed. Covers Opus-worker escalation economics as a delta on fable-sonnet-orchestrator.
---

# Fable Orchestrates, Opus Judges

Applies only when the session model is Fable — on Opus sessions use opus-sonnet-orchestrator. fable-sonnet-orchestrator applies in full; this skill adds the tier its table hides: **`"opus"` is the judgment-capable worker tier at half Fable's price** (Opus 4.8: USD 5 in / 25 out per MTok, vs Fable's 10/50 and Sonnet's 3/15) — not only the security/bio row.

## Route a worker to `"opus"` when

- Its output is a **verdict or evaluation feeding a hard-to-reverse decision** (viability calls, architecture tradeoffs, go/no-go). Don't inherit Fable for these workers: you (Fable) do the final adjudication and synthesis anyway, so the frontier backstop already exists — a parallel Fable evaluator fleet pays twice for the same layer. Panel workers score and recommend; only Fable adjudicates.
- It's an **adversarial verifier guarding a hard-to-reverse decision** — sonnet-generates / opus-verifies beats sonnet-verifies-sonnet there. Where the downstream decision is reversible, the base recipe's sonnet verifier stands.
- A **sonnet pilot showed quality gaps** — re-pilot one opus worker, then escalate that worker class before pulling the work inline to Fable.
- Security/bio-adjacent work (unchanged from the base table).

## Keep

Base tiers unchanged (see fable-sonnet-orchestrator): execution on sonnet, mechanical on haiku, decompose/adjudicate/synthesize on the Fable main loop. Escalation is per-worker — never a blanket fleet upgrade, and "this is important" is not by itself an escalation trigger.

## Opus 5 readiness

`model: "opus"` is an alias tracking the newest Opus release, so it should resolve to Opus 5 automatically at launch — verify then, re-run evals/, and re-check pricing (figures above are Opus 4.8). Expect the escalation boundary to widen: Opus 5 workers should absorb most judgment profiles that today stay inline on Fable.
