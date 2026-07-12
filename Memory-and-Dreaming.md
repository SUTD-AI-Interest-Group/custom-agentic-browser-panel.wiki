# Memory and Dreaming

**Goal.** An assistant that "wakes up already knowing the user" — without an
embeddings backend, without a server, entirely in IndexedDB.

---

## Two tiers

- **Episodes** — a raw journal of every conversation, appended turn by turn.
  **Never shown to the model during normal chat.** It is the write-ahead log, not
  the memory.
- **Memories** — small, durable, distilled facts, typed as `fact` / `preference` /
  `project` / `summary` (and later `profile`, added for form autofill). The most
  relevant are injected into the system prompt each turn.

The separation is the whole design. Feeding a growing transcript back to the model
is how you run out of context; distilling it is how you don't.

## Dreaming

Episodes become memories while you're away. The model re-reads unconsolidated
episodes alongside its current memories and emits operations — **add**, **update**
(merge duplicates), **delete** (forget stale entries) — plus a compact day summary.

It is fully automatic and has no user-facing trigger:

```ts
MIN_INTERVAL_MS = 20h   // don't dream more than ~once a day
MIN_IDLE_MS     = 30m   // and never mid-conversation
```

**An honest footnote:** those two numbers shipped in the very first commit and
have never been changed. They are not empirically derived, and we're not going to
pretend otherwise — they encode a design intent ("looser than daily; never while
the user is around") rather than a measurement. If this feature ever misbehaves,
that's the first place we'd look.

The dream output is parsed defensively, because *"the model's JSON discipline
varies"* — with hard caps (`MAX_ADDS_PER_DREAM = 12`, `MAX_MEMORY_CHARS = 600`,
`MAX_TRANSCRIPT_CHARS = 24_000`). A memory system that lets a bad night's JSON
write unbounded garbage into durable storage is a memory system that eventually
poisons every future conversation.

## No embeddings — on purpose

`searchMemories()` is keyword matching plus a recency boost with a ~30-day
half-life. That's it.

The justification is written into the source: the store is small (tens of
memories), it stays local, and the model can always re-query. Adding a vector
index would mean either shipping an embedding model into the extension or
requiring an embeddings endpoint that a local Llama server may not expose —
breaking the model-agnostic promise ([Origins and Goals](Origins-and-Goals)) to
solve a problem we don't have at this scale.

**Consistency with product constraints beat sophistication.** If the memory store
ever grows to thousands of entries, this decision should be revisited — and until
then, it shouldn't.

## The one real bug: PII following a navigation

Memory has no bug story of its own — every commit to `memory.ts` and `dream.ts` is
additive, never a fix. But its most sensitive *consumer* does.

`07edf4d` — *"fix: re-fence session origin in AutofillForm (block cross-origin PII
drift)."*

`AutofillForm` fills a form from your saved `profile` memories: name, email,
address. It filled fields in a loop, and it did **not** re-check the page's origin
between them. If the tab navigated mid-fill, it would carry on typing your real
name, email, and address **into a different origin's form**.

That is the worst class of bug this product could ship — not a crash, not a wrong
answer, but a tool designed to handle your PII quietly handing it to somebody
else. The fix re-snapshots and compares `snap.origin !== session.origin` before
**every single field**, and ends the session the moment it drifts.

The generalisable lesson is the one that also produced the origin re-fencing in
[Page Control](Page-Control): **a check performed once at the start of a loop is
not a check.** Anything that can change under you must be re-verified at the point
of use — and "the page navigated" is the single most likely thing to change under
a browser agent.
