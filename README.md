# Antigravity Workspace

Configured with a disciplined AI coding workflow:

1. **Superpowers** (`.agents/plugins/superpowers/`) — Default workflow (clarify → plan → approval on large tasks → small steps → verify before finishing).
2. **GSD Core** (`.agents/skills/gsd-*`, `.agents/gsd-core/`) — On-demand only for large, multi-phase projects (say `"use GSD"`).
3. **Agentic Awesome Skills** ([SKILLS.md](./SKILLS.md)) — Minimal starter pack of 5 `safe` web/app skills; add more on demand.
4. **CodeRabbit** (`.coderabbit.yaml`, `.agents/skills/coderabbit-*`) — Automated AI code review for pull requests and local diffs.

See [AGENTS.md](./AGENTS.md) for the active workspace rules.

## Verifying CodeRabbit

Open a pull request against `main` to confirm CodeRabbit posts a review summary and inline feedback using [`.coderabbit.yaml`](./.coderabbit.yaml). On public repos with fewer than 10 stars, comment `@coderabbitai review` if a review does not start automatically.
