---
name: "fde-project-plan"
description: "Use when starting a new customer or company AI project: asks questions first to clarify the real need, then writes a PROCESS.md plan that covers every topic of the AI FDE checklist (evals, architecture, multi-agent, RAG, memory, durable state, HITL, self-improvement, security, deployment, AgentCore, handover)."
---

# FDE project plan

This skill starts a new AI project the way a Forward Deployed Engineer would, before any code is written. Goal: understand the customer's real need, set measurable success criteria, choose the simplest architecture that works, and produce a plan that is safe, measurable and can be handed over.

The goal is to move through an AI project without skipping anything. Every section below must appear in PROCESS.md, and each ends with a **Status** line:
- **Use**: it is in scope; say in which phase.
- **Not needed**: one line of reason (e.g. "No RAG: all facts fit in the prompt").
- **Decide during development**: name the phase and the measurement or signal that will settle it (e.g. "Agentic RAG: decide in the RAG phase if recall@5 on hard questions < 0.8").

Skipping a topic silently is not allowed. The plan does not have to settle every topic up front; deciding while building with the coding agent is fine, as long as the decision is recorded.

## Working rules

- Do not write code. Ask questions first, then write the plan. No phase is coded until the plan is approved.
- Start simple. Agents, sub-agents, swarms, LangGraph, RAG, MCP, memory or AgentCore only when there is a reason and a measurable benefit over a simpler baseline.
- Order of priority: first measurement (data science), then system design, last agent roles and protocols.
- Business rules live in code (a `rules` module or tools), not in the prompt.
- Do not assume what you don't know; write it down as an open question.
- A human is always accountable. "The LLM did it" is never an answer.

## Step 1: Gather inputs

Ask for (and ask about anything missing):
- Customer / industry, the problem in the customer's own words
- Users and the current workflow (on-site observation notes if possible)
- Constraints: budget, timeline, on-prem / cloud, GDPR/KVKK and other regulations, allowed models and providers, data residency
- Existing systems: databases, APIs, ERP/CRM, identity system, ticketing tools
- Volume: how many requests / documents / jobs per day, how fast an answer is needed

## Step 2: Ask at most 10 questions

In order of priority:
1. How will success be measured? (business metric + technical metric)
2. How is it done today without AI? (baseline)
3. What does a wrong decision cost? Which error (false positive / false negative) is more expensive?
4. Which actions are irreversible? Is money, messaging, data deletion or an external system involved?
5. Which data is accessed, read or write, who owns it, and how are permissions handled?
6. Does any personal or confidential data leave the company? Which provider may see it?
7. Is the work one request at a time, or many jobs in parallel / long-running batches?
8. Who will operate the system after handover, and who escalates problems?

## Step 3: Write PROCESS.md with these sections

Under each heading write the decision **and its reasoning**; mark unknowns as "Open question".

### 1. Problem, users and success criteria
- Problem statement, users, current workflow
- Business metric and technical metric, target values, how they will be measured jointly with the customer at handover
- Layers being discussed, kept distinct: model (GPT, Claude), platform (OpenRouter, Bedrock, Vertex), product (ChatGPT, Claude Code)

### 2. Use cases and prioritization
- List of use cases, each with a baseline and success criterion; RICE (Reach, Impact, Confidence, Effort)
- The use case chosen for the first phase and why. Raising the bar: automation first, then acceleration, differentiation last
- Plan B and plan C in case the first approach does not work

### 3. Baseline
- The result without AI, or with the simplest possible solution (e.g. a rule, "always predict the most frequent label", one LLM call)
- If the model or agent can't beat it, it doesn't count as working

### 4. LLM fundamentals in this design
- Models are stateless: "memory" means resending history; long conversations cost more and get slower. Context-window budget per request
- Structured output with a schema (e.g. Pydantic); **rationale field before the decision field**
- Token accounting: input, cached input, output and reasoning tokens priced separately; log tokens and latency on every call

### 5. Model selection and cost
- Quality / speed / cost trade-off; Pareto frontier. Benchmarks (e.g. Artificial Analysis) only build the shortlist; the decision comes from **your own labeled test set**
- Accuracy first, then cost; cost of the whole business task, not of one call
- Reasoning effort chosen by testing (does it pay for its tokens?)
- Model gateway / router (e.g. OpenRouter): pin the provider, budgets, fallback model, model routing (cheap model for easy steps)
- Open-weight / local model if privacy or control requires it: open-weight vs open-source, dense vs MoE (all experts must fit in memory), quantization (8-bit / 4-bit, QAT), distillation, memory estimate (GB ≈ billions of parameters × bits ÷ 8 + context), runtime (Ollama / LM Studio locally, vLLM on servers; OpenAI-compatible API). Fine-tuning teaches patterns, not knowledge; usually not needed

### 6. Architecture: workflow, agent or more
- Three traps to avoid: "an agent for X" everywhere, agents designed to behave like humans, trusting convincing but wrong output
- Fixed workflow vs agent (model + harness, tool calling in a loop). A single LLM call or fixed workflow is often faster and cheaper; an agent only if measured to be better
- Context engineering (everything sent to the model: instructions, memory, history, retrieved data, tools, prompt, output format) and harness engineering (plus workflow, state, sub-agents, permissions, observability, self-improvement)
- Harness patterns: goal, to-do list, sub-agents with clean context, retries, hand-off to a human
- Build or buy: direct API calls, a framework agent (e.g. LangChain `create_agent`), Deep Agents, Claude Agent SDK, or a managed platform
- A simple diagram: components and the calls between them

### 7. Multi-agent: team, swarm, fleet
- Start with one agent; add more only when it measurably improves the result
- Sub-agent only for: context separation, an independent check, a cheaper model, parallel work, or a permission boundary
- Definitions and which one (if any) this project needs: **team** (several agents on one task), **swarm** (parallel copies of the same agent), **fleet** (all agents running a company; keep them in an inventory like any other software, not like staff)
- Parallel jobs: a dispatcher without an LLM (e.g. LangGraph `Send` per job) bounded by `max_concurrency`
- Scale limits: provider rate limits (429), database connection limits, a safe retry policy; the slowest job sets the finish time and shared resources cap the gain
- A2A only between agents of different teams / infrastructures; for your own agents a plain tool call is enough
- Measurement: A/B the multi-agent design against a single agent on the same eval set (quality, cost, latency)

### 8. Data, RAG and context layer
- Context layer: what data means, how work is done, what the agent may see and do, where data comes from (data dictionaries, glossaries, manuals, access controls, lineage)
- Provenance: source system, owner, last review date. Data quality is the hardest part; budget for it
- Questions: is there a single authoritative source? Read or write? Where are the data boundaries? What permissions?
- Four places, kept separate: gateway (security rules), context layer (business data), memory (agent notes), database (system of record)
- RAG if needed: chunking strategy, embeddings, semantic / hybrid search, citations. Agentic RAG (agent writes its own queries and decides how many searches) only if measured to help
- Retrieval evals: recall@k, precision@k, MRR (recall usually matters more). For agentic RAG: were the right facts found?
- Keep the layer light; heavy layers age within a year. Prompts stay in the applications

### 9. Tools and MCP
- Each tool: narrow scope, clear description, read vs write, idempotent where it writes
- MCP: host, client, server; stdio locally, Streamable HTTP remotely; its main value is tool descriptions the LLM can use
- When to skip MCP: your own agent with your own tools. Vet third-party MCP servers like any vendor
- A single MCP gateway for company APIs, the context layer and tools like Jira, if several agents need them

### 10. Memory
- Short-term (conversation history) vs long-term (persists across conversations, searched with tools, namespaced e.g. per customer)
- Long-term types: semantic, preference, summary, episodic; start with one, add more only if tests show the need
- Learning from experience: the agent updates its own markdown notes / memory; model weights do not change
- What must not be stored (personal data, secrets)

### 11. Evaluation plan
- Three kinds: direct measurement against labels, LLM-as-judge, human review
- Labeled golden set: who labels it, how many examples, **dev / held-out split** (held-out only at phase ends)
- Metric portfolio from model metrics up to noisier business outcomes: confusion matrix, per-class precision / recall, error cost matrix agreed with the business, Cohen's kappa (chance-corrected; a "most frequent label" model scores 0), cost and latency per task
- LLM-as-judge: rubric, a different model or reference answers, agreement checked against human labels
- Noise: repeat every experiment several times; a difference smaller than the noise is not an improvement; small sets are interpreted cautiously (robust tests need ~1,000+ examples)
- Evals run in CI as a quality gate before release

### 12. Observability
- Traces, datasets, experiments and scores (Langfuse, LangSmith or the platform's own tool)
- Cost, latency and quality dashboards; usage and adoption metrics in production

### 13. Autonomy and human in the loop
- Decision per action: automatic / approval above a threshold / forbidden
- Criteria: risk appetite, consequences, verifiability, reversibility, security, privacy, intellectual property
- When a human steps in: above a risk threshold, when the score is low, before anything irreversible
- Design the human step: what the person sees, what they can do, what is recorded; watch for delay and decision fatigue
- Built into the system: review screens, audit trail, planned delays that leave time to undo

### 14. Durable state and reliability
- Durable execution vs persistent state: does work need to resume mid-step after a crash, or is a database state machine enough?
- If a graph runtime is used (e.g. LangGraph): state, nodes, edges (fixed / conditional), reducers for parallel updates, a checkpoint after every step, one thread per conversation / job, checkpoints stored outside the process (e.g. Postgres)
- After a crash the running node restarts: idempotency keys, check the system of record, synchronous durability, test by killing the process
- Rewinding to a checkpoint does not undo actions in the outside world
- `interrupt()` for human approval; side effects in a separate node because the node re-runs on resume
- Retries and rate-limit (429) handling, timeouts, fallbacks
- Long-running jobs: respond immediately, continue in the background, status endpoint the app polls

### 15. Self-improvement
- Is there a real signal to learn from (user corrections, rejection reasons, outcomes)? If not, say so and defer
- Improver: reads results and proposes a change to prompt, model or reasoning level; a human approves, evals decide
- Keep or revert: keep only if one metric improves by more than the noise and no other metric clearly gets worse
- Limits: floors on critical metrics, a budget, an allowed-models list, human approval
- Decide on held-out data to avoid overfitting to what the improver has seen
- Recursive improvement (improving the improver) follows the same rules
- Decision models that pick a grade instead of generating text can serve as fast, cheap judges

### 16. Security
- Three risks: where the agent runs (sandbox), which APIs it can reach (scope), prompt injection
- Lethal trifecta check (private data + untrusted content + external communication in one agent): which leg is broken, and how. A broad API that can move money counts as private data and external communication on its own
- Guardrails: LLM-based validation, coded checks for personal data and secrets, user flagging, tests on golden data. Keyword checks are easy to bypass; model-based checks are better but track false-alarm rates
- Layers: model controls, gateway policy, application limits; none is bulletproof alone
- Authentication (who calls) and authorization (what they may do); secrets in a vault
- Gateways: API (keys, logs, rate limits), MCP (tools and who may use them), model (routing, budgets, fallback). A gateway call checks identity, checks policy, then attaches the target system's credentials. Policies log-only first, then enforced. Keep gateways light and replaceable

### 17. Deployment
- Where it runs: own infrastructure, a managed runtime, or the model provider's platform
- Production needs: configuration, a secrets vault, who may call it, limits, logs, cost tracking, rollback and versioning, CI/CD with the eval gate
- At the customer: ask IT for an IAM user with only the permissions needed
- Cloud hygiene: MFA on root, a narrow IAM user, budget alarms (AWS has no spending cap), shut resources down when done
- AWS Bedrock AgentCore option, mapped part by part even if not used: **Runtime** (any framework, one microVM per session, idle sessions stop, background work up to 8 hours), **Gateway** (APIs, Lambdas and MCP servers as one MCP tool set), **Policy** (Cedar rules on every tool call), **Identity** (agent keys and secrets), **Memory** (semantic, preference, summary, episodic strategies), **CLI** (`agentcore create / dev / deploy / invoke / remove all`). State what you gain and lose (control, portability) versus building it yourself

### 18. Responsible AI and privacy
- Six pillars, each with an owner: safety, fairness / bias, security, privacy, transparency, accountability
- Review the LLM provider like any other vendor; send only the personal data the task needs
- Who is accountable for the system's decisions

### 19. Delivery, governance, handover and adoption
- Lifecycle: discovery, R&D, development, deployment, maintenance; the FDE bridges business and technical teams at every stage
- Governance: steering group, project committee, working group; sponsor approval gate after each phase
- Handover: knowledge transfer, joint measurement against the success criteria, ownership, escalation path; the customer must run the system without you (runbook / HANDOVER.md)
- Adoption: training, champions, proof of accuracy, openness about usage. If nobody uses it, the project failed
- Feedback to your own company: product gaps and reusable work

### 20. Development tooling check
- Only decide **whether** a coding agent (Claude Code, Codex, Cursor or similar) is needed to build this project, and why. Do not plan the tooling setup in detail
- If one is used, note in one line: plan-first phases with success criteria, harden step (lint, type check, tests, hooks), a human reviews the code even when tests pass

### 21. Phases
- Each phase: tasks (checkboxes), what will be learned or decided, a "done" criterion, an owner
- A commit and an eval run at the end of every phase; plan and status table kept in the repo
- **Topic review at the start and end of each phase**: go through the topics marked "Decide during development" for this phase, decide with the measurement, and update their Status line in PROCESS.md (Use / Not needed + reason). No topic may still be undecided when the project is handed over

### 22. Open questions and risks
- Unanswered questions with owners and due dates; top risks with mitigations

## Step 4: Summarize

After writing PROCESS.md, give the user at most 5 bullets: the chosen use case, the architecture decision (workflow / single agent / multi-agent and why), the biggest risk, the open questions and the topics left to "Decide during development" (with their phases), and the "done" criterion of the first phase. Do not start Phase 1 without approval.
