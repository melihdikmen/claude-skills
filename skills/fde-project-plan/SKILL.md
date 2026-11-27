---
name: "fde-project-plan"
description: "Use when starting a new customer or company AI project: asks questions first to clarify the real need, then writes a PROCESS.md plan following an FDE checklist."
---

# FDE project plan

This skill is for starting a new AI project the way a Forward Deployed Engineer would, before any code is written. The goal: understand the customer's real need, set a measurable success criterion, and turn the project into a safe plan that can be handed over.

## Working rules

- Do not write code. Ask questions first, then write the plan. No phase is coded until the plan is approved.
- Do not suggest complex tools when a simple solution is enough. Agents, sub-agents, LangGraph, RAG, MCP or AgentCore only when there is a reason and a measurable benefit.
- Do not assume what you don't know; write it down as an open question.
- Business rules live in code, not in the prompt.
- A human is always accountable.

## Step 1: Gather inputs

Ask the user for the following (ask about anything missing):
- Customer / industry
- The problem (in the customer's own words)
- Users and the current workflow (on-site observation notes if possible)
- Constraints: budget, timeline, on-prem / cloud, GDPR/KVKK and other regulations, models and providers that may be used
- Existing systems: databases, APIs, ERP/CRM, identity system

## Step 2: Ask at most 10 questions

Clarify everything that is unclear. In order of priority:
1. How will success be measured? (business metric + technical metric)
2. How is it done today without AI? (baseline)
3. What does a wrong decision cost? Which error is more expensive?
4. Which actions are irreversible? Is there money, messaging or data deletion involved?
5. Which data will be accessed, read or write, and how are permissions handled?
6. Who will operate the system after handover?

## Step 3: Write PROCESS.md

Use the headings below. Under each heading, write the decision together with its reasoning; mark unknowns as "Open question".

### 1. Problem and success criteria
- Problem statement, users, current workflow
- Business metric and technical metric; how they will be measured at handover

### 2. Use cases and prioritization
- List of use cases; RICE (Reach, Impact, Confidence, Effort) for each
- The use case chosen for the first phase and why (automation first, then acceleration, differentiation last)

### 3. Baseline
- The result achieved without AI, or with the simplest possible solution
- If the model can't beat it, it doesn't count as working

### 4. Architecture
- Workflow or agent? If an agent is needed, why
- Business rules in code (a `rules` module / tools)
- Sub-agents only for context separation, a cheaper model, parallelism or a permission boundary, and with a measurable benefit
- A simple diagram: components and the calls between them

### 5. Data and context layer
- Sources, system of record, owner, freshness (provenance)
- Data quality risks and their budget
- Is RAG needed? If so, chunking strategy and retrieval evals (recall@k, MRR)
- Four places: gateway (security rules), context layer (business data), memory (agent notes), database (system of record)
- Memory: start with a single type (semantic / preference / summary / episodic)

### 6. Model selection
- Quality / cost / latency comparison (Pareto); shortlist from benchmarks, decision from your own test set
- If privacy requires it: a local model and a memory estimate (GB ≈ billions of parameters × bits ÷ 8 + context)
- Reasoning level is chosen by testing

### 7. Evaluation plan
- Labeled test set: who labels it, minimum number of examples, dev / held-out split
- Metrics: per-class precision/recall, error cost matrix, Cohen's kappa, comparison with the baseline
- If LLM-as-judge is needed: a rubric and an agreement check against humans
- Noise: every experiment is repeated several times; a difference smaller than the noise is not an improvement

### 8. Autonomy and human in the loop
- For each action: automatic / approval above a threshold / forbidden
- Decision criteria: risk, impact, verifiability, reversibility, security, privacy
- The human step: what the person sees, what they can do, what is recorded; measures against decision fatigue
- Audit trail, review screens, a planned delay if needed

### 9. Security
- Lethal trifecta check: are private data + untrusted content + external communication in the same agent? If so, how is it broken
- APIs that move money or have broad scope
- Prompt injection: model-level controls + gateway policy + application limits (none is enough on its own)
- Guardrails: PII and secret checks, golden data tests, false-alarm tracking
- Authentication (who) and authorization (what they can do); secrets in a vault
- Gateways: API, MCP, model gateway; policies in log-only mode first, then enforced

### 10. Reliability
- Retry and rate-limit (429) handling, `max_concurrency`
- Resuming after a crash: checkpoints stored outside the process, resume by thread ID
- Idempotency: never perform the same action twice; side effects in a separate step
- Long-running jobs: respond immediately, continue in the background, status endpoint

### 11. Observability
- Traces, logs, cost, latency and quality tracking (Langfuse / LangSmith / the platform's own tool)
- Usage and adoption metrics in production

### 12. Deployment
- Where it runs: own infrastructure, a managed runtime (e.g. AWS Bedrock AgentCore) or a provider platform
- If AgentCore is used: mapping to Runtime, Gateway, Policy (Cedar), Identity, Memory
- Configuration, secrets, who may call it, limits
- At the customer: an IAM user with only the required permissions; MFA on root, a budget alarm, shutting resources down when done
- Rollback and versioning

### 13. Responsible AI and privacy
- The six pillars: safety, fairness/bias, security, privacy, transparency, accountability; an owner for each
- Only the personal data the task needs is sent to a provider; providers are reviewed like any other vendor
- Who is accountable

### 14. Governance, handover and adoption
- Stakeholders: sponsor, steering group, working group; an approval gate at the end of each phase
- Handover: knowledge transfer, measurement, ownership, escalation path; the customer must be able to run the system without you
- Adoption: training, champions, proof of accuracy
- Plan B and plan C

### 15. Phases
- Each phase: tasks, a "done" criterion, an owner
- A commit at the end of every phase; the plan and status are kept in the repo (PLAN.md)
- Working routine: plan first, code after approval; lint + tests after every change; AI-written code is reviewed like a PR; recurring mistakes are added as rules to AGENTS.md

### 16. Open questions and risks
- Unanswered questions, their owners and due dates

## Step 4: Summarize

After writing PROCESS.md, give the user a summary of at most 5 bullets: the chosen use case, the architecture decision (workflow / agent), the biggest risk, open questions, and the "done" criterion for the first phase. Do not move on to Phase 1 without approval.
