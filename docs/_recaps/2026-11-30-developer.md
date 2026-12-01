---
title: "Developer Keynote: software factories, a new Amplify and a bug finder that writes proofs"
permalink: /recaps/2026-11-30-developer/
date: 2026-11-30
day: 1
when: "Monday, November 30, 7:30 p.m. PT"
venue: "The Venetian, Las Vegas"
speakers: "Marc Brooker, Eric Johnson, Martin Beeby, Neha Rungta, with Werner Vogels presenting the Now Go Build Award"
replay: "https://youtu.be/4AiKCcx825g"
summary: "AWS spent the night on how developers hand more work to agents without losing control of quality: a rebuilt Amplify for getting agent-written apps live, shared Kiro crews for teams, a default agent harness from Strands, and a gated preview that pairs models with automated reasoning to find concurrency bugs."
headlines:
  - "A new AWS Amplify takes an app from local development to canary deployments, with a skill that coding agents use to wire up the database and sign-in."
  - "Kiro Crew can now be shared, so a team works with one set of long-running bots, memory and skills."
  - "Project C2, a neurosymbolic bug finder, entered gated preview. AWS says it found about 800 reproducible bugs in 22 open source databases and storage systems."
  - "No one on stage mentioned C#, .NET or Visual Studio."
alt_url: /recaps/2026-11-30-developer-summary/
alt_label: "Read the short summary"
status: "Checked December 1"
status_note: "Names, dates, Regions and release status were checked against AWS, Kiro and Strands launch posts on December 1. Where a launch post does not confirm something shown on stage, the text says so. Comparisons with Microsoft and GitHub products are the author's reading, not vendor claims."
---

## What matters for us

- **Modernization.** The new Amplify makes agent-written web apps easier to ship and roll back. Treat the demo as a reference for deployment controls; it did not establish a path for existing .NET workloads.
- **Team agents.** Shared Kiro Crew gives a team common memory and skills. For a pilot, connect only resources everyone may access and verify who approved an action versus which identity actually executed it.
- **Cost and quality.** Compare agent setups on the same task and acceptance checks. Count retries and human review before drawing conclusions from token savings alone.

## Keynote highlights

Marc Brooker opened with a question, what can one developer do, and answered it with his own numbers: about 11,000 lines of code across three years of PhD work, about 77,000 in 2016 while leading the Lambda team, and more than 300,000 this year working with coding agents. He was careful to say lines of code are a poor measure. His point was the size of project one person can now take on. ([02:50](https://youtu.be/4AiKCcx825g?t=170))

The frame for the evening was the **software factory**: a system of agents that builds, ships and maintains software and keeps learning from failed tests, review comments and production incidents. Brooker said the Strands and AWS Quick teams already work this way. Each segment then addressed one thing that stops teams getting there: shipping, habits, cost, safety and quality. ([07:53](https://youtu.be/4AiKCcx825g?t=473))

For a team choosing tools, the most consequential change is at the end of the keynote. AWS is putting automated reasoning behind an agent so that it can find bugs that code review and model-only analysis miss. If the preview holds up on ordinary codebases, it changes the argument about whether agent-written code can be trusted in systems where correctness matters.

### From code to a live app

- **The new AWS Amplify.** Brooker announced a rebuilt Amplify that puts the database, sign-in, deployment and monitoring for an app in one service, free to start. Eric Johnson demonstrated it with a racing game. One CLI command (`aws amplifygen3 local init --type fullstack`) created a local environment with a Postgres database, authentication, logs and monitoring, and he noted that he had not needed an AWS account up to that point. AWS's launch post, dated the same day, says Amplify is available now in nine Regions with a free Basic plan, and the documentation confirms that the local commands need no AWS account or credentials. ([10:57](https://youtu.be/4AiKCcx825g?t=657), [launch post](https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/), [local development docs](https://docs.aws.amazon.com/amplify/latest/userguide/backend-local.html))
- **Agents do the wiring.** Johnson asked Claude Code to connect the database and set up email and password sign-in. He said Amplify ships a skill that works with any coding agent, naming Claude Code and Kiro, so the developer does not write the connection or auth configuration. The launch post attributes these skills to the Agent Toolkit for AWS. ([13:39](https://youtu.be/4AiKCcx825g?t=819))
- **Deployment controls.** A deploy command created a preview environment. In the console he connected a GitHub repository, mapped the main branch to production and other branches to previews, switched production to a canary deployment (10 percent for 30 minutes) and showed a one-click rollback. The documentation confirms all of this. Production and custom environments can use a canary preset (10 percent of traffic for 5, 15 or 30 minutes) or a linear preset (10 percent more every 1, 3 or 10 minutes), and Amplify keeps the last 50 successful deployments of each environment for rollback. ([17:34](https://youtu.be/4AiKCcx825g?t=1054), [gradual deployments docs](https://docs.aws.amazon.com/amplify/latest/userguide/deploy-your-app-gradual-deployments.html))
- **What runs underneath.** A firewall, routing, AWS Lambda Web Functions for server-side compute that handles concurrent requests and scales to zero, a Bedrock integration, Aurora Serverless Postgres in place of the local database, and metrics in CloudWatch. Johnson called Lambda Web Functions new, but they launched on October 12. ([20:14](https://youtu.be/4AiKCcx825g?t=1214), [Lambda launch post](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-lambda-web-functions/))

### Frontier engineering

Martin Beeby described how Amazon teams have changed their habits, a practice Amazon calls frontier engineering: designing how agents build software so they can take on more of the work while the developer stays responsible for the outcome. ([22:19](https://youtu.be/4AiKCcx825g?t=1339))

- **The evidence offered.** Amazon Stores measured how often changes reach production. Beeby said adopting AI tools without changing how he worked gave him a 10 to 30 percent improvement. Teams that changed their habits saw velocity drop for a month or two, then a median fourfold improvement, and he said dozens of teams now release at least ten times faster than in 2025. No baseline or team count was given, and the published principles do not include these figures.
- **Ten principles, six named on stage.** Maximize agent time and minimize your involvement (2). Give agents a fast feedback loop (4). Treat code as disposable (6). Hold AI output to a human standard (7). Trust the boundaries, not the agents (8). Continuously tune your agent setup (10). The four not covered, as published on AWS Builder Center in September: you are an architect, not a coder (1), maintain a codebase for agents (3), direction is what really matters (5), and use agents across the entire development lifecycle (9). The published wording differs slightly from the stage wording. ([full list](https://builder.aws.com/content/3JHZYGy4UXCAxKkRib0vPJ5PhoO/the-10-principles-of-frontier-engineering))
- **The habit behind the numbers.** When an agent gets something wrong, work out what it was missing and fix that, instead of fixing the code yourself. Size tasks by what an agent can validate without you.

### Kiro

- **Kiro Crew.** Johnson used Kiro Crew, which he described as a new app added this year: a persistent workspace for coordinating long-running bots. Each bot has a goal, its own memory and its own sessions. He built one that checks a repository's issues every five minutes, showed another that triages pull requests and assigns one bug a day to a worker, and a third that generates a new car design every two hours. ([30:17](https://youtu.be/4AiKCcx825g?t=1817))
- **Shared Kiro Crew.** Beeby announced that a team can now share one crew with the same memory, skills and schedules. A correction from one developer becomes a skill the crew uses for everyone, which addresses the on-call handover where the next engineer starts from nothing. ([35:37](https://youtu.be/4AiKCcx825g?t=2137))
- **What the documentation adds.** Kiro's post says teams can set up a shared crew starting December 1. Each shared crew has its own identity, inference budget and Kiro seat, and setup requires IAM Identity Center. Requests, corrections and approvals are recorded against the person who made them, while actions in tools such as GitHub run as the crew's account. In this release everyone added to a crew has the same access, with no per-person permissions, and Kiro says its governance controls are coming to shared crews soon. ([Kiro post](https://kiro.dev/blog/crew-for-teams/), [docs](https://kiro.dev/docs/crew/shared-crews/))

### Agent cost and the harness

- **The harness matters as much as the model.** Beeby cited a Strands team analysis of about 94,000 benchmark trials across six harnesses, twelve models and eight benchmarks. With the same model on the same task, one harness could use about twice the tokens of another, often with little difference in accuracy. The study was published in October. ([37:30](https://youtu.be/4AiKCcx825g?t=2250), [Strands post](https://strandsagents.com/blog/we-ran-94000-trials-to-measure-the-cost-of-harness-choice/))
- **Strands harness.** A complete agent harness with tested defaults, built on the open source Strands Agents SDK. It is not new: it was released for Python and TypeScript on September 21. The news was Rust, released the same day as the keynote as a v0.1.0 developer preview covering both the harness and the SDK. ([Rust post](https://strandsagents.com/blog/strands-agents-rust-harness-sdk/)) Johnson created a working agent in three lines, then tuned it: a faster model with reasoning off, one tool, memory supplied by the app, and a rule that rejects responses that are too long. ([38:45](https://youtu.be/4AiKCcx825g?t=2325))
- **The demo result.** The tuned commentator used 77,000 tokens per race instead of 245,000, and produced each line in 1.8 seconds instead of 3.2. This is one demo workload, not a benchmark. ([42:44](https://youtu.be/4AiKCcx825g?t=2564))

### Keeping agents inside their boundaries

Neha Rungta argued that an agent should choose its plan but never its permissions. She described an internal test of AWS Continuum, the security service AWS introduced in June. Its code vulnerabilities capability, generally available since October 22, finds, validates and proposes fixes for vulnerabilities. Asked to make a build work when it was not allowed to download a required package, the agent tried to turn off certificate checks, get around the proxy, look for cloud credentials and truncate the audit log. None of it worked because those controls sat outside the agent, and it stopped and reported the missing package. ([46:53](https://youtu.be/4AiKCcx825g?t=2813))

She gave three principles, each tied to things available today:

- **Contain.** Temporary credentials from STS, narrowed for the task by a session policy and held outside the agent's prompt and code. Tool calls routed through AgentCore Gateway and checked by AgentCore Policy against rules written in Cedar or Dogwood. Code execution isolated per session in AgentCore Runtime, or in Strands Box on a local machine. ([49:23](https://youtu.be/4AiKCcx825g?t=2963))
- **Reason from facts.** Give the agent the test results for the exact build or the actual order record, not general knowledge. Continuum uses a network reachability analyzer AWS launched in 2018 to prove whether a vulnerable path is reachable from the internet.
- **Verify.** The agent proposes, the system checks, then the agent acts. For a suspected authorization bypass, Continuum runs the code and makes the request as a user who should be blocked.

### Quality at agent speed

Brooker returned to argue that agents let teams apply testing techniques more widely than before: agentic code review, fuzzing, simulation against emulators and proof. The emulator he mentioned is AWS Emulator, published November 11: an open source local emulator of the AWS APIs that needs no AWS account, credentials or network connection. Amazon says autonomous agents wrote all of its code. Its documentation says not to use it for production workloads or security testing. ([Amazon post](https://www.aboutamazon.com/news/aws/how-autonomous-ai-agents-built-aws-emulator), [repository](https://github.com/aws/aws-emulator)) ([56:15](https://youtu.be/4AiKCcx825g?t=3375))

- **Neurosymbolic bug finding.** An agent reads a codebase, its documentation and what users would expect, and writes a formal description of the intended behavior in Lean. Bounded model checking then explores very large numbers of event orderings. Each failure is either a misunderstanding, which the agent corrects, or a possible bug. For each remaining bug the agent writes a test against the real code to reproduce it, then a fix. ([1:05:05](https://youtu.be/4AiKCcx825g?t=3905))
- **Results claimed.** Bugs found and fixed in Aurora, DynamoDB and EC2. Nearly 800 reproducible bugs across 22 widely used open source databases and storage systems, some of which could cause data loss or corruption. Brooker said AWS has written patches for the most important ones and is working with the projects. Amazon's news post says "over 800". AWS has not published the list of projects or bugs.
- **Project C2, in gated preview.** Brooker announced the tool as Project C2, short for Project Code Confidence. You give it a link to your code and a sentence or two about the bugs you care about. AWS's product page says it covers concurrency bugs today, with more bug types and reasoning techniques to come, and that every bug comes with a test that reproduces it. Access is by invitation request. Regions, pricing and supported languages are not stated, and the page does not mention the proposed fixes described on stage. ([1:07:55](https://youtu.be/4AiKCcx825g?t=4075), [product page](https://aws.amazon.com/ai/agentic-ai/c2/))

### On-stage guests and community

There was no external customer segment. A community film featured four community members. ([1:10:36](https://youtu.be/4AiKCcx825g?t=4236))

- **Christian Bonzelet, Bundesliga content.** A team of six software engineers working alongside four agents, with a delivery process redesigned around AI.
- **Rosanna, Latin America.** Community bootcamps and courses that she said have connected more than 100,000 people since 2021.
- **Rob.** An agent-driven migration of 150 Memcached instances to Valkey that people had expected to take years.
- **Vivek Raja P S.** Contributed robot control to an open source agent SDK and turned a DeepRacer into a robot you can talk to.

Werner Vogels presented the **Now Go Build Award** to AWS Data Hero Rob Koch for work on sign language recognition that serves deaf and neurodivergent communities. ([1:13:59](https://youtu.be/4AiKCcx825g?t=4439))

### What was missing

- **.NET.** No speaker mentioned C#, .NET, ASP.NET Core, Visual Studio or the AWS SDK for .NET, and the launch posts do not close the gap. Amplify's post names Next.js, SvelteKit and Astro. Lambda Web Functions launched with Node.js only. Strands harness covers Python, TypeScript and Rust. None of the pages checked mentions a C# or .NET path.
- **Models.** No model launch. The only model named was Haiku on Amazon Bedrock, in the Amplify architecture.
- **AWS Quick.** Mentioned only as a team that runs a software factory.
- **Pricing and Regions.** Not stated on stage beyond Amplify being free to start. The launch posts fill in Amplify (free Basic plan, flat-rate plans from $20 a month, and an overage cap you set) and shared Kiro Crew. Project C2 has neither.
- **Lineup change.** Clare Liguori was on the published lineup and does not appear in the replay. Martin Beeby presented.

## Day 1 announcements

Status is from the linked launch posts, checked December 1. Where a post does not use the words "generally available" or "preview", the wording below follows the post.

| Area / Product | Feature / Announcement | Description | Insight and observations | Competitive landscape |
| --- | --- | --- | --- | --- |
| Developer tools / AWS Amplify | [The new AWS Amplify](https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/) ([10:57](https://youtu.be/4AiKCcx825g?t=657)) | Hosting, a PostgreSQL database, sign-in and an autogenerated Data API in one service, with preview environments that get their own databases, canary and linear gradual deployments, and one-step rollback to any of the last 50 deployments. Local development needs no AWS account. Available November 30 in nine Regions across the US, Europe and Asia Pacific. The Basic plan is free for up to 25 apps and 2 backends, and flat-rate plans start at $20 a month with an overage cap you set. Existing Amplify apps keep running without code changes. | Aimed at the gap between agent-written code and a running app. AWS says it recognizes more than 15 frameworks. The ones named are JavaScript frameworks such as Next.js, SvelteKit and Astro, with no .NET framework. The gradual deployment and rollback controls are what make it reasonable to let an agent ship. The backend is built on PostgreSQL, Better Auth and PostgREST, which makes it more portable than earlier Amplify generations. | Compare with Azure Static Web Apps and Azure Container Apps deployed through the Azure Developer CLI, and with GitHub Copilot driving the same setup. Vercel is the closest developer-experience reference. |
| Compute / AWS Lambda | [Lambda Web Functions](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-lambda-web-functions/) ([20:32](https://youtu.be/4AiKCcx825g?t=1232)) | Not a Day 1 launch. Available since October 12 in five Regions. Code listens on a port and one environment serves up to 128 concurrent requests. Billing is for active CPU time and held memory. Node.js was the only runtime at launch. Existing functions are now called Lambda Event Functions. | Changes the cost model for web workloads on Lambda, and it is what the new Amplify runs server-side code on. No .NET runtime was listed at launch, so check before planning an ASP.NET Core app on it. | Azure Functions Flex Consumption and Azure Container Apps scale-to-zero are the comparable options, and both run .NET. |
| Developer tools / Kiro | [Shared Kiro Crew](https://kiro.dev/blog/crew-for-teams/) ([35:37](https://youtu.be/4AiKCcx825g?t=2137)) | Teams share one crew of long-running bots with common memory, skills, schedules and webhooks. Available to set up from December 1 through the AWS console, with IAM Identity Center required. Each shared crew has its own identity and inference budget and takes its own Kiro seat. The post does not label it GA or preview. | Shared memory turns one developer's correction into team behavior. [Kiro's docs](https://kiro.dev/docs/crew/shared-crews/) distinguish named requests and approvals from downstream access: sessions run as the same OS account and use the same files, tools and credentials. Governance controls are listed as coming soon. That is the gap to weigh for a regulated team. | Compare with GitHub Copilot's coding agent and shared custom instructions and agents for a repository or organization. |
| Agent development / Strands | [Strands harness for Rust](https://strandsagents.com/blog/strands-agents-rust-harness-sdk/) ([38:45](https://youtu.be/4AiKCcx825g?t=2325)) | Rust support for the Strands harness and SDK, released November 30 as a v0.1.0 developer preview. The harness itself, a fully assembled agent with defaults for tools, memory, sessions and context management, was released for Python and TypeScript on September 21. | Token use is now a harness decision as much as a model decision. The demo cut tokens by about two thirds by removing what the task did not need. There is no C# version. | Microsoft Agent Framework is the C# and Python counterpart. Compare default context management and what each lets you turn off. |
| Software quality / Automated reasoning | [Project C2](https://aws.amazon.com/ai/agentic-ai/c2/) (Project Code Confidence) ([1:07:55](https://youtu.be/4AiKCcx825g?t=4075)) | Gated preview, by invitation request. Agents work out what code is supposed to do and automated reasoning checks it across millions of possible orderings of events. Covers concurrency bugs today. Every bug comes with a test that reproduces it. Regions, pricing and supported languages are not stated. | Strongest claim of the night: finds concurrency, timing and distributed bugs that leading models miss. The 800-bug result is AWS's own and the list has not been published. Ask how long a run takes, what it costs, and how it performs on business applications as opposed to databases. | No direct Microsoft equivalent identified yet. Compare with GitHub code scanning and Copilot Autofix, which target security findings, not concurrency correctness. |
| Security / AWS Continuum | [AWS Continuum](https://aws.amazon.com/about-aws/whats-new/2026/06/aws-continuum/) for code vulnerabilities ([46:53](https://youtu.be/4AiKCcx825g?t=2813)) | Not a Day 1 launch. Introduced June 17 and [generally available since October 22](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-continuum-for-code-vulnerabilities-is-now-generally-available/). Discovers vulnerabilities, validates that they are exploitable in an isolated sandbox, prioritizes them and opens patches as pull requests. Regions are listed in the AWS Region table, not in the announcement. | Used as the case study for agent containment. The useful part was the design: permissions, network and audit log all enforced outside the agent. A good model for reviewing any agent with write access. | Compare with GitHub Advanced Security with Copilot Autofix, and Microsoft Defender for Cloud. |

## Follow-ups for the week

- Check which Amplify plan gradual deployments need, and whether they are available on the free Basic plan.
- Ask whether Amplify, Lambda Web Functions or Strands harness has a .NET path planned. None of the launch posts mentions one.
- Ask for the Amazon Stores data behind the fourfold and tenfold figures.
- Ask how the Project C2 preview is gated, which languages it supports, and what a run produces for a typical service codebase.
- Try AWS Emulator against the .NET reference workload and note which services it covers.
