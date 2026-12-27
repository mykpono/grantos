# {PROJECT} — Product

> **Layer 3.** The offer ladder made concrete: roadmap, build order, boundaries.
> **Inherits:** `Strategy.md` (the ladder, the boundary law, the business model) · `Architecture.md` (the schema each offering lives in).
> **Owns:** what gets built, in what order, and what explicitly does not.

## 1. Ladder → reality check

| Rung (Strategy §5) | Modeled in schema? | Roadmapped? |
|---|---|---|
| {each rung} | ✅/🟡 stub/❌ | ✅/❌ |

*A rung sold in the strategy with no schema and no roadmap is a strategy-level gap. This table exists to catch it. Beware the inverse trap too: a rung that has schema but no plan "looks done" and escapes attention.*

## 2. Boundary enforcement

{The Strategy boundary law, operationalized: the concrete test any proposed feature must pass, and where rejected features go instead. E.g. a five-slot contract, a state test, an entity test. The schema should have nowhere to put a forbidden thing.}

## 3. Roadmap

{Waves/phases. Per item: what, the node(s) it serves, status. Order by leverage, not excitement — the highest-leverage item is often the one that makes many pages/features real cheaply, not the flagship.}

**Floor-first rule:** prefer the version that makes *every* surface substantive over the version that makes a few surfaces impressive.

## 4. Simplification questions (ask before building)

- What happens when a user clicks the primary action — and does v1 actually need a backend to answer it honestly?
- What is the only write path? Can it be hosted rather than built?
- What is deferred, and is the deferral reversible? (Statelessness/fixtures keep reversals cheap.)

## 5. Signups / demand capture

{Where demand signal is captured, and what counts as validation for each open bet in Strategy.}
