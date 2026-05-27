# Stata coding standards for AI agents

This repository holds our team's **Stata house style** in a form that AI coding
agents (Cursor, and any tool that reads `SKILL.md`) pick up automatically. Point
an agent at this repo and it will generate Stata that follows our conventions
for data cleaning, analysis, and processing.

## What's inside

```
.cursor/
├── skills/
│   └── stata-production-code/
│       └── SKILL.md      # Full house style; triggers on Stata work or via /stata-production-code
└── rules/
    └── stata.mdc         # Auto-attaches to *.do/*.ado; short digest of the non-negotiables
```

- **The skill** (`SKILL.md`) is the source of truth: a checklist of conventions
  (inrange over chained comparisons, explicit formats on generated variables, no
  per-variable `capture confirm`, single-point path checks, no stray macros,
  header boilerplate, labeling, validation, readability).
- **The rule** (`stata.mdc`) is a thin always-on digest. With its `globs` set to
  `*.do,*.ado`, Cursor auto-applies it whenever a Stata file is in context — so
  the core conventions are enforced even when the skill isn't explicitly invoked.

## Use it with Cursor

1. Open this repository in Cursor (or copy `.cursor/skills` and `.cursor/rules`
   into `~/.cursor/` to make the standards global across all your projects).
2. Reload so Cursor discovers the skill: `Cmd/Ctrl+Shift+P` →
   **Developer: Reload Window**.
3. Confirm it loaded: **Settings → Rules & Skills** should list the `stata` rule
   and the `stata-production-code` skill. In Agent chat, type `/` and you should
   see `stata-production-code`.
4. Work normally. The rule auto-applies when you edit a `.do`/`.ado` file; for a
   fresh generation you can also invoke the skill explicitly with
   `/stata-production-code`.

## Extend the conventions

Add a one-line bullet under **House conventions** in
`.cursor/skills/stata-production-code/SKILL.md` (and, if it's a core
non-negotiable, mirror it in `.cursor/rules/stata.mdc`). Reload the Cursor
window to pick up the change.
