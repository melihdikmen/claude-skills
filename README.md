# claude-skills

Skills I've written for Claude (claude.ai and Claude Code).

## Skills

| Skill | What it does |
|---|---|
| [`fde-project-plan`](skills/fde-project-plan/SKILL.md) | Starts a new AI project the way a Forward Deployed Engineer would: first asks up to 10 questions to clarify the real need, then goes through all 20 topics of the AI FDE course (problem and metrics, RICE, baseline, LLM fundamentals, model selection, workflow vs agent, multi-agent team / swarm / fleet, RAG and context layer, tools and MCP, memory, evals, observability, HITL and send-back, durable state, self-improvement, security, deployment and AgentCore, responsible AI, user-facing copilot, handover). Every topic gets a status (Use / Not needed + reason / Decide during development + the measurement that settles it), so nothing is skipped. Delivery follows the course project, with as few files as a real project: a first release, then one change at a time. It writes `CLAUDE.md` (how the coding agent works: checks, plan-then-implement, rules, standards, stack, optional teaching mode), `docs/SPEC.md`, `docs/PLAN.md` (topic table, roadmap of later changes, phases the coding agent can verify itself) and `docs/STATUS.md` (measurements, notes from the last build). Later changes are planned when they start. |

## Usage

- **claude.ai:** Zip the skill folder and upload it under *Settings → Capabilities → Skills*.
- **Claude Code:** Copy the folder to `~/.claude/skills/` (personal) or to `.claude/skills/` inside a project.

Then trigger it by typing `/fde-project-plan` or by saying something like "I'm starting a new AI project".

## Background

`fde-project-plan` is based on the checklist I distilled from my notes on Ed Donner's *AI FDE: The Forward Deployed Engineer & Agentic AI Architect* course and from my own projects.
