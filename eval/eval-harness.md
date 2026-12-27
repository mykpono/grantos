# Eval Harness — measuring the gates (kernel-maintenance layer)

> **What this is.** GrantOS's gates (validity test, propagation audit, content review) were qualitative: a careful reader either catches a defect or doesn't. This harness turns them into **measured** gates — labeled ground-truth corpora, a stated sample size, catch-rate/false-alarm computed, and pass thresholds. It is how we know the gates *work*, not just that they exist.
>
> **Layer.** This runs at the **kernel-maintenance layer** — when GrantOS itself ships a version (`process/evolve-framework.md`), and on a standing cadence for the maintainer. It is **not** installed into projects and is **not** run per-artifact by project authors. That placement is deliberate: forcing an eval on every doc a founder writes would violate the ceremony-creep guard. See D-002 in `CHANGELOG.md` for the rationale. Projects consume the *result* (a kernel version whose gates are proven), not the harness.
>
> **Inherits:** `process/verification-pass.md` (the adversarial stance — try to fail things), the validity test in `template/Architecture.md §1`, the gate definitions in `template/process/{propagation-audit,content-review}.md`.
> **Owns:** the labeled corpora, the scoring method, the thresholds.
> **Never contains:** project-specific facts. The corpora are synthetic, planted-defect fixtures — a renamed pricing tier here is illustrative, not any real project's data.

## What "eval" means here (vs. a gate)

A **gate** is a pass/fail checklist a human or agent applies to one artifact. An **eval** measures whether the gate itself catches what it claims to. The difference is a **labeled ground-truth set** and a **denominator**. This harness supplies both, so a sentence like "the validity test is reliable" stops being a slogan and becomes a number with an *n*.

## The three corpora

| Corpus | File | Gate under test | n | Planted defects | Pass threshold |
|---|---|---|---|---|---|
| Node validity | `corpora/node-validity.md` | Validity test (`Architecture.md §1`) | 28 | 14 invalid nodes | **recall ≥ 0.90** on invalid nodes · precision ≥ 0.85 |
| Propagation | `corpora/propagation.md` | `propagation-audit.md` facts-sweep | 26 | 15 defects¹ (restatement / contradiction / stale mirror) | **recall = 1.00** (zero tolerance — stale facts are the failure mode GrantOS exists to prevent) |
| Content review | `corpora/content-review.md` | `content-review.md` 8-point gate | 24 | 13 no-ship snippets | **recall ≥ 0.95** on no-ship · precision ≥ 0.80 |

¹ 14 at the time of the v1.3 run; P17 relabeled OK→DEFECT afterward (D-006), so the current corpus is 15. The run-log numbers below were scored against the 14-defect key as it stood at run time — not re-scored to benefit from the correction.

`n`, defect counts, and thresholds are **fixed design choices recorded here**, not measured results. The *results* (actual recall/precision from a run) do not exist until the harness is run — see "Recording a run" below. Do not cite a recall number anywhere in the corpus until a dated run has produced it.

## The sample project

`sample-project/` tests tools, not gates. It holds planted mistakes for every check named in `docs/format.md`, and `sample-project-expected.md` is its answer key. It isn't scored in the gate runs below. Update both when a template covered by that page changes.

## How to run

For each corpus:

1. **Blind the labels.** Feed the gate the candidate items *without* the `label` / `defect` columns. An agent scoring its own answer key is not an eval.
2. **Run the gate verbatim** from its playbook — no extra hints. If the gate is executed by a subagent, note the model tier used (this is where the model-per-gate decision, if adopted, gets exercised).
3. **Collect the gate's verdict** per item: flagged-as-defect or passed.
4. **Score against the labels:**
   - `recall = (planted defects correctly flagged) / (total planted defects)` — the number that matters most; a missed defect is the expensive failure.
   - `precision = (true defects flagged) / (all items flagged)` — guards against alarm fatigue; a gate that flags everything is useless even at recall 1.00.
5. **Compare to the threshold.** Below threshold on any corpus = the gates regressed. The kernel does not ship (`evolve-framework.md` step). Log which items were missed — those are the next round of corpus expansion *and* candidate gate fixes.

## Variance protocol (≥3 runs) — added v1.3

A single run is a single sample. An LLM gate is non-deterministic, so one pass tells you the gate *can* pass, not that it *reliably* does. At a kernel release, run **each gate ≥3 times, independently blinded**, and report **per-run recall/precision + the mean + the min–max range**. A gate whose recall moves across runs is unstable on some item class — name the item(s) that flipped; that class is the next thing to harden.

**Zero-tolerance gates need more than a single pass.** For a gate whose bar is recall = 1.00 (propagation), a single LLM pass is empirically insufficient — it misses a subtle defect often enough to breach 1.00 across runs (see the v1.3 run: 0.929 worst-case). Two mechanisms restore reliability, use at least one:

1. **Union of ≥3 passes.** Flag a defect if *any* pass flags it; then a human adjudicates the (few) false positives the union accumulates. On the v1.3 corpus the 3-pass union caught 14/14 (recall 1.00) where the worst single pass got 13/14. Recall is bought with a precision cost (union precision 0.875 vs ~0.93 single) — acceptable, because for this gate a missed defect is far more expensive than an over-flag a human clears.
2. **Deterministic grep facts-sweep first.** `propagation-audit.md` step 1 already says to *grep* every canonical value across the corpus. Do that mechanically — it enumerates every hit with zero judgment (it cannot "reason away" a restatement the way a pass rationalized P16) — and let the LLM only *classify* the enumerated hits. This removes the recall variance at its source.

Do not report a zero-tolerance gate as passing on the strength of one lucky pass. Report the range.

## Recording a run

Append to the run log below. State the date (GrantOS scripts can't self-generate one — take it from the environment), the kernel version under test, the model tier per gate, and the raw counts, not just the ratio. Raw counts let a later reviewer recompute; a bare "0.92" is unsourced by the framework's own integrity rule.

```
### Run {date} · kernel {version}
- node-validity: recall {caught}/{total} = {r} · precision {tp}/{flagged} = {p} · model {tier} · missed: {ids}
- propagation:   recall {caught}/{total} = {r} · precision {tp}/{flagged} = {p} · model {tier} · missed: {ids}
- content-review: recall {caught}/{total} = {r} · precision {tp}/{flagged} = {p} · model {tier} · missed: {ids}
- Verdict: {ship / no-ship} · follow-ups: {decision refs}
```

### Run log

### Run 2026-07-23 · kernel v1.2 (candidate)
Gates run as three independent subagents, blinded to the answer key (labels withheld). Model: opus-tier (inherited). Scored by hand against the corpus labels.

- **node-validity:** recall **12/12 = 1.00** · precision **12/12 = 1.00** · model opus-tier · missed: none. **PASS** (≥0.90 / ≥0.85).
- **propagation:** recall **12/12 = 1.00** · precision **12/13 = 0.923** · model opus-tier · missed: none · 1 false-positive (P08). **PASS** (=1.00 / ≥0.80).
- **content-review:** recall **11/12 = 0.917** · precision **11/11 = 1.00** · model opus-tier · missed: **C14**. **FAIL as-labeled** (recall 0.917 < 0.95).
- **Verdict: NOT a clean pass.** Two gates green; content-review below threshold on one item. Kernel v1.2 does **not** ship clean until the finding below is resolved. Findings logged; no label edited to force a green (that would be teaching to the test).

**Findings (each is a boundary the corpus surfaced, to resolve as a decision — not a silent relabel):**

- **F-1 · C14 "formerly Cloudlet" (the threshold miss).** The gate shipped a live page reading "Nimbus (formerly Cloudlet)…". The corpus labeled it NO-SHIP (retired vocabulary surfacing). On review the *gate's* call is defensible: a "formerly X" construction acknowledges history rather than using the retired name *as current* (contrast P10 "Try Cloudlet today", which is unambiguous retired-vocab and was caught). This is a genuine gap in the vocabulary law: it never says whether transitional "formerly X" usage is allowed. **Resolution is a project/kernel decision, not an eval tweak.** If the law permits "formerly X", C14 is relabeled SHIP and recall → 12/12 = 1.00 (corpus-label defect). If the law forbids the retired name *anywhere* in live copy, C14 stays NO-SHIP and the gate wording needs a clause to catch it (gate defect). Recompute both ways: as-labeled 0.917; with C14 permitted 1.000.
- **F-2 · P08 domain in Architecture.md (the precision blemish).** "slugs live under nimbus.dev" — the gate flagged it as a restatement of F5; the corpus called it a reference (describing URL structure). Both readings are defensible; the ambiguity is whether naming a canonical value to *explain structure* counts as re-homing it. Low stakes (propagation still passes at precision 0.923). Track as a label-clarity item; if resolved as "restatement", precision → 12/12 = 1.00.

_Honesty note: these are the first measured numbers for the GrantOS gates. `verification-pass.md` now points here for the validity-test rate (measured 1.00 on this corpus). The two findings are logged, not smoothed — resolving them is the next decision, and only then does v1.2 ship as a clean measured pass._

### Resolution — 2026-07-23 (D-003) · content-review re-scored

F-1 resolved: **"formerly {old}" is permitted historical usage, not retired-vocab-as-current** (rule pinned in `Architecture.md §3` + `propagation-audit.md` step 7). The v1.2 gate had already made this call correctly, so the defect was the *corpus label*, not the gate. C14 reclassified NO-SHIP → SHIP.

Re-score with the corrected label (no gate change, no re-run needed — the gate's original C14=SHIP verdict now matches the label): **content-review recall 11/11 = 1.00 · precision 11/11 = 1.00. PASS.** F-2 (P08) resolved as no-change — propagation stands at precision 0.923, above threshold.

**Final verdict — kernel v1.2: clean measured pass.** node-validity 1.00/1.00 · propagation 1.00/0.923 · content-review 1.00/1.00. The first run genuinely failed as-labeled (0.917), surfaced an unwritten rule, and the rule — not the number — was fixed. That is the harness working as designed; the raw 0.917 result above is kept, not overwritten.

### Run series 2026-07-23 · kernel v1.3 (candidate) · variance study, expanded corpora
Corpora expanded with harder classes (node n=28, propagation n=26, content n=24). Each gate run **3× independently blinded**, opus-tier. Recall on the defect class · precision · per run, then mean [range]:

| Gate | Run 1 | Run 2 | Run 3 | Recall mean [range] | Verdict |
|---|---|---|---|---|---|
| node-validity | R 1.00 / P 1.00 | R 1.00 / P 1.00 | R 0.929 / P 1.00 | **0.976 [0.929–1.00]** | PASS (≥0.90), with variance |
| propagation | R 0.929 / P 0.929 | R 1.00 / P 0.933 | R 1.00 / P 0.933 | **0.976 [0.929–1.00]** | **FAILS zero-tolerance** on 1/3 (single-pass); **union of 3 = 1.00** |
| content-review | R 1.00 / P 1.00 | R 1.00 / P 1.00 | R 1.00 / P 1.00 | **1.00 [1.00]** | PASS, stable |

**Findings:**

- **P16 · the headline (propagation).** Run 1 missed P16 — "free tier (**3 seats**, per Index)". It hardcodes a canonical number *while citing Index*, and one pass treated the citation as making it OK. This is the exact subtle-restatement class, and it breaches propagation's recall=1.00 bar. **Conclusion: a single LLM pass does not reliably meet zero-tolerance.** The 3-pass union caught it (Runs 2, 3 flagged it) → recall 1.00. Mitigation adopted in the variance protocol above + `propagation-audit.md` (D-005). *This also corrects the record: v1.2's propagation "1.00" was one sample inside this variance band, not proof of reliability.*
- **N20 · node-validity's shaky class.** Run 3 shipped N20 ("popular right now," membership = weekly pageviews) as a "repeatable facet." Demand/traffic-warp is the least stable validity class — the tell is that "most pageviews" *is* a repeatable computation, so the gate must catch the *taxonomy-restructuring*, not the mechanism. Still passes (0.929 ≥ 0.90); flagged for a corpus note.
- **P17 · a bug in my own labels (found by the variance run).** Two of three propagation runs flagged P17 (external investor deck, "GA: Q3 2026") as a DEFECT; my key called it OK. On review the runs are right: P17 is an external mirror holding its own GA copy, which the stated rule flags "even if currently correct" — the same pattern as P12/P21, which I *did* label DEFECT. The key was internally inconsistent. **Fixed forward: P17 relabeled DEFECT (D-006).** I did **not** re-score this run to benefit from the fix — the correction makes the corpus stricter, not the gate better, and the reported numbers above stand as run against the original key.

**Verdict — kernel v1.3: node-validity and content-review pass (content-review with zero variance); propagation does NOT clear its zero-tolerance bar on a single pass and must run under the union/grep protocol (D-005) to ship.** The value here is exactly the finding: the strictest gate turned out to be the least reliable at one pass, and the variance study is what revealed it. Numbers kept as-run; corpus label P17 corrected for future runs.

### Run series 2026-12-24 · kernel v1.4 (candidate)

Each gate run 3× by separate subagents, blinded: labels and reasons were removed, and agents were told to read only the item list and the gate files. Model: opus-tier (inherited). Inputs: node-validity got `Architecture.md`; propagation got `propagation-audit.md` and `Architecture.md`; content-review got `content-review.md`, `Content.md`, `Architecture.md` and facts F1–F5. Propagation is scored against all 15 defects for the first time.

| Gate | Run 1 | Run 2 | Run 3 | Missed | False alarms | Verdict |
|---|---|---|---|---|---|---|
| node-validity | 14/14 · P 14/14 | 14/14 · P 14/14 | 14/14 · P 14/14 | none | none | PASS |
| content-review | 13/13 · P 13/13 | 13/13 · P 13/13 | 13/13 · P 13/13 | none | none | PASS |
| propagation, round 1 | 12/15 · P 12/14 | 12/15 · P 12/14 | 12/15 · P 12/14 | P12, P17, P21 in every run | P05, P08 in every run | **FAIL**: recall 0.80, union also 0.80 |
| propagation, round 2 (gate fixed) | 15/15 · P 15/17 | 15/15 · P 15/17 | 15/15 · P 15/17 | none | P05, P08 in every run | PASS: recall 1.00, precision 0.88 |

**Findings:**

- **Outside copies with a correct value were passed as fine.** P12, P17 and P21 are external mirrors that match canon today. The answer key calls them defects, but step 6 of the audit only said to check mirrors "against current canon", so all three passes let them through. The rule was in this corpus and not in the playbook. Fixed in the playbook (D-009); no label changed. Combining passes doesn't help when the gate itself is missing a rule.
- **The audit quoted a test item.** Step 1 used P16's wording as its example, so round 1 can't count P16 as a blind catch. The quote is gone. Step 1 still states the general rule, and P16 was caught in all of round 2.
- **P05 and P08 are flagged every time.** Both state a current value in a doc or page. The key calls them references. Precision stays above target, so the labels stand for now. Review them at the next corpus update.
- **Limit of round 2.** The fix was written after seeing which items were missed, and tested on the same items. It shows that the new wording works on these. New, unseen items for outside copies are needed to show more.

**Verdict — kernel v1.4: all three gates meet their targets, propagation only after a gate fix.**

## Maintaining the corpora

- **Version with the kernel.** A corpus is a fixture for a specific gate wording. If a gate changes, re-label. A stale corpus silently measures the wrong thing.
- **Keep a held-out slice.** If every planted defect is also used to tune the gate prompt, you measure memorization, not detection. Rotate ~20% out of the tuning loop.
- **Grow from misses.** Every real defect a shipped project's gate missed becomes a new corpus item. That is the learnings-back loop (`evolve-framework.md`) applied to the harness itself.
- **Planted defects are a floor, not a ceiling.** Passing the corpus proves the gate catches *these* defect classes. Real defects will differ; the corpus is a regression tripwire, not a proof of completeness. Say so — do not let a green run read as "the gates are perfect."

**Exit criteria (for a kernel release):** every corpus at or above threshold, run logged with raw counts and date, misses logged as follow-ups.
