# Workspace Agent Rules

These rules are always active for this Antigravity workspace.

## 1. Default Workflow = Superpowers

**Superpowers** (`.agents/plugins/superpowers/`) is the **default workflow** for all coding tasks.

For every coding task, follow this loop:
1. **Clarify first** — If requirements are unclear, ask short, focused clarifying questions before writing code (see `brainstorming` skill).
2. **Plan / design** — Present a concise plan or design (files to touch, approach, how you'll verify it) before large changes (see `writing-plans` skill).
3. **Wait for approval on large tasks** — For multi-file features, refactors, or architectural changes, pause and get confirmation before implementing.
4. **Implement in small steps** — Keep edits focused, clean, and reversible. Write tests when appropriate (see `test-driven-development` skill).
5. **Verify before finishing** — Always run relevant tests, builds, or checks and report the actual result before saying a task is done (see `verification-before-completion` skill). For bugs, trace the root cause systematically (see `systematic-debugging` skill).

Start sessions by respecting Superpowers' `using-superpowers` guidance, without letting it override the rule below about GSD Core.

## 2. GSD Core = On-Demand Only

**GSD Core** (`.agents/skills/gsd-*`, `.agents/gsd-core/`) is installed for large, multi-phase projects — **do NOT run it by default**.

- Only activate GSD Core's **Discuss → Plan → Execute → Verify → Ship** loop when the user explicitly says **"use GSD"** (or invokes a `/gsd-*` skill directly).
- When the user says "use GSD", use the installed GSD skills (`gsd-new-project`, `gsd-discuss-phase`, `gsd-plan-phase`, `gsd-execute-phase`, `gsd-verify-work`, `gsd-phase`, `gsd-code-review`, etc.). Note: `ship.md` is available under `.agents/gsd-core/workflows/ship.md`.
- Do NOT mix Superpowers planning and GSD planning automatically on the same task.

## 3. Plan Before Large Changes

- Always outline a short plan before making non-trivial edits, adding dependencies, or changing multiple files.
- Never overwrite existing user files, `.gitignore`, or agent rules without showing a diff first and getting approval.
- Ask for confirmation before installing anything globally or outside this workspace.

## 4. Always Verify Before Finishing

- Run available tests, linters, type checks, or build commands before claiming a task is complete.
- If a command or check fails (or cannot be run), report the exact error honestly — never fake or assume success.

## 5. Skills Catalog Discipline

- **Never install all 3,900+ skills** from `sickn33/agentic-awesome-skills` (or any large catalog). That bloats context and degrades quality.
- Only install individual skills on demand when a project actually needs them. See [SKILLS.md](./SKILLS.md) for the exact one-command instructions.

## 6. Explain Changes Simply

- The user is learning — explain what you changed, **why** you changed it, and how to test or use it in plain, jargon-free language.
- Keep explanations concise and point to the specific files created or modified.
