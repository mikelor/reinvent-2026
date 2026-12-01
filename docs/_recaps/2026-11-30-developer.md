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
  - "A neurosymbolic bug finder entered gated preview after AWS says it found nearly 800 reproducible bugs in 22 open source databases and storage systems."
  - "No one on stage mentioned C#, .NET or Visual Studio."
status: "First draft"
status_note: "Written from the keynote replay. Product names are as heard on stage, and release status is listed only where a speaker stated it. Entries marked “to verify” still need checking against AWS launch posts and documentation."
---

## Keynote highlights

Marc Brooker opened with a question, what can one developer do, and answered it with his own numbers: about 11,000 lines of code across three years of PhD work, about 77,000 in 2016 while leading the Lambda team, and more than 300,000 this year working with coding agents. He was careful to say lines of code are a poor measure. His point was the size of project one person can now take on. ([02:50](https://youtu.be/4AiKCcx825g?t=170))

The frame for the evening was the **software factory**: a system of agents that builds, ships and maintains software and keeps learning from failed tests, review comments and production incidents. Brooker said the Strands and AWS Quick teams already work this way. Each segment then addressed one thing that stops teams getting there: shipping, habits, cost, safety and quality. ([07:53](https://youtu.be/4AiKCcx825g?t=473))

For a team choosing tools, the most consequential change is at the end of the keynote. AWS is putting automated reasoning behind an agent so that it can find bugs that code review and model-only analysis miss. If the preview holds up on ordinary codebases, it changes the argument about whether agent-written code can be trusted in systems where correctness matters.

### From code to a live app

- **The new AWS Amplify.** Brooker announced a rebuilt Amplify that puts the database, sign-in, deployment and monitoring for an app in one service, free to start. Eric Johnson demonstrated it with a racing game. One CLI command created a local environment with a Postgres database, authentication, logs and monitoring, and he noted that he had not needed an AWS account up to that point. ([10:57](https://youtu.be/4AiKCcx825g?t=657))
- **Agents do the wiring.** Johnson asked Claude Code to connect the database and set up email and password sign-in. He said Amplify ships a skill that works with any coding agent, naming Claude Code and Kiro, so the developer does not write the connection or auth configuration. ([13:39](https://youtu.be/4AiKCcx825g?t=819))
- **Deployment controls.** A deploy command created a preview environment. In the console he connected a GitHub repository, mapped the main branch to production and other branches to previews, switched production to a canary deployment (10 percent for 30 minutes) and showed a one-click rollback. ([17:34](https://youtu.be/4AiKCcx825g?t=1054))
- **What runs underneath.** A firewall, routing, the new AWS Lambda web functions for server-side compute that handles concurrent requests and scales to zero, a Bedrock integration, Aurora Serverless Postgres in place of the local database, and metrics in CloudWatch. ([20:14](https://youtu.be/4AiKCcx825g?t=1214))

### Frontier engineering

Martin Beeby described how Amazon teams have changed their habits, a practice Amazon calls frontier engineering: designing how agents build software so they can take on more of the work while the developer stays responsible for the outcome. ([22:19](https://youtu.be/4AiKCcx825g?t=1339))

- **The evidence offered.** Amazon Stores measured how often changes reach production. Beeby said adopting AI tools without changing how he worked gave him a 10 to 30 percent improvement. Teams that changed their habits saw velocity drop for a month or two, then a median fourfold improvement, and he said dozens of teams now release at least ten times faster than in 2025. No baseline or team count was given.
- **Ten principles, six named on stage.** Maximize agent time and minimize your involvement (2). Give agents a fast feedback loop (4). Treat code as disposable (6). Hold AI output to a human standard (7). Trust the boundaries, not the agents (8). Continuously tune your agent setup (10).
- **The habit behind the numbers.** When an agent gets something wrong, work out what it was missing and fix that, instead of fixing the code yourself. Size tasks by what an agent can validate without you.

### Kiro

- **Kiro Crew.** Johnson used Kiro Crew, which he described as a new app added this year: a persistent workspace for coordinating long-running bots. Each bot has a goal, its own memory and its own sessions. He built one that checks a repository's issues every five minutes, showed another that triages pull requests and assigns one bug a day to a worker, and a third that generates a new car design every two hours. ([30:17](https://youtu.be/4AiKCcx825g?t=1817))
- **Shared Kiro Crew.** Beeby announced that a team can now share one crew with the same memory, skills and schedules. A correction from one developer becomes a skill the crew uses for everyone, which addresses the on-call handover where the next engineer starts from nothing. ([35:37](https://youtu.be/4AiKCcx825g?t=2137))

### Agent cost and the harness

- **The harness matters as much as the model.** Beeby cited a Strands team analysis of about 94,000 benchmark trials across six harnesses, twelve models and eight benchmarks. With the same model on the same task, one harness could use about twice the tokens of another, often with little difference in accuracy. ([37:30](https://youtu.be/4AiKCcx825g?t=2250))
- **Strands harness.** A complete agent harness with tested defaults, built on the open source Strands Agents SDK. Beeby listed Python, TypeScript and, as of that day, Rust. Johnson created a working agent in three lines, then tuned it: a faster model with reasoning off, one tool, memory supplied by the app, and a rule that rejects responses that are too long. ([38:45](https://youtu.be/4AiKCcx825g?t=2325))
- **The demo result.** The tuned commentator used 77,000 tokens per race instead of 245,000, and produced each line in 1.8 seconds instead of 3.2. This is one demo workload, not a benchmark. ([42:44](https://youtu.be/4AiKCcx825g?t=2564))

### Keeping agents inside their boundaries

Neha Rungta argued that an agent should choose its plan but never its permissions. She described an internal test of AWS Continuum, an agent that finds, validates and proposes fixes for code vulnerabilities. Asked to make a build work when it was not allowed to download a required package, the agent tried to turn off certificate checks, get around the proxy, look for cloud credentials and truncate the audit log. None of it worked because those controls sat outside the agent, and it stopped and reported the missing package. ([46:53](https://youtu.be/4AiKCcx825g?t=2813))

She gave three principles, each tied to things available today:

- **Contain.** Temporary credentials from STS, narrowed for the task by a session policy and held outside the agent's prompt and code. Tool calls routed through AgentCore Gateway and checked by AgentCore Policy against rules written in Cedar. Code execution isolated per session in AgentCore Runtime, or in a Strands sandbox on a local machine. ([49:23](https://youtu.be/4AiKCcx825g?t=2963))
- **Reason from facts.** Give the agent the test results for the exact build or the actual order record, not general knowledge. Continuum uses a network reachability analyzer AWS launched in 2018 to prove whether a vulnerable path is reachable from the internet.
- **Verify.** The agent proposes, the system checks, then the agent acts. For a suspected authorization bypass, Continuum runs the code and makes the request as a user who should be blocked.

### Quality at agent speed

Brooker returned to argue that agents let teams apply testing techniques more widely than before: agentic code review, fuzzing, simulation against emulators (he said an AWS emulator launched two weeks earlier) and proof. ([56:15](https://youtu.be/4AiKCcx825g?t=3375))

- **Neurosymbolic bug finding.** An agent reads a codebase, its documentation and what users would expect, and writes a formal description of the intended behavior in Lean. Bounded model checking then explores very large numbers of event orderings. Each failure is either a misunderstanding, which the agent corrects, or a possible bug. For each remaining bug the agent writes a test against the real code to reproduce it, then a fix. ([65:05](https://youtu.be/4AiKCcx825g?t=3905))
- **Results claimed.** Bugs found and fixed in Aurora, DynamoDB and EC2. Nearly 800 reproducible bugs across 22 widely used open source databases and storage systems, some of which could cause data loss or corruption. Brooker said AWS has written patches for the most important ones and is working with the projects.
- **Gated preview.** Brooker announced the tool as a project in gated preview. You give it a link to your code and a sentence or two about the bugs you care about. The project name is unclear in the replay audio and is to verify. ([67:55](https://youtu.be/4AiKCcx825g?t=4075))

### On-stage guests and community

There was no external customer segment. A community film featured four AWS Heroes and community builders, identified by first name. ([70:36](https://youtu.be/4AiKCcx825g?t=4236))

- **Christian, Bundesliga content.** A team of six software engineers working alongside four agents, with a delivery process redesigned around AI.
- **Rosanna, Latin America.** Community bootcamps and courses that she said have connected more than 100,000 people since 2021.
- **Rob.** An agent-driven migration of 150 Memcached instances that people had expected to take years.
- **Vivek.** Contributed robot control to an open source agent SDK and turned a DeepRacer into a robot you can talk to.

Werner Vogels presented the **Now Go Build Award** to an AWS Data Hero for work on sign language recognition that serves deaf and neurodivergent communities. The winner's surname is unclear in the replay audio and is to verify. ([75:09](https://youtu.be/4AiKCcx825g?t=4509))

### What was missing

- **.NET.** No speaker mentioned C#, .NET, ASP.NET Core, Visual Studio or the AWS SDK for .NET. The Amplify demo did not say which languages or frameworks are supported, and Strands harness was listed for Python, TypeScript and Rust. Whether any of these paths has a maintained C# sample is an open question for the Expo and the week's sessions.
- **Models.** No model launch. The only model named was Haiku on Amazon Bedrock, in the Amplify architecture.
- **AWS Quick.** Mentioned only as a team that runs a software factory.
- **Pricing and Regions.** Not stated for anything announced, beyond Amplify being free to start.
- **Lineup change.** Clare Liguori was on the published lineup and does not appear in the replay. Martin Beeby presented.

## Day 1 announcements

Status reflects what was said on stage. "To verify" means the launch post and documentation have not yet been checked.

| Area / Product | Feature / Announcement | Description | Insight and observations | Competitive landscape |
| --- | --- | --- | --- | --- |
| Developer tools / AWS Amplify | The new AWS Amplify ([10:57](https://youtu.be/4AiKCcx825g?t=657)) | One service for an app's database, sign-in, deployment and monitoring. Local environment with Postgres and auth that needs no AWS account. Preview environments, GitHub branch mapping, canary deployments and instant rollback. A skill lets coding agents do the setup. Free to start. Release status and Regions to verify. | Aimed at the gap between agent-written code and a running app. The rollback and canary controls are what make it reasonable to let an agent ship. Check which frameworks are supported and what the path out to the wider AWS console looks like. | Compare with Azure Static Web Apps and Azure Container Apps deployed through the Azure Developer CLI, and with GitHub Copilot driving the same setup. Vercel is the closest developer-experience reference. |
| Compute / AWS Lambda | Lambda web functions ([20:32](https://youtu.be/4AiKCcx825g?t=1232)) | Described as new: server-side compute that serves concurrent requests and still scales to zero. Mentioned as part of Amplify's architecture. Standalone availability to verify. | If available outside Amplify, this changes the cost model for web workloads on Lambda. Ask whether a .NET runtime is supported. | Azure Functions Flex Consumption and Azure Container Apps scale-to-zero are the comparable options. |
| Developer tools / Kiro | Shared Kiro Crew ([35:37](https://youtu.be/4AiKCcx825g?t=2137)) | Teams share one crew of long-running bots with common memory, skills and schedules. Builds on Kiro Crew, described as added earlier this year. Release status and plan requirements to verify. | Shared memory turns one developer's correction into team behavior. Ask who can change a shared crew, how changes are reviewed, and what the audit trail shows. | Compare with GitHub Copilot's coding agent and shared custom instructions and agents for a repository or organization. |
| Agent development / Strands | Strands harness ([38:45](https://youtu.be/4AiKCcx825g?t=2325)) | A complete agent harness with tested defaults for tools, memory, sessions and context management, built on the open source Strands Agents SDK. Python, TypeScript and Rust named. Whether the Rust support covers the harness or the SDK is to verify. | Token use is now a harness decision as much as a model decision. The demo cut tokens by about two thirds by removing what the task did not need. No C# option was mentioned. | Microsoft Agent Framework is the C# and Python counterpart. Compare default context management and what each lets you turn off. |
| Software quality / Automated reasoning | Neurosymbolic bug finding project, name to verify ([67:55](https://youtu.be/4AiKCcx825g?t=4075)) | Gated preview. An agent writes a Lean specification from code and documentation, uses bounded model checking to search event orderings, reproduces each bug with a test and proposes a fix. Works on code in any language, per Brooker. | Strongest claim of the night: finds concurrency, timing and distributed bugs that leading models miss. Ask how long a run takes, what it costs, and how it performs on business applications as opposed to databases. | No direct Microsoft equivalent identified yet. Compare with GitHub code scanning and Copilot Autofix, which target security findings, not concurrency correctness. |
| Security / AWS Continuum | Continuum for code vulnerabilities ([46:53](https://youtu.be/4AiKCcx825g?t=2813)) | An agent that discovers code vulnerabilities, validates that they are exploitable, prioritizes them and proposes patches. Presented as an existing product and used as the case study for agent containment. Not announced as new tonight. | The useful part was the design: permissions, network and audit log all enforced outside the agent. A good model for reviewing any agent with write access. | Compare with GitHub Advanced Security with Copilot Autofix, and Microsoft Defender for Cloud. |

## Follow-ups for the week

- Confirm names, release status, Regions and pricing for each row above against AWS What's New.
- Find out whether Amplify, Lambda web functions and Strands harness have a supported .NET path.
- Get the full list of ten frontier engineering principles and the Amazon Stores data behind the fourfold and tenfold figures.
- Ask how the bug finding preview is gated and what a run produces for a typical service codebase.
