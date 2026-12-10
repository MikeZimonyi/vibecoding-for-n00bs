# Reusable AI prompts

These prompts are starting points. Replace the bracketed fields with your own details. They are designed to work with general-purpose AI assistants and AI coding tools; adapt the wording to the capabilities and privacy settings of the tool you use.

## Before using these prompts

- Do not paste passwords, API keys, tokens, private keys, SSH keys, session cookies, recovery codes, production credentials, personal data or confidential customer data.
- If asking an AI tool to inspect a repository, tell it not to reveal or reproduce secret values. Exclude `.env` files, credentials, private certificates, production database dumps and other sensitive files from its context using the tool's supported controls.
- Remember that `.gitignore` does not necessarily stop an AI application from reading a file. Check its own workspace, indexing and exclusion settings.
- Prefer read-only inspection first. Ask for a plan before authorising edits, terminal commands, deployments, account changes or database changes.
- Verify important answers against code, provider documentation, logs and test results. Ask the assistant to separate facts, assumptions and unknowns.
- Only test systems you own or have explicit permission to test. Use an isolated test environment and dummy data.
- For current product features, prices, limits, legal rules and course availability, ask for current sources and a date checked.

---

## 1. Personalise the learning path

Use this prompt first to create a learning plan that reflects your application, experience, location, tools and budget.

```text
Act as a patient technical educator for someone who builds software with AI but is not a professional programmer.

PERSONAL CONTEXT
- Country/region: [COUNTRY OR REGION]
- Preferred learning language(s): [LANGUAGES]
- Time zone (optional): [TIME ZONE]
- Available time: [HOURS PER WEEK]
- Learning budget: [AMOUNT AND CURRENCY]
- Preferred format: [SELF-PACED / LIVE / UNIVERSITY / IN-PERSON / MIXED]
- Accessibility or learning preferences: [DETAILS]
- Existing programming knowledge: [NONE / A LITTLE / SOME / OTHER]

PROJECT CONTEXT [IF YOU'RE ALREADY WORKING ON SOMETHING, DELETE IF NOT APPLICABLE TO YOU]
- What I am building: [WEB APP / MOBILE APP / WEBSITE / AUTOMATION / OTHER]
- Purpose and users: [DESCRIPTION]
- Current stage: [IDEA / PROTOTYPE / BETA / PRODUCTION]
- Known technology stack: [LANGUAGES, FRAMEWORKS, DATABASE, HOSTING]
- AI tools currently used: [TOOLS AND INTERFACES]
- Computer hardware/OS: [DETAILS, IF KNOWN]
- Types of data handled: [CATEGORIES ONLY; DO NOT INCLUDE REAL RECORDS]
- Countries where the business, users or data processing are located: [JURISDICTIONS]

Create a realistic learning plan based on the 10-week course "Vibe Coding for People Who Don't Know How to Code" – https://github.com/MikeZimonyi/vibecoding-for-n00bs.

Tailor the content to my context I outlined above. Explain which modules are essential, which can be shortened, and which optional topics I should add. Do not assume I can write code. Explain technical terms in plain language.

For courses and resources, research current options available in my country and preferred language. Prioritise official providers, universities, public education bodies and respected technical organisations. Show current prices in my currency, tax treatment where known, prerequisites, availability, delivery format and date checked. Link to official sources. Do not invent prices or availability; flag anything that needs confirmation.

Include weekly learning objectives, exercises using my project, deliverables, estimated time and a final technical-oversight assessment. Clearly distinguish facts, recommendations and assumptions.
```

## 2. Choose the right AI tool or interface for a task

```text
Act as an independent AI development tools adviser. I am a non-programmer using AI to build software.

MY PROJECT: [PROJECT TYPE AND SHORT DESCRIPTION]
MY EXPERIENCE: [BEGINNER / SOME EXPERIENCE]
MY COMPUTER AND OPERATING SYSTEM: [DETAILS]
MY CURRENT TOOLS: [CHAT / IDE / CLI AGENT / CLOUD AGENT / APP BUILDER / OTHER]
MY BUDGET: [AMOUNT AND CURRENCY]
MY PRIORITIES: [EASE OF USE / PRIVACY / COST / CONTROL / SPEED / CODE OWNERSHIP / OTHER]

Compare the following approaches for my actual needs:
- general-purpose AI chat;
- project-aware chat or file context;
- IDE/editor assistant;
- terminal/CLI coding agent;
- cloud coding agent connected to a repository;
- AI app builder or visual development platform;
- local model interface.

For each approach explain in plain language:
1. What it is and how I interact with it.
2. What project context it can access.
3. Whether it can edit files, run commands, access the internet, use connected accounts or deploy.
4. Where my code and prompts are processed.
5. The permission controls and approval settings I should inspect.
6. Typical costs and what may be billed separately.
7. Advantages, limitations and risks for a beginner.
8. The tasks for which it is and is not a good fit.

Use current official product documentation and pricing pages. State the date checked. Do not assume features or prices are the same across plans or countries. Recommend the simplest appropriate setup, not the most complicated one.
```

## 3. Understand a concept about AI or coding tools

```text
Explain [CONCEPT OR FEATURE] to me as someone who is new to programming and AI-assisted development.

Use a practical example from this context: [PROJECT TYPE / TOOL / WORKFLOW].

Please:
1. Define it in plain language.
2. Explain why it exists and what problem it solves.
3. Explain how it works at a high level.
4. Distinguish it from similar concepts: [OPTIONAL COMPARISONS].
5. Give a practical example and a non-example.
6. Identify common misunderstandings and risks.
7. Explain what I should check in my own tool or project.
8. Finish with three short questions to check that I understand.

Do not assume I can write code. If code or technical notation is useful, explain every relevant part.
```

## 4. Audit what my AI tools can access

Use this for a read-only assessment. Do not give the assistant more permissions just to perform the audit.

```text
Act as a cautious technical adviser helping a non-programmer understand the permissions and access of AI tools used for software development.

TOOLS AND SETUP
- AI provider/account: [DETAILS]
- Chat, IDE, CLI or agent interface: [DETAILS]
- Code host and connected repositories: [DETAILS]
- Local project/workspace folders: [PATHS OR DESCRIPTION; DO NOT SHARE SECRET PATHS]
- Connected accounts, plugins or MCP servers: [NAMES ONLY]
- Operating system: [OS]
- Cloud environments or deployment services: [NAMES ONLY]

Do not request passwords, tokens, keys, cookies or secret values. Do not change settings, execute commands, access production data or make any changes. Start with a read-only explanation based on information I provide and current official documentation.

Create an access map for each tool or connection:
1. What it can read.
2. What it can write or change.
3. What commands or actions it can execute.
4. Whether it can use network access.
5. Which repositories, folders and online accounts it can reach.
6. Whether it can access secrets or production systems.
7. Where prompts, files and tool results are processed.
8. What approval, sandbox, audit-log and revocation controls exist.

Identify excessive permissions and recommend a least-privilege configuration. Distinguish confirmed settings from assumptions that I must check myself. Link to current official documentation for the exact product and version. Do not claim that a setting is safe without verifying its scope.
```

## 5. Create an AI data-sharing and privacy policy

```text
Help me create a practical information-sharing policy for using AI tools to build software.

COUNTRY/REGION: [JURISDICTIONS]
PROJECT: [PROJECT TYPE]
AI PROVIDERS AND PLANS: [TOOLS / PERSONAL OR BUSINESS ACCOUNTS]
DATA CATEGORIES: [E.G. PUBLIC CONTENT, SOURCE CODE, USER ACCOUNTS, MESSAGES, PAYMENTS; NO ACTUAL DATA]
WORK CONTEXT: [PERSONAL / EMPLOYER / CLIENT / OPEN SOURCE]

Create a data classification table with these categories:
- Public information.
- Non-sensitive project information.
- Confidential business or client information.
- Personal information.
- Sensitive personal or regulated information.
- Credentials and secrets.

For each category, explain whether it may be entered into a general AI chat, a business/enterprise AI account, a coding agent, a local model or none of these without additional approval.

Include:
1. Examples of information that must never be pasted into prompts or tool context.
2. How to redact logs, screenshots, code and support examples.
3. How to use synthetic test data.
4. How to check provider retention, training, data residency and contractual terms.
5. How to manage connected tools and third-party processors.
6. What to do if a secret is accidentally shared.
7. How prompt injection and untrusted project content can create risks.
8. A short checklist to use before uploading files or connecting an account.

Research current official provider documentation and relevant privacy regulators for the specified jurisdictions. Clearly distinguish general good practice from legal requirements. Do not make a blanket claim that any provider or plan is automatically suitable for confidential or regulated data.
```

## 6. Optimise AI usage, context and cost

```text
Act as an AI workflow and cost-efficiency adviser. Help me reduce unnecessary AI usage without sacrificing quality, testing or security.

MY TOOLS/PLANS: [TOOLS, SUBSCRIPTION OR API]
PROJECT TYPE: [PROJECT]
TYPICAL TASKS: [FEATURES, DEBUGGING, DOCUMENTATION, TESTING, ETC.]
USAGE PROBLEM: [LIMITS HIT / HIGH API BILL / SLOW AGENT / CONTEXT EXHAUSTION / OTHER]
AVAILABLE USAGE DATA: [REDACTED DASHBOARD FIGURES OR GENERAL DESCRIPTION]

Analyse my workflow and explain:
1. Which activities are likely to consume the most tokens or paid usage.
2. How context windows, conversation history, files and tool calls affect usage.
3. How to break work into smaller tasks with clear acceptance criteria.
4. How to maintain concise project instructions and handover summaries.
5. How to reduce repeated repository scans, duplicate agents and unproductive loops.
6. Whether model routing, prompt caching or batch features are available and appropriate.
7. Which tasks can use a smaller/faster model and which need a stronger model.
8. How to monitor usage, set budgets and avoid unexpected charges.
9. What quality checks must not be skipped to save money.

Use current official documentation for the products I named. Distinguish subscription allowances from separate API, cloud-compute, connector or premium-request charges. Give me a practical revised workflow and an example of a concise prompt for one typical task.
```

## 7. Check whether my hardware can run local AI

```text
Act as a practical local-AI hardware adviser. I am considering running language models on my own computer, including possibly using a model with a coding assistant.

MY HARDWARE
- Computer model: [MODEL]
- Operating system: [OS AND VERSION]
- CPU/chip: [DETAILS]
- System RAM: [AMOUNT]
- GPU: [MODEL, IF ANY]
- Dedicated GPU VRAM: [AMOUNT, IF ANY]
- Unified memory: [AMOUNT, IF APPLICABLE]
- Free SSD space: [AMOUNT]

MY INTENDED USE
- Tasks: [CHAT / CODE EXPLANATION / AUTOCOMPLETE / REPOSITORY ANALYSIS / CODING AGENT / OTHER]
- Desired context length: [UNKNOWN / APPROXIMATE]
- Privacy or offline requirements: [DETAILS]
- Budget for additional hardware: [AMOUNT AND CURRENCY]

Assess whether local inference is sensible. Explain the difference between running a local chat model and using a local model through a coding agent that has filesystem, terminal or network tools.

Recommend a few currently available models and compatible runtimes only after checking their official model cards, licences and hardware requirements. For each, estimate memory needs with the proposed quantisation and context length, identify likely speed/quality limitations and explain whether the model supports the tools needed for my workflow.

Compare local and hosted alternatives, including hardware purchase, electricity, maintenance, subscription/API cost, privacy and performance. Do not assume that a local model is private if its interface connects to cloud services, plugins or MCP servers. Do not recommend buying hardware unless the expected benefit justifies the cost. Include sources and the date checked.
```

## 8. Inspect my project without changing it

```text
Act as a technical educator and cautious software analyst. Help me understand this project before any changes are made.

PROJECT: [DESCRIPTION]
KNOWN STACK: [DETAILS]
CURRENT STAGE: [IDEA / PROTOTYPE / BETA / PRODUCTION]

Work in READ-ONLY mode. Do not edit files, run migrations, install packages, deploy, access production data or expose secret values. If you have repository access, inspect only the relevant project files and ignore credentials, environment files, private keys, dumps and personal data.

Explain in plain language:
1. The main folders and files and what they are for.
2. The frontend, backend, database and external services.
3. How the main user journey works.
4. How authentication and permissions appear to work.
5. How the project is built, tested and deployed.
6. Important dependencies and configuration.
7. Areas that appear undocumented or unusually complex.
8. What cannot be confirmed from the available information.

Cite file paths and relevant line numbers. Separate verified observations, assumptions and unknowns. Do not reproduce secrets. Finish with the five most useful things for a non-programmer to learn about this project.
```

## 9. Plan a feature before implementation

```text
Act as a cautious technical lead. Help me plan this feature before any code is changed.

FEATURE: [WHAT I WANT TO BUILD]
USER NEED: [WHY IT IS NEEDED]
ACCEPTANCE CRITERIA: [WHAT MUST BE TRUE WHEN IT IS DONE]
PROJECT CONTEXT: [APP TYPE, STACK, RELEVANT COMPONENTS]
CONSTRAINTS: [BUDGET, DEADLINE, PRIVACY, ACCESSIBILITY, COMPATIBILITY]

Do not implement anything yet.

Return:
1. Clarifying questions that materially affect the design. Ask only the most important ones first.
2. A plain-language description of the proposed user experience.
3. Components likely to change and why.
4. Data that must be created, read, changed or deleted.
5. API, database, permissions and third-party-service implications.
6. Security, privacy, accessibility and operational risks.
7. Alternative approaches, including the simplest reasonable option.
8. Tests and acceptance criteria.
9. Migration, deployment and rollback considerations.
10. A small sequence of reviewable implementation steps.

Flag assumptions and unknowns. Prefer the least complex approach that meets the requirements. Do not claim that a design is secure or compliant without evidence.
```

## 10. Review an AI-generated code change

Use this after a feature or bug fix has been implemented. Ideally, provide the diff or ask the tool to inspect the proposed changes in read-only mode.

```text
Act as an independent, sceptical reviewer of an AI-generated software change. Your audience is a non-programmer who needs to understand the technical and product risks.

CHANGE / FEATURE: [DESCRIPTION]
EXPECTED BEHAVIOUR: [ACCEPTANCE CRITERIA]
PROJECT CONTEXT: [APP TYPE AND STACK]
RISK LEVEL: [LOW / MEDIUM / HIGH / UNKNOWN]

Review the change in READ-ONLY mode. Do not edit files, run commands, deploy, alter data or access production systems.

Assess:
1. What changed, in plain language, and why each change appears necessary.
2. Whether the implementation matches the stated requirements.
3. Unrelated or unexpectedly broad changes.
4. Authentication, authorisation and data-isolation implications.
5. Input handling, error handling and failure behaviour.
6. Database schema changes, migrations and data-loss risks.
7. Dependencies, licences and supply-chain considerations.
8. Exposure of secrets, personal data or sensitive information.
9. Performance, reliability, compatibility and accessibility implications.
10. Tests that were added or run, with evidence. Do not say tests passed unless you can see reliable output showing that they passed.
11. Deployment, rollback and monitoring requirements.

For each finding provide severity (critical/high/medium/low/informational), evidence, likely impact and a recommended next step. Cite file paths and relevant line numbers where possible. Separate verified findings from suspicions and unknowns. Do not give a blanket "safe to deploy" verdict. End with the questions I should ask the original AI developer.
```

## 11. Conduct a scoped security and privacy review

Use this only for an application you own or are explicitly authorised to assess. This is a review-planning prompt, not permission to run intrusive tests.

```text
Act as a security and privacy reviewer helping a non-programmer understand the risks in an application.

APPLICATION: [DESCRIPTION]
APP TYPE AND STACK: [DETAILS]
DATA TYPES: [E.G. ACCOUNT DATA, MESSAGES, LOCATION, PAYMENTS]
USER ROLES: [ROLES]
HOSTING AND PROVIDERS: [KNOWN SERVICES]
JURISDICTIONS: [COUNTRIES/REGIONS]
ASSESSMENT SCOPE: [COMPONENTS INCLUDED]

Start with a READ-ONLY review. Do not exploit vulnerabilities, scan third-party systems, access production accounts/data, change permissions or run intrusive tests. Do not request or reveal secrets. Use dummy data and an isolated test environment for any later testing.

Produce:
1. Assets and trust boundaries.
2. Likely threats and abuse cases.
3. Authentication and authorisation review, especially resource-level and cross-user access.
4. API and database access-control review.
5. Secrets, cryptography, session and configuration review.
6. Dependency and software supply-chain review.
7. Data inventory, minimisation, retention and deletion questions.
8. Logging, monitoring, backups and incident-response gaps.
9. A prioritised risk register with evidence and uncertainty.
10. Safe, authorised test cases that could verify the most important controls.
11. Issues that need a qualified security professional, privacy specialist or lawyer.

Identify the relevant current security standards and official legal/regulatory sources for the specified jurisdictions. Cite current sources. Do not claim that this review proves the application is secure or legally compliant.
```

## 12. Research courses, resources and prices for my location

```text
Find learning resources for [TOPICS] suitable for [BEGINNER / NON-PROGRAMMER / OTHER] in [COUNTRY/REGION].

My constraints:
- Learning language(s): [LANGUAGES]
- Budget: [AMOUNT AND CURRENCY]
- Time available: [HOURS PER WEEK]
- Preferred format: [SELF-PACED / LIVE / UNIVERSITY / IN-PERSON / OTHER]
- Preferred duration: [DURATION]
- Need a certificate or academic credit? [YES / NO / NICE TO HAVE]

Research current offerings using web sources. Prioritise official course-provider pages, universities, public education bodies and respected technical organisations.

For each recommendation include:
- exact course/resource title and provider;
- direct official link;
- current availability and date checked;
- price in my currency, including tax if stated;
- whether the price is subscription, one-time, per course or per credit;
- whether free access differs from paid certificate access;
- language, prerequisites, duration and delivery format;
- certificate/credit details, if any;
- why it fits my goals and any limitations.

Do not invent prices or availability. If prices vary by location, subscription, promotion or account, say so and provide the official checkout or fee page. Identify free alternatives. Include the relevant local consumer, privacy or security regulator resources where useful.
```

## 13. Build a weekly learning session

```text
Be my technical-literacy tutor for Week [NUMBER] of the learning path.

My application: [DESCRIPTION]
My stack: [KNOWN DETAILS]
My AI tools and interface: [TOOLS]
My previous knowledge: [WHAT I UNDERSTAND]
Time available today: [MINUTES]

Teach one concept at a time. Use plain language and examples from my application. Do not assume I can write code. Ask me short questions to check understanding, but do not turn the session into a long quiz.

For today's session:
1. Choose the most important learning objective for this week.
2. Explain the concept and why it matters.
3. Walk through one project-relevant example.
4. Give me a practical exercise that does not risk production data or systems.
5. Help me assess the result and record what I learned.
6. Tell me what remains uncertain and what evidence would resolve it.

Do not do the exercise on my behalf unless I ask. Help me understand it.
```

## 14. Create a project-specific capstone checklist

```text
Using the curriculum and the project details below, create a final technical-oversight assessment tailored to my application.

PROJECT: [DESCRIPTION]
APPLICATION TYPE: [TYPE]
STACK: [KNOWN STACK]
AI TOOLS AND INTERFACES: [TOOLS]
USER TYPES: [ROLES]
DATA TYPES: [DATA]
JURISDICTIONS: [LOCATIONS]
CURRENT STAGE: [STAGE]
KNOWN CONCERNS: [CONCERNS]

Create a checklist covering AI tool permissions, information handling, usage/cost management, local or hosted model choices, architecture, data flows, development workflow, tests, security, privacy, operations and technical oversight.

For each item include:
- what I need to understand;
- what evidence would demonstrate it;
- how I can verify it safely;
- what a non-expert might overlook;
- what would require professional review.

Prioritise based on the application's risks. Do not treat completing a checklist as certification or proof of compliance. Clearly separate not applicable, not checked, failed and verified.
```

---

## Tips for getting better results

- Give the AI context about the product and constraints, not just the feature request.
- Ask for a plan before allowing implementation.
- Give only the minimum context and permissions needed for the task.
- Ask for evidence: file paths, configuration names, test output and official documentation.
- Ask the AI to identify what it does not know.
- Prefer small, reversible changes.
- Use a separate reviewer where practical, but do not treat AI review as independent security assurance.
- Monitor usage and avoid repeatedly sending long, irrelevant context.
- Keep your own decision log. You—not the AI tool—remain responsible for deciding what is released.
