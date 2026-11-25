# Late November 2026 Update

Two weeks after the [November 2026 Update](November-2026-Update), the work went in
two directions. One was an experiment: a small decision model that runs inside the
extension and takes the mechanical page steps. The other made what already existed
cheaper, and made it honest about what it can do. Every change below was measured
before and after, and in three places the measurement changed the change.

Everything here is on `main` (`56c391c`…`00afff8`, 21–25 November). It is not a
store release. The full suite passes 2,865 tests, and so do the 11 browser fixtures
run for this pass. Commit-level notes are in the
[changelog](https://github.com/SUTD-AI-Interest-Group/custom-agentic-browser-panel/blob/main/CHANGELOG.md).

## An on-device decision model (21–22 November)

Page control spends a chat-model step on every click. The decider is a Gemma 4
E2B with a classifier readout. It runs on WebGPU inside the extension and picks
the next action or a field's value in about 0.2 seconds, without generating
text. It went in by order of risk. Shadow mode came first and only watches.
Assist maps a whole form to saved profile keys in one pass. Driver mode lets the
decider take up to 12 page steps behind every existing page-control gate. On
173 answer-keyed steps it was 97.2% accurate at confidence ≥ 0.6, level with
Claude Sonnet on the same steps. Driver mode made no wrong action in 37 steps,
but it is not faster end to end on the benchmark, because the time goes to
waiting around the model. The full account is on its own page:
[On-Device Decider](On-Device-Decider).

## The ChatGPT-plan provider is gone (24 November)

The ChatGPT-plan provider and its native-messaging companion were integrated on
11 November and never reached a store release. They are removed (`56c391c`),
together with the optional `nativeMessaging` permission. A development install
that had configured the provider has it removed on load, along with any chat,
naming or dreaming model that pointed at it. Lychee is back to having no process
outside the browser. See [Providers and Reasoning](Providers-and-Reasoning).

## Less code at startup, and a worker that cannot load code later

KaTeX, the HTML parser and the MCP SDK client now load on demand (`7471c4b`).
Startup code fell from 2,237 to 1,649 kB in the side panel, from 1,557 to 1,397 kB
in the service worker and from 1,021 to 860 kB in the offscreen host.

One of those lazy loads broke something no unit test could see. **`import()` is
disallowed in an MV3 service worker**, and the failure is a `TypeError` only when
that code path runs: the worker still starts. Making the MCP client lazy silently
stopped the worker's MCP task monitor. All 2,800 unit tests passed. Only the
browser fixture for MCP tasks caught it, by asserting that a poll happened. Many
modules sit in both the panel's graph and the worker's, so a lazy load that is
fine in a page is fatal in the worker. The worker now has the module handed in
statically by `background.ts`. A test pins every dynamic import the worker can
reach to an allowlist, each entry with a reason.

## The page-control session the panel could not see

When durable chat moved tool execution into the service worker, the page-control
session moved with it. Three things in the panel still asked the panel's own gate
whether a session was open:

- compaction, which must pause during page control;
- the new-chain seeding that preloads the control tools;
- the agent-state block that tells the model a session is open.

That gate no longer held anything, so the answer was always "no". All three had
been silently broken. The panel now asks the worker (`chat.control.status`). Its
own gate is an inert stub that supplies schemas only, so there is one source of
truth. The "Let the agent control <host>?" card, which had fallen back to a
generic approval card, shows the page and the plan again.

Each side of that bug passed its own tests. What broke was the assumption that
both sides shared state, and nothing tested that assumption. See
[Page Control](Page-Control).

## Streaming a reply without rewriting the conversation

A durable chat run used to be one IndexedDB record. It held the conversation's
whole history and transcript, every tool schema, and the live reply. The host
flushed the reply every 200 ms and heartbeat every second, and each write
rewrote the whole record. Every watcher re-read it.

Metering the IndexedDB API in all three realms (panel, offscreen host, worker)
over a stubbed 23-turn chat measured **2.3 MB/s written and 7.6 MB/s read** while
one reply streamed. That cost grew with the conversation, not the reply.

The run is now two records (`d06d6fb`):

- a **spec** written once, holding what the run started with;
- a **live** record holding the reply parts, the lease, approvals, tool requests
  and state.

Three rules keep it split. Updates touch only the live half and store only live
fields, which are checked at compile time. The spec is written only on create and
delete, each in one transaction over both stores, so no reader can see half a
run. A loop that needs the whole run reads the spec once per run id, since it
never changes after creation. While a reply streams, writes fell to **7.5 KB/s
and reads to 25 KB/s**, at any conversation length.

Tool results needed a second step. A tool request is only the hand-off from the
worker to the offscreen host. Once the host has taken the result, the entry is
cut down to its id, name and `done`, and the result lives on in the reply parts.
In a turn with six ~30 KB page reads, each update now writes 152 KB, down from
742 KB with one record.

Existing runs are split in place by a database upgrade one version above
whatever the database was at. Testing that upgrade turned up a harness trap.
Relaunching Playwright with a new build at the same path keeps running the
**old cached service-worker script**, while the pages load the new code. The
result is a mixed-version extension that looks exactly like a migration bug.
Deleting the profile's `Service Worker` directory before relaunching fixes the
harness. Real updates are not affected.

## Hidden chats stop watching the screen

The panel keeps several chats mounted so a background turn can finish. Each one
listened to every tab switch, close and drag to keep its "what's on screen"
facts fresh, though only the visible chat has a reader for them. Screen tracking
now runs only while a chat is visible or a turn is running. A chain re-reads the
screen before its first step (`latestReads`, `src/ui/screenState.ts`), where the
newest read wins, instead of trusting facts last written while the chat was on
screen. A stale fact here is worse than a missing one: it becomes a false "the
user switched tabs" line.

## Telling the model what it can do (24 November)

The agent's tool guidance had grown in pieces inside the user-editable system
prompt. Two paragraphs disagreed about when to call `DiscoverWebMcp`. Installs
with an older stored prompt never received new guidance. Nothing in it said which
route to try first.

It now lives in `TOOL_GUIDANCE` (`src/data/promptGuidance.ts`), product machinery
appended to every prompt (`1b58a77`). An unedited old default is replaced, and
retired guidance is cut out of an edited one. It gives one route order: what the
user already shared, then a connected MCP server, then the page's own WebMCP
actions, then reading, and controlling the page only last. It tells the model to
show comparisons, trends, processes and timelines as interactive artifacts. It
names each connected MCP server with its exact tool names. Every built-in tool is
listed, and a test fails when one is missing. The model therefore loads a known
tool with `GetTool` directly instead of spending a `ToolSearch` step to find a
name it was already given.

We measured each version with a new harness (`npm run eval:prompt:browser`). It
drives the built extension against Gemma 4 in LM Studio through six fixed
scenarios: a greeting, a page summary, two visual answers, a WebMCP page and a
stub MCP server. Each scenario ran three times.

| Prompt | Runs on the expected route |
| --- | --- |
| Before | 7 / 18 |
| Route order, direct loading, MCP servers named | 16 / 18 |
| Plus one sentence about what an artifact is | **18 / 18** |
| Plus `CreateArtifact` always loaded (not adopted) | 17 / 18 |

The old prompt clicked through a page instead of using its WebMCP action, never
built an artifact, and once read the same page 48 times until the turn timed out.
The last two misses were **fake artifacts**. The model had decided to visualize,
then wrote Claude-style `<artifact>` tags, a JSON block, CDN-loading HTML or Python
into its reply instead of calling the tool. A "check before you answer" trigger
did not fix it. What fixed it was saying plainly that an artifact exists only
when you call `CreateArtifact`, and that tags, HTML, JSON or code in the reply
render nothing. Keeping `CreateArtifact` always loaded looked like the obvious
next step. It saved a step, scored one run lower, and was not adopted.

## Permissions the user could not change

Artifacts are now created and revised without a card by default. They have their
own Artifacts group in Settings → Permissions, where they can be set back to Ask
or Never. An artifact renders in the sealed sandbox and touches no page, network
or user data, so a card on every chart was friction without a decision behind it.

Adding that group showed a quieter gap (`00afff8`). Five gated tools had never
been listed in Settings: `RunCode`, both screenshot tools, `GroupTabs` and
`CloseTabs`. They always asked, and the user could never set them to Always or
Never. They are listed now, still asking by default. A test fails when any tool
is missing from the list. See
[Security and the Permission Model](Security-and-the-Permission-Model).
