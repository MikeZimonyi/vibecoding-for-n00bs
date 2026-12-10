---
layout: default
title: Courses, tools and learning resources
---

# Courses, tools and learning resources

This is a curated starting list, not an endorsement or a complete catalogue. Prefer official documentation and primary sources for product capabilities, technical and legal topics. Course quality, availability, fees, languages, hardware requirements and product features can change.

**Last checked:** 10 December 2026. **Pricing policy:** This guide does not publish fixed prices for commercial courses because prices can vary by country, currency, tax, subscription, promotion, usage and account. Use the [course and price research prompt](prompts.md#12-research-courses-resources-and-prices-for-my-location) to check current local pricing. Record the date checked and link to the provider's own fee page.

## AI fundamentals and prompting

| Resource | Best for | Cost/access | Notes |
|---|---|---|---|
| [OpenAI prompt engineering guide](https://platform.openai.com/docs/guides/prompt-engineering) | Structuring instructions and context | Documentation available online | Product-specific guidance; the underlying principles can be adapted to other assistants. |
| [Anthropic prompt engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview) | Writing clearer prompts and improving task outcomes | Documentation available online | Useful for understanding instructions, examples and structured outputs. |
| [Anthropic: Optimising for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) | Understanding token use and cost-control techniques | Documentation available online | Provider-specific; useful examples of prompt caching, context hygiene and model selection. |

## AI coding tools and agent permissions

These are examples of different interfaces, not an instruction to use one particular vendor. Read the relevant pages for the exact tool, version, account type and permission mode you use.

| Resource | Best for | Cost/access | Notes |
|---|---|---|---|
| [Claude Code documentation](https://code.claude.com/docs/en/overview) | Terminal-based coding agent and project workflows | Product access and usage limits vary by plan or API | Learn how it works, permissions, sandboxing, settings, hooks and best practices. |
| [Claude Code: How it works](https://code.claude.com/docs/en/how-claude-code-works) | Understanding agent actions, checkpoints and permission modes | Documentation available online | Explains what the agent can do and how approvals/permissions affect actions. |
| [Claude Code: Security](https://code.claude.com/docs/en/security) | Reviewing tool permissions and security boundaries | Documentation available online | Read before giving a coding agent access to files, commands or networks. |
| [OpenAI Codex documentation](https://developers.openai.com/codex) | Coding agent workflows across supported interfaces | Availability and usage depend on plan, workspace and product | Includes information about Codex in different environments. |
| [Codex: Sandbox and approvals](https://developers.openai.com/codex/concepts/sandboxing) | Understanding file/network boundaries and approval settings | Documentation available online | A useful example of how sandboxing and approval policies work together. |
| [Codex Cloud](https://developers.openai.com/codex/cloud) | Cloud coding environments and repository connections | Availability and usage depend on plan and workspace | Check repository access, environment setup, credentials and network access. |
| [GitHub Copilot agents: Responsible use](https://docs.github.com/en/copilot/responsible-use/agents) | Understanding cloud coding agent safeguards | Documentation available online; product access varies | Explains safeguards and limitations for GitHub's agent workflows. |
| [GitHub Copilot: Agent capabilities](https://docs.github.com/en/copilot/concepts/agents/about-copilot-agents) | Understanding agentic workflows on GitHub | Documentation available online; product access varies | Useful comparison with IDE autocomplete and chat experiences. |
| [Model Context Protocol](https://modelcontextprotocol.io/introduction) | Understanding how AI applications connect to tools and data sources | Open protocol documentation | Focus on permissions, trust boundaries and what an MCP server can actually do. |

## Software architecture and development workflow

| Resource | Best for | Cost/access | Notes |
|---|---|---|---|
| [GitHub Skills: Introduction to GitHub](https://github.com/skills/introduction-to-github) | Repositories, branches, commits and pull requests | Free interactive exercise | Beginner-friendly; no prior GitHub experience required. |
| [The System Design Primer](https://github.com/donnemartin/system-design-primer) | Architecture, databases, APIs, reliability and scaling concepts | Free open repository | Broad and sometimes advanced. Read selected beginner-relevant topics rather than trying to master everything. |
| [MDN: How the web works](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Environment_setup/How_the_web_works) | Understanding browsers, servers and the web | Free documentation | A useful starting point for web application fundamentals. |
| [HTTP overview (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview) | Understanding requests, responses and HTTP | Free documentation | Useful when learning how frontend and backend components communicate. |

## Testing and quality

| Resource | Best for | Cost/access | Notes |
|---|---|---|---|
| [Playwright documentation](https://playwright.dev/docs/intro) | Browser-based end-to-end testing | Free documentation and open-source framework | Useful for web apps; not every project needs Playwright. |
| [GitHub Actions documentation](https://docs.github.com/en/actions) | Automated checks and CI/CD | Documentation available online; usage limits may apply | Understand workflows and permission scopes before enabling automation. |
| [Google SRE Books](https://sre.google/books/) | Reliability, monitoring, incident response and operations | Selected books available to read online | Some material is advanced. Start with reliability principles, monitoring and incident management. |

## Security

| Resource | Best for | Cost/access | Notes |
|---|---|---|---|
| [OWASP Top 10](https://owasp.org/www-project-top-ten/) | Understanding major web application risk categories | Free | The 2025 edition is the current release identified by OWASP. It is an awareness document, not a complete security checklist or audit. |
| [PortSwigger Web Security Academy](https://portswigger.net/web-security/) | Learning web security concepts through explanations and labs | Free | Use labs and systems where testing is authorised. Start with foundational topics; some exercises are technical. |
| [OWASP Application Security Verification Standard (ASVS)](https://asvs.owasp.org/) | Understanding security requirements that can be verified | Free | More detailed and technical than the Top 10. Useful for turning broad concerns into specific requirements. |
| [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) | Understanding how web application security testing is structured | Free | A technical reference. Select relevant sections; it is not a substitute for an authorised professional assessment. |

## Local AI and hardware

| Resource | Best for | Cost/access | Notes |
|---|---|---|---|
| [Ollama documentation](https://docs.ollama.com/) | Running models locally and exposing a local model API | Free software; model and hardware costs vary | Review hardware/GPU support, model licences, context length and network exposure. |
| [Ollama: Context length](https://github.com/ollama/ollama/blob/main/docs/context-length.mdx) | Understanding how context length affects memory | Free documentation | Larger context lengths require more memory; coding agents may require substantially larger contexts. |
| [LM Studio documentation](https://lmstudio.ai/docs/app) | Downloading and running local models with a desktop interface | Free application; model and hardware costs vary | Supports local model discovery, runtime management and local APIs. |
| [LM Studio: System requirements](https://lmstudio.ai/docs/app/system-requirements) | Checking supported operating systems and hardware | Free documentation | The vendor recommends 16 GB+ RAM for many cases; exact requirements depend on the model and context. |
| [Hugging Face model hub](https://huggingface.co/models) | Finding model cards, quantisations and licences | Free browsing; access restrictions may apply to some models | Read the model card and licence; do not infer suitability from parameter count alone. |

## Privacy and legal context

| Resource | Best for | Cost/access | Notes |
|---|---|---|---|
| [European Commission: Principles of the GDPR](https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/principles-gdpr_en) | Core GDPR principles | Free official guidance | Relevant to organisations established in the EU and certain processing involving people in the EU. It is not a complete legal assessment. |
| [European Data Protection Board: Members and supervisory authorities](https://www.edpb.europa.eu/about-edpb/about-edpb/members_en) | Finding European national privacy regulators | Free official information | Outside Europe, identify the relevant local privacy or data-protection authority. |
| [Your national privacy/data protection regulator](https://www.edpb.europa.eu/about-edpb/about-edpb/members_en) | Local interpretation and official guidance | Usually free | Use the regulator relevant to your organisation, users and data processing. Do not rely on an unrelated country's legal checklist. |

## Finding suitable local courses

Search for programmes from:

- public universities and continuing-education institutions;
- national or regional digital-skills initiatives;
- adult education providers;
- recognised professional associations;
- reputable online learning platforms;
- public libraries and community technology groups.

Search using combinations such as:

- “vibe coding for non-programmers”;
- “AI-assisted software development for beginners”;
- “software architecture for non-programmers”;
- “system design fundamentals for beginners”;
- “AI coding agents and software engineering”;
- “secure software development fundamentals”;
- “OWASP for beginners”;
- “Git and GitHub for beginners”;
- “privacy by design”;
- “local LLM setup [your operating system]”;
- local equivalents in your preferred language.

## How to evaluate a course or tool

Before recommending or using a course or product, check:

1. **Audience:** Is it genuinely designed for beginners, or does it assume programming experience?
2. **Content:** Does it cover architecture, workflows, testing, security and oversight—or only prompting and app generation?
3. **Practical work:** Does it include exercises that transfer to a real project?
4. **Currency:** When was it last updated? Are the tools, models and examples still relevant?
5. **Provider:** Are the qualifications, company identity and support arrangements clear?
6. **Price:** What is the actual checkout price, including tax, currency conversion and subscription renewal terms?
7. **Usage limits:** What happens when included usage is exhausted? Is extra usage billed automatically? Are API or cloud charges separate?
8. **Data use:** What happens to prompts, files, code, logs and tool results? Are retention, training, data residency and contractual terms clear?
9. **Permissions:** What can the tool read, change, execute and connect to? Can access be restricted and revoked?
10. **Portability:** Can you export your code, data and configuration? Are you locked into a proprietary platform?
11. **Credential:** Is a certificate a completion certificate, professional credential or academic credit? Do not conflate them.
12. **Alternatives:** Is there a free official resource that teaches the same fundamentals?

## Keeping this page current

When updating a resource, include the date checked, official source link, access model and any relevant regional limitation. For tools that access files, accounts or networks, include the relevant permission and data-handling documentation. Do not copy course descriptions or teaching materials from providers; write an original summary and link to the source. Remove broken or discontinued resources, but preserve useful alternatives where possible.
