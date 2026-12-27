# {PROJECT} — Strategy

> **Layer 1 · The parent.** Everything downstream inherits from this doc.
> **Owns:** mission · positioning · laws · audience · business model · risks.
> **Never contains:** taxonomy detail, keywords, design, stack. Those live downstream.
> **Status:** {working | locked}. Unvalidated numbers are flagged ⚠ inline — hypotheses, not facts.

## 1. Mission

**WHY** {why the project exists} · **HOW** {the mechanism} · **WHAT** {what it concretely is}

## 2. Positioning

**The public line:** {one sentence a stranger repeats correctly.}

**The internal test sentence:** {the single sentence every downstream decision must serve. If a decision doesn't serve it, it's out of scope.}

⚠ Flag every claim in the line that is a *destination*, not a current fact — overclaim is the fastest way to lose trust.

## 3. Differentiation

| Versus | They | We |
|---|---|---|
| {competitor class} | {what they do} | {what we do differently} |

State the advantage honestly: is it a moat, or a head start? Plan accordingly.

## 4. Who it's for

| Segment | Who | What they want | Why they'd pay |
|---|---|---|---|

Primary bet: {segment}. ⚠ Mark prioritization unvalidated until real conversion data exists.

## 5. The offer / product ladder

{Each rung: what it is, access (free/paid), job it does. The public line should be a plain description of this ladder — that is the honesty test.}

**Boundary law:** {the structural line that keeps scope honest — e.g. what this entity ships vs. what belongs to a sibling entity or later phase. Make it enforceable in the schema, not just in copy.}

## 6. Laws (brand-level, enforced everywhere)

1. **Voice law:** {e.g. specific and battle-tested; no hype, no superlatives.}
2. **Integrity law:** {e.g. a statistic without a source doesn't ship.}
3. **Neutrality/disclosure law (if applicable):** {who gets listed, how conflicts are labeled — enforced as schema fields, not footnotes.}

## 7. Growth motion

{The one primary channel and why. Name what is deliberately NOT being done, and the cost of the concentration — with an explicit trigger + date for revisiting if the channel underperforms.}

## 8. Business model

{Tiers table. ⚠ Every price unvalidated until tested.} {Who funds the runway meanwhile, and what that frees you to optimize for.}

## 9. Risks — what could break it

| Risk | Severity | Mitigation |
|---|---|---|

## 10. What this doc constrains downstream

| Doc | Inherited constraint |
|---|---|
| `Architecture.md` | {…} |
| `Content.md` | {…} |
| `Design.md` | {…} |
| `Product.md` | {…} |
| `Engineering.md` | {…} |

*This table is the inheritance contract. `process/propagation-audit.md` checks it. A constraint broken downstream is a defect, not a difference of opinion.*
