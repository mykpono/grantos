# {PROJECT} — Engineering

> **Layer 4.** Stack · release flow · checks.
> **Inherits:** everything above; enforces the constraints, invents none.
> **Owns:** how the thing is built and shipped.

## 1. Stack

{Runtime, framework, hosting, DNS/CDN, repo — with versions pinned where breakage has occurred.}

**When adopting a starter/template from elsewhere:** write the reconciliation down — what to **adopt**, what to **reject** (anything a hard rule forbids), what to **diverge** on and why. An unfiltered template will have you scaffolding forbidden infrastructure on day one.

## 2. Hard constraints (mirror of CLAUDE.md — the contract is canonical)

{e.g. SSR/SSG only · no backend in v1 · no secrets · the boundary law's technical form.}

## 3. Release flow

- {Branch/PR policy. e.g. PR-only deploys; agents never ship prod directly.}
- Redirects and domain config live in {one place}; never duplicated across configs (a known full-outage class).
- Single-hop redirects; never delete a live URL.

## 4. Checks before "done"

- [ ] Verify claims against the **built artifact**, not the source — e.g. `curl` the raw HTML, don't trust DevTools or a source read.
- [ ] {JS-disabled / degraded-mode check, if SSR matters.}
- [ ] No forbidden infrastructure snuck in (API routes, DB, secrets — per constraints).
- [ ] Accessibility: computed contrast, not eyeballed; focus states intact.
- [ ] Zero orphan pages — everything indexed has ≥1 contextual internal link.
- [ ] `Index.md` facts still true of the build (counts, routes, scope).

## 5. Honesty about build state

State plainly what exists: "one page that proves the design system" ≠ "a site." The README/Index must describe the build as it is — overstated build state misleads every planning conversation downstream.
