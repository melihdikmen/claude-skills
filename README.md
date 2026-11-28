# claude-skills

Skills I've written for Claude (claude.ai and Claude Code).

## Skills

| Skill | What it does |
|---|---|
| [`fde-project-plan`](skills/fde-project-plan/SKILL.md) | Starts a new AI project the way a Forward Deployed Engineer would: first asks up to 10 questions to clarify the real need, then writes a `PROCESS.md` plan that covers every topic of the AI FDE course in 22 sections: problem and metrics, RICE, baseline, LLM fundamentals, model selection and open-weight models, workflow vs agent, multi-agent (team / swarm / fleet), RAG and context layer, tools and MCP, memory, evals, observability, autonomy and HITL, durable state, self-improvement, security and gateways, deployment and AWS Bedrock AgentCore, responsible AI, delivery and handover, a development-tooling check, phases and open questions. Topics that do not apply must still be listed with the reason. |

## Usage

- **claude.ai:** Zip the skill folder and upload it under *Settings → Capabilities → Skills*.
- **Claude Code:** Copy the folder to `~/.claude/skills/` (personal) or to `.claude/skills/` inside a project.

Then trigger it by typing `/fde-project-plan` or by saying something like "I'm starting a new AI project".

## Background

`fde-project-plan` is based on the checklist I distilled from my notes on Ed Donner's *AI FDE: The Forward Deployed Engineer & Agentic AI Architect* course and from my own projects.
