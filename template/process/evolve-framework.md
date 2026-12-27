# Process — Evolve GrantOS (learnings back to the kernel)

**When:** a project's audit/verification catches a failure class no playbook anticipated · a kernel rule keeps getting fought or skipped · you've hand-written the same missing playbook again.

1. **Log it locally first** — a decision entry in the project where it happened ("skipped X three times because Y"). Honest local records are the raw material; don't editorialize upward immediately.
2. **Classify:** project-specific quirk (stays local) · adaptation-layer improvement (better template text, new optional playbook) · **kernel change** (touches the six kernel rules — highest bar).
3. **Promotion tests:** a playbook is promoted when ~3 projects independently needed it. A kernel change needs evidence from more than one project, or one unambiguous failure the kernel caused.
4. **Apply to the master template**, not to one project's copy. Bump the version in `CHANGELOG.md` with what changed and which project surfaced it.
   - **Kernel-release eval gate (numeric).** Before the version bump ships, run `eval/eval-harness.md` against the labeled corpora. The kernel does **not** ship unless every corpus meets its threshold: node-validity recall ≥ 0.90, propagation recall = 1.00, content-review recall ≥ 0.95. Log the run (raw counts + date + model tier). A gate change that lowers a corpus below threshold is a regression, not a release. This is the framework's own `ship.md` — measured, not vibed.
5. **Propagate deliberately:** projects record their kernel version in `Index.md` and upgrade by diffing the changelog — never assume running projects auto-inherit changes.
6. **Shrink as readily as you grow.** A process consistently skipped across projects gets smaller or cut, and the changelog says why. Ceremony that survives only in the template is dead weight.

**Exit criteria:** change classified · evidence cited · master template updated · changelog entry · affected projects notified of the version bump.
