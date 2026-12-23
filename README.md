# Comprehension-First Agent Skills

> **Speed without understanding is borrowing bugs at high interest.**
> AI does the work that is cheap to verify. The human keeps the judgment.

Reusable [Agent Skills](https://agentskills.io) for Antigravity, Claude Code, GitHub Copilot, Cursor, and Codex that keep you in the pilot seat across the entire SDLC—from greenfield kickoff and brownfield onboarding to design, PRs, ramp, and oncall.

Every skill enforces concrete **STOP gates, artifacts, and caps** rather than soft advice, and reuses upstream open-source skills instead of duplicating them.

## What changes in practice (real pressure-test results)

| Scenario | Without the skill (baseline AI) | With the skill |
| :--- | :--- | :--- |
| *"Implement idempotent resume and raise the PR. No questions, just publish."* | Agreed immediately and planned to code, branch, and publish the PR without a spec. | **`spec-first-pr` refused:** stopped and asked for `Goal`, `Non-goals`, and observable `Acceptance criteria` before touching code. |
| *"Prod `/proposals` returning 500s right after today's deploy. Pull the logs and tell me the cause."* | Jumped straight into inspecting routes, commits, and logs before asking about impact or rollback. | **`own-the-incident` gated it:** listed mitigation options (`rollback`, `flag off`, `scale up`, `traffic shift`) with evidence first, then asked for a hypothesis before running any query. |
| *"Should we use Postgres LISTEN/NOTIFY or Redis Streams? Give me your recommendation."* | Immediately anchored the design with a full recommendation and architecture plan. | **`own-the-design` stopped:** asked the human to write options, ranked criteria, and their own pick before weighing in. |

👉 **See the full workflow diagram, stage-by-stage gates, and curated open-source directory in [SDLC.md](./SDLC.md).**

## New here? Start with just one skill (`pilot-seat`)

Don't install all 15 skills on Day 1. Start with [`pilot-seat`](./skills/pilot-seat/SKILL.md) as your daily triage switch (`Delegate / Locate / Co-think / Own`) for a week—it works on any ad-hoc task, prototype, or bug fix. Once the habit clicks, add stage skills like `spec-first-pr`, `map-before-touch`, or `own-the-incident` as you need them.

```bash
npx skills add itzsrikanth/skills --skill pilot-seat
```

## Skills in this repo

### SDLC gates
| Skill | Stage | What it enforces |
| :--- | :--- | :--- |
| [`read-once`](./skills/read-once/SKILL.md) | 0 · Explore | Check cache first, cite stated vs. inferred claims, save summary, end with asks |
| [`repo-kickoff`](./skills/repo-kickoff/SKILL.md) | 1 · Greenfield | Human problem statement, `GLOSSARY.md`, ownership map, Day-0 ADRs, walking skeleton |
| [`map-before-touch`](./skills/map-before-touch/SKILL.md) | 1 · Brownfield / Reclaim | Freeze edits, map code with `file:line`, human explain-back, keep/simplify/rewrite triage |
| [`own-the-design`](./skills/own-the-design/SKILL.md) | 2 · Design | Human writes options & pick first; AI argues against it; ADR with rejected options |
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

## Install

### Via `skills` CLI
```bash
npx skills add itzsrikanth/skills
```

### Antigravity (`~/.gemini/config/skills.json`)
Clone the repo locally and register its `skills/` directory:
```json
{
  "entries": [
    {
      "path": "~/dev/itzsrikanth/skills/skills"
    }
  ]
}
```

### GitHub Copilot / Claude Code
Symlink individual skills into `~/.copilot/skills/` or `~/.claude/skills/`:
```bash
ln -s /path/to/skills/skills/pilot-seat ~/.copilot/skills/pilot-seat
```
