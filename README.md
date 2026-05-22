# Migration Subagents

A starter pack of five specialized Cursor subagents for legacy framework migrations.

Originally built for a server-rendered Java → React migration — the kind of work you do when a long-lived Spring app needs a SPA frontend. Generalized here as starting points other teams can copy and adapt.

## What's in here

| Agent | Job |
| --- | --- |
| `inventory` | Crawls a defined scope of the codebase, classifies modules (leaf unit / simple container / complex workflow / shared infrastructure), and assigns a t-shirt size. |
| `test-gen` | Writes behavioral tests against the legacy implementation first. Those become the regression suite for the migrated implementation. |
| `migrate` | Converts a module to the target framework, runs the tests, iterates until green. Hard cap of 5 attempts before it flags for human review. |
| `modernize` | Refactors mechanical translation into idiomatic patterns for the target framework. Produces a changelog. |
| `verify` | Runs the full behavioral test suite, distinguishes flakes from real failures, and reports pass/fail with debug artifacts. |

## Quick start

Copy the contents of `.cursor/agents/` into the same path in your own repo. Cursor picks them up automatically.

```bash
cp -r .cursor/agents/* /path/to/your/repo/.cursor/agents/
```

## The pattern that makes this work

Every agent has:

- **One job.** Not three, not "and also."
- **A numbered `When invoked:` workflow.** Concrete steps in order.
- **A clear failure mode.** What to do when it can't confidently complete the work — stop and flag for human review, not thrash or guess.

Agents that don't know when to stop are how you end up with quietly broken code.

## Notes on Cursor subagents

These follow Cursor's project-level subagent convention: `.cursor/agents/<name>.md` with YAML frontmatter (`name`, `description`) and a markdown body that serves as the system prompt. The `description` field is what the parent agent reads to decide when to auto-delegate, so phrase it as a trigger ("Use immediately when…").
