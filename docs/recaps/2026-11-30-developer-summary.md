---
layout: recap
title: "Developer Keynote summary"
permalink: /recaps/2026-11-30-developer-summary/
day: 1
when: "Monday, November 30, 7:30 p.m. PT"
venue: "The Venetian, Las Vegas"
speakers: "Marc Brooker, Eric Johnson, Martin Beeby, Neha Rungta, with Werner Vogels presenting the Now Go Build Award"
replay: "https://youtu.be/4AiKCcx825g"
summary: "How developers hand more work to agents without losing control of quality: a rebuilt Amplify, shared Kiro crews, a Strands harness for Rust, and Project C2 for finding concurrency bugs."
alt_url: /recaps/2026-11-30-developer/
alt_label: "Read the full recap"
---

## What matters for us

- **Modernization.** The new Amplify makes agent-written web apps easier to ship and roll back. Treat the demo as a reference for deployment controls; it did not establish a path for existing .NET workloads.
- **Team agents.** Shared Kiro Crew gives a team common memory and skills. For a pilot, connect only resources everyone may access and verify who approved an action versus which identity actually executed it.
- **Cost and quality.** Compare agent setups on the same task and acceptance checks. Count retries and human review before drawing conclusions from token savings alone.

## Keynote highlights

### The software factory

- **What one developer can do.** Marc Brooker went from about 11,000 lines of code in three years of PhD work to more than 300,000 this year with coding agents, and framed the night around "software factories": agents that build, ship and maintain software and learn from failures. ([02:50](https://youtu.be/4AiKCcx825g?t=170), [07:53](https://youtu.be/4AiKCcx825g?t=473))

### From code to a live app with Amplify

- **The new AWS Amplify.** Hosting, PostgreSQL, sign-in and a data API in one service. Local development needs no AWS account, and it is available now in nine Regions with a free Basic plan. ([10:57](https://youtu.be/4AiKCcx825g?t=657), [launch post](https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/), [local development docs](https://docs.aws.amazon.com/amplify/latest/userguide/backend-local.html))
- **Agents do the setup.** Eric Johnson had Claude Code wire up the database and sign-in using an Amplify skill from the Agent Toolkit for AWS that works with any coding agent. ([13:39](https://youtu.be/4AiKCcx825g?t=819))
- **Safe deployments.** Preview environments, canary and linear gradual rollouts for production, and one-step rollback to any of the last 50 deployments. ([17:34](https://youtu.be/4AiKCcx825g?t=1054), [gradual deployments docs](https://docs.aws.amazon.com/amplify/latest/userguide/deploy-your-app-gradual-deployments.html))
- **Lambda Web Functions underneath.** Amplify runs server code on Lambda Web Functions, which serve concurrent requests and scale to zero. Presented as new, but launched October 12. ([20:14](https://youtu.be/4AiKCcx825g?t=1214), [launch post](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-lambda-web-functions/))

### Frontier engineering: new habits for working with agents

- **Slower first, then faster.** Martin Beeby said Amazon teams that changed their habits slowed down for a month or two, then saw a median fourfold improvement. Teams that only added AI tools saw 10 to 30 percent. ([22:19](https://youtu.be/4AiKCcx825g?t=1339))
- **Ten principles, six on stage.** Minimize your involvement, give agents a fast feedback loop, treat code as disposable, hold AI output to a human standard, trust the boundaries, and keep tuning your agent setup. ([25:01](https://youtu.be/4AiKCcx825g?t=1501), [the ten principles](https://builder.aws.com/content/3JHZYGy4UXCAxKkRib0vPJ5PhoO/the-10-principles-of-frontier-engineering))

### Kiro crews for teams

- **Kiro Crew.** Long-running bots, each with a goal, memory and its own sessions, shown triaging issues and pull requests on a schedule. ([30:17](https://youtu.be/4AiKCcx825g?t=1817))
- **Shared Kiro Crew.** A team shares one crew's memory, skills and schedules, so one developer's correction teaches everyone. Available from December 1. Governance controls are coming soon. A named approval does not give the resulting action a separate downstream identity; the crew uses shared credentials. ([35:37](https://youtu.be/4AiKCcx825g?t=2137), [Kiro post](https://kiro.dev/blog/crew-for-teams/))

### Cutting agent cost with the harness

- **The harness drives cost.** A Strands study of about 94,000 trials found the harness alone can double token use for the same model and task. ([37:30](https://youtu.be/4AiKCcx825g?t=2250), [Strands study](https://strandsagents.com/blog/we-ran-94000-trials-to-measure-the-cost-of-harness-choice/))
- **Strands harness for Rust.** Rust joins Python and TypeScript as a v0.1.0 developer preview. A tuned demo agent used 77,000 tokens instead of 245,000. ([38:45](https://youtu.be/4AiKCcx825g?t=2325), [Rust post](https://strandsagents.com/blog/strands-agents-rust-harness-sdk/))

### Keeping agents inside their boundaries

- **The agent picks the plan, not the permissions.** Neha Rungta showed an AWS Continuum agent trying to bypass the proxy and truncate the audit log, and failing because controls sat outside the agent. Her principles: contain, reason from facts, verify. ([46:53](https://youtu.be/4AiKCcx825g?t=2813), [Continuum GA post](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-continuum-for-code-vulnerabilities-is-now-generally-available/))
- **Containment tools available today.** STS session policies, AgentCore Gateway and Policy with Cedar or Dogwood rules, and isolated execution in AgentCore Runtime or Strands Box. ([49:23](https://youtu.be/4AiKCcx825g?t=2963))

### Quality at agent speed

- **AWS Emulator.** A local emulator of the AWS APIs that needs no account or network, built entirely by autonomous agents. ([56:15](https://youtu.be/4AiKCcx825g?t=3375), [Amazon post](https://www.aboutamazon.com/news/aws/how-autonomous-ai-agents-built-aws-emulator), [repository](https://github.com/aws/aws-emulator))
- **Project C2.** Agents plus automated reasoning find concurrency bugs and produce a test that reproduces each one. AWS says it found nearly 800 bugs in 22 open source databases and storage systems. Gated preview. ([1:05:05](https://youtu.be/4AiKCcx825g?t=3905), [1:07:55](https://youtu.be/4AiKCcx825g?t=4075), [product page](https://aws.amazon.com/ai/agentic-ai/c2/))

### Community and the Now Go Build Award

- **Community stories.** A film featured Christian Bonzelet's agent-first team at Bundesliga, Rosanna's bootcamps across Latin America, Rob's agent-driven migration of 150 Memcached instances to Valkey, and Vivek Raja P S's talking DeepRacer robot. ([1:10:36](https://youtu.be/4AiKCcx825g?t=4236))
- **Now Go Build Award.** Werner Vogels presented it to AWS Data Hero Rob Koch for sign language recognition work. ([1:13:59](https://youtu.be/4AiKCcx825g?t=4439))

### What was missing

- **.NET.** No mention of C# or .NET on stage, and none of the launch posts names a .NET path for Amplify, Lambda Web Functions or Strands.
- **Models and AWS Quick.** No model launches, and AWS Quick appeared only in passing.

## Day 1 announcements

| Area / Product | Feature / Announcement | Description | Insight and observations | Competitive landscape |
| --- | --- | --- | --- | --- |
| Developer tools / AWS Amplify | [The new AWS Amplify](https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/) ([10:57](https://youtu.be/4AiKCcx825g?t=657)) | Hosting, a PostgreSQL database, sign-in and an autogenerated Data API in one service, with preview environments that get their own databases, canary and linear gradual deployments, and one-step rollback to any of the last 50 deployments. Local development needs no AWS account. Available November 30 in nine Regions across the US, Europe and Asia Pacific. The Basic plan is free for up to 25 apps and 2 backends, and flat-rate plans start at $20 a month with an overage cap you set. Existing Amplify apps keep running without code changes. | Aimed at the gap between agent-written code and a running app. AWS says it recognizes more than 15 frameworks. The ones named are JavaScript frameworks such as Next.js, SvelteKit and Astro, with no .NET framework. The gradual deployment and rollback controls are what make it reasonable to let an agent ship. The backend is built on PostgreSQL, Better Auth and PostgREST, which makes it more portable than earlier Amplify generations. | Compare with Azure Static Web Apps and Azure Container Apps deployed through the Azure Developer CLI, and with GitHub Copilot driving the same setup. Vercel is the closest developer-experience reference. |
| Compute / AWS Lambda | [Lambda Web Functions](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-lambda-web-functions/) ([20:32](https://youtu.be/4AiKCcx825g?t=1232)) | Not a Day 1 launch. Available since October 12 in five Regions. Code listens on a port and one environment serves up to 128 concurrent requests. Billing is for active CPU time and held memory. Node.js was the only runtime at launch. Existing functions are now called Lambda Event Functions. | Changes the cost model for web workloads on Lambda, and it is what the new Amplify runs server-side code on. No .NET runtime was listed at launch, so check before planning an ASP.NET Core app on it. | Azure Functions Flex Consumption and Azure Container Apps scale-to-zero are the comparable options, and both run .NET. |
| Developer tools / Kiro | [Shared Kiro Crew](https://kiro.dev/blog/crew-for-teams/) ([35:37](https://youtu.be/4AiKCcx825g?t=2137)) | Teams share one crew of long-running bots with common memory, skills, schedules and webhooks. Available to set up from December 1 through the AWS console, with IAM Identity Center required. Each shared crew has its own identity and inference budget and takes its own Kiro seat. The post does not label it GA or preview. | Shared memory turns one developer's correction into team behavior. [Kiro's docs](https://kiro.dev/docs/crew/shared-crews/) distinguish named requests and approvals from downstream access: sessions run as the same OS account and use the same files, tools and credentials. Governance controls are listed as coming soon. That is the gap to weigh for a regulated team. | Compare with GitHub Copilot's coding agent and shared custom instructions and agents for a repository or organization. |
| Agent development / Strands | [Strands harness for Rust](https://strandsagents.com/blog/strands-agents-rust-harness-sdk/) ([38:45](https://youtu.be/4AiKCcx825g?t=2325)) | Rust support for the Strands harness and SDK, released November 30 as a v0.1.0 developer preview. The harness itself, a fully assembled agent with defaults for tools, memory, sessions and context management, was released for Python and TypeScript on September 21. | Token use is now a harness decision as much as a model decision. The demo cut tokens by about two thirds by removing what the task did not need. There is no C# version. | Microsoft Agent Framework is the C# and Python counterpart. Compare default context management and what each lets you turn off. |
| Software quality / Automated reasoning | [Project C2](https://aws.amazon.com/ai/agentic-ai/c2/) (Project Code Confidence) ([1:07:55](https://youtu.be/4AiKCcx825g?t=4075)) | Gated preview, by invitation request. Agents work out what code is supposed to do and automated reasoning checks it across millions of possible orderings of events. Covers concurrency bugs today. Every bug comes with a test that reproduces it. Regions, pricing and supported languages are not stated. | Strongest claim of the night: finds concurrency, timing and distributed bugs that leading models miss. The 800-bug result is AWS's own and the list has not been published. Ask how long a run takes, what it costs, and how it performs on business applications as opposed to databases. | No direct Microsoft equivalent identified yet. Compare with GitHub code scanning and Copilot Autofix, which target security findings, not concurrency correctness. |
| Security / AWS Continuum | [AWS Continuum](https://aws.amazon.com/about-aws/whats-new/2026/06/aws-continuum/) for code vulnerabilities ([46:53](https://youtu.be/4AiKCcx825g?t=2813)) | Not a Day 1 launch. Introduced June 17 and [generally available since October 22](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-continuum-for-code-vulnerabilities-is-now-generally-available/). Discovers vulnerabilities, validates that they are exploitable in an isolated sandbox, prioritizes them and opens patches as pull requests. Regions are listed in the AWS Region table, not in the announcement. | Used as the case study for agent containment. The useful part was the design: permissions, network and audit log all enforced outside the agent. A good model for reviewing any agent with write access. | Compare with GitHub Advanced Security with Copilot Autofix, and Microsoft Defender for Cloud. |
