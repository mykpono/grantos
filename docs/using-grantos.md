# Using GrantOS

How to set GrantOS up in a project and work with it day to day. To install the skill itself, see the [README](../README.md#install).

## Set up a new project

With the skill installed, ask Claude to "install GrantOS in this project". By hand:

1. Copy the five starter files, using the commands in the [README](../README.md#by-hand).
2. In `Index.md`, set the file paths in the block at the top. Delete the lines for documents you don't have.
3. Fill in the key facts. Under **Find**, list words that appear wherever a fact is mentioned, including old names.
4. List every outside place that repeats project facts, such as wikis and shared documents.
5. Fill in D-001 in `Decisions.md`, and note anything you changed or left out.

## Set up an existing project

1. Run the [propagation audit](../template/process/propagation-audit.md) first. It finds repeated facts and contradictions.
2. Review the findings before anything is restructured.
3. Move each fact to one home, and replace the copies with references.
4. Move replaced documents to `_archive/`, each with a note naming what replaced it.
5. Log past decisions only where the reason was actually written down, and mark those entries as reconstructed.

## Day to day

1. **Start a session.** The agent reads `Index.md`, then opens only the documents the task needs.
2. **Make a decision.** Log what was chosen, over what and why, on the same day.
3. **Carry it through.** Search for the old value and the words under "Find". Update every current document and tick each one off.
4. **Hit a conflict.** The agent quotes the earlier reason and asks you. If you go ahead, a new entry replaces the old one, which stays as history.
5. **Finish with a document.** Mark it as done in the index and at the top of the file, so nobody builds from it again.

When something seems off, ask the agent to run the propagation audit.

## The playbooks

The first two are in the starter set. The rest are optional.

| Playbook | Use it when |
|---|---|
| [`make-a-decision`](../template/process/make-a-decision.md) | A choice limits future work or changes a key fact |
| [`propagation-audit`](../template/process/propagation-audit.md) | After a structural change, before a major build, or monthly |
| [`add-a-node`](../template/process/add-a-node.md) | You add a topic, page or other structural item. Mostly for content sites |
| [`content-review`](../template/process/content-review.md) | Before anything is published |
| [`verification-pass`](../template/process/verification-pass.md) | Before a build phase, or when the documents feel finished |
| [`ship`](../template/process/ship.md) | Before a production release |
| [`evolve-framework`](../template/process/evolve-framework.md) | A playbook fails, gets skipped or is missing |

## The optional documents

| Template | Holds |
|---|---|
| [`Strategy.md`](../template/Strategy.md) | Vision, positioning, brand rules and business model |
| [`Architecture.md`](../template/Architecture.md) | Concepts, data model, names and URLs |
| [`Content.md`](../template/Content.md) | Voice, keywords and publishing plan |
| [`Design.md`](../template/Design.md) | Design system and page templates |
| [`Product.md`](../template/Product.md) | Roadmap, build order and boundaries |
| [`Engineering.md`](../template/Engineering.md) | Stack, release flow and checks |
| [`CLAUDE.md`](../template/CLAUDE.md) | A full set of hard rules for agents, for when the four starter lines aren't enough |

Several of these assume a website or content project. Drop or rewrite what doesn't fit, and log the change as a decision. [The framework](framework.md) explains which rules stay fixed and which stage each file is for.
