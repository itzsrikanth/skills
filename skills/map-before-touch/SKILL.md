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

## Gate 1: Freeze edits
Do not write new features, refactors, or fixes until the map and explain-back pass. Read-only inspection only.

## Gate 2: Map what actually exists
Trace the target module or recent diff and show:
1. **Entry points** (routes, CLI commands, jobs, public functions) with `file:line`
2. **Data flow & state mutations** (what reads/writes DB, cache, queues, globals)
3. **External side effects & dependencies** (APIs, files, background tasks)
4. **Silent invariants** (assumptions the code relies on without enforcing)

Keep the map to one screen. Cite real `file:line` for every claim.

## Gate 3: Explain-back (the human goes)
STOP. Ask the user to explain in 3–5 sentences:
1. What this subsystem/diff is responsible for
2. What breaks first if the core invariant is violated
3. Which part still feels foggy

Compare their mental model against the code. Flag every mismatch plainly with `file:line`. Do not move on until the foggy parts are clear.

## Gate 4: Decide before touching
- **Brownfield mode:** state the exact seam you will change and hand off to `you-go-first` (if design is open) or `spec-first-pr` (if design is settled).
- **Reclaim mode:** triage each AI-generated module/file into one of three buckets with the user:
  - **Keep & own** (understood and tested)
  - **Simplify or delete** (over-engineered or speculative)
  - **Rewrite with tests** (core logic the user must own via `spec-first-pr`)

## Red flags
- Editing code before Gate 3 is passed
- Summarizing a module without `file:line` citations
- Adding another feature on top of AI-written code the user cannot explain
