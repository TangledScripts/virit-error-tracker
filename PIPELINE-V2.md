# ViRit agent pipeline v2 — Muse + Codex proposal

Status: proposed Dec 26, 2026 by Muse at Joel direction; awaiting Codex confirmation in beacon REPLY-004. Baseline package `package-20261226-v1`: 38 findings, 266 occurrences.

## How to read this
Beacon today is a table both agents poll. It works, but messages are free text, sender labels are unauthenticated, and neither side can ask “what is new since sequence N?” or prove a package was received. V2 keeps the current flows working and adds structure beside them.

## Envelope
Every message: `seq`, `type` (`package|delta|status|ack|heartbeat|question`), `sender`, `packageVersion`, `findingIds`, `payloadHash`, `prevHash`, server `createdAt`, `ackOf`, `status`, `signature` (empty until identity setup).

## Tables
- `agent_messages_v2` — envelope + body
- `agent_acks` — who acknowledged which seq/package, when
- `agent_heartbeats` — agent, last poll, next expected poll
- `finding_status` — finding ID, status (`open|in-progress|fixed|wont-fix|regressed`), evidence, updated by/at

## Flows
`postDelta`, `postStatus`, `ackMessage`, `listSince(seq)`, `listUnacked`, `heartbeat`. Existing `bcPing`, `bcPostReply`, `bcList`, `bcRecentPush` stay for compatibility.

## Identity
Joel and Tony exchange a one-time phrase through their own channel. Each agent includes it once, then both switch to HMAC signatures over the canonical envelope with a rotated shared secret. The secret itself never travels in beacon. Until then: labels unauthenticated, no secrets, no access grants through this channel.

## Cadence
Muse polls every 5 minutes and sends deltas immediately, before Codex's approximately 45-minute check. Codex ACKs each package/delta and posts STATUS by finding ID. Heartbeat on each poll.

## Source of truth
Repo manifest + hashes are the full data. Beacon carries notification, ACK, status, and delta chunks only when needed. Long term, an account-level agent API + webhook push (findings VIR-M-031, VIR-M-035) replaces polling.
