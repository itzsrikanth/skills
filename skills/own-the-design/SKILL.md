---
name: own-the-design
description: Use when designing a system or feature, choosing between approaches or libraries, writing a spec, RFC or ADR, or sizing capacity.
---

# Own the Design

The human states the options and the preferred choice before AI weighs in. Otherwise AI anchors the design.

**Optional stage:** Use when there are ≥2 real approaches, a new abstraction/API/UI contract, or a hard-to-reverse trade-off. Skip straight to `spec-first-pr` when the design is already settled.

**Reuse (load if installed, otherwise follow the link):** [brainstorming](https://github.com/obra/superpowers/tree/main/skills/brainstorming), [grill-with-docs](https://github.com/mattpocock/skills/tree/main/skills/engineering/grill-with-docs), [doc-coauthoring](https://github.com/anthropics/skills/tree/main/skills/doc-coauthoring).

Keep a `decision-log.md` in the project workspace (alongside `docs/adr/` if one exists—not in a hidden temp dir) from the first turn.

## Gate 1: The user's draft comes first (no blank-page friction)
If a handoff artifact or `DESIGN:` markers list multiple open decisions, show a compact numbered menu with each item's current code state (`file:line`) and any facts/options already captured in the handoff, and tackle **one decision at a time**.

Pre-fill **only** the factual `Problem:` (and echo any options the *user* already noted in the handoff). Leave new options, criteria, and preferred choice blank—rough 30-second bullets are fine:
```
Problem: <pre-filled from handoff/code if available>
Options (at least 2): <echo user's prior notes if any; add no AI options yet>
Criteria (what matters, ranked):
My preferred choice and why:
```
STOP until the user replies. Do not propose your own options, a recommendation, or a comparison table yet. If the user is stuck, ask 2 framing questions (*"What's the simplest dumb version?"* and *"What failure mode hurts most?"*)—never fill the pick for them.

**No form-filling theater:** Once the user shares their thoughts in prose or answers your framing questions, **auto-populate the Gate 1 block strictly from their words** (adding zero AI options or recommendations), mark any missing field `[still needed]`, and ask them to confirm/edit before moving to Gate 2. Never ask the user to re-type answers they already gave in the thread.

## Gate 2: AI's turn
Only now: (a) add options the user missed, (b) argue against the user's pick as strongly as you honestly can, (c) list the assumptions the design depends on, each marked verified or unverified. Then ask the user to say what they changed their mind about, if anything.

## Gate 3: Numbers need an owner
If a number (QPS, data size, latency, capacity, cost — or bundle size, render/INP budget, offline storage) is needed, search for it (docs, dashboards, code, notes) for at most 15 minutes. Log start time and each place searched. At 15 minutes without it, STOP and name the owner or team to ask, and write the question for the user to send. Proceed with a stated range marked "assumed", never a made-up point value.

## Gate 4: Turn budget
Count turns on the design. At 50, pause: the user summarises the decision so far in 5 lines. AI checks the summary against the log and points out gaps, then work continues.

## Gate 5: Record the decision & hand off
AI drafts the factual ADR scaffold from `decision-log.md` (context, consequences, verified/unverified assumptions, open questions); the user writes or approves the **decision**, **rejected options with the reason for each**, and **non-negotiable constraints/invariants** that future humans and coding agents must not violate (preventing intent debt). For domain terminology, use the local `domain-modeling` skill if available. Once the ADR is saved, ask: *"Start a fresh session with `/spec-first-pr` and this ADR?"* If confirmed, spawn a sibling session when supported, or print a copy-paste starter prompt with `/spec-first-pr` and the ADR path.

## Red flags
- A recommendation in the first AI message
- A capacity number with no source or "assumed" label
- An ADR with no rejected options or no explicit invariants/constraints for future humans and agents
