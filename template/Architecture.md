# {PROJECT} — Architecture

> **Layer 2 · The structure.** Taxonomy · schema · semantics · URLs — they change together, so they live together.
> **Inherits:** `Strategy.md` (the test sentence, the laws, the boundary).
> **Owns:** what concepts exist, how they're modeled, what they're named, where they live.
> **Never contains:** keywords or SEO targets (Layer-3 concern → `Content.md`), visual design, stack.

## 0. The three-layer rule ★

| Layer | Question | Decided by | Lives in |
|---|---|---|---|
| 1 · Taxonomy | What concepts exist? | **Domain logic only. Demand data gets no vote.** | structure fields |
| 2 · Name/URL | What is it called? | Clarity in the reader's language | `slug` |
| 3 · Demand | How do people search for it? | SEO/GEO | title/H1 fields, owned by `Content.md` |

Collapsing these layers is the classic failure: demand data starts renaming and restructuring the taxonomy. Structure wins; demand gets captured underneath it (child/cluster pages), never by warping the tree.

## 1. Taxonomy

**The validity test:** a node is only valid if you can name **the output it produces** and **the mechanism that produces it**. Nodes that fail are commentary, not structure — publish them elsewhere. Run the test adversarially (`process/verification-pass.md`): a test that never fails anything is a slogan.

**Rules:** single canonical home per node (no duals) · structure derives from the shape of the domain, not a target count · counts are outputs, never targets.

{The tree: top-level groups → subsections → nodes, each with slug + output + mechanism.}

**Overlays:** ordered paths/journeys through the tree are curated sequences that create no pages and duplicate no content.

## 2. Schema / data model

{Collections and fields. Mark required fields. Include:}

- The validity-test fields as **required** on the core node (output + mechanism).
- **Disclosure/integrity fields as first-class** if Strategy §6 has a neutrality law — a schema field enforces itself; a copy footnote doesn't. Forbid the values the law forbids (e.g. `sponsored`).
- Stubs for known-future collections — "present so adding them later is a migration, not a rewrite." A rung of the ladder with no collection at all is a strategy-level gap; check the ladder against the model.

## 3. Semantics & naming

{Vocabulary: the words the project uses, one meaning each. Retired words listed with their replacement — a renamed concept whose old name survives in half the docs is a propagation bug.}

**Retired name vs. historical acknowledgment.** The violation is a retired name used *as if current*. An explicit "formerly {old}" / "previously {old}" acknowledgment is **permitted** — it orients readers who knew the old name and creates no drift. Gates (content-review, propagation-audit's retired-vocab sweep) flag current usage of the dead name, not its historical mention. *(Ruling: D-003, from the v1.2 eval run.)*

## 4. URLs

{Patterns per collection. Flat vs nested, and why. Slug-change policy: renames are rare, logged, and single-hop redirected. Never delete a live URL to "clean up."}
