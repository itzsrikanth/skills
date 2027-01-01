# Sources & Attribution

This file tracks the research papers, upstream open-source skills, and external engineering articles that informed skills in this repository—keeping individual `SKILL.md` files concise (<80 lines) while crediting original authors properly.

## Foundational Research Papers

| Year | Authors / Org | Title & Link | Informed |
| :--- | :--- | :--- | :--- |
| 1985 | Peter Naur | *Programming as Theory Building* (*Microprocessing and Microprogramming*, 15(5)) | `repo-kickoff`, `map-before-touch`, `SDLC.md` |
| 2025 | Lee et al. (Microsoft Research & CMU, CHI 2025) | [*The Impact of Generative AI on Critical Thinking*](https://doi.org/10.1145/3706598.3713778) | `own-the-design`, `verdict-first-review`, `README.md` |
| 2025 | Laban et al. (Microsoft / Salesforce Research) | [*LLMs Get Lost in Multi-Turn Conversation*](https://arxiv.org/abs/2505.06120) | Fresh sibling-session handoffs across stage skills |
| 2025 | Chroma Research | [*Context Rot*](https://research.trychroma.com/context-rot) | Short stage handoff artifacts over long transcripts |
| 2025 | Anthropic Engineering | [*Effective Context Engineering for AI Agents* & *Effective Harnesses for Long-Running Agents*](https://www.anthropic.com/engineering) | Workspace artifact handoffs (`ADR`, `incident-log.md`, `handoff`) |
| 2026 | Shen & Tamkin (Anthropic) | [*How AI Impacts Skill Formation*](https://arxiv.org/abs/2601.20245) | `pilot-seat`, `map-before-touch`, `interview-grill`, `README.md` |
| 2026 | arXiv:2603.14225 | [*"I'm Not Reading All of That": Cognitive Engagement with Agentic Coding Assistants*](https://arxiv.org/abs/2603.14225) | `spec-first-pr` (vertical slices + 3 "why"s), `verdict-first-review` |

## Upstream Open-Source Skills & Tools Reused or Referenced

| Source Repo | Specific Skills / Patterns | Used By |
| :--- | :--- | :--- |
| [obra/superpowers](https://github.com/obra/superpowers) | `systematic-debugging`, `test-driven-development`, `verification-before-completion`, `writing-skills`, `brainstorming`, `receiving-code-review` | `own-the-incident`, `spec-first-pr`, `agent-builder-pilot`, `own-the-design`, `verdict-first-review` |
| [mattpocock/skills](https://github.com/mattpocock/skills) | `diagnosing-bugs`, `tdd`, `wizard`, `research`, `grill-with-docs`, `code-review`, `codebase-design`, `domain-modeling`, `improve-codebase-architecture`, `teach`, `grill-me`, `wait-what`, `retro` | `own-the-incident`, `spec-first-pr`, `script-it-twice`, `read-once`, `own-the-design`, `verdict-first-review`, `map-before-touch`, `SDLC.md` |
| [anthropics/skills](https://github.com/anthropics/skills) | `skill-creator`, `discernment-nudge`, `doc-coauthoring` | `agent-builder-pilot`, `read-once`, `own-the-design` |
| [janestreet/agent_skills](https://github.com/janestreet/agent_skills) | `socratic-tutor` | `SDLC.md` (Learn, quiz & reflect) |
| [rodbv/socratic-skills](https://github.com/rodbv/socratic-skills) | `quiz-me` | `SDLC.md` (Learn, quiz & reflect) |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `interview-me`, `code-review-and-quality` | `SDLC.md`, `verdict-first-review`, `spec-first-pr` |
| [Aider](https://aider.chat/docs/usage/watch.html) | Inline AI code-comment markers (`AI?` / `AI!`) | Inspired agreed comment-only markers (`TOCHECK:`, `FIXME:`, `TODO:`, `DESIGN:`, `DELETE?:`) in `map-before-touch` |

## Original Skills (Author-Created Baseline)

The following skills were authored directly in this repository (building on the research and upstream links above where noted):

- `agent-builder-pilot`, `ai-retro`, `evidence-not-story`, `interview-grill`, `map-before-touch`, `own-the-design`, `own-the-incident`, `pilot-seat`, `public-distill`, `query-not-answer`, `read-once`, `repo-kickoff`, `script-it-twice`, `spec-first-pr`, `verdict-first-review`

## Automated Feed Additions

*New insights and adaptations proposed by curation runs are appended below (one row per source—every entry reflects an actual edit to a skill or doc).*

| Date | Source (Author / Org — Title & Link) | Skill / File Updated | Concrete Idea Adapted |
| :--- | :--- | :--- | :--- |
| 2026-12-29 | Buçinca, Malaya & Gajos (Harvard, CSCW 2021) — [To Trust or to Think: Cognitive Forcing Functions Can Reduce Overreliance on AI](https://arxiv.org/abs/2102.09692) | `README.md`, `SDLC.md` | Grounded human-first commit gates (`own-the-design`, `verdict-first-review`, `own-the-incident`) in cognitive forcing function evidence |
| 2026-12-29 | Barke, James & Polikarpova (OOPSLA 2023) — [Grounded Copilot: How Programmers Interact with Code-Generating Models](https://arxiv.org/abs/2206.15000) | `pilot-seat`, `README.md`, `SDLC.md` | Restricted `Delegate` to known-outcome acceleration; require `Co-think`/`Own` when exploring unfamiliar domains |
| 2026-12-29 | Sreecharan Sankaranarayanan (L@S 2026) — [Mitigating "Epistemic Debt" using Metacognitive Scripts](https://arxiv.org/abs/2602.20206) | `pilot-seat`, `README.md`, `SDLC.md` | Upgraded closing ownership check to causal questions (how a branch/invariant causes or prevents failure) rather than summary recall |
| 2026-12-29 | Margaret-Anne Storey (2026) — [From Technical Debt to Cognitive and Intent Debt](https://arxiv.org/abs/2603.22106) & Tavantzis, Storey et al. (2026) — [Cognitive Debt in the GenAI Era](https://arxiv.org/abs/2610.37888) | `own-the-design`, `spec-first-pr`, `README.md`, `SDLC.md` | Added explicit non-negotiable invariants/constraints to ADRs and PR descriptions so intent survives merge for future humans and agents |
| 2026-12-29 | Chou, Lee, Choudhuri & Ma (2026) — [Vibe-GUIDE: A Graph-based User Interface in IDEs for Oversight in Vibe Coding](https://arxiv.org/abs/2609.23859) | `map-before-touch`, `README.md`, `SDLC.md` | Required a persistent compact module/flow graph saved in the handoff artifact so structure survives across turns |
| 2026-12-29 | White et al. (ICSE 2027) — [Feeling Easier, Working Harder](https://arxiv.org/abs/2611.12019) & Oertel et al. (2026) — [The Comprehension Gap](https://arxiv.org/abs/2611.24216) | `map-before-touch`, `README.md`, `SDLC.md` | Required code-cited explain-back (pointing to a real symbol/`file:line`) to counter skimming AI summaries instead of code |
| 2026-12-29 | Yang et al. (2026) — [Did Your Agent Tell You? Evaluating Deviation Disclosure (FIDA-Bench)](https://arxiv.org/abs/2612.21511) | `pilot-seat`, `spec-first-pr`, `verdict-first-review`, `README.md`, `SDLC.md` | Added mandatory Deviation Disclosure (skipped/partial work, unrequested edits, open-point choices) before claiming done and during PR review |
| 2026-12-29 | Gustavo Pinto (2026) — [Do AI-Generated Tests Verify Anything?](https://arxiv.org/abs/2612.22284) & Addy Osmani — [code-review-and-quality](https://github.com/addyosmani/agent-skills/blob/main/skills/code-review-and-quality/SKILL.md) | `spec-first-pr`, `verdict-first-review`, `pilot-seat`, `README.md`, `SDLC.md` | Banned silent test deletion/skipping/weakening, rejected presence-only assertions, added live 1-fault mutation spot-check & caller-verified review findings |
| 2026-12-29 | Birgitta Böckeler / Thoughtworks (martinfowler.com, 2026) — [Harness Engineering for Coding Agent Users](https://martinfowler.com/articles/harness-engineering.html) | `script-it-twice`, `README.md` | Added Harness Steering rule: promote repeated agent defects (2+ times) into deterministic linters, structural tests, or hooks instead of more prose rules |
| 2026-12-29 | Simon Willison (2026) — [Agentic Engineering Patterns: Linear Walkthroughs & Interactive Explanations](https://simonwillison.net/guides/agentic-engineering-patterns/linear-walkthroughs/) | `map-before-touch` | Required command-extracted verbatim code excerpts (`sed`/`rg`/`nl`) in maps and offered linear walkthroughs / interactive steppers for foggy algorithms |
| 2026-12-31 | arXiv:2612.41683 (Dec 2026) — [Intent Debt Paid, Cognitive Debt Remains: An Empirical Study of Developer Understanding and Intent Traceability in Pre-Coding Review for LLM](https://arxiv.org/abs/2612.41683) | `README.md`, `SDLC.md` | Incorporated empirical findings showing intent debt repayment does not automatically resolve cognitive debt unless paired with explicit test and constraint verification |

