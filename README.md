# Vibe Coding for People Who Don't Know How to Code

**A practical course on using AI to build software—and understanding what you are shipping. Community input welcome!**

You do not need to become a professional programmer to build useful software with AI. But you do need enough understanding to direct AI tools, protect your information, control what those tools can access, recognise risky decisions, test what has been built and know when to involve an experienced professional.

This course is for people who are learning to build websites, mobile apps, internal tools, automations and other software with AI assistants or coding agents. It covers both sides of the work: **how to use AI effectively and safely, and how to understand the software AI helps create.**

> The goal is not to write every line of code yourself. It is to become an informed, capable builder who can direct AI, understand the system, verify the work and take responsibility for the result.

This course is developed with the help of AI by a person who is also on their vibe coding journey. I want to share what I've learned along the way, and also learn from others who know more about this field than me, as well as from others who are also on the same journey. 

## Start here

The content here is just a skeleton for a course that you can use to create a learning plan that is suited to exactly your needs. Use the [course personalisation prompt](prompts.md#1-personalise-the-learning-path) to turn this into an individual plan.

## Who this course is for

This course is designed for people who:

- have little or no programming experience;
- use, or want to use, tools such as ChatGPT, Claude, Claude Code, Codex, Cursor, GitHub Copilot, Replit, Lovable, Bolt, v0 or similar products;
- can get AI to generate features but do not necessarily understand how the underlying system works;
- want to move beyond prototypes and build software that other people can rely on;
- need to understand permissions, privacy, costs and the risks of connecting AI to their code, computer and online accounts;
- want to make informed technical decisions without becoming full-time software developers.

You can follow the course with a web app, mobile app, desktop application, website, internal tool, automation or no-code/low-code project. Not every topic will apply equally to every person and project; the prompts help you tailor the course.

## Course at a glance

**Default pace:** ~10 weeks, around 4–6 hours per week. Go at your own pace; the weeks are learning modules, not deadlines.

| Week | Focus | Practical outcome |
|---|---|---|
| 1 | Understanding AI assistants and language models | A personal guide to using AI well, checking its work and recognising its limits |
| 2 | AI development tools and interfaces | A map of the tools available and when to use chat, an IDE, a coding agent or an app builder |
| 3 | Permissions, privacy, costs, tokens and local AI | A safe access policy, information-sharing rules and a realistic AI usage plan |
| 4 | How applications work | A high-level map of your application's components and data flows |
| 5 | Architecture, databases and APIs | An understandable architecture overview and key design decisions |
| 6 | Development workflow and version control | A safe, documented path from idea to release |
| 7 | Testing, deployment and reliability | A test plan, release checklist and recovery basics |
| 8 | Application security | A prioritised security review and access-control map |
| 9 | Privacy, legal context and operations | A data inventory, retention plan and operational runbook |
| 10 | Technical oversight and capstone | A repeatable AI review process and a technical handbook for your project |

## What you should be able to do afterwards

By the end, you should be better able to:

- choose an appropriate AI tool for a task and understand the difference between ordinary chat and tools that can inspect or change a project;
- understand what an AI tool can access on your computer, in a repository or through connected accounts;
- use least-privilege permissions, approval gates, branches and test environments to limit risk;
- decide what information can safely be shared with an AI provider and what must be kept out of prompts and tool context;
- understand tokens, context windows, usage limits and the main ways AI development costs arise;
- assess whether local AI is useful for your needs and whether your hardware can run a suitable model;
- explain the main parts of an application and how they communicate;
- understand repositories, branches, commits, pull requests, dependencies, tests and releases;
- recognise common application security and privacy risks;
- review what an AI coding assistant changed and ask for evidence that it works;
- know when an experienced developer, security tester, privacy specialist or lawyer should be involved.

## Important limitations

- This is a technical-literacy course, not a programming qualification or professional engineering certification.
- Completing it does **not** certify an application as secure, compliant, reliable or production-ready.
- AI-generated explanations and reviews can be incomplete or wrong. Verify important claims using primary documentation, tests, observable results and independent review.
- Do not give an AI tool broader access than a task requires. Do not disable safeguards simply to avoid approval prompts.
- Do not paste passwords, API keys, private keys, session cookies, recovery codes, production credentials, customer records or confidential information into an AI tool unless the relevant organisation has explicitly approved that exact tool and data use.
- Security testing must only be performed on systems you own or have explicit permission to test. Use isolated test environments and dummy data.
- Laws and regulatory requirements depend on the countries, users, business model and data involved. The course is educational, not legal advice.
- Higher-risk applications—particularly those handling health, financial, children's, identity or other sensitive data—need proportionately stronger controls and qualified professional review.

## Contributing

This is intended to be a living community course. Contributions are welcome, including:

- clearer explanations and beginner-friendly examples;
- new topics, exercises and reusable prompts;
- learning paths for different countries, languages and legal jurisdictions;
- tool comparisons and permission walkthroughs;
- hardware guidance and local-AI experiments;
- vetted courses, books and free learning materials;
- corrections when links, features, prices or standards change;
- translations and accessibility improvements.

### The content of this course structure:
- [The 10-week course](docs/curriculum.md)
- [Using AI tools safely and effectively](docs/using-ai-tools.md)
- [Reusable prompts to personalise your learning](docs/prompts.md)
- [Courses, tools and learning resources](docs/resources.md)
- [How to contribute](CONTRIBUTING.md)

### What lives here, what doesn't
Given that I myself am learning about this right now, most of the actual learning material lives elsewhere. This is my way of figuring out what topics are important for vibe coders to learn about, and then refer them to the right (ideally free) resources. 

As such, the main focus of the content here is to provide a structure and descriptions. This may change, but this is the approach for now. Exceptions include course content where it isn't available elsewhere, or where a free resource can be created, especially where the content is not available at an affordable price.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request. Keep recommendations vendor-neutral where possible, distinguish facts from opinion, and include a date and source when adding information that can change.

## Licence

The original learning materials in this repository are offered under the [Creative Commons Attribution 4.0 International License](LICENSE). Third-party resources remain the property of their respective authors and are linked for educational purposes; their own licences and terms apply.

## A note on terminology

“Vibe coding” is a popular term for building software with AI, sometimes with limited direct code inspection. This course uses the phrase in its title because it is widely recognised, but its emphasis is on **responsible AI-assisted software development**: understanding, testing and taking responsibility for the result, regardless of which tool or workflow is used.
