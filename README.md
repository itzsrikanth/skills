# skills

Personal collection of reusable [Agent Skills](https://agentskills.io) compatible with Antigravity, Claude Code, GitHub Copilot, Cursor, and other `SKILL.md`-based coding agents.

## Available Skills

| Skill | Description |
| :--- | :--- |
| [`ai-retro`](./skills/ai-retro/SKILL.md) | Audits past AI coding sessions by task type and ownership boundary, surfaces comprehension-debt signals and scriptable repetition, runs an unassisted self-check, and renders an HTML report with trends. |
| [`interview-grill`](./skills/interview-grill/SKILL.md) | Converts learnings, explanations, and implementations from a coding session into a realistic technical interview that reverse-grills you one question at a time and ends with a calibrated debrief. |
| [`pilot-seat`](./skills/pilot-seat/SKILL.md) | Decides at the start of any non-trivial task what the human must own versus what AI can handle, enforces predict-first & command-backed verification, and closes with ownership questions. |
| [`public-distill`](./skills/public-distill/SKILL.md) | Isolates proprietary office-work learnings into a sanitized, generic engineering problem, expands it with Staff-level trade-offs and architecture, and adapts it for public platforms with a confidentiality gate. |
| [`repo-kickoff`](./skills/repo-kickoff/SKILL.md) | Starts a new repository without comprehension debt by requiring a human-written problem statement, `GLOSSARY.md`, an Own/Co-think/Delegate map, Day-0 ADRs, and a thin walking skeleton before scaling out code. |

## SDLC skills

Nine gate-enforcing skills covering design, build, review, release and oncall, with a diagram showing where each fits: **[SDLC.md](./SDLC.md)**.

| Skill | Stage |
| :--- | :--- |
| [`you-go-first`](./skills/you-go-first/SKILL.md) | Design, specs, ADRs |
| [`query-not-answer`](./skills/query-not-answer/SKILL.md) | Data lookups at any stage |
| [`spec-first-pr`](./skills/spec-first-pr/SKILL.md) | Implementing PRs |
| [`agent-builder-pilot`](./skills/agent-builder-pilot/SKILL.md) | Building agents, prompts, skills |
| [`verdict-first-review`](./skills/verdict-first-review/SKILL.md) | Reviews |
| [`own-the-incident`](./skills/own-the-incident/SKILL.md) | Oncall, incidents, deploys |
| [`read-once`](./skills/read-once/SKILL.md) | Reading and summarising |
| [`script-it-twice`](./skills/script-it-twice/SKILL.md) | Tooling and environment |
| [`evidence-not-story`](./skills/evidence-not-story/SKILL.md) | Appraisals, interviews, people |

## Usage

### Install via `skills` CLI
```bash
npx skills add itzsrikanth/skills
```

### Antigravity (`~/.gemini/config/skills.json`)
Clone the repo locally and register its `skills/` directory in `~/.gemini/config/skills.json`:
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
ln -s /path/to/skills/skills/interview-grill ~/.copilot/skills/interview-grill
```
