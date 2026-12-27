# Sample project: expected results

`eval/sample-project/` is a small made-up project with planted mistakes. This page is the answer key for the checks named in `docs/format.md`. Don't show it to an agent that is being tested, and don't move it into the project folder.

A tool passes when it reports exactly the rows below. Decision rows point to the entry's heading line, except `missing-decision`, which points to the line with the missing ID.

## Errors

| Check | File | Line | What is wrong |
|---|---|---|---|
| `bad-path` | `Index.md` | 5 | `handbook/Support.md` doesn't exist |
| `duplicate-id` | `Decisions.md` | 69 | Second D-006. The first is on line 60 |
| `duplicate-id` | `CLAUDE.md` | 7 | Second H-2. The first is on line 6 |
| `missing-decision` | `Decisions.md` | 6 | D-012 is superseded by D-030, which isn't in the log |
| `missing-decision` | `Index.md` | 22 | Launch date is set by D-021, which isn't in the log |
| `done-with-open-boxes` | `Decisions.md` | 50 | D-007 is done with an unticked box |

## Warnings

| Check | File | Line | What it found | Real problem? |
|---|---|---|---|---|
| `all-ticked-not-done` | `Decisions.md` | 23 | D-010 | Yes |
| `stuck-decision` | `Decisions.md` | 23 | D-010, open since July 16, 2026 | Yes |
| `stuck-decision` | `Decisions.md` | 33 | D-009, open since July 14, 2026 | Yes |
| `no-checklist` | `Decisions.md` | 43 | D-008 | Yes |
| `fact-mentioned` | `Pricing.md` | 6 | Team plan price: old price, $39 | Yes, contradiction |
| `fact-mentioned` | `Pricing.md` | 8 | Free plan limit: old limit, 3 seats | Yes, contradiction |
| `fact-mentioned` | `FAQ.md` | 5 | Product name: "formerly Cloudlet" | No, allowed history |
| `fact-mentioned` | `FAQ.md` | 9 | Product name: "Download Cloudlet" | Yes, old name used as current |
| `fact-mentioned` | `FAQ.md` | 13 | Launch date: the current value, repeated | Yes, copy |
| `fact-mentioned` | `Architecture.md` | 7 | Free plan limit: "number of seats from `Index.md`" | No, a pointer |
| `archive-cited` | `Architecture.md` | 11 | Links to `_archive/Old_Pricing.md` | Yes |

A tool must report the two "No" rows, because `fact-mentioned` lists every match. The last column is for whoever judges the matches.

**Also reported:** "Support reply target, in hours" (`Index.md` line 23) is not searchable. It has no "Find" words and its value is only a number. That page gives this no check name or level.

## Correct text that must not be reported

| Where | Why it looks wrong | Why it is fine |
|---|---|---|
| `Decisions.md`, D-002 | Uses the old name | The log is skipped, and the text is history |
| `Decisions.md`, D-003 | Has an unticked box | It is superseded, not done |
| `Decisions.md`, D-005 | Smaller heading and extra text after the status | Tools read the format loosely |
| `Decisions.md`, D-011 | Has an unticked box and is old | It is reopened, not done or propagating |
| `Decisions.md`, D-012 | Has no boxes | It says `none` |
| `CHANGELOG.md` | Old name, price and limit | Changelogs are skipped |
| `_archive/Old_Pricing.md` | Old name, price and limit | The archive is skipped |
| `Pricing.md` line 10 | Mentions the archive | It isn't a link |

## Reading choices

That page doesn't settle these, so this key assumes:

- Report one `fact-mentioned` row per fact per line, even if several "Find" words match.
- Ignore upper and lower case when matching.
- For a duplicate ID, report the later line.
- `stuck-decision` counts from the decision's **Date**.
