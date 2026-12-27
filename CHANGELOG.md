# GrantOS — Kernel Changelog

Projects record their kernel version in `Index.md` and upgrade deliberately. Every entry: what changed, and what surfaced it.

## Public release: notes on this copy

The kernel is still v1.4, and every v1.4 template is unchanged. For publication:

- `template/CLAUDE.starter.md` holds the four starter lines as a file, and new projects now start with five files instead of three.
- The former README is `docs/framework.md`, and the file format page is `docs/format.md`.
- Names of private projects and tools were removed from this history. The findings and numbers are as recorded.

## v1.4 — 2026-12-24

- **Shared format added** to the `Index.md`, `Decisions.md` and `CLAUDE.md` templates, so tools can read them. Defined in `docs/format.md` (D-008).
- **New decision status, "superseded by"** (D-007).
- **Stale-fact search widened.** The audit now looks for "Find" words and old values, not only the current value. *Source: review of the v1.3 audit; a search for "5 seats" can't find a page that still says "3 seats".*
- **Status check added** to the decision sweep and to `make-a-decision` step 6. *Source: the first project to use GrantOS, where 5 of 11 decisions marked done still had unticked boxes.*
- **Outside copies are defects even when correct** (D-009). *Source: the v1.4 release tests, where all three passes missed the same three items.*
- **Sample project added** (`eval/sample-project/`), with planted mistakes for every check in the format page and a separate answer key.
- **`evolve-framework` assigned to an install stage** (Building). It had none.
- **Release tests:** node-validity 1.00 and content-review 1.00 in all three runs. Propagation failed at 0.80 in all three, then reached 1.00 in all three after the D-009 fix. Raw results and limits: `eval/eval-harness.md`.
- **Weekly totals are no longer facts.** *Source: the first project to use GrantOS, where `Index.md` says 45 decisions and the log has 46.*

### D-007 · Add a "superseded by" status
**Date:** 2026-12-24 · **Status:** ✅ done
**Chose:** a fourth status, `superseded by D-NNN`, that keeps the old entry.
**Over:** leaving replaced decisions marked done; deleting them.
**Why:** v1.3 had no way to show that a decision was replaced, so an old choice could still read as current. This touches kernel rule 3 (the decision format). It only adds an option, and existing entries stay valid. Cost accepted: it comes from review, not from a failure logged in a project, so it doesn't meet the usual evidence bar for kernel changes.
**Reversible?** Easy
**Propagates to:**
- [x] `template/Decisions.md`
- [x] `template/process/make-a-decision.md`
- [x] `template/process/propagation-audit.md`
- [x] The user guide

### D-008 · Give the templates a format tools can read
**Date:** 2026-12-24 · **Status:** ✅ done
**Chose:** a small block at the top of `Index.md`, a "Find" column, and permanent IDs for hard rules.
**Over:** letting each tool guess file names and layouts; building checks into GrantOS itself.
**Why:** real projects rename and move files, so a tool has to be told where they are. GrantOS stays plain Markdown, and any automatic checking belongs in a separate tool. Cost accepted: a few more lines to fill in at install.
**Reversible?** Medium. Tools will depend on it once they exist.
**Propagates to:**
- [x] `template/Index.md`
- [x] `template/Decisions.md`
- [x] `template/CLAUDE.md`
- [x] `SKILL.md` and `README.md` install steps
- [x] The user guide
- [x] `eval/sample-project/`

### D-009 · An outside copy is a defect even when its value is right
**Date:** 2026-12-24 · **Status:** ✅ done
**Chose:** say so in step 6 of the propagation audit: replace the copy with a link, or remove the value.
**Over:** changing the three test labels to OK; relying on more passes to catch it.
**Why:** the test set already used this rule (D-006), but the playbook never stated it, so every pass missed the same items. Cost accepted: some outside pages, such as partner listings, need a price on them. Those will keep being flagged until someone decides what to do about them.
**Reversible?** Easy
**Propagates to:**
- [x] `template/process/propagation-audit.md`
- [x] `eval/eval-harness.md` run log
- [x] The user guide

## v1.3 — 2026-07-23

- **Variance protocol added** (`eval/eval-harness.md`): a kernel release now runs each gate **≥3× independently blinded** and reports per-run recall/precision + mean + range, not a single number. Rationale: one LLM pass tells you a gate *can* pass, not that it *reliably* does.
- **Corpora expanded with harder defect classes** (node n=24→28, propagation n=22→26, content n=20→24): black-box mechanism, synonym dual-home, unit-dropping near-miss, stale relative date, config-value reference, fake-sourced stat, properly-labeled estimate, subtle self-containment break, and a D-003 regression guard.
- **First variance run (2026-07-23):** node-validity recall 0.976 [0.929–1.00], content-review **1.00 [1.00] (zero variance)**, propagation **0.976 [0.929–1.00] — breaches its zero-tolerance bar on 1 of 3 single passes** (see D-005). Full table + findings in the harness run log.
- **Correction to the record:** v1.2's propagation "1.00" was a single sample inside this variance band, not proof of reliability. The honest reliable protocol for that gate is the union/grep of D-005.
- **Classification:** adaptation-layer. Six kernel rules unchanged in wording.

### D-004 · Measure gates across ≥3 runs, not one
**Chose:** require a multi-run variance read (mean + range) for every gate at kernel release.
**Over:** a single scored run (v1.2's approach).
**Why:** the v1.3 run showed real run-to-run movement — propagation 0.929↔1.00, node-validity 0.929↔1.00 — that a single pass hides. A gate's *reliability*, not its best case, is what should gate a release.
**Reversible?** Easy — additive protocol.

### D-005 · Zero-tolerance gates run mechanical-grep + union-of-≥3, never a single LLM pass
**Chose:** the propagation facts-sweep must (a) enumerate hits by an actual `grep`, letting the model only *classify* them, and/or (b) take the union of ≥3 classification passes, then adjudicate false positives.
**Over:** trusting one reasoning pass to hit recall = 1.00.
**Why:** in the v1.3 run a single pass missed P16 — "free tier (3 seats, *per Index*)" — rationalizing the restatement because it cited Index. The 3-pass union caught it (recall 1.00). For a gate where a missed defect is the worst case, buying recall with a small precision cost a human clears is the right trade. Cost accepted: the zero-tolerance gate is now more expensive to run (≥3 passes or a grep step).
**Reversible?** Medium — it's now the documented bar for shipping that gate.
**Propagates to:** `process/propagation-audit.md` step 1 ✅ · `eval/eval-harness.md` variance protocol ✅.

### D-006 · P17 relabeled OK→DEFECT (corpus-label bug found by the variance run)
**Chose:** an external mirror stating a canonical value is a DEFECT even when the value is currently consistent — so P17 (investor deck "GA: Q3 2026") is a defect, matching P12/P21.
**Over:** the original OK label (I had treated a vaguer, consistent external copy as reference-grade).
**Why:** two of three propagation runs flagged P17; on review the runs were right and my key was internally inconsistent. Fixed forward; the v1.3 run numbers were **not** re-scored to benefit (the fix makes the corpus stricter, not the gate better).
**Reversible?** Easy — a label.

## v1.2 — 2026-07-23

- **Eval harness added** (`eval/eval-harness.md` + `eval/corpora/`): three labeled planted-defect corpora — node-validity (n=24), propagation (n=22), content-review (n=20) — with stated sample sizes, catch-rate/false-alarm scoring, and pass thresholds (propagation recall = 1.00; node-validity ≥ 0.90; content-review ≥ 0.95). Turns the qualitative gates into **measured** ones. *Source: a dogfooding review against an external "Product Builder" rubric (ship-it-yourself · rigorous evals · end-to-end lifecycle) — GrantOS had gates but no eval: no ground-truth set, no denominator.*
- **Kernel-release eval gate wired in** (`evolve-framework.md` step 4): a kernel version does not ship unless every corpus meets threshold. `ship.md` gained a scope note distinguishing project-release (its checklist) from kernel-release (checklist + eval thresholds).
- **"~35" heuristic demoted** (`verification-pass.md` step 2): an unsourced "1 failure in ~35" figure had no denominator — it was the exact defect step 3 tells you to hunt. Demoted to a labeled heuristic; the measured catch-rate now lives in the eval harness.
- **First eval run recorded** (`eval/eval-harness.md`, 2026-07-23): node-validity recall 1.00, propagation recall 1.00, content-review recall 1.00 (after D-003). The run initially **failed** content-review as-labeled (0.917) — it surfaced an unwritten vocabulary rule (D-003). The rule was fixed, not the number; the raw 0.917 result is kept in the log. This is the harness working as designed on its first use.
- **"formerly {old}" rule pinned** (`Architecture.md §3` + `propagation-audit.md` step 7): a retired name used *as current* is a defect; a "formerly {old}" historical acknowledgment is permitted. Surfaced by the eval run (D-003).
- **Classification:** adaptation-layer addition (new optional, maintenance-layer process + strengthened existing gates). The **six kernel rules are unchanged in wording** — this measures rule 6 (the gates), it does not rewrite it. Promotion to a kernel-rule change stays gated on evidence from >1 project.

### D-002 · Eval harness lives at the kernel-maintenance layer, not the project layer
**Chose:** run the labeled eval only when GrantOS ships a kernel version (`evolve-framework.md`), storing corpora in a root `eval/` folder that is **not** copied into projects.
**Over:** (a) installing an eval playbook into every project's `template/process/` and gating each project release on it; (b) no eval at all, keeping gates qualitative.
**Why:** (a) violates the ceremony-creep guard — a founder on a bad week will not hand-label a corpus per release, and teaching people to skip a gate is worse than not having it; (b) leaves the framework's central claim ("the gates work") unmeasured. Measuring the gates *once, centrally, at kernel release* gives the rigor without taxing daily use. Cost accepted: project-level gates remain judgment-based between kernel releases — the eval proves the gate *design*, not each project's execution of it.
**Reversible?** Easy — the harness is additive; deleting `eval/` returns to v1.1 behavior.

### D-003 · "formerly {old}" is permitted; retired name *as current* is the defect
**Date:** 2026-07-23 · **Status:** ✅ (propagated to `Architecture.md §3`, `process/propagation-audit.md` step 7, `eval/corpora/content-review.md` C14)
**Chose:** the retired-vocabulary rule flags a dead name used *as if current*; an explicit "formerly {old}" / "previously {old}" acknowledgment is allowed.
**Over:** forbidding the retired name in any live copy whatsoever (would have required a new gate clause and kept C14 a violation).
**Why:** surfaced by the first eval run — the content-review gate shipped "Nimbus (formerly Cloudlet)" (corpus C14) against a NO-SHIP label. On review the gate was right and the label was too strict: "formerly X" orients readers and creates no drift, which is the only thing the rule exists to prevent (contrast the genuine violation, `propagation.md` P10 "Try Cloudlet today"). Fixed the rule and the corpus label, not the gate. Cost accepted: a retired name now legitimately appears in some live copy; the sweep must distinguish usage-as-current from historical mention.
**Reversible?** Easy — flip the rule text and re-label C14; the gate behavior is unaffected either way.

## v1.1 — 2026-07-22

- **Renamed** to **GrantOS**, skill name `grantos`.
- **Kernel vs. adaptation split** made explicit (README): six kernel rules adopted verbatim; everything else adapts by adding/filling, never by editing kernel rules; deviations logged as decisions. *Source: first dogfooding review — the evolution mechanism existed only in conversation, violating the framework's own propagation rule.*
- **Staged install by project maturity** (README): prototype → building → publishing → production → multi-doc. Anti-ceremony: don't install gates before the stage that needs them.
- **Learnings-back loop** added: `process/evolve-framework.md` + this changelog + kernel version recorded in each project's `Index.md`.
- **Ceremony-creep guard** written into the README: skipped process is data about the process.

## v1.0 — 2026-07-22

- Initial release: layer model (Index / Strategy / Architecture / domain siblings / Engineering + CLAUDE.md), two spines (Decisions.md, process/), three propagation rules, six process playbooks. Distilled from a real project's post-mortem (propagation failure and unrecorded rationale as the two design-target failure modes).
