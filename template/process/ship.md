# Process — Ship

**When:** any release to production.

1. **Constraints check** — run `CLAUDE.md`'s "before you say done" list. All of it. On the **built artifact**, not the source.
2. **Propagation check** — no ⏳ decisions touching what's shipping; `Index.md` describes the thing being shipped.
3. **Content gate** — everything new passed `content-review.md`.
4. **Degradation check** — every section renders sanely with its data source empty; no fake controls, no phantom rungs.
5. **URL discipline** — no live URL deleted; any rename has a single-hop redirect; canonical config in its one home.
6. **Post-ship** — verify in production (the raw response, not the DevTools DOM) · update build-state honestly in `Index.md` · log anything learned that changes a decision.

**Exit criteria:** checklist green · Index current · release noted.

> **Scope note.** This gate ships a **project's** release, judged against that project's `CLAUDE.md` and content. It deliberately does **not** run the framework's eval corpora — forcing a labeled-eval on every project release would violate the ceremony-creep guard. The eval harness (`eval/eval-harness.md`) is a separate, numeric gate that runs when **GrantOS itself** ships a kernel version (`evolve-framework.md`). Project ship = this checklist; kernel ship = this checklist *plus* the eval thresholds. See D-002 in `CHANGELOG.md`.
