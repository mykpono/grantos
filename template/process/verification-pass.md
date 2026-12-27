# Process — Verification Pass (adversarial)

**When:** before committing to a build phase; after any long planning stretch; whenever the corpus feels "done."
**Stance:** try to *fail* things, not confirm them. State your prior first, so the finding stays honest if it reverses.

1. **Inventory asserted-never-tested claims.** Every "X is true" the corpus relies on that nobody has verified against reality (the built artifact, real data, a primary source). Test the load-bearing ones. *Compute, don't eyeball* (contrast ratios, counts, sums).
2. **Run the validity test adversarially** across all nodes. Expect casualties — a test that never fails anything is a slogan; zero failures is suspicious, not reassuring. *(Heuristic, not a measured rate: a healthy corpus fails a few nodes. The validity test's **measured** catch-rate lives in `eval/eval-harness.md` against the labeled node-validity corpus — cite that number when you need one, never an unsourced ratio. GrantOS previously carried a "1 in ~35" figure here with no denominator; it was demoted for exactly the reason step 3 gives.)*
3. **Hunt unsourced numbers** — including frameworks with invented weights and suspiciously precise figures (two-decimal coefficients nobody can source are a tell). Demote to labeled hypotheses or delete. Never invent a plausible citation to close a gap.
4. **Check convergence.** Where multiple docs independently point at the same conclusion nobody has acted on, surface it — the corpus is trying to tell you something.
5. **Check the build against the record.** Does the described build state match what exists? Overstatement is a defect.
6. **Name what you cannot verify** by the means available (e.g. a visual judgment from reading CSS) and assign it to a human, explicitly, rather than pretending coverage.
7. **Log everything** — findings to decisions where they change anything; fix-lists ordered by cost, cheapest first.

**Exit criteria:** load-bearing claims tested or explicitly flagged untested · unsourced numbers demoted/cut · fix-list logged with owners.
