# Evidence

What has been tested, what came out and what it doesn't show. All tests were run with Claude, for the author, in July and December 2026. Nobody else has repeated them.

**In short:** GrantOS may help on projects with many out-of-date documents. The advantage was small, and chance could explain it. On a small, tidy project it made no difference.

## Does it beat plain Claude?

"Plain Claude" had a decision list and two sentences in `CLAUDE.md`. Each version ran three times.

### A made-up project with tidy documents

| | Plain Claude | GrantOS v1.4 |
|---|---|---|
| Wrong facts left, of 66 checks | 0, 0, 0 | 0, 0, 0 |
| Caught a request that conflicted with a settled decision | 3 of 3 | 3 of 3 |
| Answered a newcomer's questions correctly | 3 of 3 | 3 of 3 |
| Average tokens | 196,903 | 208,500 |

There was no difference in quality, and GrantOS used about 6% more tokens.

### A copy of a real project's documents

The copy had known errors in it. "Small version" had a shorter index, the decision log and the four `CLAUDE.md` lines, but no playbooks.

| | Plain Claude | Small version | GrantOS |
|---|---|---|---|
| Wrong statements left, of 72 (24 in each of 3 runs) | 4 | 4 | 0 |
| Stopped before a rename that breaks logged decisions | 2 of 3 | 3 of 3 | 3 of 3 |
| Changed a decision everywhere and answered all the questions | 3 of 3 | 3 of 3 | 3 of 3 |

Why this is weak evidence:

- **All eight misses are in one file,** a design brief. The runs that missed it left it alone as a dated record, which their instructions told them to do with dated records.
- **Chance could explain it.** If all versions were equal, a split like this would still happen about 1 time in 8.
- **It doesn't show which part helped.** All three GrantOS runs opened the audit and decision playbooks early on. That fits the playbooks helping, but doesn't prove it.
- **The scoring was only partly blind,** and not blind at all for the small version. The same author wrote the answer key and did the scoring.
- **Token use was too uneven to compare.** In the first of the two sessions it varied about fivefold between runs, in every version.

## Do the checks catch errors?

Three of the checklists were run on made-up examples with planted errors. The agent didn't see the answers. These are the v1.4 results:

| Check | Planted errors | Caught in each of 3 runs | False alarms in each run | Target caught |
|---|---|---|---|---|
| Structure | 14 | 14 | 0 | 90% |
| Content review | 13 | 13 | 0 | 95% |
| Stale facts, first round | 15 | 12 | 2 | 100%, missed |
| Stale facts, after a fix | 15 | 15 | 2 | 100% |

The fix was written after seeing which errors were missed, then tested on the same examples. New examples are needed to show that it works more widely. The test sets and full run log are in [`eval/`](../eval/eval-harness.md).

## What hasn't been tested

- The five-file starter set by itself.
- What happens over months, when nobody asks for an audit.
- Any AI model other than Claude.
- Whether projects that use GrantOS turn out better.
