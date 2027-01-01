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
| **Storey (2026)** — [*From Technical Debt to Cognitive and Intent Debt*](https://arxiv.org/abs/2603.22106) & **Tavantzis et al. (2026)** — [*Cognitive Debt in the GenAI Era*](https://arxiv.org/abs/2610.37888) | Software health spans three debts: technical (code), cognitive (shared team understanding), and intent (externalized rationale/constraints); cognitive debt hides behind working code and passing tests. | `own-the-design` (ADR invariants), `spec-first-pr`, `repo-kickoff` |
| **arXiv:2612.41683 (Dec 2026)** — [*Intent Debt Paid, Cognitive Debt Remains: An Empirical Study of Developer Understanding and Intent Traceability in Pre-Coding Review for LLM*](https://arxiv.org/abs/2612.41683) | Empirical study showing that while pre-coding review and task accounts pay off intent debt, cognitive debt (developer understanding) persists unless actively verified through test and constraint prediction. | `spec-first-pr`, `verdict-first-review` |
| **Pinto (2026)** — [*Do AI-Generated Tests Verify Anything?*](https://arxiv.org/abs/2612.22284) & **Yang et al. (2026)** — [*Did Your Agent Tell You? (FIDA-Bench)*](https://arxiv.org/abs/2612.21511) | Line coverage certifies execution, not verification (100%-covered files kill 0 mutants; up to 30% presence-only assertions), and coding agents omit 42–71% of silent deviations unless explicitly prompted. | `spec-first-pr` (mutation spot-check + deviation disclosure), `verdict-first-review`, `pilot-seat` |
| **White et al. (ICSE 2027)** — [*Feeling Easier, Working Harder*](https://arxiv.org/abs/2611.12019), **Oertel et al. (2026)** — [*The Comprehension Gap*](https://arxiv.org/abs/2611.24216) & **Chou et al. (2026)** — [*Vibe-GUIDE*](https://arxiv.org/abs/2609.23859) | AI adds +11.2% objective cognitive load while nudging readers to skim AI prose instead of code; persistent structural maps and active code reading protect fault-finding comprehension. | `map-before-touch` (structural graph + code-cited explain-back) |
| **arXiv:2603.14225 (2026)** — [*"I'm Not Reading All of That": Cognitive Engagement with Agentic Coding Assistants*](https://arxiv.org/abs/2603.14225) | Human cognitive engagement drops across agentic tasks because tools lack reflection and verification affordances, creating cognitive debt. | `spec-first-pr` (vertical slices + 3 "why"s), `verdict-first-review` |
| **Buçinca, Malaya & Gajos (CSCW 2021)** — [*To Trust or to Think*](https://arxiv.org/abs/2102.09692) & **Lee et al. (CHI 2025)** — [*The Impact of Generative AI on Critical Thinking*](https://doi.org/10.1145/3706598.3713778) | Cognitive forcing functions (human commits before seeing AI output) cut overreliance significantly more than passive explanations; higher AI confidence lowers critical thinking. | `own-the-design` (anti-anchoring), `verdict-first-review`, `own-the-incident` |
| **Barke et al. (OOPSLA 2023)** — [*Grounded Copilot*](https://arxiv.org/abs/2206.15000) & **Sankaranarayanan (L@S 2026)** — [*Mitigating Epistemic Debt*](https://arxiv.org/abs/2602.20206) | Developers alternate between *acceleration* (known path) and *exploration* (uncertain path); causal self-explanation gates prevent epistemic debt before integration. | `pilot-seat` (delegate guardrail + causal ownership questions) |
| **Laban et al. (2025)** — [*LLMs Get Lost in Multi-Turn Conversation*](https://arxiv.org/abs/2505.06120) & **Chroma Research (2025)** — [*Context Rot*](https://research.trychroma.com/context-rot) | ~39% average accuracy drop in multi-turn chats (+112% unreliability after wrong early turns) and non-uniform degradation as context noise accumulates. | Fresh sibling-session handoffs via short stage artifacts (`ADR`, `handoff`, `incident-log`) |
| **Peter Naur (1985)** — *Programming as Theory Building* (*Microprocessing & Microprogramming*, 15(5)) | Source code is a lossy snapshot; the real product is the human mental *theory* needed to evolve and debug it. | `repo-kickoff`, `map-before-touch` |

---

## Skills in this repo

### SDLC gates
| Skill | Stage | What it enforces |
| :--- | :--- | :--- |
| [`read-once`](./skills/read-once/SKILL.md) | 0 · Explore | Check cache first, cite stated vs. inferred claims, save summary, end with asks |
| [`repo-kickoff`](./skills/repo-kickoff/SKILL.md) | 1 · Greenfield | Human problem statement, `GLOSSARY.md`, ownership map, Day-0 ADRs, walking skeleton |
| [`map-before-touch`](./skills/map-before-touch/SKILL.md) | 1 · Brownfield / Reclaim | Freeze code edits, persistent structural graph + verbatim `file:line` quotes, code-cited explain-back, triage |
| [`own-the-design`](./skills/own-the-design/SKILL.md) | 2 · Design *(optional)* | Human writes options & pick first; AI argues against it; ADR with rejected options & invariants |
| [`query-not-answer`](./skills/query-not-answer/SKILL.md) | 2 / 5 / 6 · Data & Ramp | Expected range first; verbatim query + caveats; 3-fact ramp guardrails |
| [`spec-first-pr`](./skills/spec-first-pr/SKILL.md) | 3 · Build | User spec, vertical-slice cap, approved tests (no test-weakening), mutation spot-check, deviation disclosure, 3 "why"s |
| [`agent-builder-pilot`](./skills/agent-builder-pilot/SKILL.md) | 3 · AI features | Human rubric & golden cases, 20+ labelled traces before graders, ablation tests |
| [`verdict-first-review`](./skills/verdict-first-review/SKILL.md) | 4 · Review | Tests + mutation spot-check first, human verdict before AI findings, caller-verified max 5 `file:line` comments |
| [`own-the-incident`](./skills/own-the-incident/SKILL.md) | 6 · Oncall | Mitigate first, hypothesis before queries, verbatim queries, human-written RCA |
| [`script-it-twice`](./skills/script-it-twice/SKILL.md) | Any stage | Search precedent; 2nd time becomes a script (or deterministic lint/test sensor for repeated agent mistakes); dry-run gate |
| [`evidence-not-story`](./skills/evidence-not-story/SKILL.md) | Periodic | AI gathers linked evidence only; human writes narrative; private path enforced |

### Meta, learning & writing
| Skill | What it does |
| :--- | :--- |
| [`pilot-seat`](./skills/pilot-seat/SKILL.md) | Universal front door: classifies tasks (`Delegate / Locate / Co-think / Own`), enforces predict-first, deviation disclosure & causal checks |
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
