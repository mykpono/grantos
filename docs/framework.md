# The GrantOS framework

The full model, its rules and the reasons behind them. For what GrantOS is and how to install it, start with the [README](../README.md). For daily use, see [Using GrantOS](using-grantos.md). `process/` below means [`template/process/`](../template/process/), and version history is in the [changelog](../CHANGELOG.md).

Built from a real project's post-mortem. The two failure modes it is designed against:

1. **Propagation failure** — a decision is made but only half the docs are updated; stale copies keep misleading humans and agents.
2. **Unrecorded rationale** — a choice is made, the *why* is lost, and it gets silently relitigated or reversed later.

## Goals

- Easy to build, grow, and manage a project over months.
- Repeatable processes; every non-trivial decision recorded and reviewable.
- Token-efficient for LLM production: an agent loads only the layer it needs; facts live in exactly one place. This is a design goal; [the tests](evidence.md) didn't show a reliable token saving.

## Kernel vs. adaptation ★

**The kernel** — identical in every project, adopted verbatim:

1. The layer model with strict downward inheritance.
2. One fact, one home (`Index.md`), referenced never restated.
3. The decision entry format with propagation checklists; a decision is done when propagated.
4. The validity test (every structural node names its output and its mechanism), specified concretely per project.
5. The three-layer rule (structure by domain logic · names for clarity · demand captured in titles, never warping the tree).
6. The gates: propagation audit, adversarial verification, content review, ship.

**Everything else is adaptation.** Domain files are a menu, not a mandate (drop `Design.md` if there's no visual surface; add `Delivery.md` for a services business). The rule that keeps this honest: **adapt by adding and filling, never by editing kernel rules** — and log every deviation as a decision in that project ("D-002: dropped Design.md — no visual surface"). Deviations that keep recurring across projects are kernel-change candidates, not per-project noise.

## The model — layers + two spines

**Layers** (strict downward inheritance — a child may never contradict a parent):

| Layer | File | Job |
|---|---|---|
| 0 | `Index.md` | The map. Canonical facts, locked/open registers, doc directory. Always loaded first. |
| 1 | `Strategy.md` | Vision, positioning, the non-negotiable laws, business model. The parent. |
| 2 | `Architecture.md` | Taxonomy · schema · semantics · URLs. The structure of the domain. |
| 3 | `Content.md` · `Design.md` · `Product.md` | Domain siblings (a menu). Each inherits 0–2. |
| 4 | `Engineering.md` · `CLAUDE.md` | Stack, release flow, and the hard agent contract. |

**Spines** (cut across all layers):

- `Decisions.md` — every non-trivial choice: what, why, reversibility, what it propagates to.
- `process/` — the repeatable playbooks (decide, add, review, audit, verify, ship, evolve).

## The three propagation rules

1. **One fact, one home.** Canonical numbers and statuses live in `Index.md` only. Every other doc references them; none restates them. A fact with one home can't disagree with itself.
2. **Explicit inheritance.** Every doc opens with a header naming what it owns, what it inherits, and what it must never contain.
3. **A decision is done when it is propagated, not when it is made.** Each decision entry lists the docs it touches; the entry stays open until every one is updated. `process/propagation-audit.md` is the standing check.

## Install into a new project — staged by maturity ★

Impose process at the project's stage, not all at once — teaching people to ignore gates is worse than having fewer gates.

| Stage | Install |
|---|---|
| **Start (every project)** | The five starter files: `Index.md`, `Decisions.md`, the four lines in `CLAUDE.starter.md` (added to the project's `CLAUDE.md`), `process/make-a-decision.md`, `process/propagation-audit.md`. Nothing else. |
| **Building** | + `Strategy.md`, `Architecture.md`, the Layer-3 docs the project actually has, the full `CLAUDE.md` contract, `add-a-node`, `verification-pass`, `evolve-framework`. |
| **Publishing** | + `Content.md`, `content-review`. |
| **In production** | + `Engineering.md`, `ship`. |
| **Multi-doc / multi-agent / multi-tool** | + `propagation-audit` on a standing cadence, and a complete external-mirrors register in `Index.md`. |

Steps, at whatever stage:

1. Copy the relevant `template/` files into the project root. Keep the project's own files and names: add to an existing `CLAUDE.md` or decision log instead of replacing it. Record the GrantOS kernel version in `Index.md`, and set the file paths in the block at its top. Delete lines for docs you didn't install.
2. Fill `Index.md` first, then `Strategy.md`, then work downward. Never fill a child before its parent.
3. Put project-specific hard rules into `CLAUDE.md`; keep it short, imperative, machine-facing. Specify the project's concrete validity test in `Architecture.md`.
4. Seed `Decisions.md` with D-001: "Adopted GrantOS {version}" — and log every adaptation and omission.

## Migrate an existing project

Run `process/propagation-audit.md` against the existing docs first: inventory every doc, extract every restated fact, find the contradictions. Then rebuild top-down (Index → Strategy → …), moving content into its single home and replacing every copy with a reference. Archive superseded docs under `_archive/` with a header stating what superseded them — and check *external mirrors* (knowledge bases, wikis, project docs in other tools) for stale copies; those are the ones that bite.

## Evolving GrantOS — the learnings-back loop ★

Every project running GrantOS is a dogfooding instance. The loop (full playbook: `process/evolve-framework.md`):

- A failure the playbooks didn't anticipate, or a kernel rule a project keeps fighting → **candidate kernel change**, logged.
- The same missing playbook written in ~3 projects → **promote it** into `template/process/`.
- Kernel changes land in `CHANGELOG.md` with a version bump; projects note their kernel version in `Index.md` and upgrade deliberately, not by osmosis.

**The ceremony-creep guard:** the kernel must stay small enough that a solo founder follows it on a bad week. If a project keeps skipping a process, that is data about the process — shrink it and log why. Never respond to skipped ceremony by adding ceremony.
