# On-Device Decider

Page control spends one chat-model step on every page action. With the local test
model (LM Studio, Gemma 4 26B) a step takes 3–8 seconds, and most of them go to
tool discovery and session plumbing rather than to the page. The decider is an
experiment in taking the mechanical part of browsing off the chat model: a small
model that runs inside the extension picks the next click, or which saved value
fills a field, in about 0.2 seconds. The chat model keeps the planning, the
language and anything the small model is unsure about.

It was built on 21–22 November 2026 and lives behind **Settings → Experimental**.
It is off by default and does nothing until the user imports the model.

Design: [`2026-11-21-decider-harness-design.md`](https://github.com/SUTD-AI-Interest-Group/custom-agentic-browser-panel/blob/main/docs/superpowers/specs/2026-11-21-decider-harness-design.md).
Every number on this page is from the results report,
[`2026-11-21-decider-harness-results.md`](https://github.com/SUTD-AI-Interest-Group/custom-agentic-browser-panel/blob/main/docs/superpowers/research/2026-11-21-decider-harness-results.md).

---

## The model never writes

The model is `strands-decider-E2B-gemma4-v2-2611`: a Gemma 4 E2B whose output layer
was replaced by a 255-code readout. Given a text description of the page and a
question, it returns a calibrated probability for each option of a choice, a
yes/no or a score. It never generates text, so it cannot invent a selector, a URL
or a value. It can only pick from what the page and the user's data offer.

This is the second attempt at a fast lane. October's Von/`Act` tool (a 395M
ModernBERT we fine-tuned) was removed in `a0df0e2`. The loop it taught us was kept
and ported: act only above a confidence threshold, never take an unsure step that
commits anything, refuse to repeat the last action on an unchanged element, give
up after three steps that change nothing. What changed is the model: a general
pretrained decision model with calibrated confidence, and no training on our side.

## Where it runs

A local Python server was the fastest thing to try, and it was ruled out: Lychee
has no server, and adding one for an experiment would change what the product is.
Chrome's Prompt API only runs Gemini Nano, and WebLLM only runs generative models,
so neither can run a classifier with its own readout. What worked was a one-time
conversion to ONNX, run with `onnxruntime-web` on WebGPU, with a WASM fallback. The
spike measured exact parity at full precision, 8-bit parity on WebGPU, and
110–230 ms per decision on real page states.

The files are large: about 5 GB, most of it two token-embedding tables. They are
imported once, by an explicit click, into the extension's Origin Private File
System, and every file is checked against the manifest's SHA-256. The worker reads
the tables **row by row** through a `FileSystemSyncAccessHandle`, so a decision
touches T rows and never loads 2.8 GB into memory. The model's status lives in
`chrome.storage.local` under `deciderModel`. It never goes in the old
`lychee-system1` cache, because `legacyCleanup.ts` deletes that cache on every
update.

**The engine lives in the panel, but the tools run in the service worker.** Like
the PDF and MCP engines, the decider is owned by the side panel: its heavy work
runs in a dedicated module worker the panel starts, since synchronous file handles
exist only in dedicated workers. Under durable chat, though, the service worker
executes every tool call. So the service worker holds forwarding hooks
(`src/decider/relay.ts`) that reach the engine through a listener scoped to the
current chain. That listener accepts only our own service worker and only this
conversation. Observations are fire-and-forget. The two awaited calls are Assist's
form mapping and each driver step, and each one is bounded, cancellable and
abort-aware. **The worker re-validates every reply against its own snapshot**:
the index must be on the page, the select value must be one of the options it
read, and excluded pairs are refused. A wrong or stale answer from the panel can
therefore never become an action. A test walks the import closure of the worker
bundle and bans the engine, OPFS storage and the tokenizer from it.

## Three modes, in order of risk

**Shadow** answers every `ControlPage` and `AutofillForm` step alongside the chat
model and never acts. It records agreement, confidence and latency, and Settings
shows a calibration table. A shadow record holds operations, indices, numbers and
key names only. It never holds page text, URLs, element names or typed values,
which is the same exclusion-by-construction rule as the turn trace. Shadow mode
cannot change what the agent does, so it went first.

**Assist** is the user's own idea: form filling as a lookup. Saved information is
a JSON object, and in one pass the decider picks *which key* fills each field.
`AutofillForm` called without `fields` takes this path, fills the fields it is
confident about and reports the rest back to the chat model. The spike filled a
seven-field form, decoys included, in 0.32 seconds. Every existing `AutofillForm`
guard stays: the session, foreground parking, the per-field origin check, the card
on a sensitive field, and never submitting.

**Driver** adds a `FastSteps` tool that lets the decider take up to 12 page steps
inside an open page-control session. It was deferred until shadow mode produced
numbers, and built only when they cleared the bar below. It reuses every
`ControlPage` gate:

- the session;
- the foreground check;
- origin fencing;
- a one-shot card on every point of no return;
- a fresh re-check of the target right before acting, including a checkbox's
  checked state, since a flipped box would make the click do the opposite.

It hands back to the chat model when it is done, unsure or blocked.

**Off, or a missing model, means off.** Both realms settle the effective mode
before they build a ToolSet. Unless driver mode is on and the model is ready,
`FastSteps` is absent, and `AutofillForm` is byte-for-byte the tool it was before
the decider existed.

## What the measurements said

The go/no-go bar for driver mode was set before any run:

| Criterion | Bar | Measured |
| --- | --- | --- |
| Answer-keyed steps | ≥ 150 | 173 |
| Accuracy at p ≥ 0.6 | ≥ 85% | 97.2% (137/141) |
| Against Claude Sonnet on the same steps | within 5 points | 96.9% vs 96.9% |
| Accuracy rises with confidence | monotone | 71% → 83% → 93% → 98% |

The decider and the chat models were wrong in **different places, never on the
same step**. The decider won on the store fixture (98.5% vs 84.6%), where the chat models
were misled by a stale "Cart (0)" header, clicked the wrong link or took
`navigate` shortcuts. The chat models won on forms (100% vs 87.5%).

**All four of the decider's confident errors were one blind spot.** A newsletter
form had "Deals" pre-ticked and the goal said "Audio only". The decider never
proposed clicking the ticked box. It ticked something else or submitted, at
p 0.63–0.91. The options said `click [7]`, the mechanism. They now name the
outcome, `untick [7]` / `tick [7]` / `choose [7]`, and in the later driver runs
Assist filled that form, untick included, in one call. A model can only choose an
action it can recognise in the list.

**A screenshot variant was measured and rejected**: no accuracy gain, measurable
harm, and 2.9 times the latency. The decider stays text-only.

**The harness had defects of its own.** It computed answer keys on a pre-fill
registry, let parallel tool calls race on the page, and used a cart header that
never updated. An apparent set-of-marks misalignment turned out to be Playwright
reporting a device-pixel ratio of 1 while capturing at 2×. None of these changed a
verdict, but each one distorted specific scores. Measuring the measurement was
part of the work.

## Accurate is not the same as fast

Driver mode, measured end to end, made **no wrong action in 37 executed steps**.
It was also **not faster across the benchmark**: the median change with Gemma was
+0.7 s per task. The one place it helped was multi-step store flows with the local
model: about −6 s per task, −2.5 chat-model steps and −13k input tokens.

The decider itself was never the bottleneck. It decided in 154 ms p50 and 548 ms
p95, which is 2–8% of a multi-step call. The time went to what happened around it:

1. **The first typed value waited for the profile.** Every Gemma call that began
   with a `type` waited 13–26 seconds for a chat-model call that structures the
   profile, even though every one of those values came from the request. Answering
   from the request's values first cut the first `type` from 16.8 s to 0.9 s. Kept.
2. **Search counted as a point of no return.** In the unsure band (0.4–0.6) a
   point of no return hands back, and 8 of 15 "click Search" decisions did. The
   decider was right on all 15. Letting a card cover that band ended the
   hand-backs, but the extra reach produced 7 wrong steps in 61, all on one task,
   and each passed a card a person would plausibly approve. The card said "Click
   'Add to cart'", not the quantity. That change was reverted completely. The
   underlying cause was fixed instead: the question that picks a value now carries
   the user's whole request as well as the sub-goal. On a three-run re-check of
   that task, every run succeeded with no wrong action. The exact case behind the
   seven wrong steps did not recur, so the fix is shown by its unit tests rather
   than by a run.
3. **Few tasks have the right shape.** Only 3 of the 16 benchmark tasks are
   multi-step page flows. Forms go to Assist, and help-site and inbox tasks take a
   single click.

## `@driver`: the same turn, a different model

Typing `@driver` in the composer sends a message straight to the decider. Only the
**model** is swapped. `chatHost.ts` runs a scripted model (`driverScript.ts`) that
calls `RequestPageControl`, then `FastSteps` with the message's quoted text as
values, and then writes a short reply that names labels and key names, never
values. Every card, Stop, the transcript and the saved conversation follow the
ordinary durable-chat path. The token grants nothing: the "Control <host>" card and
every point-of-no-return card still stand. A stuck run offers "Continue with chat
model" instead of handing off by itself.

Two edge cases shaped the parser. A tab titled "Driver Booster…" is not a
`@driver` mention, so tab mentions are removed before the token is looked for. For
a search or shopping request with no quoted text, the decider is told the goal as
a plan (`search for "<phrase>", then <goal>`). The chat bubble keeps the user's own
words.

## Where it stands

The decider is a harness for the user's own experiments. It is not a feature for
every install, and it is not in a store release. The open questions are about the
benchmark rather than the model: driver mode needs longer flows (pagination,
filters, multi-item carts, multi-page forms) before a few seconds of gain can be
resolved. The decider also sometimes overshoots a narrow sub-goal (4 of 17 calls).
The cards still gate every commit when it does.

See [Page Control](Page-Control) for the gates it reuses, and
[Lessons Learned](Lessons-Learned) for what generalized.
