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
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `interview-me` | `SDLC.md` (Discover, design & architecture) |
| [Aider](https://aider.chat/docs/usage/watch.html) | Inline AI code-comment markers (`AI?` / `AI!`) | Inspired agreed comment-only markers (`TOCHECK:`, `FIXME:`, `TODO:`, `DESIGN:`, `DELETE?:`) in `map-before-touch` |

## Original Skills (Author-Created Baseline)

The following skills were authored directly in this repository (building on the research and upstream links above where noted):

- `agent-builder-pilot`, `ai-retro`, `evidence-not-story`, `interview-grill`, `map-before-touch`, `own-the-design`, `own-the-incident`, `pilot-seat`, `public-distill`, `query-not-answer`, `read-once`, `repo-kickoff`, `script-it-twice`, `spec-first-pr`, `verdict-first-review`

## Automated Feed Additions

*New insights and adaptations proposed by the scheduled RSS curation automation are appended below (one row per source).*

| Date | Source (Author / Org — Title & Link) | Skill / File Updated | Concrete Idea Adapted |
| :--- | :--- | :--- | :--- |
| 2026-12-29 | Addy Osmani — [Comprehension Debt](https://addyosmani.com/blog/comprehension-debt/) | `pilot-seat` / `README.md` | Guarding against comprehension debt when delegating implementation to coding agents |
| 2026-12-29 | Storey et al. (Univ. of Victoria / Microsoft) — [A Graph-based User Interface in IDEs for Oversight in Vibe Coding](https://arxiv.org/abs/2609.23859) | `pilot-seat` | Persistent mental maps and active comprehension oversight during agentic generation |

