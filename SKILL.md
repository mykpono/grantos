---
name: grantos
description: GrantOS — install and operate a doc-and-decision operating system for any project. Layered docs (Index/Strategy/Architecture/domain siblings), a decision log with propagation discipline, and repeatable process playbooks. Use when starting a new project, restructuring a messy doc corpus, logging a decision, running a propagation audit / verification pass / content gate / ship checklist, or feeding project learnings back into the framework.
---

# GrantOS

A reusable operating system for project documentation, decisions, and repeatable processes. Full rationale: `docs/framework.md`. Templates: `template/`. Kernel history: `CHANGELOG.md`. Current kernel: **v1.4**.

## Core model (memorize this)

- **Layers, strict downward inheritance:** 0 `Index.md` (map + canonical facts + locked/open + external mirrors + kernel version) → 1 `Strategy.md` (vision + laws) → 2 `Architecture.md` (taxonomy · schema · semantics · URLs) → 3 `Content.md` / `Design.md` / `Product.md` (a menu, not a mandate) → 4 `Engineering.md` + `CLAUDE.md` (agent contract). A child never contradicts a parent.
- **Two spines:** `Decisions.md` (what/why/reversible/propagates-to) and `process/` (playbooks).
- **Three propagation rules:** (1) one fact, one home — `Index.md` only, everything else references; (2) every doc declares owns/inherits/never-contains; (3) a decision is done when *propagated*, not when made.
- **Kernel vs. adaptation:** six kernel rules (`docs/framework.md` ★) are adopted verbatim. Everything else adapts by **adding and filling, never by editing kernel rules**; every deviation is logged as a decision in that project.

## When asked to INSTALL into a new project

1. Give every new project the five starter parts from `template/`: `Index.md`, `Decisions.md`, the four lines in `CLAUDE.starter.md` (add them to the project's `CLAUDE.md`), `process/make-a-decision.md` and `process/propagation-audit.md`. Everything else is optional and arrives at the stage that needs it (staged table in `docs/framework.md`). Don't impose the full set on day one.
2. Copy the files into the project root. Keep the project's own files and names: add to an existing `CLAUDE.md` or decision log instead of replacing it. Fill every `{placeholder}` from what the project says, or ask. If existing docs contradict each other or a decision, list it under Open and ask which is right. Record the kernel version in `Index.md`, and set the file paths in the block at its top. Delete lines for docs you didn't install.
3. Fill `Index.md` first, then `Strategy.md`, then downward. Never fill a child before its parent. Skip docs that aren't installed.
4. When the project installs the full `CLAUDE.md` contract, write project-specific hard rules into it (3–6, imperative, one-line-why each). When it installs `Architecture.md`, specify the project's **concrete** validity test there — "output + mechanism" means different things per domain.
5. Seed `Decisions.md` with D-001 ("Adopted GrantOS v1.4") listing every adaptation and omission.
6. List all **external mirrors** (knowledge bases, wikis, other tools holding project facts) in `Index.md` — they are propagation liabilities.

## When asked to MIGRATE an existing project

1. Run `template/process/propagation-audit.md` against the existing corpus first — inventory docs, extract restated facts, find contradictions. Report before restructuring.
2. Rebuild top-down; move each fact to its single home; replace copies with references.
3. Archive superseded docs under `_archive/` with a header naming what superseded them. Check external mirrors for stale copies — update or mark them.
4. Reconstruct `Decisions.md` from evidence *only where rationale is actually recorded*; mark reconstructed entries as such — never invent rationale.

## When operating day-to-day

- Any constraining choice → `process/make-a-decision.md`. Adding structure → `process/add-a-node.md`. Publishing → `process/content-review.md`. Releasing → `process/ship.md`.
- Periodically (or after any structural change): `process/propagation-audit.md`. Skip a step when the project doesn't have the doc it names. D-003 and D-005 in that playbook are GrantOS's own decisions, not the project's. Before build phases: `process/verification-pass.md` (adversarial — try to fail things; state your prior first).
- When a playbook fails, gets skipped repeatedly, or is missing → `process/evolve-framework.md`: log locally, classify (local quirk / adaptation / kernel change), promote with evidence, bump `CHANGELOG.md`. A kernel release must pass `eval/eval-harness.md` (labeled corpora, numeric thresholds) before the version bump ships.
- Load minimally: CLAUDE.md → Index.md → the one Layer-3 doc the task needs.

## The eval harness (kernel-maintenance layer)

`eval/` measures whether the gates actually catch defects — labeled planted-defect corpora, stated `n`, catch-rate/false-alarm computed, thresholds set. It runs when **GrantOS ships a kernel version**, not per-project or per-artifact (that placement respects the ceremony-creep guard; see D-002 in `CHANGELOG.md`). Projects consume the result, never the harness. Passing shows the gates catch these planted defects, not that projects turn out better (`docs/evidence.md`). Each gate is run **≥3× blinded** and reported as mean + range (D-004); zero-tolerance gates (propagation) run mechanical-grep + union-of-≥3, never a single LLM pass (D-005).

## Hard lines (apply even if the user's docs don't say so yet)

- Never restate a canonical fact outside `Index.md`; reference it.
- Never reopen a logged decision without arguing against its recorded rationale.
- Never cite `_archive/` or `_reference/` as authority from a live doc.
- Never invent a source to legitimize a number; demote or delete instead.
- Never respond to skipped ceremony by adding ceremony — shrink the process and log why.
