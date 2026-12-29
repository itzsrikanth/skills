---
name: map-before-touch
description: Use before editing an unfamiliar existing codebase or module (brownfield), or when waking up mid-implementation after letting AI write code you no longer fully understand ("reclaim ownership").
---

# Map Before Touch

Never edit code you cannot explain. Never keep building on AI-written code you do not own.

**Reuse (load if installed, otherwise follow the link):** [codebase-design](https://github.com/mattpocock/skills/tree/main/skills/engineering/codebase-design) for module boundaries, [interview-grill](../interview-grill/SKILL.md) for deeper questioning.

Choose the mode first:
- **Brownfield mode:** unfamiliar existing code you are about to change.
- **Reclaim mode:** mid-implementation work where AI wrote code faster than you understood it.

## Gate 1: Freeze code edits (comment markers only)
Do not edit executable code, imports, or formatting until the map and explain-back pass.
Comment-only markers are allowed **only after the user agrees** on each item, so findings don't get lost across files:
- `TOCHECK:` — user spotted something unclear or fishy; agent investigates/explains
- `FIXME:` — confirmed bug or broken invariant; fix via `spec-first-pr` once gates lift
- `TODO:` — agreed small cleanup; revisit later
- `DESIGN:` — architectural trade-off; escalate to `own-the-design` (ADR), don't patch yet
- `DELETE?:` — speculative or AI-overengineered code; candidate to cut in Gate 4

All markers are temporary working memory (`rg "TOCHECK:|FIXME:|TODO:|DESIGN:|DELETE\?:"`)—resolve or convert them to issues/ADRs before raising a PR.

## Gate 2: Map what actually exists
Trace the target module or recent diff and show:
1. **Entry points** (`file:line`): routes, CLI commands, jobs, public functions — or pages/screens, route guards, event handlers, lifecycle hooks
2. **Data flow & state mutations:** DB, cache, queues, globals — or local/global store, URL/query state, server-cache (React Query/SWR), and re-render/effect triggers
3. **External side effects & boundaries:** APIs, files, background tasks — or network/optimistic updates, browser storage (`localStorage`/cookies/IndexedDB), timers/listeners and cleanup
4. **Silent invariants:** unvalidated backend assumptions — or prop/state ordering, SSR/hydration vs. client-only, and auth/session assumptions

Include a **compact module/flow graph** (ASCII or Mermaid) saved in the handoff artifact so the structure persists across turns rather than disappearing in chat. Quote **real code lines extracted via command** (`sed`/`rg`/`nl`)—never paraphrase code from memory. Keep the map to one screen and cite real `file:line` for every claim.

## Gate 3: Explain-back (the human goes)
STOP. Ask the user to explain in 3–5 sentences, **pointing to at least one concrete symbol or `file:line`** from the code (not just restating the AI summary):
1. What this subsystem/diff is responsible for
2. What breaks first if the core invariant is violated
3. Which part still feels foggy

Compare their mental model against the code. Flag every mismatch plainly with `file:line`. If an algorithm, state machine, or data flow still feels foggy, offer a **linear code walkthrough** or a **self-contained interactive stepper/diagram** before moving on. Do not proceed until the foggy parts are clear.

## Gate 4: Decide & hand off
- **Brownfield mode:** state the exact seam to change. Skip straight to `spec-first-pr` if the design is settled; go to `own-the-design` only if ≥2 real design options exist.
- **Reclaim mode:** triage each AI-generated module/file into one of three buckets with the user:
  - **Keep & own** (understood and tested)
  - **Simplify or delete** (over-engineered or speculative)
  - **Rewrite with tests** (core logic the user must own via `spec-first-pr`)
- **Exit handoff:** AI drafts a 4-line summary (`Target seam`, `Core invariants`, `Open markers`, `Next stage`) plus the structural graph and saves it to a handoff file once the user approves. Then ask: *"Start a fresh session with `/<next-skill>` and this handoff file?"* If confirmed, spawn a new sibling session when the harness supports it (e.g., Antigravity `conversations`, Copilot Desktop), or print a 3-line copy-paste starter prompt with `/<next-skill>` and the artifact path.

## Red flags
- Editing executable code before Gate 3 is passed
- Adding comment markers without the user's agreement, or leaving `TOCHECK:`/`DESIGN:` in a final PR
- Summarizing a module without `file:line` citations or paraphrasing code instead of quoting real lines
- Accepting a summary-only explain-back with zero reference to the actual code
- Adding another feature on top of AI-written code the user cannot explain
