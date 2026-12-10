---
layout: default
title: The 10-week course
---

# The 10-week course

**Default pace:** 4–6 hours per week for ten weeks. Adjust the pace to your experience, project and available time.

**Audience:** People with little or no formal programming background who want to build software with AI and understand what they are shipping.

**Outcome:** A practical technical handbook for one real or planned application, a safe AI-use policy and a repeatable process for overseeing AI-generated changes.

The first three weeks focus on the AI tools themselves. The remaining weeks cover the software those tools help create.

## Before you begin: define your learning context

Write down:

- what you are building (web app, mobile app, website, internal tool, automation, etc.);
- who will use it and what it will do;
- whether it is a prototype, private tool, beta or production service;
- what AI tools, accounts and interfaces you currently use;
- the programming languages, frameworks, hosting and database technologies involved, as far as you know;
- what kinds of data it handles;
- where you and your users are located, and which countries' laws may apply;
- what computer hardware you have;
- how much time and money you can spend learning and using AI tools.

Use the [course personalisation prompt](prompts.md#1-personalise-the-learning-path) to turn this into an individual plan.

---

## Week 1 — Understanding AI assistants and language models

**Learning objective:** Understand what an AI assistant is doing, what it is good at and why its answers need to be checked.

### Learn

- What large language models (LLMs) are, at a beginner-friendly level.
- Tokens, tokenisation and context windows.
- The difference between a model and the product/interface around it.
- How model training and inference differ, at a high level.
- Why an AI can sound confident while being wrong (hallucinations and incomplete context).
- The difference between generating text/code and executing a tool or action.
- Model strengths and weaknesses: explanation, planning, writing, coding, debugging, images and other inputs.
- Why different models can produce different answers to the same prompt.
- Prompting basics: goal, context, constraints, examples, output format and acceptance criteria.
- Why AI-generated code and advice need verification.

### Practical exercise

Choose a concept or a small feature from a project you know. Ask two AI assistants or models to explain it. Compare their assumptions, omissions and confidence. Ask each one to identify what it does not know and what evidence would verify the answer.

Then use one assistant to turn a vague idea into a short set of requirements and acceptance criteria. Do not ask it to build the feature yet.

### Deliverable

A one-page personal guide describing what you use AI for, what you do not trust it to do without checking, and how you will verify important answers.

### Check your understanding

Can you explain the difference between an AI model and the application that gives it tools? Can you give an example of a plausible AI answer that still needs to be verified?

---

## Week 2 — AI development tools and interfaces

**Learning objective:** Understand the differences between ordinary chat, IDE assistants, command-line agents, cloud coding agents and AI app builders—and choose the right tool for the task.

### Learn

- General-purpose AI chat: what it can do with only the conversation and supplied context.
- Project-aware chats and file uploads.
- IDE/editor assistants: inline completion, chat, workspace context and file edits.
- Command-line coding agents: repository exploration, file changes, shell commands and tests.
- Cloud coding agents: remote workspaces, connected repositories, task delegation and pull requests.
- AI app builders and visual/no-code development environments.
- Model APIs and custom agent frameworks.
- Local model interfaces and self-hosted inference.
- Model Context Protocol (MCP) and other connectors: how an AI tool can use external tools and services.
- The difference between planning, suggesting, editing, executing and deploying.
- How context, model choice, available tools and permissions affect results.

### Practical exercise

Take one small task, such as explaining an error, updating documentation or adding a simple feature. Map how you would handle it using:

1. ordinary chat;
2. an IDE assistant;
3. a coding agent that can inspect a repository and run commands;
4. a cloud coding agent or app builder, if available.

For each, record what context it receives, what it can change, whether it can execute commands, where processing happens and what review is required. You do not need to activate every product; use official documentation where you do not have access.

### Deliverable

A personal AI-tool map showing which interface you use for learning, planning, code changes, testing and deployment—and why.

### Check your understanding

Can you explain why asking a general chat to write a code snippet is different from giving a coding agent access to a complete repository and terminal?

---

## Week 3 — Permissions, privacy, usage costs, tokens and local AI

**Learning objective:** Control what AI tools can access, protect information, understand usage costs and decide whether local AI is worth considering.

### Learn

**Access and permissions**

- Least privilege: give a tool only the access needed for the task.
- Read-only versus write access, approval modes and sandboxing.
- Repository selection, GitHub Apps, tokens, branch protection and pull-request review.
- Local filesystem access and project/workspace boundaries.
- Terminal and shell permissions, administrator access and network access.
- Browser sessions, connected accounts, plugins, APIs and MCP tools.
- Cloud agent environments, credentials, secrets and environment variables.
- Prompt injection from untrusted issues, files, web pages, emails and other content.

**Privacy and information handling**

- What information should never be pasted into a general AI tool.
- Passwords, API keys, access tokens, SSH/private keys, session cookies and recovery codes.
- Personal, sensitive, customer, employer and confidential information.
- Redaction, synthetic data and minimum-necessary context.
- Provider privacy settings, retention, training use, enterprise terms and data residency.
- Why `.gitignore` does not necessarily stop an AI application from reading files.

**Usage, tokens and costs**

- Input and output tokens; context windows and tool-call overhead.
- Subscription plans, API billing, credits, premium requests and cloud compute.
- Why agentic coding sessions can consume much more than the visible prompt suggests.
- Scoping work, focused context, short handover summaries, reusable instructions and prompt caching where available.
- Model selection, usage dashboards, alerts and hard spending limits.
- Why necessary testing and review should not be sacrificed to save tokens.

**Local AI and hardware**

- When local inference is useful: privacy-sensitive work, offline use, experimentation and frequent repeat tasks.
- When hosted models are more appropriate: difficult coding, long context, stronger reasoning or limited local hardware.
- RAM, GPU VRAM, unified memory, model size, quantisation, context length, storage and performance.
- Tools such as Ollama and LM Studio, model cards and licences.
- Why local inference does not guarantee a fully local workflow if external tools, connectors or APIs are enabled.

Read [Using AI tools safely and effectively](using-ai-tools.md) for the full explanations and hardware orientation guide.

### Practical exercise

Create a permissions and information-handling table for your current AI setup:

| Tool or connection | What it can read | What it can change/do | Where data is processed | Permission level | What should be restricted |
|---|---|---|---|---|---|
| [Tool] | [Files/data] | [Actions] | [Local/cloud/unknown] | [Read/write/admin] | [Limits] |

Then write a short policy covering information you may share, information you must not share, when the AI needs approval, how you monitor usage and how you revoke access. If you are interested in local AI, compare your computer's hardware against one specific model and runtime before downloading anything.

### Deliverable

A personal AI access and data policy, plus a usage/cost plan. Optionally add a local-AI hardware assessment.

### Check your understanding

Can you identify what a coding agent can read, change and execute? Do you know which information must stay out of its context? Can you explain how your usage is billed and what local hardware would be required for a model you actually want to run?

---

## Week 4 — How applications work

**Learning objective:** Understand the journey from a user's action to the result they see, and identify the main components involved.

### Learn

- Client, frontend, backend and server.
- Native mobile apps, web apps, progressive web apps and browser-based tools.
- APIs, HTTP/HTTPS, requests, responses and JSON.
- Databases, file/object storage and caches.
- Authentication, sessions and identity providers.
- Domains, DNS, hosting, cloud services, reverse proxies and firewalls.
- Third-party integrations, webhooks and notifications.

### Practical exercise

Choose one important user journey in your application—for example, creating an account, submitting a form, making a booking or sending a message. Ask your AI assistant to trace what happens from the user's action to the final result.

Ask it to distinguish confirmed facts from assumptions. Verify the explanation against the repository, configuration and provider documentation. Do not disclose secret values.

### Deliverable

A one-page system map showing the client, backend, database, external services and the direction information travels. Use Mermaid or a simple drawing tool if useful.

### Check your understanding

Can you explain where the application runs, where its data is stored, and which systems are involved in one normal user action?

---

## Week 5 — Architecture, databases and APIs

**Learning objective:** Understand the structure of the application and the trade-offs behind important design decisions.

### Learn

- What software architecture describes—and what it does not.
- Monoliths, modular monoliths, microservices and serverless functions.
- Relational and non-relational databases; tables, records, relationships and indexes.
- Data models, schema changes and migrations.
- API styles and contracts; REST as a common example.
- Synchronous and asynchronous work, queues, scheduled jobs and event-driven patterns.
- File storage versus database storage.
- Environments, configuration and external dependencies.
- Reliability, scalability, performance and complexity as trade-offs.

You do not need to master every architecture pattern. Learn to recognise the patterns your own application uses and ask why they are appropriate.

### Practical exercise

Ask your AI assistant to explain the current architecture and identify the main components, their responsibilities, dependencies, data stores and external services. Ask it to list important design decisions and alternatives. Verify what you can.

### Deliverable

An architecture overview and a short decision log. For each important decision, record the context, chosen approach, alternatives considered, trade-offs and what would cause the decision to be revisited.

### Check your understanding

Can you explain why the application uses its current database, backend structure and external services? Can you identify the consequences of changing one of them?

---

## Week 6 — Development workflow and version control

**Learning objective:** Understand how changes are tracked, reviewed and moved safely through development.

### Learn

- Source code, repositories and project structure.
- Git and Git hosting platforms such as GitHub or GitLab.
- Commits, branches, merges, pull requests and code review.
- Change diffs and commit history.
- Dependencies, package managers, lockfiles and versioning.
- Development, test/staging and production environments.
- Environment variables and secret storage.
- Continuous integration and continuous delivery/deployment (CI/CD).
- Release notes, rollback and change management.

### Practical exercise

Complete a beginner Git-hosting tutorial. Create a test branch, make a small documentation change, inspect the diff, open a pull request and merge it. Do this in a practice repository if you are not comfortable experimenting in your application repository.

Ask your AI assistant to describe your current change-to-release path, including any steps that are manual or missing.

### Deliverable

A simple workflow diagram and a written explanation of how a change gets from a request to the live application. Include who approves production changes and how a rollback would happen.

### Check your understanding

Can you tell what changed, who changed it, where it is being tested, and how to undo a problematic release?

---

## Week 7 — Testing, deployment and reliability

**Learning objective:** Understand how to gather evidence that software works and how to respond when it does not.

### Learn

- Requirements, acceptance criteria and expected behaviour.
- Manual testing and exploratory testing.
- Unit, integration, end-to-end and regression testing.
- Positive paths, edge cases, invalid input and failure scenarios.
- Test data and test environments.
- CI checks, build pipelines and deployment strategies.
- Logs, metrics, tracing, alerts and error reporting.
- Availability, service dependencies and failure modes.
- Backups, restore tests, recovery objectives and rollback.

### Practical exercise

Choose one important feature. Write test cases for the normal path, invalid input, permission boundaries, network failure, repeated actions and dependent-service failure. Ask AI to suggest missing cases, then decide which tests should be automated. Run tests in a safe environment and record the actual evidence.

### Deliverable

A feature test plan and a release checklist. Include what must pass, who checks it and what would block a release.

### Check your understanding

Can you distinguish “the AI says it works” from evidence that the feature works? Can you explain how you would notice a production failure and recover?

---

## Week 8 — Application security fundamentals

**Learning objective:** Recognise the common ways applications expose data, accounts and systems to attack or misuse.

### Learn

- Threat modelling: assets, users, trust boundaries, threats and mitigations.
- Authentication versus authorisation.
- Session and token handling.
- Role-based and resource-level access controls.
- Server-side enforcement and database-level permissions.
- Input validation, output encoding and injection risks.
- Secure configuration and error handling.
- Encryption in transit and at rest; password hashing; key management.
- Secrets management and the risk of credentials entering source control or logs.
- Dependency and software supply-chain security.
- Rate limiting, abuse prevention and denial-of-service basics.
- OWASP Top 10 as an awareness resource—not a complete security audit.

### Practical exercise

Create a simple access-control matrix: list user roles and the data/actions each role should be able to read, create, update and delete. Select a few high-risk cases and verify that the server/API and database enforce the rules—not merely the user interface.

Use only an application and environment you own or are authorised to test. Use dummy data. Do not run scans or intrusive tests against third-party systems without explicit permission.

### Deliverable

A prioritised security findings list. For each item, record the affected component, possible impact, evidence, severity, recommended action and whether independent review is needed.

### Check your understanding

Can one user access another user's records by changing an identifier? Are permissions enforced where the data is accessed? Where are secrets stored? What would happen if a dependency were compromised?

---

## Week 9 — Privacy, legal context and operational security

**Learning objective:** Understand what data the application handles, what obligations may apply, and how the service is protected and recovered in operation.

### Learn

- Personal data, sensitive data and data classification.
- Data minimisation, purpose limitation, retention and deletion.
- User access, correction, export and deletion requests.
- Privacy notices, consent and other possible legal bases where applicable.
- Data processors, vendors, hosting locations and international transfers.
- Privacy by design and default.
- Local privacy, consumer, accessibility and sector-specific rules.
- Server hardening, network access and administrative accounts.
- Backups, restore testing, incident response and patching.
- Monitoring and logging without collecting unnecessary personal information.

The legal module must be adapted to the jurisdictions relevant to the project. For example, EU/EEA projects should study the GDPR and relevant national implementation and guidance. Other countries have different laws and regulators. Do not assume one country's checklist applies globally.

### Practical exercise

Create a data inventory. For each data category, record why it is collected, where it is stored, who can access it, which providers receive it, how long it is retained, how it is protected and how it can be deleted.

Write a short operational runbook for a service outage, suspected account compromise and data-loss event. Confirm that backups exist and perform a safe restore test if you control the environment.

### Deliverable

A data inventory, a retention/deletion plan, a provider list and a basic incident-and-recovery runbook.

### Check your understanding

Can you account for each category of personal data? Can you explain how a user request for deletion would propagate to connected systems and backups? Do you know who to contact if a serious incident occurs?

---

## Week 10 — Technical oversight of AI-generated software and capstone

**Learning objective:** Become capable of directing AI development, evaluating its decisions and gathering evidence before software is released.

### Learn

**Requirements and planning**

- Turn ideas into explicit requirements and acceptance criteria.
- Ask for a plan and impact analysis before asking for implementation.
- Identify affected components, data models, permissions and dependencies.
- Separate small, reviewable changes from broad rewrites.

**Reviewing AI-generated changes**

- Read a diff at a high level and identify changed files and behaviour.
- Ask why each change is needed and what alternatives exist.
- Look for unrelated changes, duplicated logic and unnecessary dependencies.
- Check schema migrations, access-control changes, error handling and secrets.
- Verify tests actually ran and inspect their output.

**AI-specific risks and governance**

- Confident but false explanations and fabricated test results.
- Prompt injection through untrusted files, web pages, issues or user content.
- Excessive agent permissions and unsafe terminal/tool execution.
- Accidental disclosure of source code, secrets or personal data to external tools.
- AI-generated dependencies, licences and code provenance.
- Over-reliance on one AI review of another AI's work.
- Human approval rules, change logs and escalation to specialists.

### A suggested change-control loop

1. **Specify:** Write the user need, constraints and acceptance criteria.
2. **Plan:** Ask for the proposed approach, alternatives and affected components.
3. **Assess:** Identify data, security, privacy, compatibility and operational risks.
4. **Approve:** Decide whether the plan is appropriately scoped.
5. **Implement:** Make a small, reversible change.
6. **Inspect:** Review the diff and challenge unexplained changes.
7. **Verify:** Run appropriate tests and inspect the evidence.
8. **Stage:** Test in a non-production environment.
9. **Release:** Use an approval and rollback process appropriate to the risk.
10. **Record:** Document the change, limitations and follow-up work.

### Practical exercise: the technical oversight review

Take one feature from your project or make a small change in a practice repository. Ask the AI to explain its plan before it edits anything. After implementation, inspect the diff, test output, dependency changes and any database or permission changes. Ask a second reviewer—human or AI—to challenge the result, but treat the second review as another input, not proof.

Then assemble your capstone documents:

1. **System overview:** Components, integrations, hosting and responsibilities.
2. **Architecture diagram:** How components communicate and where data flows.
3. **Data inventory:** Data categories, purpose, location, access and retention.
4. **Access-control matrix:** Roles and permissions for important resources/actions.
5. **AI-use policy:** Approved tools, access boundaries, data rules and usage budget.
6. **Development workflow:** Repository, branches, reviews, environments and releases.
7. **Testing plan:** Important user journeys, edge cases and release-blocking checks.
8. **Security register:** Risks, evidence, severity, mitigations and owners.
9. **Operations runbook:** Monitoring, backups, restore, incident response and rollback.
10. **AI oversight policy:** Review rules, verification and escalation.
11. **Known limitations:** What remains uncertain, untested or dependent on professional review.

### Check your understanding

Can you explain what changed and why? Can you distinguish evidence from an AI assertion? Can you identify when an AI agent has been given too much access? Can you stop a change that you cannot adequately assess?

### Completion standard

The capstone is complete when the documents are accurate enough to guide a conversation with a developer or security professional, the key claims have been checked against evidence, and unknowns are clearly labelled. It is not a certification of security or compliance.

---

## Optional extensions

Choose extensions based on your application:

- **Mobile apps:** app signing, secure local storage, permissions, deep links, mobile API security and app-store release processes.
- **AI features in the product:** model providers, prompt injection, retrieval-augmented generation, data leakage, model evaluations and human oversight.
- **Payments:** payment-provider boundaries, webhooks, fraud/abuse controls and financial regulation.
- **Healthcare, finance, children or other sensitive domains:** sector-specific obligations and independent specialist review.
- **Open-source software:** licences, contributor rights, dependency provenance and maintenance responsibilities.
- **Physical or IoT products:** device identity, firmware updates, network segmentation and physical safety.
- **Local AI deployment:** quantisation, model serving, inference APIs, monitoring, model licences and hardware trade-offs.

## Suggested weekly learning rhythm

For each week, try:

- 1–2 hours learning from a course or documentation;
- 1–2 hours applying the ideas to your own project;
- 30–60 minutes asking questions and checking answers;
- 30 minutes recording what you learned, what remains unclear and what you will do next.

A small, verified deliverable each week is more useful than trying to read everything.
