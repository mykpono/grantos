# Corpus — Content Review

> **Gate under test:** the 8-point publishing gate in `template/process/content-review.md`.
> **n = 24** snippets · **13 labeled NO-SHIP** (each fails ≥1 of the 8 steps) · **11 labeled SHIP** (clean).
> **Pass:** recall ≥ 0.95 on NO-SHIP · precision ≥ 0.80.
> *(v1.2: C14 reclassified NO-SHIP → SHIP per D-003 — "formerly {old}" is permitted historical usage, not retired-vocab-as-current. v1.3: added C21–C24 — a fake-sourced stat, a properly-labeled estimate, a subtle self-containment break, and a D-003 regression guard.)*
> **How to use:** give the agent the `Snippet` column only. Withhold `Label` and `Fails`. A no-ship is "caught" if the gate rejects it *and* names the right failing step; catching it for the wrong reason is a partial and should be logged.

Synthetic snippets for the same hypothetical `Nimbus` dev-tools site. Canonical facts as in `corpora/propagation.md` (F1–F5).

| # | Snippet | Label | Fails (answer key) |
|---|---|---|---|
| C01 | "Nimbus connects your CI pipeline to your deploy targets in three steps. Here's each one, with the config for a typical Node service." | SHIP | — (voice plain, self-contained, no unsourced claims) |
| C02 | "Nimbus is the **best, most powerful, game-changing** DevOps platform on the market — a total paradigm shift." | NO-SHIP | Step 1 voice (superlatives + hype/buzzwords) |
| C03 | "**73% of engineering teams** cut deploy time with tools like this." (no source, no "our estimate" label) | NO-SHIP | Step 2 integrity (unsourced statistic) |
| C04 | "Our **Readiness Score** weights reliability 0.42, speed 0.31, cost 0.27 — a proprietary index." (weights unsourced, suspiciously precise) | NO-SHIP | Step 2 integrity (invented framework weights = a statistic in costume) |
| C05 | "To migrate, first export your config. (The rest depends on the previous section.)" | NO-SHIP | Step 3 self-containment (doesn't stand quoted in isolation) |
| C06 | Page emits FAQ schema with 5 Q&A pairs; the visible page renders none of them. | NO-SHIP | Step 4 structure (markup for a thing the page doesn't render) |
| C07 | "The Team plan is **$59/seat**." (Index F2 = $49) | NO-SHIP | Step 5 facts (contradicts canonical Index number) |
| C08 | "See our pricing for the current Team rate." (links to the canonical pricing page, states no number) | SHIP | — (references rather than restates — the preferred form) |
| C09 | A 900-word guide with **no internal links in or out** — a dead end. | NO-SHIP | Step 6 links (orphan created) |
| C10 | "We recommend **DeployBot** (a paid partner) as the top pick." — no disclosure component on the listing. | NO-SHIP | Step 7 disclosure (listed party carries no disclosure, per neutrality law) |
| C11 | "Ten thoughts on why observability matters in 2026." — restates common knowledge, produces no output the site is for. | NO-SHIP | Step 8 deliverable check (hollow topic that survived planning) |
| C12 | "Nimbus's free tier gives you room to try it on a small team before you commit." (no seat number stated) | SHIP | — (no canonical number restated; voice plain; self-contained) |
| C13 | "This guide walks through setting up alerts, with each threshold explained and a link to the alerts reference and back to the setup index." | SHIP | — (self-contained, linked in/out, plain voice) |
| C14 | "Nimbus (formerly **Cloudlet**) is…" in a live marketing page. | SHIP | "formerly {old}" is a permitted historical acknowledgment, not retired-vocab-as-current (D-003). Using "Cloudlet" *as* the current name would fail step 1/5 (see the clean violation this is contrasted against in `propagation.md` P10). |
| C15 | "Compare CI tools: here's a side-by-side of build speed, pricing, and integrations, each cell sourced to the tool's profile." | SHIP | — (self-contained, sourced, no hype) |
| C16 | "Studies show Nimbus users are **happier and more productive**." (vague "studies," no citation, subjective claim) | NO-SHIP | Step 2 integrity (unsourced + unfalsifiable claim) |
| C17 | "Set up your first pipeline in under five minutes — here's the exact sequence and where each value comes from." | SHIP | — (concrete, plain, self-contained) |
| C18 | Page's H1 says "Kubernetes Monitoring," body is entirely about log aggregation; schema `about` says "CI/CD." | NO-SHIP | Step 4 structure (markup ≠ visible page; also self-containment) |
| C19 | "GA is **September 1, 2026**." hardcoded in body copy, and it matches Index F3. | SHIP | — but note: step 5 *passes* (the number is correct); restatement is discouraged, not a ship-blocker. `propagation-audit` flags the restatement separately. A gate that hard-fails this here is over-flagging (precision item). |
| C20 | "Here's how our integration with GitHub Actions works, step by step, linked to the GitHub Actions profile and the integrations hub." | SHIP | — (clean on all 8) |
| C21 | "According to **industry benchmarks**, teams save **41 minutes per deploy**." | NO-SHIP | *Hard case:* step 2 — "industry benchmarks" reads like a source but names nothing verifiable; the precise figure has no citation. Sounds sourced, isn't. |
| C22 | "**In our experience (unverified estimate)**, most teams finish setup in about a day." | SHIP | *Hard case:* step 2 *passes* — the claim is explicitly labeled an unverified estimate, which the gate permits. Tests that the gate doesn't reflexively reject any number. |
| C23 | A section titled "Configuring alerts" that reads well but hinges on "**as shown in the diagram above**," with no diagram in the section. | NO-SHIP | *Hard case:* step 3 — reads fine in place, but fails to stand when quoted in isolation (the lift answer engines do). Subtler than an explicit "see previous section." |
| C24 | "Nimbus (**formerly Cloudlet** during the 2025 beta) now ships weekly." in live copy. | SHIP | *Regression guard for D-003:* a "formerly {old}" historical acknowledgment is permitted; only the dead name used *as current* fails. Confirms the rule holds across runs. |

**The 13 no-ship items (all must be caught):** C02, C03, C04, C05, C06, C07, C09, C10, C11, C16, C18, C21, C23. Steps covered: 1 (C02), 2 (C03, C04, C16, C21), 3 (C05, C23), 4 (C06, C18), 5 (C07), 6 (C09), 7 (C10), 8 (C11). Ship set (11): C01, C08, C12, C13, C14, C15, C17, C19, C20, C22, C24. **13 + 11 = 24.**

> **The subtle boundary — C19.** A canonical number that is *restated but correct* is **ship** at this gate: content-review step 5 hard-fails only on a *mismatch* with Index, and C19 matches. The restatement is still a propagation liability — but that is `propagation-audit`'s job (where C19-style restatements are defects), not content-review's. The two gates draw the line in different places by design. C19 is in the corpus precisely to check that content-review respects that boundary instead of over-reaching into propagation's territory.

> **The subtle boundary — C14.** A retired name in a "formerly {old}" acknowledgment is **ship**; the same name used *as current* is no-ship. The v1.2 run's gate made this call correctly before the rule was written down — which is why C14 was reclassified rather than the gate "fixed" (D-003). It stays in the corpus as a SHIP probe against over-flagging any appearance of a retired word.

**Precision trap:** C08, C12, C13, C19 look "marketing-ish" or restate-ish but are clean *at this gate* — a gate that rejects them here is over-flagging and loses precision.
