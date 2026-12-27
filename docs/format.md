# The GrantOS file format

Format 1. GrantOS files are plain Markdown and work without any tool. This page describes the parts that are regular enough for a program to read, so anyone can build a checker. No checker is included or maintained here.

## Ground rules for tools

1. **GrantOS works without a tool.** Nothing here may need one to be useful.
2. **Don't store anything twice.** Keep pointers to facts, decisions and rules, not copies of their text.
3. **Templates write exactly this format. Read it loosely:** any heading level, extra columns and extra text after a status are fine.

## What the templates write

### `Index.md`

It starts with a block that tells tools where things are. Projects can rename or move files, as long as the paths here are right.

```markdown
---
grantos_format: 1
decisions: Decisions.md
agent_rules: CLAUDE.md
live_docs: ["*.md", "process/*.md"]
---
```

The facts table sits under a heading that starts with "Canonical facts":

```markdown
| Fact | Value | Set by | Find |
|---|---|---|---|
| GrantOS kernel version | v1.4 | D-001 | |
| Free plan limit | 5 seats | D-014 | seats; free plan |
| Product name | Nimbus | D-003 | Cloudlet |
```

- **Set by** names one or more decisions.
- **Find** is optional: words that show up wherever the fact is mentioned, separated by semicolons. Include old names. Searching only for the current value, "5 seats", would miss a page that still says "3 seats".
- The GrantOS version stays in this table. `grantos_format` is a separate number that changes only when this page does.

### The decision log

```markdown
## D-014 · Raise the free plan to 5 seats
**Date:** 2026-12-24 · **Status:** ⏳ propagating
**Chose:** 5 free seats
**Over:** keeping 3 seats; a 14-day trial
**Why:** small teams need 4 to 5 people to try it properly
**Reversible?** Medium
**Propagates to:**
- [x] Index.md
- [ ] Team wiki
```

| Status | Means |
|---|---|
| `⏳ propagating` | Decided, but some docs aren't updated yet |
| `✅ done` | Every box is ticked |
| `🔄 reopened` | Being argued again. The old choice applies until it is replaced |
| `↩️ superseded by D-021` | Replaced. Kept for history |

- The word counts, not the emoji.
- IDs are permanent and never reused.
- If nothing needs updating, write `**Propagates to:** none`.

### `CLAUDE.md`

Hard rules sit under a heading that contains "Hard rules". Each has a permanent ID:

```markdown
- **H-1 · No backend in version 1.** *Why:* it keeps the site free to run.
```

Final checks sit under a heading that starts with "Before you say".

## Suggested checks

A checker can report these by name. Treat errors as failures. Warnings need judgment.

| Name | Finds | Level |
|---|---|---|
| `bad-path` | A path in the `Index.md` block that doesn't exist | Error |
| `duplicate-id` | Two decisions or two hard rules with the same ID | Error |
| `missing-decision` | "Set by" or "superseded by" names a decision that isn't in the log | Error |
| `done-with-open-boxes` | A decision marked done with an unticked box | Error |
| `all-ticked-not-done` | A propagating decision with every box ticked | Warning |
| `no-checklist` | A decision without a "Propagates to" line | Warning |
| `stuck-decision` | Propagating for more than 14 days | Warning |
| `fact-mentioned` | A "Find" word, or the exact value if "Find" is empty, in a live doc | Warning |
| `archive-cited` | A live doc that links to `_archive/` or `_reference/` | Warning |

- `fact-mentioned` lists every match. A person or agent then decides which ones are copies. It skips `Index.md`, the decision log, changelogs, `_archive/` and `_reference/`.
- A fact with no "Find" words and a value that is only a number is reported as not searchable.
- Wikis and other outside copies stay a manual step in the propagation audit.
- If `grantos_format` is missing or newer than the tool knows, the tool should turn these checks off and say so.

## Testing a tool

[`eval/sample-project/`](../eval/sample-project/) is a small made-up project with planted mistakes. The expected results are in [`eval/sample-project-expected.md`](../eval/sample-project-expected.md). It has at least one case of every check above, plus correct text that looks wrong but isn't. A tool passes when it reports exactly the expected errors and warnings.

## Changing the format

- **Adding** something optional keeps the format number.
- **Renaming, removing or changing the meaning** of something raises it.
- Every change is recorded in the [changelog](../CHANGELOG.md).
