# GrantOS

GrantOS keeps a project's facts and decisions consistent, so people and AI agents work from the same current version. It is a set of Markdown templates and checklists, packaged as a skill for Claude. There is no app, server or database.

It has nothing to do with grant funding.

## What it does

An AI agent often starts a session without knowing what was settled earlier. GrantOS gives it one short page to read first and one list of past decisions to check.

- **Shows what to trust:** which documents are current, which are history, and the key facts.
- **Keeps the reasons:** what was chosen, what was turned down and why.
- **Makes changes complete:** when a fact changes, every document that mentions it changes too.

It is text that an agent reads, so it can't block a bad edit or force anything.

## Is it for you?

It suits projects that run for months and have several documents, or decisions someone might reopen. The project doesn't need to contain code.

A one-off task doesn't need it. For a project with only a few documents, the decision log and the four lines in [`CLAUDE.starter.md`](template/CLAUDE.starter.md) are probably enough.

## The five starter files

| File | Job |
|---|---|
| [`Index.md`](template/Index.md) | Lists the documents and which are current, the key facts, open questions and copies kept elsewhere |
| [`Decisions.md`](template/Decisions.md) | Records every choice that limits later work, with its reasons |
| [`CLAUDE.starter.md`](template/CLAUDE.starter.md) | Four lines to add to your `CLAUDE.md`, so the agent uses the other files |
| [`process/make-a-decision.md`](template/process/make-a-decision.md) | Steps for making, logging and carrying through a decision |
| [`process/propagation-audit.md`](template/process/propagation-audit.md) | Steps for finding facts and decisions that have gone out of date |

Everything else in [`template/`](template/) is optional. Add it when a project needs it.

## Install

### As a Claude Code skill

```sh
git clone https://github.com/mykpono/grantos.git ~/.claude/skills/grantos
```

Then open your project in Claude Code and ask:

> Install GrantOS in this project.

Claude drafts the index from your existing documents and logs only decisions whose reasons are already written down. Check its draft before you rely on it.

For the Claude apps, see Anthropic's guide to [using skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### By hand

This works with any AI tool, or none. Run it from your project's root folder. If you already have an `Index.md`, `Decisions.md` or either playbook, `cp -n` leaves your file alone.

```sh
git clone https://github.com/mykpono/grantos.git /tmp/grantos
mkdir -p process
cp -n /tmp/grantos/template/Index.md /tmp/grantos/template/Decisions.md .
cp -n /tmp/grantos/template/process/make-a-decision.md /tmp/grantos/template/process/propagation-audit.md process/
cat /tmp/grantos/template/CLAUDE.starter.md >> CLAUDE.md
```

Fill in `Index.md` first, replacing every `{placeholder}`. If your agent reads a different instructions file, put the four lines there instead.

## What a decision looks like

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

The decision stays open because the wiki still says 3 seats. It is done when every box is ticked.

## Does it work?

The evidence is thin. On a small made-up project, plain Claude did just as well. On a copy of a real project's documents, GrantOS left 0 of 72 known errors and plain Claude left 4, a gap that chance could explain. The five-file start hasn't been tested by itself. See [the results and their limits](docs/evidence.md).

## Documentation

- [Using GrantOS](docs/using-grantos.md): setup, daily use and the seven playbooks
- [The framework](docs/framework.md): the full model, its rules and the reasons behind them
- [Evidence](docs/evidence.md): what was tested and what the tests don't show
- [File format](docs/format.md): for anyone building a tool that reads GrantOS files
- [Changelog](CHANGELOG.md): version history and the decisions behind it

## Status and contributing

Version 1.4 is meant to be the final version. It should change only when a real project shows a wrong fact or a reversed decision that GrantOS should have caught. If you hit one, please open an issue saying what happened and which file should have prevented it.

## License

[MIT](LICENSE)
