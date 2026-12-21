# SDLC skills: AI-assisted development you still comprehend

Nine skills, one per recurring situation in the software lifecycle. They share one principle:

> **AI does the work that is cheap to verify. The human keeps the judgment.**

Each skill turns that into enforced gates (STOP points, files that must exist, caps on output), not advice. Existing open-source skills are **linked, not copied**; each skill here only adds the gates on top.

## How the skills fit together

```mermaid
flowchart LR
  subgraph K["1 · Kickoff"]
    RK["repo-kickoff"]
    RO["read-once (optional)"]
  end

  subgraph D["2 · Design"]
    YGF["you-go-first: options, ADR"]
    QD["query-not-answer: capacity, QPS"]
  end

  subgraph B["3 · Build"]
    SFP["spec-first-pr: spec + tests first"]
    ABP["agent-builder-pilot (optional): AI features"]
  end

  subgraph R["4 · Review"]
    VFR["verdict-first-review: own PR + peers' PRs"]
  end

  subgraph L["5 · Release and ramp"]
    QR["query-not-answer: ramp metrics"]
  end

  subgraph O["6 · Operate / oncall"]
    OI["own-the-incident"]
    QO["query-not-answer: logs, KQL"]
  end

  subgraph X["Any stage"]
    STT["script-it-twice"]
  end

  subgraph P["Periodic"]
    ENS["evidence-not-story: appraisal"]
    AR["ai-retro (optional)"]
  end

  RK --> YGF
  RK -.-> RO
  RO -.-> YGF
  YGF <--> QD
  YGF --> SFP
  YGF -.->|"AI feature"| ABP
  ABP -.-> SFP
  SFP --> VFR
  VFR -->|"changes requested"| SFP
  VFR -->|"merged"| QR
  QR -->|"regression"| OI
  OI <--> QO
  OI -->|"permanent fix"| SFP
  OI -->|"follow-up ADR"| YGF
  SFP & OI & QO -->|"repeated 2nd time"| STT
  YGF & SFP & OI -->|"evidence"| ENS
  ENS -.-> AR
  AR -.->|"new scripts"| STT

  classDef opt stroke-dasharray:5 5,color:#888
  class RO,ABP,AR opt
```

## Which skills run at each stage

Blue = skills in this repo. Grey dashed = upstream skills they reuse.

```mermaid
flowchart TB
  subgraph S1["1 · Discover / kickoff"]
    direction TB
    C1["repo-kickoff<br/>read-once"]
    O1["research · teach<br/>discernment-nudge"]
  end
  subgraph S2["2 · Design"]
    direction TB
    C2["you-go-first<br/>query-not-answer"]
    O2["brainstorming · grill-with-docs<br/>doc-coauthoring"]
  end
  subgraph S3["3 · Build"]
    direction TB
    C3["spec-first-pr<br/>agent-builder-pilot"]
    O3["test-driven-development · tdd<br/>verification-before-completion<br/>writing-skills · skill-creator"]
  end
  subgraph S4["4 · Review"]
    direction TB
    C4["verdict-first-review"]
    O4["srivenka-review · code-review<br/>receiving-code-review · grill-me"]
  end
  subgraph S5["5 · Release / ramp"]
    direction TB
    C5["query-not-answer"]
    O5["verification-before-completion"]
  end
  subgraph S6["6 · Operate / oncall"]
    direction TB
    C6["own-the-incident<br/>query-not-answer"]
    O6["systematic-debugging<br/>diagnosing-bugs"]
  end

  S1 --> S2 --> S3 --> S4 --> S5 --> S6
  S4 -->|"changes requested"| S3
  S6 -->|"permanent fix"| S3
  S6 -->|"follow-up ADR"| S2

  subgraph X["Any stage"]
    direction LR
    CX["script-it-twice"]
    OX["wizard · teach · grill-me · wait-what"]
  end
  subgraph P["Every few weeks / months"]
    direction LR
    CP["ai-retro<br/>evidence-not-story"]
    OP["retro"]
  end

  S6 -.-> P
  P -.->|"habits, scripts"| X
  X -.-> S1

  classDef custom fill:#eef2ff,stroke:#4f46e5,color:#1e1b4b
  classDef oss fill:#f5f5f4,stroke:#a8a29e,stroke-dasharray:4 3,color:#44403c
  class C1,C2,C3,C4,C5,C6,CX,CP custom
  class O1,O2,O3,O4,O5,O6,OX,OP oss
```

## Stage by stage: what to say, what to expect

| Stage | You say | Skill | What you must do (gate) | You get |
| :--- | :--- | :--- | :--- | :--- |
| 1 Kickoff | "New repo for X" / "read this ticket" | [`repo-kickoff`](./skills/repo-kickoff/SKILL.md), [`read-once`](./skills/read-once/SKILL.md) | Write the problem statement; AI checks its cache before re-reading | Glossary, ownership map; cited, saved summary ending in your decisions |
| 2 Design | "Should we use A or B?" | [`you-go-first`](./skills/you-go-first/SKILL.md) | Write options, criteria and your pick first | Counter-arguments, assumptions list, ADR with rejected options |
| 2/5/6 Data | "How many / what's the QPS?" | [`query-not-answer`](./skills/query-not-answer/SKILL.md) | State the expected range first | Query + result + caveats; reusable saved query |
| 3 Build | "Implement X and open a PR" | [`spec-first-pr`](./skills/spec-first-pr/SKILL.md) | Write goal, non-goals, criteria; approve tests; answer 3 "why"s | Tested change, predicted-vs-actual file diff, PR with your "why" |
| 3 AI features | "Make the agent better" | [`agent-builder-pilot`](./skills/agent-builder-pilot/SKILL.md) | Write rubric and golden cases; label 20+ traces | Changes tied to failing cases; ablation results |
| 4 Review | "Review this PR" | [`verdict-first-review`](./skills/verdict-first-review/SKILL.md) | Commit to a verdict and top concern first | Your verdict + at most 5 `file:line` comments |
| 6 Oncall | "Alert firing / deploy broke" | [`own-the-incident`](./skills/own-the-incident/SKILL.md) | Authorize mitigation; give hypothesis; write the RCA | Mitigation options with evidence; verbatim queries; incident log |
| Any | "Set up / clean up X" (again) | [`script-it-twice`](./skills/script-it-twice/SKILL.md) | Approve the dry-run listing | A saved, documented script |
| Periodic | "Prep my appraisal" | [`evidence-not-story`](./skills/evidence-not-story/SKILL.md) | Write the narrative yourself | Evidence table with links; claim check; "needs a number" gaps |

### A feature, end to end

1. **Kickoff:** `read-once` on the ticket, so it is read once, with asks listed at the end.
2. **Design:** you write options and a pick; `you-go-first` attacks it; `query-not-answer` supplies the QPS; ADR is saved.
3. **Build:** you write the spec; tests are approved before code; `spec-first-pr` quizzes you before the PR.
4. **Review:** `verdict-first-review` on your own PR (or a peer's) before merge.
5. **Ramp:** `query-not-answer` on ramp metrics, against the range you predicted.
6. **Oncall:** a regression pages you; `own-the-incident` mitigates first, then makes you commit to a hypothesis before any query. The permanent fix loops back to step 3.
7. **Anywhere:** the second time you run the same setup or query, `script-it-twice` makes it a script.

## Learning is already covered

Use these upstream skills when you want to understand something rather than ship it; no new skill needed:

| Need | Skill |
| :--- | :--- |
| Be taught a topic | [teach](https://github.com/mattpocock/skills/tree/main/skills/productivity/teach) |
| Stress-test a plan | [grill-me](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) |
| An explanation didn't land | [wait-what](https://github.com/mattpocock/skills/tree/main/skills/productivity/wait-what) |
| Turn a learning session into interview questions | [`interview-grill`](./skills/interview-grill/SKILL.md) (this repo) |
| Decide delegate vs own at task start | [`pilot-seat`](./skills/pilot-seat/SKILL.md) (this repo) |
| Review a single session / many sources | mattpocock [retro](https://github.com/mattpocock/skills/tree/main/skills/engineering/retro), [research](https://github.com/mattpocock/skills/tree/main/skills/engineering/research) |
| Periodic review of all sessions | [`ai-retro`](./skills/ai-retro/SKILL.md) (this repo) |

## Open-source skills worth using (by stage)

The skills in this repo are thin human-in-the-loop gates built to sit *on top of* a much richer open-source ecosystem. Even if you don't use our gates, these upstream skills are worth installing directly:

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

### Build, test & ship
| Skill | Repo | What it's great for |
| :--- | :--- | :--- |
| [writing-plans](https://github.com/obra/superpowers/tree/main/skills/writing-plans) / [executing-plans](https://github.com/obra/superpowers/tree/main/skills/executing-plans) | obra/superpowers | Breaking a design into checkable implementation steps |
| [test-driven-development](https://github.com/obra/superpowers/tree/main/skills/test-driven-development) | obra/superpowers | Strict red-green-refactor TDD loop |
| [tdd](https://github.com/mattpocock/skills/tree/main/skills/engineering/tdd) | mattpocock/skills | Behavior-first TDD focused on contracts over implementation |
| [verification-before-completion](https://github.com/obra/superpowers/tree/main/skills/verification-before-completion) | obra/superpowers | Refusing to claim "done" without fresh command output |
| [webapp-testing](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) | anthropics/skills | Verifying web apps with real browser runs |
| [using-git-worktrees](https://github.com/obra/superpowers/tree/main/skills/using-git-worktrees) / [finishing-a-development-branch](https://github.com/obra/superpowers/tree/main/skills/finishing-a-development-branch) | obra/superpowers | Isolated branches and clean merge/PR wrap-up |
| [writing-skills](https://github.com/obra/superpowers/tree/main/skills/writing-skills) | obra/superpowers | TDD and pressure-testing for authoring agent skills |
| [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) | anthropics/skills | Packaging, evaluating, and iterating on skills |

### Review, debug & operate
| Skill | Repo | What it's great for |
| :--- | :--- | :--- |
| [code-review](https://github.com/mattpocock/skills/tree/main/skills/engineering/code-review) | mattpocock/skills | Structured PR review |
| [requesting-code-review](https://github.com/obra/superpowers/tree/main/skills/requesting-code-review) / [receiving-code-review](https://github.com/obra/superpowers/tree/main/skills/receiving-code-review) | obra/superpowers | Pre-review prep and responding critically (not blindly) to review comments |
| [systematic-debugging](https://github.com/obra/superpowers/tree/main/skills/systematic-debugging) | obra/superpowers | Disciplined root-cause debugging instead of shotgun patching |
| [diagnosing-bugs](https://github.com/mattpocock/skills/tree/main/skills/engineering/diagnosing-bugs) | mattpocock/skills | Reproducing and isolating bugs before touching code |
| [wizard](https://github.com/mattpocock/skills/tree/main/skills/engineering/wizard) | mattpocock/skills | Generating interactive bash wizards for human-only setup/ops steps |

### Learn, quiz & reflect
| Skill | Repo | What it's great for |
| :--- | :--- | :--- |
| [teach](https://github.com/mattpocock/skills/tree/main/skills/productivity/teach) | mattpocock/skills | Guided teaching on an unfamiliar topic |
| [grill-me](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) | mattpocock/skills | Relentless Socratic grilling on a plan, idea, or decision |
| [wait-what](https://github.com/mattpocock/skills/tree/main/skills/productivity/wait-what) | mattpocock/skills | Pausing to unpack when an explanation didn't land |
| [socratic-tutor](https://github.com/janestreet/agent_skills) | janestreet/agent_skills | Strict Socratic tutoring with a 0–5 skill map and spaced reviews |
| [socratic-skills (`quiz-me`)](https://github.com/rodbv/socratic-skills) | rodbv/socratic-skills | Quizzing yourself on a diff, spec, or plan before committing |
| [retro](https://github.com/mattpocock/skills/tree/main/skills/engineering/retro) | mattpocock/skills | Single-session retrospective |

## Install

All skills live under `skills/<name>/SKILL.md`:

- **`skills` CLI:** `npx skills add itzsrikanth/skills`
- **Antigravity:** add `{ "path": "~/dev/itzsrikanth/skills/skills" }` to `entries` in `~/.gemini/config/skills.json`.
- **Copilot / Claude Code:** `ln -s <repo>/skills/<name> ~/.copilot/skills/<name>`
