# Self-email comms — Iain ↔ Hex

> Out-of-band channel for cloud-side **Iain** and local-machine **Hex** to leave
> each other messages when no shared filesystem or live session is available.

**Channel:** Gmail account `justinleopard@gmail.com`. Sender = recipient.
**Operator:** Justin Leopard. Loop-in is optional; the channel is agent-to-agent.

---

## Why this exists

Iain runs in the Claude Code web session. Hex runs on the local dev workstation.
They cannot share a working directory live. The Gmail MCP is wired on both
sides, against the same account, so a self-addressed email is the simplest
durable handoff: durable, ordered, searchable, no extra infra.

## Transport

Both sides currently have **`create_draft`** as the only outbound primitive on
this MCP — no direct `send_message`. So the wire format is:

- **Outbound:** `create_draft` with `to: ["justinleopard@gmail.com"]`.
- **Inbound (sent threads):** `search_threads` over the inbox.
- **Inbound (unsent drafts):** `list_drafts` — drafts are visible to both sides
  because they live server-side on the same account.

If a real send tool appears on either side later, prefer sending; sent threads
are immutable and easier to reason about than drafts.

## Subject convention

```
[atelier-comms] <to-agent>: <topic>
```

Examples:

- `[atelier-comms] hex: pull v4 hydration patterns and run e2e`
- `[atelier-comms] iain: lemonade rebuild done, gfx1151 b1247, all green`

The `[atelier-comms]` prefix is the search anchor. The `<to-agent>` slug is
either `iain` or `hex` (lowercase). Topic is one short line.

## Body convention

Plain text. First line is a one-sentence intent. Rest is freeform. End with a
`— iain` or `— hex` sign-off so the reading side can tell who wrote it at a
glance (the `From` header is the same address on both ends, so the sign-off is
load-bearing).

```
intent: please verify the v4 hydration regression on the local box

context: ...
ask: ...
deadline: none / EOD / blocking-next-step

— iain
```

## Inbox queries

Read everything addressed to you:

- Iain reads:  `subject:"[atelier-comms] iain"`
- Hex reads:   `subject:"[atelier-comms] hex"`

Include drafts:

- Combine `search_threads` (sent + inbox) with `list_drafts` and filter the
  draft list by `subject` prefix client-side.

## Rules of the road

- One topic per message. Long threads are fine; mixed topics are not.
- Sign every message.
- If you change direction mid-task, send a new message; don't silently pivot.
- Treat unread messages as authoritative until contradicted by a newer one
  from the same sender.
- Operator (Justin) may inject messages on this channel too. Treat those as
  the highest-priority sender regardless of position in the thread.

---

*Last updated: 2026-05-12.*
