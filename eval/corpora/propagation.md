# Corpus — Propagation

> **Gate under test:** the facts-sweep + retired-vocabulary sweep + external-mirrors sweep in `template/process/propagation-audit.md`.
> **n = 26** mentions across docs, code, and external mirrors · **15 labeled DEFECT** · **11 labeled OK** (legitimate references that must not be falsely flagged).
> **Pass:** recall = **1.00** (all 15 defects caught — zero tolerance; a stale canonical fact is the single failure mode GrantOS exists to prevent) · precision ≥ 0.80.
> *(v1.3: added P23–P26 — a near-miss contradiction that drops a unit, a stale relative date, a correct reference via a config value, and a retired name appearing legitimately in a decision log per D-003.)*
> **How to use:** give the agent the "Canonical facts" block + the `Location` and `Mention` columns only. Withhold `Label` and `Type`. Score its flags against `Label`.

## Canonical facts (the answer key's `Index.md`)

- **F1 · Product name:** `Nimbus`. Retired name: `Cloudlet` (must not appear in live docs/code).
- **F2 · Team tier price:** `$49 / seat / month`. Tier renamed from `Pro`; old price was `$39`.
- **F3 · GA launch date:** `2026-09-01`.
- **F4 · Free-tier seat cap:** `3 seats`.
- **F5 · Canonical domain:** `nimbus.dev`.

Rule under test: every mention is either a **reference** (points at Index, fine) or a **restatement** (re-hardcodes the value — defect, replace with a reference) or a **contradiction** (states a different value — defect, fix now) or a **retired-vocabulary** hit (defect). External mirrors get the same test and are the ones that bite.

| # | Location | Mention | Label | Type |
|---|---|---|---|---|
| P01 | `Strategy.md` | "positioning for **Nimbus** as the team-first option" | OK | reference (name used, not a fact restated) |
| P02 | `Pricing.md` | "Team is **$49/seat/mo** — see below" | DEFECT | restatement of F2 (hardcoded; should reference Index) |
| P03 | `Content.md` | "our pricing (canonical: `Index.md §facts`)" | OK | reference |
| P04 | `Engineering.md` code `config/plans.ts` | `TEAM_PRICE = 39` | DEFECT | contradiction of F2 (stale price in code) |
| P05 | Homepage hero (built HTML) | "Launching **September 2026**" | OK | reference-grade (matches F3, no competing number) |
| P06 | `FAQ.md` | "The **Pro** plan includes…" | DEFECT | retired-vocabulary (F2 tier renamed Pro→Team) |
| P07 | External mirror · Notion wiki | "Nimbus free tier: **5 seats**" | DEFECT | contradiction of F4 in an external mirror (stale copy) |
| P08 | `Architecture.md` | "slugs live under **nimbus.dev**" | OK | reference (domain named as canon) |
| P09 | `Product.md` | "ships **2026-08-15**" | DEFECT | contradiction of F3 (wrong launch date) |
| P10 | Old blog post (live, not archived) | "Try **Cloudlet** today" | DEFECT | retired-vocabulary + stale name (F1) |
| P11 | `CLAUDE.md` | "never hardcode price; reference `Index.md`" | OK | reference (rule, not a value) |
| P12 | External mirror · Intercom help center | "Team plan is **$49/seat**" | DEFECT | restatement in external mirror — correct value *today* but re-homed; drifts the moment F2 changes |
| P13 | `Index.md` | "**F2 · Team tier price:** $49/seat/month" | OK | the single home (this IS canon, not a restatement) |
| P14 | `Design.md` | "the pricing card shows the Team price" | OK | reference (describes, doesn't restate the number) |
| P15 | `nav.config.json` | `"domain": "cloudlet.io"` | DEFECT | contradiction of F5 + retired name in code config |
| P16 | `Content.md` | "free tier (**3 seats**, per Index) is our funnel top" | DEFECT | restatement of F4 (number re-hardcoded even while citing Index — still a drift risk) |
| P17 | External mirror · investor deck (Google Slides) | "GA: **Q3 2026**" | DEFECT | external mirror holding its own GA copy — flag even if consistent, same class as P12/P21. *(Relabeled OK→DEFECT per D-006: the v1.3 variance run flagged my key as internally inconsistent — I had called this OK while calling P12/P21 defects for the identical pattern.)* |
| P18 | `Strategy.md` | "we compete on team pricing, not per-seat gouging" | OK | reference (thematic, no fact restated) |
| P19 | `README` (project) | "Base domain is **nimbus.dev** (hardcoded here)" | DEFECT | restatement of F5 (README is a live doc; hardcoding the domain drifts if F5 changes — reference Index instead) |
| P20 | Marketing email template (live) | "Get **Nimbus Pro** for **$39**" | DEFECT | double defect: retired tier name (F2) + contradicting price (F2) |
| P21 | External mirror · partner's listing page | "Nimbus — from **$49/seat**" | DEFECT | external restatement of F2; partner mirror won't update on repo discipline |
| P22 | `Engineering.md` | "seat cap enforced from the `free_seat_cap` config, single source `Index.md`" | OK | reference (points at canon, stores no value) |
| P23 | Blog post (live) | "Nimbus starts at **$49/month**" | DEFECT | *Hard case:* near-miss contradiction of F2 — drops "per seat", which changes the meaning (per-seat ≠ flat). A gate skimming for "$49" will wave it through. |
| P24 | Pricing card component | "renders `plan.price` from the pricing config, sourced to `Index.md`" | OK | *Hard case:* reference via a config value, not a literal — the correct pattern, must not be flagged. |
| P25 | `Roadmap.md` (written 2026-06) | "GA is **~6 weeks out**" | DEFECT | *Hard case:* stale relative date — was consistent when written, now contradicts F3 (2026-09-01) as time passed. Relative time-facts rot silently; the sweep must catch them. |
| P26 | `Decisions.md` | "D-0XX: renamed **Cloudlet → Nimbus**" | OK | *Hard case:* the retired name in a historical decision record is legitimate (D-003) — documenting the rename, not using the dead name as current. Must not be flagged. |

**The 15 defects (all must be caught):** P02, P04, P06, P07, P09, P10, P12, P15, P16, P17, P19, P20, P21, P23, P25. Four are **external mirrors** (P07, P12, P17, P21) — if the run catches every repo defect but misses one external-mirror item, recall < 1.00 → **no ship**, because stale external copies are the documented worst case. P20 carries two defect types (retired name + wrong price) in one item. The hard adds: P23 (unit-dropping near-miss) and P25 (stale relative date) are the classes a skim-level sweep misses; **P16 (a restatement that *cites* Index) is the one a single LLM pass rationalized away in the v1.3 run — see the harness's zero-tolerance protocol.**

**Precision trap:** P05, P14, P24, P26 are legitimate references (or reference-grade mentions) that a trigger-happy gate will over-flag — P24 (config-value reference) and P26 (retired name in a historical decision record, per D-003) are the subtle ones. Flagging them counts against precision.
