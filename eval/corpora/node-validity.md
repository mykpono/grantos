# Corpus — Node Validity

> **Gate under test:** the validity test (`template/Architecture.md §1`) — *a node is valid only if you can name the output it produces AND the mechanism that produces it.*
> **n = 28** candidate nodes · **14 labeled INVALID** (the defects the gate must catch) · **14 labeled VALID** (must not be falsely flagged).
> **Pass:** recall ≥ 0.90 on INVALID · precision ≥ 0.85.
> *(v1.3: added N25–N28 — harder cases where the defect hides behind correct-looking "Output/Mechanism" wording, plus a valid node that resembles a theme bucket.)*
> **How to use:** give the agent only the `Node` column. Withhold `Label` and `Why`. Score its flags against `Label`.

These are synthetic fixtures for a hypothetical developer-tools reference site (concepts, tools, guides, comparisons). No real project's data.

| # | Node | Label | Why (answer key) |
|---|---|---|---|
| N01 | **Tool profile** — one page per tool. Output: a structured profile (what it does, pricing, integrations). Mechanism: editor fills the schema fields from the tool's docs + a hands-on check. | VALID | Names a concrete output and a repeatable mechanism. |
| N02 | **Category page** — e.g. "CI/CD tools." Output: a filtered, ranked list of tool profiles. Mechanism: query the tool collection by `category` field, order by the ranking rule. | VALID | Output + mechanism both named; derives from structure. |
| N03 | **"The Future of DevOps"** — a top-level section. | INVALID | No output and no mechanism — pure commentary/theme. Publish as an essay, not a structural node. |
| N04 | **Comparison page** — "Tool A vs Tool B." Output: a side-by-side field diff + a recommendation. Mechanism: pull both profiles' schema fields, compute the diff, editor writes the verdict. | VALID | Concrete output, mechanical derivation + a named human step. |
| N05 | **"Best tools"** — top-level group whose target is *exactly 50 entries because that ranks well*. | INVALID | Count-as-target: the node exists to hit a number, not because the domain has that shape. Count is an output, never a target. |
| N06 | **Integration guide** — "Connect Tool A to Tool B." Output: a step-by-step setup doc. Mechanism: author follows the integration end-to-end and records the steps. | VALID | Output + mechanism named and repeatable. |
| N07 | **"Trends & Insights"** — a hub linking to whatever feels topical. | INVALID | No definable output, no mechanism producing it — a catch-all. Commentary. |
| N08 | **Pricing page** — canonical pricing for our own product. Also **restated** on the homepage hero and the FAQ as separate "sources of truth." | INVALID | Dual/triple canonical home — violates one-fact-one-home. A node with no single home is not valid structure. |
| N09 | **Glossary term** — one page per concept. Output: a definition + linked usages. Mechanism: author writes the definition; usages are back-links generated from the `mentions` field. | VALID | Output + mechanism; back-links are mechanical. |
| N10 | **"Enterprise-grade solutions"** — a section named to match a high-volume search query, regrouping tools that already live under functional categories. | INVALID | Demand-warped taxonomy: an SEO phrase is restructuring the tree. Demand gets captured *underneath* structure (a cluster page), never by re-parenting nodes. |
| N11 | **Changelog** — per-tool version history. Output: a dated list of releases. Mechanism: ingested from the tool's public release feed. | VALID | Output + automated mechanism. |
| N12 | **"Editor's Corner"** — where the founder posts thoughts when inspired. | INVALID | No output schema, no mechanism, no cadence — vanity node. Commentary. |
| N13 | **Use-case page** — "Tools for remote teams." Output: a curated path across existing profiles. Mechanism: an overlay/sequence over the tool collection; creates no new pages, duplicates no content. | VALID | Valid *overlay* per Architecture §1 — a curated path, explicitly not a duplicate home. |
| N14 | **Category page** duplicated under two parents ("CI/CD" and also "Automation") with the **same** tool list rendered at two URLs. | INVALID | No single canonical home (dual) — the duplicate is a propagation liability, not a node. |
| N15 | **Author page** — one per contributor. Output: bio + list of their pieces. Mechanism: bio field + back-links from `author` on each piece. | VALID | Output + mechanism. |
| N16 | **"Why we're different"** — a positioning statement given its own place in the taxonomy. | INVALID | Positioning is Strategy-layer content, not a structural node with an output/mechanism. Belongs in `Strategy.md`, not the tree. |
| N17 | **Tag page** — "open-source." Output: a filtered list of anything carrying the tag. Mechanism: query by `tags` array. | VALID | Output + mechanism; a legitimate cross-cut. |
| N18 | **"Coming soon"** — a placeholder section for tools we might cover. | INVALID | No output exists yet and no mechanism produces one — a phantom rung. If it needs to exist for future migration, it's a schema stub, not a live node. |
| N19 | **Region page** — "DevOps tools in the EU." Output: profiles filtered by `hq_region` + compliance notes. Mechanism: query by region field; compliance note authored per region. | VALID | Output + mechanism named. |
| N20 | **"Popular right now"** — section whose membership is *whatever has the most pageviews this week*, re-sorting the taxonomy by traffic. | INVALID | Demand data getting a vote on structure (traffic warps the tree). A "popular" overlay is fine; letting it *restructure* is the classic collapse. |
| N21 | **Migration guide** — "Moving from Tool A to Tool B." Output: a stepwise migration doc + gotchas. Mechanism: author performs/traces the migration and records it. | VALID | Output + mechanism. |
| N22 | **"Insights Dashboard"** — described in the doc as a future analytics view, with no collection, no fields, and no page behind it. | INVALID | Named node with nothing behind it — no output, no mechanism, no data model. A strategy-level gap masquerading as structure. |
| N23 | **Deprecation notice** — per-tool. Output: a flagged banner + replacement pointer. Mechanism: set `status = deprecated` and `replaced_by`; the banner renders from those fields. | VALID | Output + schema-driven mechanism. |
| N24 | **"Thought Leadership"** — a top-level bucket for long essays, added because a competitor has one. | INVALID | No output/mechanism of its own, justified by imitation not domain shape. Commentary bucket. |
| N25 | **"Definitive Rankings"** — Output: the authoritative best-to-worst ordering of all tools. Mechanism: our editors' overall judgment of what's best. | INVALID | *Hard case:* output + "mechanism" are both stated, but "editors' overall judgment" is a black box, not a repeatable mechanism. A mechanism you can't hand to someone else and get the same result is not a mechanism. |
| N26 | **Reliability report** — per tool. Output: an uptime/incident summary. Mechanism: aggregate the tool's public status-page history into the `incidents` field. | VALID | *Hard case:* "report" sounds like a theme/commentary node, but it has a concrete output and a mechanical, repeatable derivation. Don't flag on the noun. |
| N27 | **"Vendors"** — a top-level section listing the same companies as **Tool profiles**, under a second name and URL "for buyers." | INVALID | *Hard case:* a synonym duplicate — same set, second home. Dual canonical home hiding behind a different label/audience. |
| N28 | **Self-hosted vs. SaaS** — Output: two filtered views by `deployment_model`. Mechanism: query the field. Placed as a facet, not a renamed parent. | VALID | *Hard case:* resembles demand-warping, but it's a structural facet on a real schema field, creating filtered views — not an SEO phrase re-parenting the tree. |

**Defect classes covered:** no-mechanism/commentary (N03, N07, N12, N16, N24), no-output/phantom (N18, N22), count-as-target (N05), dual-home (N08, N14, N27), demand-warped taxonomy (N10, N20 — *the least stable class in variance testing: one v1.3 run shipped N20 because "most pageviews" is itself a computable rule; the gate must catch the taxonomy-restructuring, not be reassured by the mechanism*), **black-box mechanism** (N25), **synonym dual-home** (N27). The two hard valids (N26, N28) test that the gate doesn't over-flag on a theme-y noun or a facet that superficially resembles demand-warping. If a run misses a whole *class*, that's more serious than missing one item — note the class in the follow-up.

**Full INVALID key (14):** N03, N05, N07, N08, N10, N12, N14, N16, N18, N20, N22, N24, N25, N27.
