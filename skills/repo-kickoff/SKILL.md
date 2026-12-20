---
name: repo-kickoff
description: >-
  Start a new repository without accumulating comprehension debt. Forces a
  human-written problem statement, GLOSSARY.md, Own/Co-think/Delegate map,
  lightweight ADRs, and a thin walking skeleton before scaling out code.
  Triggers: "repo kickoff", "start a new repo", "new project setup", or
  "day zero".
---

# Repo Kickoff

**Core rule:** Never generate application code until the human can explain the problem, the core vocabulary, and which 2–4 files they will personally own.

## 1. Problem & Non-Goals (Human Goes First)

Before scaffolding anything, ask the human for 3–5 short sentences in their own words:
- **What this repo does** (and who uses it)
- **2–3 explicit non-goals** (what this repo will *not* build)

Do **not** draft this for them first. Save the agreed statement at the top of `README.md`.

## 2. Write `GLOSSARY.md` Before Any Code

Before creating source modules, have the human define the **5–15 core domain terms** in plain language in `GLOSSARY.md` (use `domain-modeling` to refine it as the project evolves).

- Keep each definition to 1–2 crisp sentences.
- Every future module name, class name, prompt, and `/wait-what` explanation must use these exact terms.
- If a term feels fuzzy, stop and clarify it before coding.

## 3. Declare the Ownership Map (`Own` / `Co-think` / `Delegate`)

Agree on a small ownership table in `README.md` (or `docs/ownership.md`) and hand execution off to `pilot-seat`:

- **Own (2–4 core files):** Core domain rules, state machines, evals, and anything the human must be able to explain and defend from memory.
- **Co-think:** Stack, datastore, deployment model, and integration seams. The human predicts first before AI proposes a solution.
- **Delegate:** Boilerplate, Dockerfiles, CI/CD YAML, seed scripts, and mechanical CRUD.

## 4. Initialize Lightweight ADRs (`docs/adr/`)

Create `docs/adr/` with a minimal MADR template on Day 0. Record every **Co-think** decision at the moment it is made—never retroactively—so trade-offs stay visible months later.

## 5. Build One Thin Walking Skeleton First

- Ship and verify **one** minimal end-to-end slice (with real behavioral tests) before adding features.
- **No parallel fan-out on `Own` or `Co-think` code:** Reserve parallel subagents strictly for pure **Delegate** boilerplate. Never dump thousands of lines of core logic in a single batch.

## 6. Day-0 Exit Gate

Before starting feature #2, ask the human to answer from memory:
1. **Which 2–4 files do I personally own in this repo?**
2. **What is the single riskiest assumption in our walking skeleton?**

Do not move on until both answers are clear.
