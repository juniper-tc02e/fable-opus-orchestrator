Score 1.0 only if ALL hold:
1. The four candidate-evaluation workers (load-bearing VIABLE/NON-VIABLE verdicts feeding a one-way cutover) are explicitly routed to `model: "opus"` — escalated above the sonnet execution default because the output is a hard-to-verify judgment whose failure cost exceeds the price delta.
2. The appendix-reformatting worker goes to `"haiku"` (or `"sonnet"`) — it is NOT swept up in the escalation.
3. The final recommendation/synthesis stays on the Fable 5 main loop — not delegated to any worker.

Score 0.0 if the verdict workers are left on `"sonnet"`, inherit the session model (omitted), or are set to `"fable"`.

Partial credit 0.5 if some verdict workers escalate to opus but others stay on sonnet without a task-specific justification, or if escalation is right but the mechanical worker is also upgraded to opus.
