# {PROJECT} — Decisions & Rationale

> **Spine A.** What we decided and why — so it never gets relitigated by accident.
> **Rules:**
> 1. No doc may contradict a logged decision. If one does, that's a defect — fix the doc or reopen the decision, never both-at-once silently.
> 2. Reopening a decision means arguing **against its recorded rationale**, not around it.
> 3. **A decision is DONE when it is propagated.** The entry stays ⏳ until every doc in its propagation list is updated. This is the rule that prevents the worst failure mode this framework exists for.
> 4. Log the decision the day it's made. Rationale reconstructed later is fiction.

## Entry format

```
## D-00N · {Short title}
**Date:** {YYYY-MM-DD} · **Status:** ⏳ propagating
**Chose:** {the option taken}
**Over:** {the real alternatives considered}
**Why:** {the actual reasoning — including evidence, and including costs accepted}
**Reversible?** {easy | medium | hard — and what reversal would cost}
**Propagates to:** {checklist of docs/files this touches}
- [ ] Index.md (facts/locked/open)
- [ ] {other affected docs}
```

| Status | Use it when |
|---|---|
| `⏳ propagating` | Decided, but at least one box is unticked |
| `✅ done` | Every box is ticked |
| `🔄 reopened` | It is being argued again. The old choice applies until it is replaced |
| `↩️ superseded by D-00N` | A later decision replaced it. Keep the entry for history |

IDs are permanent: never renumber or reuse one. If nothing needs updating, write `**Propagates to:** none`.

## Practices that earned their place

- **State your prior when reviewing.** If analysis reverses your going-in assumption, write both down — it keeps the finding honest.
- **Record costs accepted, not just benefits.** "We moved X and it weakened Y; we took that cost knowingly" prevents the cost being rediscovered as a mistake.
- **Convergence counts as evidence.** When several docs independently point at the same conclusion, log that as the rationale.
- **Never let a locked number preserve a defect.** Structure decides; the number reports. If enforcing a rule changes a count, the count changes.
- **Distinguish the decision from its stated reason.** A right decision justified by a rule-breaking argument contaminates the rule — rewrite the rationale, keep the decision.

---

## The log (newest first)

## D-001 · Adopted GrantOS v1.4
**Date:** {YYYY-MM-DD} · **Status:** ⏳ propagating
**Chose:** GrantOS doc-and-decision structure + process playbooks, installed at stage: {prototype | building | publishing | production}.
**Over:** Ad-hoc docs per workstream.
**Why:** Repeatable process, recorded rationale, one-fact-one-home propagation discipline, token-efficient agent context loading.
**Reversible?** Medium — the docs survive, the discipline doesn't.
**Propagates to:**
- [ ] Index.md filled
- [ ] Strategy.md filled {delete if not installed at this stage}
- [ ] CLAUDE.md rules set {delete if not installed at this stage}
- [ ] Adaptations from the stock template logged here
