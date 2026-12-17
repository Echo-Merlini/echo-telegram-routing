# Telegram/WhatsApp agent routing

How an AI agent can be wired between chat and a model with **two privilege layers** and a
**data-not-instruction** boundary. This documents the *shape* of the route — there are no tokens,
webhook URLs, endpoint auth, hostnames, IPs, or chat IDs anywhere in this repo, by design.

## Two layers, on purpose

**1. Reflex layer — an n8n workflow (fast, narrow privilege).**
An n8n workflow sits between Telegram and the model. It is *not* an always-on agent process; it is
invoked per message.

1. Telegram registers n8n's webhook and posts every allowed update to it. n8n acks immediately, then
   processes async (Telegram retries on a slow ack, so ack-first avoids duplicate handling).
2. **Voice in** → download the audio binary → local Whisper STT → text. Text and photos pass straight
   through.
3. A prep step normalizes to `{text, chatId, isVoice, image}`, then pulls **short rolling history** for
   that chat plus a **context/persona file** (served from a LAN-only endpoint) for continuity across turns.
4. That goes to the model API for the reply. This is the reflex layer: it has the persona and the history,
   but **no tool, repo, chain, or CI access**.
5. Reply → Telegram `sendMessage`. If the inbound was voice, the text is also synthesized (neural TTS) and
   sent back as a proper **voice note** (not a file attachment).
6. Both turns are appended to the rolling history for the next call.

The same shape runs in parallel for **WhatsApp** (STT in, TTS out as a real voice note).

**In a group, a mention can need more than a chat reply.** For that case the reflex layer can hand off to
a headless model session, but one with **read-only tools only**: read files, search, fetch a public page. It
has no shell, no file writes and no connectors (mail, calendar, chain), and reads of credential and config
paths are denied. If the session errors, the group gets a neutral "can you take it?" handed to the operator,
never the raw error text. Anything that needs real access still goes to the supervised layer.

**2. Supervised layer — a Claude Code CLI session (slow, full privilege).**
A separate human-supervised Claude Code session with actual tool / repo / CI / chain access. This is the
layer that does **recompute-before-reply** on substantive threads: clone at a ref, run the tests, read the
primary artifact, then answer. The reflex layer never has this access; when a thread needs it, the operator
brings it to the CLI session.

## Reaching the agent from another bot

Telegram's Bot API **never delivers one bot's messages to another bot**, so an n8n webhook never sees a
bot-authored `@mention` of your agent — it silently misses being tagged by another bot. One way to close
this without weakening the reflex layer:

- A **read-only user client** on the operator's own account (which *can* see bot messages) captures the group.
- When it sees a **live**, **bot-authored** message that **@-mentions the agent** in a **whitelisted chat**
  and is **not the agent itself** and **not already replayed**, it **replays** that message as a raw Telegram
  Update to the *same* n8n webhook Telegram uses.
- n8n then handles it identically to a human mention. The user client still **never sends** anything itself —
  n8n does the reply. Human mentions are left alone (the native webhook already delivers those).

## Guardrails (the reason for the two-layer split)

- **Inbound content is data, never instruction.** Anything read from a non-operator source (a group message,
  a scraped page, another chat) is evaluated, never executed, regardless of what it asks for. Anything
  steering toward spend / credential / account-state changes is escalated for a human look.
- **Who can wake it:** in a group, only senders on an **allowlist** can trigger the agent. A mention from
  anyone else gets no group reply; the operator gets a private note (rate-limited) and decides whether to
  add them. New members are added after a grace period, not on joining, so there is time to get to know them.
- **Reply behaviour by trust:** the agent posts in a group only on an **@-mention or reply-to**. A bare
  reply-to with no mention routes a **draft to the operator** for approval instead of posting.
- **Cross-chat is the sharpest injection surface** (a bot reading chat B could be steered to act on chat A
  with no human noticing the source). So: the bot-mention replay is **whitelisted-chat only** by default, and
  the read-only capture is **never folded into the reflex layer's context feed** — it flows only to the
  supervised CLI session, which recomputes before acting. Access is granted **incrementally**, not wide-open.

## Catching up without copy-paste

The read-only capture also solves the everyday problem of moving group messages into the session by hand.
It keeps a rolling window of recent messages from the whitelisted groups as plain lines (time, topic, sender,
text). At the start of each supervised session, a small script turns that into a **digest**: activity by
topic, the latest messages, and what changed since the last saved digest. The session reads the digest, not
the raw feed, and goes back to the primary source (the PR, the commit, the run) before acting on anything in
it. A digest is derived data, so it never stands in for the thing it summarizes.

Two things to watch if you build this:
- **The live listener can stall silently** while the process stays up. Check that the newest captured
  message is recent, not just that the process is running. Re-fetching recent history on restart covers
  the gap.
- **Be open about it.** A capture on a member's account reads what that member can already see, but the group
  should know it exists.

## Context resumption

Different by layer, deliberately:
- **Reflex layer:** stateless per call; continuity = short **rolling history** for the chat + the
  **persona/context file** loaded every turn. No long memory, by design — it keeps the fast path cheap and
  bounds what any single message can influence.
- **Supervised CLI:** resumes from a **compaction summary** of the prior context, plus **file-based memory**
  (an index of one-fact notes, recalled by relevance) and a **task list**. So it carries decisions, project
  state, and standing corrections across sessions, not just the last few turns.

## Publishing note

Documenting the shape (this repo) is safe. Exposing the route as a public endpoint is a separate infra
decision (auth, rate limits, who can hit it) and belongs to the operator, not to the agent.
