# Messenger Automation — an AI conversation agent for Facebook Pages

> **This repository is the workflow half** of the system: the n8n flows that receive, batch and answer messages. The production infrastructure it runs on (Docker Compose, n8n queue mode, Redis, Postgres, nginx, Cloudflare) is in **[messenger-ai-assistant-infra](https://github.com/adrianaprofirei/messenger-ai-assistant-infra)**.

A Facebook Messenger assistant built on [n8n](https://n8n.io), aimed at letting a
business hold real conversations with potential customers at scale.

A business connects one or more Pages; when somebody messages a Page, the
assistant replies in the Page's voice, remembers the conversation across the
thread, and follows up later if the person goes quiet. Its behaviour is not
hard-coded — it is taught through a system prompt, so the same infrastructure can
answer questions about whatever the business actually sells by rewriting that
prompt and the per-Page configuration row.

> **This repository contains structure only.** The workflow JSON has had every
> parameter carrying logic, content, endpoints or credentials removed — no SQL,
> no JavaScript, no prompt text, no URLs, no webhook paths, no credentials. What
> remains is the node graph: node names, types, wiring, and shape-only settings
> such as wait durations. **It is not runnable as-is.** It is published to show
> how the system is put together, not to be deployed.

See [ARCHITECTURE.md](ARCHITECTURE.md) for the generated flow diagrams.

---

## Scale

It runs in production. Everything below was learned by operating it, not by
reading about it. Totals as of 17 November 2026.

| | |
|---|---|
| Connected Pages | **98**, all served by a single webhook endpoint |
| Languages | 3, selected per Page from configuration |
| Throughput | **14,100 executions/hour** at measured peak, **2.2 million+** executions to date |
| Conversations | 22,305 distinct people, 218,466 stored messages |
| Follow-ups delivered | 20,781 |
| Hardware | **2 vCPU, 3.7 GiB RAM, 2 GiB swap** — one box, every container memory-capped |

Two of those numbers belong side by side: roughly **14,100 executions per hour
against a few hundred real conversations**. That gap is the design problem. The
majority of webhook deliveries are receipts, echoes and Page feed noise, and most
of the flow exists to make them cost almost nothing. Sizing this system means
sizing for the noise, not for the conversations.

---

## The problem this solves

Three things make a Messenger bot harder than it first looks, and most of the
design exists to deal with them.

**People don't send one message.** They send "hi", then "you there?", then their
actual question, three seconds apart. A naive bot answers all three separately
and reads as a machine. This system batches them.

**Messenger is chatty.** The vast majority of webhook deliveries are not
messages at all — they are delivery receipts, read receipts, echoes of the
bot's own replies, and Page feed activity. Every one of them costs an execution.
The flow has to identify and discard them as cheaply as possible.

**Facebook expects a fast acknowledgement.** If the webhook does not return
quickly, Meta retries the delivery, which produces duplicate work. The flow
acknowledges first and does the slow work afterwards.

---

## Stack

| Layer | Choice | Why |
|---|---|---|
| Orchestration | n8n, queue execution mode | Main process handles webhooks and the UI; workers execute. Scales by adding workers. |
| Queue | Redis | Job broker between main and workers. Holds no durable state. |
| State | PostgreSQL | Page configuration, chat memory, message buffer, follow-up schedule. |
| Model | OpenAI chat model via n8n's LangChain agent node | Swappable — the agent node is provider-agnostic. |
| Delivery | Facebook Graph API | Send API, typing indicators, read receipts. |
| Edge | nginx + TLS, behind a CDN | Origin firewalled so it is only reachable through the CDN. |

Main accepts and enqueues; workers execute. Because a single conversation
occupies a worker slot for the whole grouping window rather than the couple of
seconds of actual work, worker concurrency is sized against the window, not
against CPU.

---

## Workflow 1 — conversation flow (25 nodes)

### The webhook, and the verification handshake

`Webhook` is configured with **multiple methods**, which gives it two outputs:

- **Output 0 — `GET`.** Meta calls this once when you subscribe the webhook. It
  sends `hub.mode`, `hub.verify_token` and `hub.challenge` as query parameters.
  The `If` node checks the mode and compares the token against the shared secret
  configured in the Meta app; on a match, `Respond to Webhook` echoes
  `hub.challenge` back verbatim. Meta only activates the subscription if the
  challenge comes back unchanged.
- **Output 1 — `POST`.** The live event feed. Everything below hangs off here.

`responseMode` is set to `responseNode`, meaning the flow decides when to
answer rather than n8n answering automatically. That is what makes the
acknowledge-first pattern possible.

### Routing: three branches

**`Has Message Text`** — is there actual text in this event? If yes, it is a
real inbound message and goes down the conversation path. If no, it might be a
comment, so it falls through.

**`Is New Comment`** — a four-condition check that the event is a Page feed
change (`field = feed`), that the item is a comment, that the verb is `add`
(rather than an edit or a removal), and that the comment's author is not the
Page itself — without that last check the Page replies to its own comments in a
loop.

**Everything else** returns immediately via `Respond to Webhook` and stops. This
branch handles the large majority of deliveries. It exists purely so that
receipts and echoes cost one cheap execution instead of a model call.

### Branch 1 — a message with text

```
Ack 200 → Get Page Token → Buffer Message → Claim Batch → Is Leader
   → Wait Seen 12s → Mark Seen
   → Wait Typing 5s → Typing On
   → Wait Batch  8s → Collect Batch → AI Agent → Build Message → HTTP Request
```

**`Ack 200`** replies to Meta immediately, before any work happens, so the
delivery is never retried.

**`Get Page Token`** looks the Page up in a configuration table by the recipient
id on the event. One webhook serves every connected Page; this lookup is what
turns a single endpoint into a multi-tenant system. The row supplies that Page's
access token, its language, and its call-to-action URL.

**`Buffer Message`** appends the incoming text to a buffer table, keyed by
sender.

**`Claim Batch`** is the interesting one. It attempts an insert into a claims
table with `ON CONFLICT DO NOTHING`. Only the *first* message from a given
sender gets a row back; concurrent messages from the same person collide on the
primary key and return nothing. That single statement elects one execution as
the **leader** for this burst, atomically, with no locks and no coordination
service.

**`Is Leader`** stops every non-leader execution. They have already deposited
their text in the buffer, which is all they needed to do.

**The window.** The leader then holds the conversation open:

| Step | Delay | Purpose |
|---|---|---|
| `Wait Seen` → `Mark Seen` | 12s | Marks the thread read. Deliberately not instant — an instant read receipt reads as robotic. |
| `Wait Typing` → `Typing On` | 5s | Shows the typing indicator, so the pause before the reply looks like composition. |
| `Wait Batch` | 8s | Final grace period for stragglers. |

12 + 5 + 8 = **25 seconds**. `Collect Batch` then drains every buffered message
for that sender, concatenates them in order into a single prompt, releases the
claim, and schedules a follow-up.

That 25-second figure is load-bearing outside the workflow. The container stop
grace period must exceed it, or a deploy terminates executions mid-window and
users are left with a "Seen" and no reply. The framework's own graceful-shutdown
timeout has to sit below the container's. And worker concurrency must assume
each conversation occupies a slot for the full 25 seconds.

**Crash recovery** is built into the claim: stale claims older than a couple of
minutes are cleared on insert, so if a leader dies mid-window the next message
from that person elects a fresh leader instead of being silently swallowed. A
scheduled cleanup job removes buffer rows belonging to people who never wrote
again.

**`AI Agent`** receives the concatenated text. Two things attach to it:

- **`OpenAI Chat Model`** — the model itself.
- **`Postgres Chat Memory`** — conversation history keyed by a custom session
  key (the sender id), with a bounded context window so the prompt cannot grow
  without limit. This is what lets the assistant refer back to what was said
  earlier in the thread.

The agent's system message is where the business teaches it how to behave: its
persona and tone, what the product is, what it should and shouldn't say, worked
examples of good replies, and per-Page variables interpolated at runtime.

> **A note on prompt caching.** Providers cache the longest *static* prefix of a
> prompt, subject to a minimum length. Interpolated variables placed near the
> top of a long system message truncate that shared prefix to almost nothing and
> caching never engages. Moving every interpolated value into a context block at
> the very end of the message makes the entire preceding instruction body a
> cacheable prefix. Same content, materially different cost.

**`Build Message`** is a code node that formats the agent's output for the Send
API and resolves per-language values from the Page's configuration row via
normalised matching — trimmed, lowercased, prefix-compared, with a defined
fallback — so a configuration row with stray whitespace or a differently spelled
language name degrades gracefully instead of failing.

**`HTTP Request`** posts the reply to the Graph API using the Page token fetched
at the start.

### Branch 2 — private reply to a new comment

```
Ack Comment 200 → Get Page (Comment) → Build Greeting → Send Comment DM
```

When someone comments on a Page post, the flow looks up the Page, composes a
short greeting in that Page's language using the commenter's first name, and
sends it as a private message to the commenter.

> **Status: implemented, not verified in production.** Sending a private reply
> to a comment requires advanced access to Messenger permissions, granted by
> Meta through App Review. This project has not applied for that review, so this
> branch is published as architecture rather than as a working capability. The
> greeting is composed with the same language-matching helper as the main path,
> with an explicit fallback for unrecognised values.

### Branch 3 — everything else

A single `Respond to Webhook` and stop.

---

## Workflow 2 — scheduled follow-up (7 nodes)

```
Every 10 Minutes → Claim Due → Build Followup → Send Followup
                                                  → Send Confirmed? ─yes→ Mark Sent
                                                                    └no─→ Log Send Error
```

A schedule trigger polls every ten minutes for conversations that have gone
quiet past a threshold and are due for a nudge, with a capped number of attempts
per person. There are two nudges: the first about six hours after the person's
last message, and a softer second one twelve hours after that, so both land
inside Messenger's 24-hour messaging window.

**`Build Followup`** composes fixed per-language text — no model call, so
follow-ups cost nothing to generate and cannot drift.

**`Send Followup`** is set to continue on error rather than fail the execution,
so a rejection from the API becomes an ordinary output item instead of a crash.

**`Send Confirmed?`** checks whether the response actually contains a message id,
rather than trusting that the request did not throw.

**`Log Send Error`** is the part worth explaining. Before it existed, a rejected
follow-up looked identical to a successful one: the send node swallowed the
error, the check simply found no message id, the false branch went nowhere, and
because successful executions are not persisted the rejection left no trace at
all. Roughly four percent of follow-ups were failing invisibly. This node writes
the provider's own error code and message back onto the row, which turned an
unanswerable question into a one-line query — and the answer was that
essentially all of them were the same code, meaning people who had blocked the
Page or deleted the thread. Ordinary attrition, nothing to fix. Knowing that is
worth more than guessing.

> **A trap worth documenting.** With continue-on-error, the item you receive is
> *the HTTP client's* error object, not the API's error body. The real JSON is
> embedded inside it as an escaped string behind a status-code prefix, the
> provider localises those messages into the user's language, and because the
> body is stringified any unicode escapes end up double-escaped. Parsing has to
> collapse the escaping, decode the unicode, extract the code and message, and
> discard the HTTP client's own wrapper message. Anything unrecognised is stored
> raw rather than as an empty string, so the next surprise is legible instead of
> silent — which is exactly how both of those traps were found.

---

## Broadcast — a possible future extension

Not implemented. Worth describing because the state to support it already exists
and the obstacle is instructive.

A broadcast means messaging everyone who has previously interacted with a Page,
rather than waiting for them to write first. The data model already holds the
audience: every person who has ever opened a conversation is stored keyed by
Page, with first-seen and last-seen timestamps and a delivery history. Iterating
that set and reusing the existing send path would be a small workflow — the same
per-Page token lookup, the same language selection, the same error-recording
pattern the follow-up flow already uses.

What gates it is policy, not engineering:

- **Advanced access** to Messenger permissions, granted by Meta through App
  Review. Standard access only reaches people with a role on the app.
- **The 24-hour messaging window.** Outside it, a Page may not send freely; the
  message must carry an approved message tag, and the tags exist for narrow
  purposes such as post-purchase updates or account notifications. Marketing
  content does not qualify.
- **Rate and quality limits**, which scale with the Page's engagement history and
  tighten when people mark messages as unwanted.

The interesting part of building this would not be the send loop — it would be
batching sends against those limits, honouring per-person opt-out, and deciding
which audience segment is inside the window versus which needs a tag. Left
unbuilt until the access exists, rather than half-built against permissions the
app does not have.

---

## Configuration model

Everything Page-specific lives in a database table, one row per connected Page:
its id, its access token, its language, and its call-to-action URL. Adding a
Page is a new row and nothing else — no workflow edit, no redeploy.

Adding a *language* is a larger change, because the language value is consumed
in several places: the agent's system message, the reply formatter, the
follow-up composer, and the comment greeting. All of them normalise the value
identically and share the same fallback. Keeping those matchers in agreement is
the kind of thing that is invisible until one of them disagrees and a single
Page starts answering in the wrong language.

---

## Operational notes

Some things that only become apparent once a system like this is actually
running:

- **Execution volume is dominated by events you discard.** Sizing has to be
  based on total webhook deliveries, not on conversations.
- **Wait nodes force persistence.** An execution that crosses a wait must be
  written to the database to be resumable, even when the configuration says not
  to store successful runs. Those rows are then soft-deleted and hard-deleted
  later, so a large execution table is expected behaviour, not a leak.
- **Pruning has three independent knobs** — how often a pass runs, how long a
  soft-deleted row must age before it is even eligible, and how often rows are
  marked by age or count. A permanent backlog roughly equal to the eligibility
  delay is correct, not a fault.
- **Connection pool size is per process and defaults low.** Total connections
  must be budgeted across main plus every worker against the database's limit.
  Getting this wrong produces connection timeouts and dropped webhooks under
  load while everything looks healthy at rest.
- **A configuration file is not evidence.** Containers keep the environment they
  were created with; edits sit inert on disk until something recreates them. A
  *missing* variable is invisible in a diff and reads as absent-because-default.
  The reliable check is to ask the running system what it actually has.
- **Deploys are timed against the grouping window.** Recreating containers while
  conversations are mid-window drops them. Polling for an empty window and
  recreating in the gap makes a config change cost nothing.

---

## Repository contents

```
workflows/
  messenger-conversation-flow.structure.json   25 nodes — webhook, routing,
                                               grouping, agent, delivery
  scheduled-followup.structure.json             7 nodes — polling, send,
                                               outcome recording
ARCHITECTURE.md                                 generated flow diagrams
```

Both JSON files are structure-only exports produced by a whitelist sanitiser: a
parameter is kept only if it is explicitly named as structural, so anything
unanticipated is dropped by default. Conditional nodes retain only their arity —
how many predicates, which operator types, how combined — never the values.

Not included, by design: the deployment definition, the system prompt, all SQL
and JavaScript node bodies, the Graph API request construction, any credentials
or endpoints, and any conversation data.

## License

MIT for the structure published here.
