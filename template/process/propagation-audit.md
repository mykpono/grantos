# Process — Propagation Audit

**When:** after any structural decision · before any major build phase · on a standing cadence (monthly is cheap).
**Why:** the single most damaging failure mode is a decision that updated half the docs. This audit is how the other half gets found.

1. **Facts sweep.** Take every canonical fact from `Index.md`. Grep the whole corpus (and code: nav files, config, constants) for each: its current value, the words in its **Find** column, and any old value recorded in `Decisions.md`. Searching only for the current value ("5 seats") never finds the page that still says "3 seats". Every hit is either a reference (fine) or a restatement (fix: replace with a reference) or a contradiction (defect: fix now, note which decision it violated).
   - **This is a *mechanical* grep, not a judgment scan (D-005).** Enumerate every hit of every canonical value with an actual `grep`/search — never eyeball the corpus for "where the price is mentioned." A single reasoning pass provably misses a subtle restatement: in the v1.3 eval a pass excused a repeated value because the sentence cited Index. Citing the source doesn't make a copy a reference. Because this sweep's bar is zero-tolerance (recall = 1.00), let the grep enumerate the hits and only *classify* each hit by judgment; and when an agent runs the classification, take the **union of ≥3 passes** (any pass flagging = flagged), then adjudicate false positives. Don't certify this sweep on the strength of one pass.
2. **Inheritance sweep.** For each row of Strategy §10's contract table, check the downstream doc actually honors it. Score it: inherited / broken / partial. Broken = defect.
3. **Decision sweep.** Check every entry's status against its boxes, by search rather than from memory:
   - Marked `done` with an unticked box: defect. Finish the update, or set it back to `propagating`.
   - Marked `propagating` with every box ticked: confirm the updates are real, then mark it `done`.
   - Replaced by a later decision but not marked `superseded by D-NNN`: mark it.
   - Any doc that contradicts a `done` decision: defect.
4. **Archive sweep.** No live doc cites `_archive/` or `_reference/` as authority. A withdrawn doc still supplying evidence to live specs is a defect.
5. **Verdict sweep.** Any standing verdicts ("GO", "approved", "locked") whose premises have since changed? Withdraw them explicitly.
6. **External mirrors sweep.** Check every mirror listed in `Index.md` (knowledge bases, wikis, project docs in other tools) against current canon. A wrong value is a contradiction. A value that is right today is still a restatement, and so a defect: nothing updates it when the fact changes. Replace it with a link to the canonical source, or remove the value. **Stale external copies are the ones that mislead future sessions** — they don't get updated by repo discipline.
7. **Retired-vocabulary sweep.** Words `Architecture.md §3` retired: confirm they're gone from live docs and code comments (a "locked" comment defending a superseded label is how drift survives review). Flag the dead name used *as current*; an explicit "formerly {old}" historical acknowledgment is permitted, not a defect (D-003).

**Exit criteria:** zero contradictions · zero restatements of Index facts · zero archive citations · mirrors current · every decision's status matches its boxes · findings logged.
