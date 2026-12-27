# {PROJECT} — Design

> **Layer 3.** The design system · page templates · briefs.
> **Inherits:** `Strategy.md` (laws — honesty is structural) · `Architecture.md` (what pages exist).
> **Owns:** tokens, components, templates, accessibility bar.

## 1. Design system

- **Tokens:** {palette, type, spacing}. Locked values marked LOCKED — changing one is a decision.
- **The accessibility trap to check for:** a locked accent that passes as fill can fail as small text. Maintain `-text` variants (≥4.5:1) for any accent used as type; mark fill-only tokens as fill-only **in the token file**, or they're a trap for the next person.
- Visible focus states, ≥44px hit targets, never remove focus outlines.

## 2. Honesty rules (from Strategy — rendered here)

- Never render a control that doesn't do what it says (a fixture behind a "Run" label is a fake button — label it "see a worked example").
- Never render a rung/section that doesn't exist — no greyed-out "coming soon"; absent thing → section ends.
- Disclosure is a **component**, not fine print.

## 3. Templates

{Inventory: template → sections → which collections feed each section. The most important block on the highest-traffic template gets specced first and deepest.}

**Graceful degradation per section:** define what renders when a data source is empty — the empty state is part of the spec.

## 4. Briefs

{One brief per commissioned surface: job, blocks, states, the worked example with real content — never lorem.}

## 5. Validation that needs a human

{List judgments that can't be made from source/specs — e.g. body type read at length, printed. Name them; don't pretend a spec review covers them.}
