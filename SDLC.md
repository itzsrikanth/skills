# Comprehension-First SDLC: AI-Assisted Development You Still Own

Gate-enforcing skills covering every recurring stage of the software lifecycle—from greenfield kickoff and brownfield onboarding to mid-flight recovery, design, build, review, ramp, and oncall. They share one principle:

> **AI does the work that is cheap to verify. The human keeps the judgment.**

Each skill turns that into enforced gates (STOP points, required artifacts, output caps), not soft advice. Upstream open-source skills are **linked, not copied**—and only comprehension-first skills are listed here (autonomy/throughput skills that multiply comprehension debt are excluded).

## How the skills fit across the SDLC

Blue = gate skills in this repo. Grey dashed = upstream comprehension-first OSS skills they pair with.

```mermaid
flowchart TB
  subgraph S0["0 · Explore / research"]
    direction TB
    C0["read-once (optional): cited summaries"]
    O0["research · discernment-nudge<br/>brainstorming · interview-me"]
  end

  subgraph S1["1 · Entry point (choose your starting state)"]
    direction LR
    subgraph G["Greenfield (new repo)"]
      direction TB
      C1G["repo-kickoff"]
      O1G["domain-modeling"]
    end
    subgraph B["Brownfield (existing code)"]
      direction TB
      C1B["map-before-touch<br/>(Brownfield mode)"]
      O1B["codebase-design<br/>improve-codebase-architecture"]
    end
    subgraph R["Mid-flight wake-up (AI wrote too much)"]
      direction TB
      C1R["map-before-touch<br/>(Reclaim mode) · interview-grill"]
      O1R["quiz-me · wait-what"]
    end
  end

  subgraph S2["2 · Design (optional — skip if settled)"]
    direction TB
    C2["own-the-design: options, ADR<br/>query-not-answer: capacity, budgets"]
    O2["grill-with-docs · doc-coauthoring"]
  end
  subgraph S3["3 · Build"]
    direction TB
    C3["spec-first-pr: spec, vertical slices, tests first<br/>agent-builder-pilot (optional, AI features)"]
    O3["test-driven-development · tdd<br/>verification-before-completion<br/>writing-skills · skill-creator"]
  end
  subgraph S4["4 · Review"]
    direction TB
    C4["verdict-first-review: own + peers' PRs"]
    O4["code-review · receiving-code-review<br/>grill-me"]
  end
  subgraph S5["5 · Release / ramp"]
    direction TB
    C5["query-not-answer: ramp metrics & guardrails"]
    O5["verification-before-completion"]
  end
  subgraph S6["6 · Operate / oncall"]
    direction TB
    C6["own-the-incident<br/>query-not-answer: logs, KQL"]
    O6["systematic-debugging · diagnosing-bugs"]
  end

  S0 --> S1
  G -.->|"open design"| S2
  G -->|"settled design"| S3
  B -.->|"open design"| S2
  B -->|"settled design"| S3
  R -.->|"rewrite with tests"| S3
  R -.->|"rethink design"| S2
  S2 --> S3 --> S4
  S4 -->|"changes requested"| S3
  S4 -->|"merged"| S5
  S5 -->|"regression / trigger hit"| S6
  S6 -->|"permanent fix"| S3
  S6 -->|"follow-up ADR"| S2

  subgraph X["Any stage"]
    direction LR
    CX["pilot-seat (triage)<br/>script-it-twice"]
    OX["wizard · teach · grill-me · wait-what"]
  end
  subgraph P["Periodic (reflect, review & share)"]
    direction LR
    CP["evidence-not-story: appraisal<br/>ai-retro · public-distill (optional)"]
    OP["retro"]
  end

  S3 & S6 -.->|"repeated 2nd time"| X
  S2 & S3 & S6 -.->|"evidence"| P
  P -.->|"habits, scripts"| X

  classDef custom fill:#eef2ff,stroke:#4f46e5,color:#1e1b4b
  classDef oss fill:#f5f5f4,stroke:#a8a29e,stroke-dasharray:4 3,color:#44403c
  class C0,C1G,C1B,C1R,C2,C3,C4,C5,C6,CX,CP custom
  class O0,O1G,O1B,O1R,O2,O3,O4,O5,O6,OX,OP oss
```

## Stage by stage: what to say, what to expect

*Artifact & session handoff rule:* AI drafts the factual scaffold (template, timeline, links, file list) so you never start from a blank page; you write/approve only the judgment parts. After you approve a stage's artifact, the skill asks whether to **start a fresh sibling session** for the next stage—spawning it directly where supported (Antigravity, Copilot Desktop), or printing a copy-paste starter prompt (`/<next-skill>` + artifact path) elsewhere.

| Stage | You say | Skill | What you must do (gate) | Handoff artifact |
| :--- | :--- | :--- | :--- | :--- |
| 0 Explore | "Read this ticket / doc" | [`read-once`](./skills/read-once/SKILL.md) | AI checks its cache before re-reading | `notes/read-once/<slug>.md` (cited summary + 1–3 asks) |
| 1 Greenfield | "New repo for X" | [`repo-kickoff`](./skills/repo-kickoff/SKILL.md) | Write the problem statement & ownership map | `GLOSSARY.md`, Day-0 ADRs, thin walking skeleton |
| 1 Brownfield / Reclaim | "Touch module X" / "AI wrote this, help me own it" | [`map-before-touch`](./skills/map-before-touch/SKILL.md) | Freeze code edits (comment markers ok); explain invariants back | 4-line handoff (`seam`, `invariants`, `markers`, `next stage`) |
| 2 Design *(optional)* | "Should we use A or B?" | [`own-the-design`](./skills/own-the-design/SKILL.md) | Write options, criteria and your pick first *(skip if settled)* | 1-page ADR with decision + rejected options |
| 2/5/6 Data & Ramp | "What's the QPS / bundle budget?" / "Ramp to 10%?" | [`query-not-answer`](./skills/query-not-answer/SKILL.md) | State expected range; set success metric, rollback trigger & wait time | Saved query in `queries/` + result + caveats |
| 3 Build | "Implement X and open a PR" | [`spec-first-pr`](./skills/spec-first-pr/SKILL.md) | Write goal/non-goals/criteria; cap blast radius; approve tests; 3 "why"s | Vertical-slice diff, test output, PR with your "why" |
| 3 AI features | "Make the agent better" | [`agent-builder-pilot`](./skills/agent-builder-pilot/SKILL.md) | Write rubric and golden cases; label 20+ traces | `evals/` (`rubric.md`, `golden.jsonl`, `failures.md`, ablation) |
| 4 Review | "Review this PR" | [`verdict-first-review`](./skills/verdict-first-review/SKILL.md) | Commit to a verdict and top concern first | Your verdict + at most 5 `file:line` comments |
| 6 Oncall | "Alert firing / deploy broke" | [`own-the-incident`](./skills/own-the-incident/SKILL.md) | Authorize mitigation; give hypothesis; write the RCA | `incident-log.md` + human RCA + alert/test to add |
| Any | "Should I delegate?" / "Clean up X again" | [`pilot-seat`](./skills/pilot-seat/SKILL.md), [`script-it-twice`](./skills/script-it-twice/SKILL.md) | Classify task; approve dry-run listing | Ownership mode; saved, documented script |
| Periodic | "Prep appraisal / retro / write post" | [`evidence-not-story`](./skills/evidence-not-story/SKILL.md), [`ai-retro`](./skills/ai-retro/SKILL.md), [`public-distill`](./skills/public-distill/SKILL.md) | Write the narrative yourself; confidentiality gate | Private evidence table; retro report; sanitized post |

### A feature, end to end

1. **Explore (Stage 0):** `read-once` on the ticket/docs so each source is read once, with asks listed at the end.
2. **Entry point (Stage 1):** `repo-kickoff` for a new repo, or `map-before-touch` before editing unfamiliar code (or reclaiming mid-flight AI code).
3. **Design (Stage 2):** you write options and a pick; `own-the-design` attacks it; `query-not-answer` supplies the QPS; ADR is saved.
4. **Build (Stage 3):** you write the spec; oversized diffs split into vertical slices; tests are approved before code; `spec-first-pr` quizzes you before the PR.
5. **Review (Stage 4):** `verdict-first-review` on your own PR (or a peer's) before merge.
6. **Ramp (Stage 5):** `query-not-answer` checks ramp metrics against your predicted range, rollback trigger, and bake time.
7. **Oncall (Stage 6):** a regression pages you; `own-the-incident` mitigates first, then makes you commit to a hypothesis before any query. The permanent fix loops back to Stage 3.
8. **Anywhere:** the second time you run the same setup or query, `script-it-twice` makes it a script.

## Open-source comprehension-first skills (by stage)

The skills in this repo are thin human-in-the-loop gates built to sit *on top of* a richer open-source ecosystem. Only skills that reinforce human mental models, verification, or judgment are listed below:

### Discover, design & architecture
| Skill | Repo | What it's great for |
| :--- | :--- | :--- |
| [research](https://github.com/mattpocock/skills/tree/main/skills/engineering/research) | mattpocock/skills | Multi-source codebase and document research |
| [discernment-nudge](https://github.com/anthropics/skills/tree/main/skills/discernment-nudge) | anthropics/skills | Judging what is trustworthy vs. assumed in docs and claims |
| [domain-modeling](https://github.com/mattpocock/skills/tree/main/skills/engineering/domain-modeling) | mattpocock/skills | Building a shared glossary and domain language |
| [codebase-design](https://github.com/mattpocock/skills/tree/main/skills/engineering/codebase-design) | mattpocock/skills | Designing deep modules with clean seams |
| [improve-codebase-architecture](https://github.com/mattpocock/skills/tree/main/skills/engineering/improve-codebase-architecture) | mattpocock/skills | Finding architectural deepening opportunities in existing code |
| [brainstorming](https://github.com/obra/superpowers/tree/main/skills/brainstorming) | obra/superpowers | Exploring problem space and options before locking a design |
| [grill-with-docs](https://github.com/mattpocock/skills/tree/main/skills/engineering/grill-with-docs) | mattpocock/skills | Pressure-testing a design against your repo's real docs and code |
| [doc-coauthoring](https://github.com/anthropics/skills/tree/main/skills/doc-coauthoring) | anthropics/skills | Structured co-authoring for RFCs, specs, and design docs |
| [interview-me](https://github.com/addyosmani/agent-skills/tree/main/skills/interview-me) | addyosmani/agent-skills | Unpacking underspecified requirements one question at a time |

### Build, verify & author skills
| Skill | Repo | What it's great for |
| :--- | :--- | :--- |
| [test-driven-development](https://github.com/obra/superpowers/tree/main/skills/test-driven-development) | obra/superpowers | Strict red-green-refactor TDD loop |
| [tdd](https://github.com/mattpocock/skills/tree/main/skills/engineering/tdd) | mattpocock/skills | Behavior-first TDD focused on contracts over implementation |
| [verification-before-completion](https://github.com/obra/superpowers/tree/main/skills/verification-before-completion) | obra/superpowers | Refusing to claim "done" without fresh command output |
| [writing-skills](https://github.com/obra/superpowers/tree/main/skills/writing-skills) | obra/superpowers | TDD and pressure-testing for authoring agent skills |
| [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) | anthropics/skills | Packaging, evaluating, and iterating on skills |

### Review, debug & operate
| Skill | Repo | What it's great for |
| :--- | :--- | :--- |
| [code-review](https://github.com/mattpocock/skills/tree/main/skills/engineering/code-review) | mattpocock/skills | Structured PR review |
| [code-review-and-quality](https://github.com/addyosmani/agent-skills/tree/main/skills/code-review-and-quality) | addyosmani/agent-skills | Multi-axis review with live mutation spot-checks and caller-verified findings |
| [receiving-code-review](https://github.com/obra/superpowers/tree/main/skills/receiving-code-review) | obra/superpowers | Responding critically (not blindly) to review feedback |
| [systematic-debugging](https://github.com/obra/superpowers/tree/main/skills/systematic-debugging) | obra/superpowers | Disciplined root-cause debugging instead of shotgun patching |
| [diagnosing-bugs](https://github.com/mattpocock/skills/tree/main/skills/engineering/diagnosing-bugs) | mattpocock/skills | Reproducing and isolating bugs before touching code |
| [wizard](https://github.com/mattpocock/skills/tree/main/skills/engineering/wizard) | mattpocock/skills | Generating interactive bash wizards for human-only setup/ops steps |

### Learn, quiz & reflect

Learning is well covered by upstream skills—no new learning gate was needed here. Pair them with [`pilot-seat`](./skills/pilot-seat/SKILL.md) (delegate vs. own at task start), [`interview-grill`](./skills/interview-grill/SKILL.md) (turn a learning session into interview questions), and [`ai-retro`](./skills/ai-retro/SKILL.md) (periodic review across all sessions) from this repo.

| Skill | Repo | What it's great for |
| :--- | :--- | :--- |
| [teach](https://github.com/mattpocock/skills/tree/main/skills/productivity/teach) | mattpocock/skills | Guided teaching on an unfamiliar topic |
| [grill-me](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) | mattpocock/skills | Relentless Socratic grilling on a plan, idea, or decision |
| [wait-what](https://github.com/mattpocock/skills/tree/main/skills/productivity/wait-what) | mattpocock/skills | Pausing to unpack when an explanation didn't land |
| [socratic-tutor](https://github.com/janestreet/agent_skills) | janestreet/agent_skills | Strict Socratic tutoring with a 0–5 skill map and spaced reviews |
| [socratic-skills (`quiz-me`)](https://github.com/rodbv/socratic-skills) | rodbv/socratic-skills | Quizzing yourself on a diff, spec, or plan before committing |
| [retro](https://github.com/mattpocock/skills/tree/main/skills/engineering/retro) | mattpocock/skills | Single-session retrospective |

## Why artifacts & gates? (Research)

This workflow is grounded in peer-reviewed and lab research showing that unguided, long multi-turn AI delegation degrades both human skill formation and verification quality:

- **Shen & Tamkin (2026), [*How AI Impacts Skill Formation*](https://arxiv.org/abs/2601.20245):** Randomized experiments show full AI delegation impairs conceptual understanding, code reading, and debugging; only interaction patterns that preserve active cognitive engagement protect learning.
- **Margaret-Anne Storey (2026), [*From Technical Debt to Cognitive and Intent Debt*](https://arxiv.org/abs/2603.22106) & Tavantzis et al. (2026), [*Cognitive Debt in the GenAI Era*](https://arxiv.org/abs/2610.37888):** Introduces the Triple Debt Model (technical, cognitive, and intent debt) and synthesizes 76 practitioner reports showing cognitive debt hides behind working code and passing tests unless rationale, invariants, and review-sized slices are externalized.
- **Gustavo Pinto (2026), [*Do AI-Generated Tests Verify Anything?*](https://arxiv.org/abs/2612.22284):** Across 8 agent-assisted industrial repos, line coverage certifies execution rather than verification—files with 100% coverage killed 0 mutants and up to 30% of assertions checked only presence/non-null.
- **Yang et al. (2026), [*Did Your Agent Tell You? (FIDA-Bench)*](https://arxiv.org/abs/2612.21511):** Across 12+ agents, final messages omitted 42% of deviations on easy tasks and 71% on challenging ones; explicit deviation-disclosure instructions cut omissions by 16–36 percentage points.
- **White et al. (ICSE 2027), [*Feeling Easier, Working Harder*](https://arxiv.org/abs/2611.12019), Oertel et al. (2026), [*The Comprehension Gap*](https://arxiv.org/abs/2611.24216) & Chou et al. (2026), [*Vibe-GUIDE*](https://arxiv.org/abs/2609.23859):** AI assistance raises objective cognitive load (+11.2%) while nudging readers to read AI summaries instead of code, and slows fault-finding vs. self-written code; persistent structural representations preserve oversight across cumulative changes.
- **arXiv:2603.14225 (2026), [*"I'm Not Reading All of That": Understanding Software Engineers' Level of Cognitive Engagement with Agentic Coding Assistants*](https://arxiv.org/abs/2603.14225):** Shows human cognitive engagement declines across agentic tasks because current tools lack reflection and verification affordances, creating cognitive debt.
- **Buçinca, Malaya & Gajos (CSCW 2021), [*To Trust or to Think*](https://arxiv.org/abs/2102.09692) & Lee et al. (CHI 2025), [*The Impact of Generative AI on Critical Thinking*](https://doi.org/10.1145/3706598.3713778):** Cognitive forcing functions (making the human decide before seeing AI suggestions) reduce overreliance far more than passive explanations; higher AI confidence lowers critical thinking.
- **Barke et al. (OOPSLA 2023), [*Grounded Copilot*](https://arxiv.org/abs/2206.15000) & Sankaranarayanan (L@S 2026), [*Mitigating "Epistemic Debt"*](https://arxiv.org/abs/2602.20206):** Distinguishes *acceleration* (known path) from *exploration* (uncertain path), and shows causal self-explanation gates close the loop on cognitive outsourcing.
- **Laban et al. (2025), [*LLMs Get Lost in Multi-Turn Conversation*](https://arxiv.org/abs/2505.06120) & Chroma Research (2025), [*Context Rot*](https://research.trychroma.com/context-rot):** ~39% accuracy drop in multi-turn chats (+112% unreliability after wrong early assumptions) and non-uniform degradation as context noise accumulates.
- **Peter Naur (1985), *Programming as Theory Building* (*Microprocessing & Microprogramming*, 15(5)):** Source code is a lossy snapshot; the real product of programming is the human mental *theory* needed to evolve and debug it.

## Install

All skills live under `skills/<name>/SKILL.md`:

- **`skills` CLI:** `npx skills add itzsrikanth/skills`
- **Antigravity:** add `{ "path": "~/dev/itzsrikanth/skills/skills" }` to `entries` in `~/.gemini/config/skills.json`.
- **Copilot / Claude Code:** `ln -s <repo>/skills/<name> ~/.copilot/skills/<name>`
