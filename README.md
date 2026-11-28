# claude-skills

Skills I've written for Claude (claude.ai and Claude Code).

## Skills

| Skill | What it does |
|---|---|
| [`fde-project-plan`](skills/fde-project-plan/SKILL.md) | Starts a new AI project the way a Forward Deployed Engineer would: first asks up to 10 questions to clarify the real need, then goes through all 19 topics of the AI FDE course (problem and metrics, RICE, baseline, LLM fundamentals, model selection, workflow vs agent, multi-agent team / swarm / fleet, RAG and context layer, tools and MCP, memory, evals, observability, HITL, durable state, self-improvement, security, deployment and AgentCore, responsible AI, handover). Every topic gets a status (Use / Not needed + reason / Decide during development + the measurement that settles it), so nothing is skipped. It writes `docs/PLAN.md` (status table, phases with success criteria the coding agent can verify itself), one `docs/topics/<topic>.md` per topic in use, `PROCESS.md` (how the coding agent works: checks, plan-then-implement, rules) and `docs/STATUS.md`. |

## Usage

- **claude.ai:** Zip the skill folder and upload it under *Settings → Capabilities → Skills*.
- **Claude Code:** Copy the folder to `~/.claude/skills/` (personal) or to `.claude/skills/` inside a project.

Then trigger it by typing `/fde-project-plan` or by saying something like "I'm starting a new AI project".

## Background

`fde-project-plan` is based on the checklist I distilled from my notes on Ed Donner's *AI FDE: The Forward Deployed Engineer & Agentic AI Architect* course and from my own projects.
