# Skills Guide (`SKILLS.md`)

This workspace uses **on-demand skill installation** to keep your AI context fast and clean.
Do **not** install the full 3,900+ skill catalog from `sickn33/agentic-awesome-skills`.

- **Browse the catalog online:** https://aaskills.tech/
- **Full catalog list (GitHub):** https://github.com/sickn33/agentic-awesome-skills/blob/main/CATALOG.md
- **Current release referenced:** `v23.3.0`

---

## Installed Starter Skills (`.agents/skills/`)

These 5 `safe`-rated starter skills from `sickn33/agentic-awesome-skills` were installed for general web/app development (chosen to avoid duplicating Superpowers' workflow skills):

| Skill | Why it's installed |
| :--- | :--- |
| `clean-code` | Guides clean, readable code and refactoring habits (great while learning). |
| `web-design-guidelines` | Reviews UI files against modern web design and accessibility guidelines. |
| `tailwind-design-system` | Design tokens, component variants, and responsive patterns for Tailwind CSS apps. |
| `api-design-principles` | REST & GraphQL API design best practices and checklists. |
| `javascript-testing-patterns` | Practical JS/TS testing patterns (complements Superpowers' TDD workflow). |

*(Workflow plugins/skills are separate: **Superpowers** lives in `.agents/plugins/superpowers/`, and **GSD Core** lives in `.agents/skills/gsd-*` + `.agents/gsd-core/`.)*

---

## Add a New Skill Later (One Command)

### Option 1: Using GitHub CLI (`gh`) — easiest if signed in

Run `gh auth login` once on your laptop/desktop (if not already signed in), then from your project root run:

```bash
gh skill install sickn33/agentic-awesome-skills skills/<skill-name>/SKILL.md --agent antigravity-cli --scope project --pin v23.3.0
```

Preview a skill before installing:

```bash
gh skill preview sickn33/agentic-awesome-skills skills/<skill-name>/SKILL.md@v23.3.0
```

*(Example: replace `<skill-name>` with `wcag-audit-patterns` or `nextjs-app-router-patterns`. Check the exact skill folder name in `CATALOG.md` first.)*

### Option 2: Using Git (works without signing into `gh`)

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/sickn33/agentic-awesome-skills.git /tmp/aas-pick && git -C /tmp/aas-pick sparse-checkout set --no-cone /skills/<skill-name>/ && cp -r /tmp/aas-pick/skills/<skill-name> .agents/skills/ && rm -rf /tmp/aas-pick
```

---

## Removing a Skill

Delete its folder from `.agents/skills/`:

```bash
rm -rf .agents/skills/<skill-name>
```
