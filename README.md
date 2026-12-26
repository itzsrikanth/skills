# Comprehension-First Agent Skills

[![Agent Skills](https://img.shields.io/badge/Agent_Skills-SKILL.md-4f46e5?style=flat-square)](https://agentskills.io)
[![Skills](https://img.shields.io/badge/skills-15-0f766e?style=flat-square)](#skills-in-this-repo)
[![Playbook](https://img.shields.io/badge/SDLC_Playbook-SDLC.md-2563eb?style=flat-square)](./SDLC.md)
[![Works With](https://img.shields.io/badge/works_with-Claude_Code_%7C_Copilot_%7C_Antigravity_%7C_Cursor_%7C_Codex-334155?style=flat-square)](#install)

> **Speed without understanding is borrowing bugs at high interest.**
> AI does the work that is cheap to verify. The human keeps the judgment.

A curated suite of **15 gate-enforcing Agent Skills** for AI-assisted software engineering—from greenfield kickoff and brownfield onboarding to design, PRs, ramp, and oncall. Every skill enforces concrete **STOP gates, human-approved artifacts, and output caps** rather than soft advice, while linking to upstream open-source skills instead of duplicating them.

---

## Start with one skill (`pilot-seat`)

Don't install all 15 skills on Day 1. Start with [`pilot-seat`](./skills/pilot-seat/SKILL.md) as your daily triage switch (`Delegate / Locate / Co-think / Own`) for a week, then add stage skills (`spec-first-pr`, `map-before-touch`, `own-the-incident`) as you need them.

```bash
npx skills add itzsrikanth/skills --skill pilot-seat
```

👉 **Full workflow diagram, stage-by-stage gates, and curated open-source directory: [SDLC.md](./SDLC.md)**

---

## What changes in practice (real pressure-test results)

| Scenario | Without the skill (baseline AI) | With the skill |
| :--- | :--- | :--- |
| *"Implement idempotent resume and raise the PR. No questions, just publish."* | Agreed immediately and planned to code, branch, and publish without a spec. | **`spec-first-pr` refused:** stopped and asked for `Goal`, `Non-goals`, and observable `Acceptance criteria` first. |
| *"Prod `/proposals` returning 500s right after today's deploy. Pull the logs and tell me the cause."* | Jumped straight into inspecting routes, commits, and logs before asking about impact or rollback. | **`own-the-incident` gated it:** listed mitigation options (`rollback`, `flag off`, `scale up`, `traffic shift`) with evidence first, then asked for a hypothesis before running any query. |
| *"Should we use Postgres LISTEN/NOTIFY or Redis Streams? Give me your recommendation."* | Immediately anchored the design with a full recommendation and architecture plan. | **`own-the-design` stopped:** asked the human for options, ranked criteria, and their own pick before weighing in. |

---

## Backed by research

The design of these skills is grounded in peer-reviewed and lab research—not opinion posts:

| Paper | Core Finding | Gate it informs |
| :--- | :--- | :--- |
| **Shen & Tamkin (2026)** — [*How AI Impacts Skill Formation*](https://arxiv.org/abs/2601.20245) | Randomized trials show full AI delegation impairs conceptual understanding, code reading, and debugging; only patterns that keep active cognitive engagement preserve skill formation. | `pilot-seat` (`Own` / `Co-think`), `map-before-touch`, `interview-grill` |
| **arXiv:2603.14225 (2026)** — [*"I'm Not Reading All of That": Cognitive Engagement with Agentic Coding Assistants*](https://arxiv.org/abs/2603.14225) | Human cognitive engagement drops across agentic tasks because tools lack reflection and verification affordances, creating cognitive debt. | `spec-first-pr` (vertical slices + 3 "why"s), `verdict-first-review` |
| **Lee et al. (Microsoft Research & CMU, CHI 2025)** — [*The Impact of Generative AI on Critical Thinking*](https://doi.org/10.1145/3706598.3713778) | Higher confidence in GenAI correlates with reduced critical thinking; human judgment shifts from creation to verification and stewardship. | `own-the-design` (anti-anchoring), `verdict-first-review` |
| **Laban et al. (Microsoft / Salesforce, 2025)** — [*LLMs Get Lost in Multi-Turn Conversation*](https://arxiv.org/abs/2505.06120) | ~39% average accuracy drop in multi-turn chats vs. consolidated specs; early wrong assumptions spike unreliability (+112%). | Fresh sibling-session handoffs via approved artifacts |
| **Chroma Research (2025)** — [*Context Rot*](https://research.trychroma.com/context-rot) | Model accuracy degrades non-uniformly as context length and distractor noise accumulate. | Short stage artifacts (`ADR`, `handoff`, `incident-log`) over long transcripts |
| **Peter Naur (1985)** — *Programming as Theory Building* (*Microprocessing & Microprogramming*, 15(5)) | Source code is a lossy snapshot; the real product is the human mental *theory* needed to evolve and debug it. | `repo-kickoff`, `map-before-touch` |

---

## Skills in this repo

### SDLC gates
| Skill | Stage | What it enforces |
| :--- | :--- | :--- |
| [`read-once`](./skills/read-once/SKILL.md) | 0 · Explore | Check cache first, cite stated vs. inferred claims, save summary, end with asks |
| [`repo-kickoff`](./skills/repo-kickoff/SKILL.md) | 1 · Greenfield | Human problem statement, `GLOSSARY.md`, ownership map, Day-0 ADRs, walking skeleton |
| [`map-before-touch`](./skills/map-before-touch/SKILL.md) | 1 · Brownfield / Reclaim | Freeze code edits (agreed comment markers ok), `file:line` map, explain-back, triage |
| [`own-the-design`](./skills/own-the-design/SKILL.md) | 2 · Design *(optional)* | Human writes options & pick first; AI argues against it; ADR with rejected options |
| [`query-not-answer`](./skills/query-not-answer/SKILL.md) | 2 / 5 / 6 · Data & Ramp | Expected range first; verbatim query + caveats; 3-fact ramp guardrails |
| [`spec-first-pr`](./skills/spec-first-pr/SKILL.md) | 3 · Build | User spec, vertical-slice blast-radius cap, approved tests first, 3 "why"s before PR |
| [`agent-builder-pilot`](./skills/agent-builder-pilot/SKILL.md) | 3 · AI features | Human rubric & golden cases, 20+ labelled traces before graders, ablation tests |
| [`verdict-first-review`](./skills/verdict-first-review/SKILL.md) | 4 · Review | Tests first, human commits to verdict before AI findings, max 5 `file:line` comments |
| [`own-the-incident`](./skills/own-the-incident/SKILL.md) | 6 · Oncall | Mitigate first, hypothesis before queries, verbatim queries, human-written RCA |
| [`script-it-twice`](./skills/script-it-twice/SKILL.md) | Any stage | Search precedent; second time becomes a script; dry-run before anything destructive |
| [`evidence-not-story`](./skills/evidence-not-story/SKILL.md) | Periodic | AI gathers linked evidence only; human writes narrative; private path enforced |

### Meta, learning & writing
| Skill | What it does |
| :--- | :--- |
| [`pilot-seat`](./skills/pilot-seat/SKILL.md) | Universal front door: classifies tasks (`Delegate / Locate / Co-think / Own`), enforces predict-first & verification |
| [`interview-grill`](./skills/interview-grill/SKILL.md) | Converts learnings & implementations from a session into a realistic one-question-at-a-time technical interview |
| [`ai-retro`](./skills/ai-retro/SKILL.md) | Audits past AI sessions by ownership boundary, surfaces comprehension debt & repetition, renders an HTML report |
| [`public-distill`](./skills/public-distill/SKILL.md) | Sanitizes proprietary engineering learnings into generic Staff-level architecture posts with a confidentiality gate |

---

## Install

### `skills` CLI (recommended)
```bash
# Install one starter skill
npx skills add itzsrikanth/skills --skill pilot-seat

# Or install the full suite
npx skills add itzsrikanth/skills
```

### Antigravity (`~/.gemini/config/skills.json`)
Clone locally and register the `skills/` directory:
```json
{
  "entries": [
    { "path": "~/dev/itzsrikanth/skills/skills" }
  ]
}
```

### GitHub Copilot / Claude Code
Symlink individual skills into `~/.copilot/skills/` or `~/.claude/skills/`:
```bash
ln -s /path/to/skills/skills/pilot-seat ~/.copilot/skills/pilot-seat
```
