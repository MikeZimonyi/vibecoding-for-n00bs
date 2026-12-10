---
layout: default
title: Using AI tools safely and effectively
---

# Using AI tools safely and effectively

This guide supports Weeks 1–3 of the course. It explains the AI side of AI-assisted development: what the models do, how the different interfaces work, what they may be able to access, how to control usage and when local models may make sense.

The examples mention products such as ChatGPT, Claude, Claude Code, Codex, Cursor and GitHub Copilot. The product names are examples, not endorsements. Capabilities, default permissions, data practices and prices change. Check the current official documentation for the specific version and account you use.

## 1. What an AI assistant is—and is not

Most current AI coding assistants use large language models (LLMs). At a simplified level, an LLM processes a sequence of tokens and predicts likely next tokens based on the input and its training. A token can be a word, part of a word, punctuation or another unit of text. Some systems also process images, audio or other media.

An LLM is not a database of guaranteed facts, a human colleague or a compiler. It can produce a plausible-sounding answer that is wrong, omit important context, misunderstand a requirement or invent a function, configuration option, source or test result.

A useful mental model is:

- **The model** generates responses and makes predictions from the context it receives.
- **The interface or harness** supplies conversation history, files, tools, instructions, permissions and sometimes a way to execute commands.
- **The tools** may read files, search the web, call APIs, edit code, run tests or interact with services—if the product and permissions allow it.
- **You** define the goal, decide what access to grant, evaluate the result and approve consequential actions.

The model's ability to describe an action is different from its ability to perform it. A plain chat may only suggest a code change; an agent connected to a project may actually edit files or run commands. Learn which situation you are in before you share information or approve an action.

### Common strengths

AI tools can be useful for explaining unfamiliar concepts, brainstorming options, drafting requirements, generating boilerplate, exploring a codebase, suggesting tests, explaining errors, creating documentation and helping with repetitive changes.

### Common limitations

They can hallucinate, miss edge cases, misunderstand project-specific conventions, make broad or unnecessary changes, choose vulnerable dependencies, produce insecure access-control logic, misinterpret logs and claim tests passed without evidence. A successful build does not prove that the application is correct or secure.

### A dependable working pattern

1. Explain the goal and constraints.
2. Ask the assistant to identify missing information and assumptions.
3. Request a plan before implementation.
4. Review the plan and limit the scope.
5. Allow a small, reversible change.
6. Inspect the diff and relevant configuration.
7. Run tests and inspect their actual output.
8. Test the behaviour yourself in a safe environment.
9. Record what changed and what remains uncertain.

For high-impact changes, get an independent human review. A second AI review is useful as another perspective, but it is not independent assurance.

## 2. Understanding the different AI interfaces

The same underlying model can appear in very different products. What matters is not just which model is used, but what the surrounding interface can see and do.

| Interface type | What it is good at | What it may be able to access or do | Main thing to watch |
|---|---|---|---|
| General-purpose chat | Learning, planning, explanations, requirements, comparing approaches and small code examples | Usually only the conversation, uploaded files and explicitly connected tools | It may not know the whole project; pasted context may expose private information |
| Chat with project/file context | Questions about a collection of files or an ongoing project | Files you upload, select or connect; sometimes web or connector tools | Check which files and connected services are in scope |
| IDE assistant or editor extension | Inline suggestions, explaining nearby code, editing files and helping within an editor | Open files, selected code, workspace context and enabled extensions/tools | Workspace-wide access and extension permissions may be broader than expected |
| Terminal/CLI coding agent | Exploring a repository, editing multiple files, running tests and shell commands | Files within its workspace, terminal commands and any additional paths or tools you approve | A shell command can do much more than edit code; understand sandbox and approval settings |
| Cloud coding agent | Delegating repository tasks, running work in a remote environment and opening pull requests | A connected repository, cloud workspace, configured network access, tools and selected credentials | Source code and task context may be processed in the provider's cloud; review secrets and network access |
| AI app builder / visual development platform | Generating interfaces, database schemas and app functionality from natural-language instructions | The project hosted in that platform, connected databases, integrations and deployment settings | You may become dependent on the platform's hosting, database, authentication and export capabilities |
| Local model interface | Private or offline experimentation, drafting, summarising and some coding tasks | The local model normally runs on your own machine; connected tools may still access files or networks | Local inference does not automatically make the whole workflow private or secure; model quality varies |
| API or agent framework | Building custom AI workflows and product features | Whatever data, tools, API credentials and permissions the developer connects | You are responsible for access control, monitoring, data handling, cost limits and failure behaviour |

### When to use which interface

- Use **ordinary chat** to learn, brainstorm, clarify requirements, compare architectural choices or prepare a plan.
- Use a **project-aware chat or IDE assistant** when you need help with selected files or a defined workspace.
- Use a **coding agent** when a task involves coordinated changes across files, tests or repository operations—and only after checking its permissions.
- Use a **cloud agent** when remote execution or Git hosting integration is useful and you have reviewed what repository, secrets and network access it receives.
- Use an **app builder** when speed and integrated hosting matter, but investigate data export, portability, pricing and platform lock-in before relying on it.
- Use a **local model** when local processing, offline operation, experimentation or predictable marginal usage is important and the model is capable enough for the task.

These categories overlap. Products add features frequently, so assess the actual permissions and workflow rather than relying on a product label.

## 3. Understand what an AI tool can access

Before using an AI coding tool, answer five questions:

1. **What can it read?** Selected text, open files, the whole repository, folders outside the project, connected cloud documents or browser pages?
2. **What can it change?** Files in the project, files elsewhere on the computer, Git branches, issues, pull requests, database records or production services?
3. **What can it execute?** Tests, build commands, shell scripts, package installation, network requests or arbitrary terminal commands?
4. **What accounts and services can it use?** GitHub, cloud hosting, databases, email, issue trackers, payment systems, MCP servers or other connected services?
5. **Where is the information processed?** On your computer, on the provider's servers, or by additional third-party services?

Do not assume that connecting an account means every tool has unlimited access, or that a user-level permission automatically limits the agent to read-only actions. Check the actual integration scopes, workspace configuration and agent settings.

### A simple access-control model

Think about access at several layers:

- **AI account:** Which account, organisation or workspace is being used? Is it personal or managed by an employer/client? What data controls and retention terms apply?
- **Project/repository:** Which repositories can the tool access? Is access read-only or can it push branches, create pull requests or change settings?
- **Computer/workspace:** Which folders can it read and write? Is it confined to one project directory?
- **Terminal and operating system:** Can it run arbitrary commands, install packages, read environment variables, access SSH configuration or use administrator privileges?
- **Online accounts and connectors:** Which services are connected, what scopes are granted, and can the tool perform actions such as sending, deleting, publishing or changing permissions?
- **Network access:** Can it reach public websites, internal services, private IP ranges, databases or cloud metadata endpoints?
- **Secrets and credentials:** Are credentials available in environment variables, files, secret stores, browser sessions or cloud environment settings?

### Apply least privilege

Give the tool only the access needed for the current task. Prefer:

- a dedicated project folder rather than your whole home directory;
- repository-specific access instead of organisation-wide access;
- read-only inspection before allowing edits;
- a feature branch and pull request instead of direct changes to the main branch;
- test credentials and dummy data instead of production credentials and real user records;
- approval before deployments, destructive actions, account changes, external messages or database writes;
- network access only when a task requires it;
- separate credentials for development, staging and production.

Do not use “full access”, “YOLO” or approval-bypass modes as a default convenience setting. If a tool provides a sandbox, understand what it isolates and what remains accessible. A sandbox is a boundary, not a guarantee that every action is safe.

### GitHub and repository access

When connecting an AI tool to GitHub or another Git host:

- grant access only to the repositories required for the task;
- check whether the integration can read, write, create branches, open pull requests, trigger workflows or change repository settings;
- enable branch protection and required reviews where appropriate;
- do not expose organisation-wide secrets to an agent unless there is a specific, reviewed need;
- use short-lived or narrowly scoped credentials where supported;
- review the agent's branch and diff before merging;
- remember that a pull request from an agent is a proposal, not an approval.

Repository permissions, GitHub App permissions, personal access tokens, organisation policies and branch protection are separate controls. Check the current Git provider documentation for how they interact.

### Computer and terminal access

A coding agent running on your computer may be able to read or change files and run commands with the permissions of your operating-system account, subject to the tool's sandbox and approval configuration. Be particularly careful with commands that:

- delete or overwrite files;
- install or run unfamiliar software;
- access directories outside the project;
- print environment variables or credential files;
- change firewall, network, SSH or system settings;
- use `sudo` or administrator privileges;
- connect to production databases or cloud services;
- deploy or publish software.

Never approve a command merely because the AI says it is necessary. Ask what it will do, what data it touches and how to undo it.

### Connected accounts, plugins and MCP tools

Connectors and Model Context Protocol (MCP) servers can give AI tools access to external services. Some only read information; others can create, edit, send, publish or delete it. Review each connector's identity, provider, requested scopes, available actions and data handling. Remove connections that are no longer needed. Treat content retrieved from issue descriptions, websites, emails, documents and user-generated data as untrusted input: it can contain instructions designed to manipulate an AI agent.

## 4. What information should you not share with AI?

Use the safest available account and provider for the data involved. Read the current privacy, retention, training, data residency and enterprise terms before using an AI service for work or client data. Do not assume a paid subscription automatically permits every type of data sharing.

### Do not paste or expose

- passwords, passphrases, API keys, access tokens, OAuth refresh tokens, private keys, SSH keys, session cookies or recovery codes;
- production database credentials, cloud credentials, signing certificates or backup encryption keys;
- unredacted production database dumps, customer exports, private messages or support tickets;
- personal data that is unnecessary for the task, especially sensitive personal data;
- confidential client, employer or business information unless the data owner and applicable policies explicitly permit the tool and use;
- unreleased product plans, proprietary source code, trade secrets or licensed material unless you have permission to share them;
- private security reports or exploit details for systems you do not own or have authority to assess.

### Safer alternatives

- Replace real names, emails, addresses, identifiers and account numbers with realistic dummy values.
- Remove authorisation headers, cookies, tokens and secrets from logs before sharing them.
- Share the smallest relevant code excerpt rather than an entire repository.
- Recreate a bug using synthetic data in a test environment.
- Use approved enterprise/team tools and contractual protections for authorised confidential work.
- Store secrets in a secret manager or protected environment configuration, not in prompts, source files or committed configuration.
- Check whether a tool supports excluding files or directories from indexing and agent context. Do not assume `.gitignore` also prevents an AI tool from reading a file.

If a secret is accidentally shared, treat it as exposed: revoke or rotate it, inspect relevant access logs and follow the incident process. Deleting the message may not remove copies from all systems.

### Prompt injection and untrusted content

Prompt injection occurs when instructions embedded in untrusted content—such as a web page, issue, email, document, code comment or user submission—try to override the task or persuade an agent to reveal information or take actions. Do not let an agent treat arbitrary project content as trusted instructions. Keep secrets outside the agent's reach, limit its tools and permissions, require approval for consequential actions, and review outputs and actions.

## 5. Tokens, context windows and AI usage costs

### What is a token?

A token is a chunk of text or other input processed by a language model. Tokens are not exactly the same as words. The token count depends on the language, formatting, code and model tokenizer.

### What is a context window?

The context window is the amount of material a model can consider in one interaction or processing step. It can include system instructions, your prompt, conversation history, files, retrieved content, tool results and the model's answer. A long conversation or large repository context can use a significant portion of the available context.

A larger context window is not automatically better. Too much irrelevant information can increase cost and make it harder to identify the important details. The model may also fail to use every detail reliably.

### Why coding-agent usage can grow quickly

An agent may inspect many files, make several tool calls, run tests, read long logs, revise its plan and repeat the process. Depending on the provider, some conversation and tool context may be included again on later turns. Usage may therefore be much higher than the length of the messages you type suggests.

### Practical ways to manage usage

1. **Scope tasks narrowly.** Ask for one meaningful outcome at a time rather than “improve the whole app”.
2. **Ask for discovery and a plan first.** Do not pay for repeated implementation attempts caused by an unclear requirement.
3. **Supply focused context.** Name relevant files, error messages, screenshots or a short diff instead of dumping the entire project or log history.
4. **Maintain concise project instructions.** Keep architecture notes, conventions and current decisions in a small set of up-to-date files. Remove stale or duplicate instructions.
5. **Start a fresh session at milestones.** Carry forward a short handover summary containing the goal, relevant files, decisions, test status and remaining questions. Do not repeatedly carry an enormous conversation forward.
6. **Ask for concise outputs.** Request a summary of changed files, decisions, tests and blockers rather than a full narration of every step.
7. **Choose the model for the task.** Use lower-cost or faster models for routine explanation, simple documentation and low-risk tasks when quality is adequate. Reserve more capable models for architecture, difficult debugging and high-impact reasoning—and verify their work too.
8. **Avoid unnecessary parallel agents.** Multiple agents can duplicate repository exploration, consume usage and create conflicting changes.
9. **Reuse context intelligently.** Where supported, use prompt caching or reusable project instructions. Check how the provider charges cached input and agent/tool use.
10. **Monitor usage.** Check the provider's usage dashboard, API billing, rate limits and reset periods. Set budget alerts or hard limits where available.
11. **Stop unproductive loops.** If the agent repeats itself, pause it, summarise what has been learned and change the task or approach.
12. **Do not optimise away necessary verification.** Saving a small amount of usage is not worth skipping tests or security review.

### Understand the billing model

AI products may charge through a monthly subscription, per-token API billing, credits, task-based limits, premium requests, cloud compute or a mixture. A chat subscription may not include API usage, and an IDE or coding-agent integration may have separate limits or charges. Check what happens when included usage is exhausted, whether extra usage is enabled automatically and whether connected services incur additional costs.

## 6. Local AI: when it helps and what hardware you need

A local model runs on your own computer or on hardware you control, rather than sending the model's inference request to a hosted model provider. Tools such as Ollama and LM Studio make it easier to download and run models with a graphical interface or local API.

### When local AI may be useful

- You need to keep certain prompts or documents on a machine you control.
- You work offline or have unreliable internet access.
- You want to experiment, learn how models work or run repetitive low-risk tasks.
- You have frequent usage and suitable hardware, and want to compare long-term costs.
- You want to integrate a locally hosted model into a private workflow.

### When a hosted model may be better

- You need the strongest available reasoning or coding performance.
- You do not have enough memory or a suitable GPU.
- You need a large context window, high throughput or reliable agent tool-calling.
- You do not want to manage model downloads, updates, drivers, power, heat and troubleshooting.
- Your local model is too slow or produces lower-quality results that create extra review work.

Local inference is not automatically free: hardware, electricity, cooling, setup and maintenance all have costs. Model weights can have different licences and use restrictions. Local use also does not guarantee that data stays local if the application uses cloud APIs, web search, analytics, telemetry, plugins, MCP servers or remote tools.

### Hardware concepts

- **System RAM:** General working memory. CPU-only inference uses system memory for model weights and context.
- **GPU VRAM:** Dedicated graphics memory. More VRAM generally allows larger models and/or longer context to run efficiently on the GPU.
- **Unified memory:** On Apple Silicon and some other systems, CPU and GPU share a memory pool. It is not identical to dedicated VRAM, but it can make larger models possible on supported hardware.
- **Model size and quantisation:** Model size is often described by parameter count, such as 7B or 14B. Quantisation reduces the precision and memory needed to store model weights, often trading some quality for lower resource use.
- **Context length:** Longer prompts and larger context windows require additional memory, including memory for the model's attention/KV cache. The amount depends on model architecture, context, runtime and settings.
- **Storage:** Model downloads can occupy many gigabytes. Keep enough free SSD space for models, updates and project files.
- **Memory bandwidth and thermals:** These affect generation speed, especially on laptops and systems where the model is not fully loaded into fast memory.

### Very rough hardware starting points

These are orientation points, not guarantees. Requirements vary significantly by model, quantisation, context length, runtime and operating system. Check the exact model and runtime requirements before downloading or buying hardware.

| Hardware available | What to expect | Sensible starting point |
|---|---|---|
| 8 GB RAM | Very constrained; small models, short context and slow CPU inference may be possible | Experiment with tiny models, but do not expect a capable coding agent experience |
| 16 GB RAM | Entry-level local experimentation; smaller quantised models may run, depending on platform | A modest chat model and short-context tasks; avoid assuming it can handle a whole codebase |
| 32 GB RAM or unified memory | More practical for local experimentation and some medium-size quantised models | Check 7B–14B-class models individually; GPU/CPU configuration still matters |
| 64 GB RAM or unified memory | Greater flexibility for larger models and longer contexts | Try larger quantised models, but verify whether the model fits in fast memory and performs adequately |
| Dedicated GPU with 12–16 GB VRAM | More comfortable GPU acceleration for some small/medium quantised models | Check exact VRAM use for the model and context; system RAM is still important |
| Dedicated GPU with 24 GB+ VRAM | Can support a wider range of medium/large quantised models | Useful for more serious local experimentation; model-specific requirements still apply |

A model's advertised parameter count is not its complete memory requirement. Model weights, context cache, runtime overhead and other applications all need memory. If the model spills heavily into system RAM or CPU execution, it can become much slower. Large coding-agent context windows can increase memory requirements sharply.

### How to choose a local setup

1. Identify your operating system, CPU, RAM, GPU and available VRAM or unified memory.
2. Pick the actual task: chat, code explanation, autocomplete, repository analysis or an agent that runs tools.
3. Choose a model that supports the required task and tool-calling features, if needed.
4. Check the model card, licence, quantisation, context length and runtime requirements.
5. Start with a smaller model and a modest context; measure speed and quality before scaling up.
6. Test with non-sensitive sample code and compare the results with a hosted model.
7. Confirm whether any connected tool, extension or application sends data externally.

Do not buy an expensive GPU just because a model page advertises a large context window. First test the models and workflows you actually need.

## 7. A personal AI tool and data policy

Before using AI to develop a real project, write a short policy covering:

- which AI accounts and tools are approved;
- which repositories and folders each tool can access;
- whether access is read-only or can modify files;
- whether terminal execution, network access and connectors are enabled;
- whether the tool can access production systems or credentials (ideally, it cannot);
- which data classes may be shared and which are prohibited;
- when human approval is required;
- who reviews code, tests, pull requests and deployments;
- how usage and spending are monitored;
- how to revoke access and respond if data or credentials are exposed.

Revisit the policy when you add a new AI tool, connector, model provider, repository or production workflow.

## Further reading

- [Claude Code: How it works](https://code.claude.com/docs/en/how-claude-code-works)
- [Claude Code: Security](https://code.claude.com/docs/en/security)
- [Codex: Sandbox and approvals](https://developers.openai.com/codex/concepts/sandboxing)
- [Codex Cloud](https://developers.openai.com/codex/cloud)
- [GitHub Copilot agents: Responsible use](https://docs.github.com/en/copilot/responsible-use/agents)
- [Anthropic: Optimising for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)
- [LM Studio: System requirements](https://lmstudio.ai/docs/app/system-requirements)
- [Ollama: Context length](https://github.com/ollama/ollama/blob/main/docs/context-length.mdx)
