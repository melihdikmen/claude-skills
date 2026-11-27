# claude-skills

Skills I've written for Claude (claude.ai and Claude Code).

## Skills

| Skill | What it does |
|---|---|
| [`fde-project-plan`](skills/fde-project-plan/SKILL.md) | Starts a new AI project the way a Forward Deployed Engineer would: first asks up to 10 questions to clarify the real need, then writes a `PROCESS.md` plan following a 16-section FDE checklist (problem and metrics, RICE, baseline, architecture, context layer, model selection, evals, autonomy/HITL, security, reliability, observability, deployment/AgentCore, responsible AI, handover, phases, open questions). |

## Usage

- **claude.ai:** Zip the skill folder and upload it under *Settings → Capabilities → Skills*.
- **Claude Code:** Copy the folder to `~/.claude/skills/` (personal) or to `.claude/skills/` inside a project.

Then trigger it by typing `/fde-project-plan` or by saying something like "I'm starting a new AI project".

## Background

`fde-project-plan` is based on the checklist I distilled from my notes on Ed Donner's *AI FDE: The Forward Deployed Engineer & Agentic AI Architect* course and from my own projects.
