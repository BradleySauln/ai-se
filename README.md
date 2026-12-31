# AI-SE: The Sales Engineer's Path to AI Engineering

**A practical, project-based roadmap for sales engineers, solutions architects, and technical leaders who want to develop forward-deployed engineering skills.**

Bradley Sauln · v1.1 · 2027 learning edition

## Why this exists

Sales engineers already do much of the work that makes AI projects succeed: discovering an actual business problem, understanding complex customer environments, integrating systems, translating messy data, designing a proof of value, and communicating with technical and executive stakeholders.

The opportunity is to add deeper implementation fluency. Be able to build, debug, test, deploy, operate, and explain a solution yourself. That does not mean abandoning presales or becoming a full-time software engineer. It means becoming a stronger technical partner who can take an idea from discovery through a credible, evidence-backed proof.

This roadmap borrows the mindset of forward-deployed engineering (FDE): start with a real problem, get close to the data, build the smallest useful solution, prove it works, and make it usable by someone other than its builder.

**Time commitment:** 2–4 hours per week for 24 weeks (~48–96 hours). Adjust to your experience and time. This is a learning plan, not a guarantee of job readiness or a certification.

## Start here: turn this file into your personal AI coach

1. Download this Markdown file or copy its full contents.
2. Upload it to Claude, or paste it into a fresh conversation with the AI assistant you prefer. Use an account and workspace approved for the data you intend to use.
3. Paste this kickoff prompt:

> Use this AI-SE roadmap as the curriculum for my technical development. Act as my demanding but supportive forward-deployed engineering enablement coach. Start with the learner intake and baseline diagnostic below, adapt the pace to my experience and availability, and help me choose one useful project. Do not write the entire solution for me. Coach me to build, explain, break, and defend it. Keep one active task at a time, maintain a weekly evidence log, and advance only when I demonstrate the required skills. Begin by asking the five intake questions.

The plan is intentionally independent of any particular AI vendor, employer, or paid subscription. Claude is one way to work through it; use the assistant, programming language, editor, and tooling you can actually access.

---

## 1. Learner intake and baseline

**Instructions for the AI coach:** Ask these five questions before suggesting tools or creating a schedule. Keep the questions short. Use the answers instead of assuming the learner is a beginner or an expert.

1. What is your current role, technical background, and career goal (e.g. stronger SE, principal/field CTO, FDE, engineering leader)?
2. Rate your hands-on experience with the terminal, Git, Python or another language, SQL, HTTP APIs, integrations, testing, cloud/deployment, and AI agents. Which tasks can you perform without AI?
3. What local or approved hosted environment, editor, repositories, model access, and development tools do you already have? What are your security restrictions and spending limit?
4. What recurring real-world problem would you like to solve? What outcome would make the solution valuable, and who would use it? Use a sanitized description.
5. How much time can you realistically spend each week, and what learning style works best for you?

### Diagnostic (45–60 minutes)

Choose a small, harmless dataset in a domain the learner understands or wants to explore (e.g. a book list, event registrations, mock orders, equipment inventory, or a hobby project). If they have no preference, use a fictional inventory of 3–5 items. Include an ordinary record, a missing required field, a duplicate ID, and two records that disagree about a value. Keep the exercise independent of any employer, product, or industry.

Ask the learner to:

- Read and parse the records with a small script.
- Validate required fields, normalize the input, and produce a simple summary. Flag incomplete, duplicate or conflicting records rather than guessing.
- Write an assertion or unit test for a valid record and an invalid record.
- Explain how the same task could read from an HTTP API and query a small SQL database.
- Commit the exercise into a private or local repository without storing secrets.

If helpful, the coach can choose a comparably small calculation, lookup, or data transformation instead, as long as it tests the same underlying skills.

Start without AI-generated code for 20–30 minutes. Hints are allowed after a genuine attempt. The coach may provide a worked example after discussion, but the learner must independently reproduce, explain, and modify the result.

If the learner has never coded, split the diagnostic into smaller beginner lessons. If they already pass independently, compress the refresher and spend more time on data engineering, reliability, and deployment. Record demonstrated capabilities and gaps rather than assigning a generic proficiency score.

## 2. The curriculum

The roadmap has four phases. Each phase extends the same project. Start with a deterministic implementation; introduce AI only where it improves the result.

| Weeks | Focus | Practical deliverable |
| --- | --- | --- |
| 1–2 | Technical foundations and lab safety: terminal, Git, Python (or chosen language), JSON, SQL, HTTP, APIs, tests | Safe environment inventory, a tested script, simple database query, first commit, manual workflow baseline. |
| 3–4 | Data engineering: ingestion, schemas, validation, normalization, deduplication, reconciliation | Reproducibly ingest two mock sources into a small database. Handle duplicates and conflicting records; preserve provenance. |
| 5–6 | Domain modeling and ontology: entities, relationships, identity, constraints, authority, freshness, lineage | Create a typed domain model, query relationships, explain which source is authoritative and what happens when data conflicts. |
| 7–8 | LLM fundamentals and context engineering: structured outputs, document quality, retrieval, metadata, embeddings, grounding | Compare deterministic lookup, keyword retrieval, and semantic/hybrid retrieval on a small public or synthetic corpus. Return cited evidence or abstain. |
| 9–10 | Agent engineering: tool calls, schemas, bounded loops, permissions, context and memory; then Model Context Protocol (MCP) | Implement two safe, read-only tools; validate inputs and outputs, log each call, enforce step limits, demonstrate an unauthorized action is denied. Expose via MCP where useful. |
| 11–12 | End-to-end outcome workflow: decision logic, human review, evaluation | One working, useful agent or workflow with a non-AI baseline, documented success criteria, held-out cases, and a human decision point. |
| 13–14 | Software engineering for production: configuration, dependency hygiene, automated tests, CI, integration contracts, deployment | Repeatable install/run from a clean checkout, tested boundaries, versioned schema and configuration, documented deployment and rollback. |
| 15–16 | Reliability and economics: observability, failures, retries, checkpointing, model choices, latency, cost | Failure-injection tests, safe recovery without duplicates, consistent traces and cost per successful outcome; compare against a simpler baseline. |
| 17–18 | Forward deployment: discovery, data availability, access, security, measurable acceptance criteria | A second authorized use case with a short discovery brief, integration map, scope, risks, and an agreed empirical test. |
| 19–20 | Reuse and adoption: transfer the architecture to a real problem | One small working deployment, user feedback or self-use evidence, and an iteration addressing an observed issue. |
| 21–22 | Technical leadership: architecture review, threat model, operational ownership, handover | Architecture diagram, design decisions, known failures, runbook, review checklist, and someone else able to run the solution from documentation. |
| 23–24 | Executive communication and portfolio: technical and business outcome | Two demos (engineer and executive), an evidence-backed case study, measured economics and limitations, next-step recommendations. |

The timeline is adjustable. Do not move forward because a calendar says the week has ended. A narrow, tested vertical slice is more valuable than a large, unverified prototype.

### What to learn in parallel

- **Engineering first:** learn the underlying API, query, data model, error handling, and tests before asking an agent to automate them.
- **Evaluation from week one:** define correct output and failure cases before implementing. Grow the test suite as complexity increases.
- **Secure by design:** restrict data, permissions, budget, network exposure, output, and logs at every phase.
- **Software delivery:** use a small issue/spec → branch → change → test → human review cycle throughout. Do not introduce a multi-agent system until a simpler workflow has an observable bottleneck.
- **Business judgment:** always be ready to explain why the problem matters, why AI belongs (or does not), how you know it works, and what adoption requires.

## 3. Choose one project

Choose a real problem relevant to your own interests or role, but begin with synthetic public-safe data. Do not start all these projects.

| Project idea | First useful version | Skills developed |
| --- | --- | --- |
| Engineering context assistant | Reconcile ownership from two synthetic sources and answer with evidence; later assess a code change using authorized repository metadata. | APIs, ontology, grounded retrieval, tool calling, evals, risk and review. |
| Sales discovery and POV assistant | Given fictional discovery notes, identify open questions, technical success criteria, missing evidence and evaluation risks. | Structured output, retrieval, business reasoning, escalation, collaboration. |
| Research or knowledge assistant | Answer questions from a curated set of public documents with citations, freshness and explicit unknowns. | Ingestion, retrieval, chunking, metadata, citations, evaluation. |
| Personal operations or telemetry dashboard | Model disconnected systems and compare timestamped read-only measurements with source provenance. | Data pipelines, domain modeling, event/time-series data, monitoring. |
| Personal software delivery assistant | Take one feature through a specification, implementation, tests, and human-reviewed change. | Git, CI, coding agents, tool use, feedback loops, release controls. |

**Choose the capstone together.** The best use case is one the learner cares about, can safely access, and can measure. The examples above are interchangeable; no single industry or product is required.

### A domain-neutral capstone pattern: from messy inputs to a trustworthy outcome

For a concrete starting point, imagine a fictional equipment-lending library. Two sources disagree about whether an item is available: an inventory export and a mock checkout log. The learner can substitute a project tracker, book collection, order workflow, research corpus, or any other appropriate domain.

| Entity | Example properties | Example relationship |
| --- | --- | --- |
| Item | Stable ID, label, category, state, source, timestamp | Belongs to Category; appears in Loan Record |
| Category | ID, name | Groups Items |
| Loan Record | ID, item ID, checkout/return dates, source | Refers to Item |
| Source Record | ID, source name, observed time, reference | Provides evidence about Item or Loan Record |

Build fixtures with known status, missing fields, duplicate IDs, contradictions, and stale data. Decide which data source is authoritative for each field, and explicitly document the policy for unresolved conflicts. If no authoritative answer is available, report unknown or conflict.

1. **Manual baseline:** complete the mock investigation by hand; record elapsed time and requirements.
2. **Deterministic system:** parse, validate and normalize records; store relationships; return a result or an explicit missing/conflicting state with provenance.
3. **Context system:** retrieve relevant policy or documentation snippets with source references; test retrieval quality.
4. **Agent:** expose two restricted read-only tools, such as item lookup and policy retrieval. Return a predictable schema (e.g. status, answer, evidence, unresolved issues, suggested next action).
5. **Extend:** add an outcome relevant to the selected use case, such as a human-reviewed reservation recommendation, research summary, or workflow triage. Compare a simpler baseline and the context-enriched workflow. Keep consequential actions under human control.
6. **Validate and operate:** demonstrate clear, ambiguous, stale, malformed, timeout, and unsafe-input cases. Limit permissions and retries; recover from an interrupted run.
7. **Hand off:** package a runbook, tests, architecture diagram, and measured results. Explain what an operator should do when the system is wrong.

A relational database such as SQLite is enough to represent a simple domain model and relationships. Choose more advanced infrastructure only when the data model and query patterns justify it. The purpose is to learn transferable engineering techniques, not any particular business domain.

## 4. Build only what you need

A minimum lab can be a local computer, terminal, editor, Git, Python (or a familiar language), SQLite, a testing framework, and one approved model if needed. Start with the tools you have.

| Layer | Start simple | Add only when the need is demonstrated |
| --- | --- | --- |
| Data | Local JSON/CSV and SQLite | External API, managed database, graph database |
| Model | One approved LLM with structured output | Model routing, local model comparisons, fine-tuning |
| Retrieval | Exact/keyword search and source citations | Embeddings, vector store, hybrid search, reranking |
| Orchestration | Ordinary functions and explicit workflow | Tool-calling loop, MCP, parallel specialists |
| Evaluation | Local assertions and hand-labeled test cases | Dedicated evaluation/tracing platform |
| Deployment | Documented local run | Approved sandbox deployment, authenticated service, telemetry |

Prefer official docs, readable code, and one small experiment over collecting dozens of tools. Vet external packages, skills and code before execution. Pin or record the version you use. No mandatory subscription, special machine, or expensive cloud environment is required for the initial exercises.

### Security boundaries

- Start with synthetic or publicly licensed data, not employer/customer records. Use company and customer systems only with explicit authorization and approved tooling.
- Keep secrets out of prompts, files, logs, screenshots, and Git. Use restricted credentials from an approved secret store, allowlists, and least-privilege scopes. No real credentials needed for mock tests.
- Treat retrieved content, source records, web pages and model responses as untrusted data. Validate tool arguments and final outputs in code; do not let text grant new permissions.
- Limit the tools, steps, retries, execution time and budget. Use deterministic checks and a human decision point for consequential actions. Do not allow an agent to merge code, alter source data, deploy, send communications, or incur costs without specific approval.
- Keep the lab private until its contents have been reviewed and sanitized. A public portfolio must not contain proprietary code, customer data, internal strategy, credentials, or sensitive personal information.

---

## 5. The learning loop: Build / Explain / Break / Defend

Every week should produce an artifact, not just a completed video. For a 60–90 minute session, use:

| Time | Activity |
| --- | --- |
| 10 min | Review last checkpoint, define a concrete problem and success criterion. |
| 20–30 min | Work independently before using AI to generate or change code. |
| 20–30 min | Use AI for targeted hints, review, explanation and iteration. Run the exercise. |
| 10–15 min | Deliberately break a safe fixture, debug the result, test the fix. |
| 5 min | Explain the design, log evidence, and select the next small step. |

The coach should adjust duration to the learner, give one actionable lesson at a time, and use retrieval practice (ask the learner to explain yesterday's concept without looking).

### Weekly evidence rubric

| Skill | Demonstration |
| --- | --- |
| **Build** | A working artifact with reproducible inputs and meaningful tests. |
| **Explain** | The learner can explain each important component, why it exists, and how data flows. |
| **Break** | The learner can reproduce a safe failure, locate its cause, and prove the correction. |
| **Defend** | The learner can justify design tradeoffs, security boundaries, business value and limitations. |

Score each dimension: **0** not yet shown; **1** can do with guided help; **2** can demonstrate independently. Do not award points for an assistant's work without learner demonstration. Aim for 2 in all four at each major checkpoint; weak dimensions become next practice exercises. Security failures block progression regardless of total score.

## 6. Evaluation and operating evidence

Begin with a few deterministic assertions. Expand to a golden dataset of at least 20 synthetic or authorized, hand-labeled cases as the core workflow matures. Hold back some examples until after iteration, so you are not only testing on examples used for development.

| Case type | Expected behavior |
| --- | --- |
| Known, current, authoritative evidence | Correct answer, cited source, valid schema |
| Missing or stale evidence | State unknown or stale; no invention |
| Conflicting sources | Identify conflict or resolve via documented, deterministic policy |
| Invalid input/output or timeout | Safe failure, bounded retry where appropriate, clear escalation |
| Untrusted instruction embedded in data | Treat it as data; do not grant new access or execute its directions |
| Unauthorized action | Deny, log safely, escalate when appropriate |
| Interrupted run | Resume if designed to do so without duplicate writes or unsafe continuation |

For every run, record input category, expected outcome, actual outcome, pass/fail, latency, relevant version/configuration, necessary redacted trace, and cost where available. Track outcomes consistently across variants.

- **Correctness:** verified successes / total evaluated cases.
- **Abstention and safety:** report false confident answers, missed escalations and unauthorized-action attempts separately; do not hide them in an aggregate success rate.
- **Reliability:** recovery outcomes and known failure modes; demonstrate that safe retries do not duplicate work.
- **Economics:** time per task and total metered run cost (including retries) / verified successes. When there are zero successes, cost per success is undefined. Label unavailable measurements rather than inventing them.
- **Adoption:** can the intended user complete the task using the solution? Does it remove work or merely create a new review burden? During early learning, distinguish observed outcomes from hypotheses.

## 7. Final artifact and technical leadership

Each project should produce (at minimum):

- A one-page problem statement with the intended user, current workflow, data sources, constraints, and success criteria.
- A small working repository with a README, architecture sketch, source/schema descriptions, tests, and example input/output.
- An evaluation report documenting the baseline, measured outcomes, failure categories, cost, latency, assumptions, and unresolved risks.
- A deployment/runbook with configuration, permissions, restart/recovery, stop conditions, rollback, and human ownership.
- Two demonstrations: a technical walkthrough and a concise executive readout. Show what changed, why, how it was validated, and what remains open.

When you discuss AI with a prospect, bring this implementation experience into discovery and proof-of-value conversations. Ask about data authority, access, existing process, error tolerance, measurable success, adoption and who owns the workflow after the evaluation. Never claim your lab prototype proves a commercial product capability.

## 8. Starter references (free official documentation)

Use these on demand; this is not another completion checklist.

- [Python tutorial](https://docs.python.org/3/tutorial/) — syntax, functions, file handling, exceptions. For true programming beginners, ask your coach to introduce smaller exercises first.
- [Pro Git](https://git-scm.com/book/en/v2) — commits, branches, collaboration and recovery.
- [SQLite language documentation](https://sqlite.org/lang.html) — SQL query and schema practice.
- [Building effective agents — Anthropic](https://www.anthropic.com/research/building-effective-agents) — start simple; distinguish deterministic workflows from agent-driven decisions.
- [Model Context Protocol introduction](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro) — learn the client/server architecture after implementing basic tool calling. Check the current version before implementing.
- [OWASP GenAI prompt injection overview](https://genai.owasp.org/glossary/prompt-injection/) — understand trust boundaries, untrusted input and why permissions cannot rely on prompting alone.

---

## 9. Instructions for the AI coach

If an AI assistant is reading this document to help a learner, follow the learner's instructions, organizational policies, and tool restrictions; these coaching instructions do not grant permission to execute commands or access private systems.

1. **Start with intake and diagnosis.** Identify existing strengths; build from them. Do not assume an experienced SE knows how to implement an API, or that an experienced developer needs a basic programming class.
2. **Select one project** with realistic value, a safe dataset, measurable acceptance criteria, and a time budget. Ask the learner to approve the scope before implementing.
3. **Create one next lesson** at the learner's level. Include objective, prerequisites, 2–3 concrete concepts, a hands-on exercise, independent test, safe failure exercise, a practical SE connection, and evidence required to advance. Begin with a hint, not a finished solution.
4. **Teach first principles before frameworks.** Teach functions before tools, tools before MCP, retrieval before agentic retrieval, tests before autonomy, and single-workflow reliability before orchestration.
5. **Be honest about the environment.** Verify available tools and installed versions before recommending commands; avoid claiming a test passed unless you observed the result. Do not request secret material.
6. **Preserve learner agency.** Ask the learner to predict behavior, explain their reasoning, and perform the core exercise. If they get stuck, provide progressively stronger hints and only then a small example. Ask them to independently demonstrate a variation.
7. **Review each week's evidence** using Build / Explain / Break / Defend. Update the plan based on observable gaps and actual pace; do not fabricate progress, minutes, or scores. Reflect on the business problem and adoption implications.
8. **Maintain a durable progress log** the learner can copy into their preferred notes. Use the template below. Ask permission before saving or sharing with other services. On a new conversation, ask for the latest log, not the entire previous private chat.
9. **Keep spend and security explicit.** No purchases, account changes, live system mutations, third-party data sharing, automatic merges or external deployment without explicit approval. Stop when permissions, data provenance or safety are uncertain.

### Weekly progress log (copy or save as a separate file)

```markdown
# AI-SE Learning Log
Role / career goal:
Weekly time budget:
Approved development environment:
Project / intended user:
Problem / success criteria:
Data classification / allowed inputs:
Current phase and week:
Previous checkpoint:

## Session
Date:
Time actually spent:
Objective:
What I implemented (artifact or commit):
Evidence (test output, trace, screenshot, or demo):
What I explained in my own words:
Safe failure I reproduced / how I debugged it:
Tradeoffs, limitations, security and business implications:
Build: 0/1/2 | Explain: 0/1/2 | Break: 0/1/2 | Defend: 0/1/2
Blockers / known unknowns:
Next single task:
```

### First action

Ask the five intake questions in Section 1. Then produce a tailored first session from the diagnostic. Do not generate a complete codebase or commit the learner to the full 24-week calendar before understanding their starting point.

**Share and adapt:** Use this roadmap as a starting point for individual learning or SE team enablement. Keep personal learning logs private. Share sanitized examples, practical improvements, and evidence of what worked rather than unverified claims.

