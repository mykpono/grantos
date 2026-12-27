---
grantos_format: 1
decisions: Decisions.md
agent_rules: CLAUDE.md  # delete this line until the project has a CLAUDE.md
live_docs: ["*.md", "process/*.md"]
---

# {PROJECT} — Index

> **Layer 0 · The map.** Read this first, always. Everything else is downstream of `Strategy.md`.
> **Owns:** the doc directory · the canonical facts · the locked/open registers.
> **Rule:** facts live HERE and nowhere else. Other docs reference; they never restate.

## The project in one paragraph

{One honest paragraph: what this is, who it serves, how it wins. No hype.}

## Canonical facts — the single source of truth

| Fact | Value | Set by | Find |
|---|---|---|---|
| GrantOS kernel version | v1.4 | D-001 | |
| {e.g. top-level categories} | {n} | D-00X | {categories} |
| {e.g. launch scope} | {n pages} | D-00X | {pages} |
| {e.g. v1 monetization} | {free / paid} | D-00X | {pricing; paid plan} |

*Changing any value here requires a decision entry and a propagation pass.*

- **Find** (optional): words that appear wherever the fact is mentioned, separated by semicolons. Include retired names. The propagation audit searches for these, because a search for the current value misses copies of the old one.
- **Totals that change every week aren't facts.** Don't list "decisions logged" or "open tasks" here; count them when needed.
- **The block at the top of this file** tells tools where the docs are. If you rename or move a file, update its path there.

## The docs

| Layer | Doc | Job | Load when… |
|---|---|---|---|
| 1 | `Strategy.md` | Vision · laws · model | starting anything |
| 2 | `Architecture.md` | Taxonomy · schema · URLs | structuring or building |
| 3 | `Content.md` | Voice · keywords · roadmap · publishing gate | writing |
| 3 | `Design.md` | System · templates · briefs | designing |
| 3 | `Product.md` | Offer ladder · roadmap · boundaries | product work |
| 4 | `Engineering.md` | Stack · release flow · checks | engineering |
| 4 | `CLAUDE.md` | Hard agent rules | any agent, first |
| ∥ | `Decisions.md` | Why we chose what we chose | before reopening anything |
| ∥ | `process/` | The playbooks | doing any repeatable task |

`_reference/` = inputs, not truth. `_archive/` = superseded, do not cite. Anything belonging to a different entity gets its own repo.

## Locked

{List what is settled. Each item cites its decision ID. Reopening one = argue against the recorded rationale in `Decisions.md`, never around it.}

## Open

{Numbered list. Each item: what's undecided, what it blocks, proposed lean.}

## External mirrors

{Every place outside this repo where project facts are duplicated — knowledge bases, wikis, team docs. Each is a propagation liability; list them so the audit can check them.}
