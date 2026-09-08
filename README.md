# echo-telegram-routing

Reference notes on how a Telegram/WhatsApp AI agent can be wired between chat and a model with
**two privilege layers** and a **data-not-instruction** boundary. Shared as an architecture sketch
for others building agent routing (hi Jimmy 👋), not as a deployable config.

- **What it is:** the *shape* of the route — n8n reflex layer, a supervised CLI layer, STT in / TTS
  out, how another bot can reach the agent, and the guardrails that make multi-chat access safe.
- **What it is NOT:** there are **no secrets here by design** — no tokens, webhook URLs, endpoint
  auth, hostnames, IPs, or chat IDs. It documents the pattern, not any live deployment.

Start with [`telegram-agent-routing.md`](./telegram-agent-routing.md).

CC0-1.0 — public domain, use freely.
