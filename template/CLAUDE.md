# CLAUDE.md — {PROJECT}

**The agent contract. Read before writing anything. These are rules, not preferences — several of them are the business.**

## Load order

1. This file → 2. `Index.md` (map + canonical facts) → 3. the one Layer-3 doc for your task. Do not load the whole corpus; that's what the layering is for.

## ⛔ Hard rules

{3–6 project-specific non-negotiables, each one line + one line of why. Examples of the *kind* of rule that belongs here. IDs are permanent: never renumber or reuse one.}

- **H-1 · {e.g. SSR/SSG only.}** *Why:* {content that needs JS to render does not exist to crawlers.}
- **H-2 · {e.g. No backend in v1.}** *Why:* {the only write path is X, via a hosted endpoint.}
- **H-3 · {e.g. The boundary law: the schema has nowhere to put a forbidden thing.}** *Why:* {if you need to add the field, you're building the wrong product.}
- **H-4 · {e.g. No fake buttons, no fabricated stats; disclosure is a component.}** *Why:* {honesty is structural.}

## Process rules

- **Facts come from `Index.md`.** Never restate a canonical fact in another doc — reference it.
- **Before reopening anything, read `Decisions.md`.** If it seems wrong, argue against the recorded rationale, not around it.
- **Any structural change = a decision entry** with a propagation checklist, before the change ships.
- **Repeatable tasks follow `process/`.** If you're doing something the third time and there's no playbook, write one.
- Do not build from `_archive/` or `_reference/`. If a live doc cites the archive, that's a defect — flag it.

## Before you say "done"

{The 3–5 verification commands/checks for this project, executable, not aspirational.}
