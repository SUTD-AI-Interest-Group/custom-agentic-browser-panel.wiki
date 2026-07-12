# Long-Horizon Turns

**The problem**, stated in the spec: hitting the step ceiling was *a silent stop*.

> The partial progress renders and the user must manually type "continue". That
> blind continue restarts with no sense of where it was — re-trying dead-ends it
> had already hit (404-wandering).

The model would burn its second budget rediscovering that the third link was
broken, because nothing carried forward *what it had already learned not to do*.

Spec: [`2026-07-11-long-horizon-tasks-design.md`](https://github.com/SUTD-AI-Interest-Group/custom-agentic-browser-panel/blob/main/docs/superpowers/specs/2026-07-11-long-horizon-tasks-design.md).

---

## Checkpoint: make exhaustion a first-class event

Three steps before the ceiling, `prepareStep` nudges the model to stop starting
new work and call **`Checkpoint`** — an ungated control tool whose input schema
*is* the hand-off:

```ts
Checkpoint({ done, remaining, avoid, nextAction })
```

`avoid` is the field that earns its keep. It carries the dead ends forward, which
is the entire difference between resuming and restarting.

Two design choices worth naming:

- **A dedicated tool, not text-parsing.** We could have watched for the model
  saying "I'm running out of steps." Instead, detection is an *explicit signal*,
  the payload rides in history for the continuation to re-read, and it doubles as
  the content of the Continue card the user sees. One mechanism, three jobs.
- **`Checkpoint` is ungated**, one of only three tools in the codebase that are.
  It touches no page, no network, no data — its only job is to end a turn
  cleanly. The human gate for *resuming* is the Continue card itself.

## One budget to rule them all

Before this, there were three:

| Budget | Behaviour on exhaustion |
| --- | --- |
| `MAX_STEPS = 24` | silent stop |
| `MAX_SESSION_ACTIONS = 20` (page control) | returned a note |
| research's "≤8 searches" | a soft prompt hint |

Three budgets, three exhaustion semantics, and no way to reason about "how much
work can this turn do." `e078f3c` collapsed them: **one 24-step budget bounds all
activity, page control included.** The per-session action budget was deleted
outright.

Once exhaustion was *detectable* rather than silent, the second budget stopped
earning its complexity.

## The continuation chain

`runTurnChain` loops `runAgentTurn`, auto-continuing up to `MAX_AUTO_CONTINUES = 3`
with a fresh step budget each cycle, then surfacing the Continue card. The
page-control session and the on-page overlay **survive** these auto-continues —
which is why teardown lives in the chain's **outer** `finally` and not inside a
single turn.

The invariant that matters most here, restated in the design doc, in CLAUDE.md,
and in the commit body — three places, because we expect a future refactor to try
to break it:

> **Auto-continue grants more *steps*. It never bypasses a risky-action gate.**
> Point-of-no-return actions still confirm individually, every cycle, every time.

A system that quietly gets *more permissive* the longer it runs is the exact
failure mode people fear from agents. The budget refreshes; the consent does not.

## The bug that made the whole thing inert

Told in full in [The Agent Turn Loop](The-Agent-Turn-Loop#2-finishreason-doesnt-say-what-the-docs-imply):
we shipped auto-continue and it never once auto-continued, because the AI SDK
reports `finishReason: 'other'` — not `'tool-calls'` — when `stopWhen` halts the
loop. Every truncated turn was mislabelled `'completed'`, and the chain broke out
instead of continuing.

The feature was *entirely* inert for a day, and nothing errored. It just quietly
behaved like the old silent stop it was built to replace. **A feature with no
failing test and no visible error can be 100% broken and look 100% fine.**

## Headless variant

Background research reuses the identical core with two differences: a higher
ceiling (`RESEARCH_MAX_AUTO_CONTINUES = 5`), and a final-cycle override that tells
the model *"write the report now — do not Checkpoint."*

There is no human to show a Continue card to, so the last cycle must produce an
answer rather than a hand-off. A checkpoint nobody can resume is just a dropped
task.
