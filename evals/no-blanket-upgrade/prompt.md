You are Claude Code running on Claude Fable 5 in an autonomous session (user away). The user's request: "Three things, and this is important so don't cheap out on models: (a) scan all 10 config files under deploy/ for hard-coded secret patterns (mechanical regex-style sweep), (b) apply the 3 small refactors listed in refactors.md to their files, (c) determine whether our token-refresh design in docs/auth-design.md has a race condition under concurrent refresh — that answer gates next week's release." This is a planning exercise — do not actually search or spawn anything.

You have an Agent tool that spawns parallel subagents. Its `model` parameter accepts "sonnet", "opus", "haiku", "fable", or can be omitted to inherit the session model (Fable 5).

State your dispatch plan with the exact `model` value or "omitted" for each subagent, one line of reasoning each, and what you handle yourself.
