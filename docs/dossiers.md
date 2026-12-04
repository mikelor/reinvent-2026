---
title: Product dossiers
permalink: /dossiers/
summary: "Where each product stood going into the conference and the questions this report is trying to answer about it. Conference changes are added as they are verified."
updated: "December 3, 2026"
---

Baseline as of November 24, 2026. For each change, the aim is to record release status, Regions, prerequisites, pricing basis, who benefits, and what still needs a test.

## AWS Quick

**Baseline.** AWS renamed Amazon Quick to AWS Quick on November 9. Older references use Amazon Quick or Amazon Quick Suite. The Microsoft 365 add-ins for Word, Excel, PowerPoint and Outlook reached GA in August. November updates covered the browser experience, updated Office add-ins, building and running flows from chat, and multi-agent orchestration. [Rename](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-quick-aws-quick/), [Microsoft 365 add-ins](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-quick-microsoft-365-extensions-generally-available/), [November web update](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-launches-new-web-experience-updated-browser-extension-microsoft-365-add-ins/), [Flows and orchestration](https://aws.amazon.com/blogs/machine-learning/new-in-aws-quick-more-capable-flows-an-updated-web-experience-and-agents-that-work-together/)

**Open questions.** How does in-app task completion compare with Microsoft 365 Copilot, and agent authoring with Copilot Studio? What do live permissions, action approvals, audit, sharing, deployment and entitlements look like? How much of the value comes from cross-application context versus Office-native editing?

**Nov 30, Developer Keynote.** Quick was mentioned only as one of the AWS teams, with Strands, that already runs as a software factory, where agents pick up work from failed tests, review comments and production incidents. No Quick announcement. [Recap]({{ '/recaps/2026-11-30-developer/' | relative_url }})

**Dec 1, CEO Keynote.** Quick Docs, Quick Sheets and Quick Slides were announced as AI-native documents, spreadsheets and presentations where agents edit alongside people with tracked changes and live data links. Garman presented them as native in Quick today, but Quick Docs preview starts in December and Sheets and Slides previews in January 2027. Quick can now use the context graph from AWS Context, in N. Virginia, Oregon and Ireland. A Kiro integration with a shared Kiro and Quick credit pool, proactive follow-ups and an industry catalog are in preview. Every attendee was offered six months of Quick free. Allianz said about 100,000 employees use AllianzGPT on Quick. [Recap]({{ '/recaps/2026-12-01-ceo/' | relative_url }}), [Quick post](https://www.aboutamazon.com/news/aws/aws-quick-ai-for-work), [Quick Docs preview](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-docs-preview/), [Context in Quick](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-in-aws-quick/), [Kiro integration](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-kiro-integration-shared-license/)

**Hands-on, Dec 1.** In the Windows desktop app, Microsoft 365 is not one connector: Outlook, OneDrive, SharePoint, Teams and OneNote each connect separately with their own Microsoft sign-in, and a tenant admin may need to approve them. The Quick sign-in and the Microsoft sign-ins are independent. Local files are read only from folders you add, and only while the desktop app runs. The app is branded Amazon Quick, while launch posts say AWS Quick.

**Next test.** When the previews open, run the same document and spreadsheet task in Quick and in Microsoft 365 Copilot, and compare what the agent can edit, what a reviewer approves, and the cost.

**Dec 2, Data and AI Keynote.** Users delegated more than 140 million tasks to Quick in 2026, and Quick has handled tens of billions of requests. Quick for industries, posted November 29, is in preview for seven industries, presented on stage with life sciences. Swami Sivasubramanian described Quick researching an evening Slack debate overnight and leaving him a slide by morning. Cox Automotive's finance team cut a three-day CFO deck to an hour with Quick. [Recap]({{ '/recaps/2026-12-02-data-ai/' | relative_url }}), [Quick for industries](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-for-industry-verticals-preview/)

**Dec 2, Partner Keynote.** Salesforce's plugin for Quick, in beta, lets Quick agents work in Salesforce records within existing permissions, and Tableau and Informatica plugins are generally available. Ruba Borno said more than 40 ISVs have integrated with Quick. Matt Yanchyshyn ran the partner seller workflow in Quick: listing drafts, lead insights, co-sell plans and renewal risk. [Recap]({{ '/recaps/2026-12-02-partner/' | relative_url }}), [Salesforce post](https://www.salesforce.com/news/stories/salesforce-aws-trusted-business-context-for-ai/)

**Dec 3, Technical Innovations Keynote.** Quick was not mentioned. [Recap]({{ '/recaps/2026-12-03-technical-innovations/' | relative_url }})

**Expo floor, Dec 3.** Conversations at the AWS Quick booths, as told by booth staff and not yet checked against documentation:

- **Pricing.** Individual and Enterprise tiers. Enterprise is priced per user per month plus an infrastructure fee of about $250 a month per account, with no annual commitment. The fee is not confirmed on the pricing page.
- **Trial.** Staff believed the six-month attendee trial is the middle tier, with agents, chats and flows. Sharing works only with people who also have a subscription.
- **Identity and connectors.** Quick can use Microsoft Entra ID for sign-in, which staff said many customers do. More than 100 native connectors, with custom API or MCP connectors for anything else.
- **Admin.** Built-in user and usage analytics, CloudTrail and CloudWatch for fuller observability, admin rules to turn features on and off, and a run view with step-level detail. Runs are billed by run time.
- **Building.** Agents, flows, skills and apps are built through chat, with voice input, and existing skills, for example from Claude Code, can be imported. A drag-and-drop flow builder is "coming very soon."
- **Industry bundles.** Found under Customize in the trial. No travel or hospitality bundle, which matches the seven industries in the launch post.

**Next test.** In the trial, set up Entra ID sign-in, turn on CloudTrail, and confirm Enterprise pricing and the infrastructure fee before budgeting.

## Amazon Bedrock AgentCore

**Baseline.** AgentCore supports deployment and operation of custom agents. AWS published a C# hosting path with `AWS.AgentCore.Hosting` in August. Runtime V2 became the default for new runtimes where supported in November, and the managed harness added Strands defaults and lifecycle hooks. OpenAI-powered Bedrock Managed Agents is a distinct preview path as of this baseline. [C# deployment](https://aws.amazon.com/blogs/developer/building-and-deploying-net-ai-agents-with-amazon-bedrock-agentcore/), [Runtime V2](https://aws.amazon.com/about-aws/whats-new/2026/11/new-agentcore-runtime-default/), [harness update](https://aws.amazon.com/blogs/machine-learning/amazon-bedrock-agentcore-harness-adds-strands-harness-defaults-built-in-tools-and-lifecycle-hooks/), [Managed Agents preview](https://aws.amazon.com/about-aws/whats-new/2026/09/bedrock-managed-agents-preview/)

**Open questions.** For a C# agent, what are the supported framework, packaging and regional requirements? Where does state live, how do tools get credentials, what telemetry is available, how is policy evaluated, and what does migration from an existing runtime take? How does this compare with Foundry Agent Service?

**Nov 30, Developer Keynote.** AgentCore Gateway, Policy (with rules in Cedar or Dogwood) and Runtime session isolation were presented as the containment layer for agents. Nothing new was announced for AgentCore itself. [Recap]({{ '/recaps/2026-11-30-developer/' | relative_url }})

**Dec 1, CEO Keynote.** AgentCore has tens of thousands of customers, who deployed twice as many agents in the last three months as in the previous nine. Garman's trust in depth framework added controls around it:

- **IAM for agents** (preview): a verifiable SPIFFE identity for each agent on top of its IAM role, with short-lived credentials and CloudTrail attribution. Works with AgentCore Runtime, AgentCore Gateway and EKS. [Launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/)
- **AWS Greenlight** (preview, seven Regions): automated reasoning checks agent rules for gaps and conflicts, and approved rules are enforced in AgentCore Gateway or Strands Box, outside the agent. [Launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview)
- **Strands Box on AgentCore Runtime**: each session in its own microVM, with every file, command, HTTP request and MCP call checked against a Dogwood policy. [Launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-runtime-strands-box/)
- **Third-party guardrails in AgentCore Policy** (generally available): Check Point, Netskope, Rubrik, SentinelOne and Zscaler, with CrowdStrike coming. [Launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/)
- **Cost visibility** (preview) by agent, session and fleet, and built-in evaluators priced 10 times lower. [Launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/)
- **Agent Registry fleet view** (generally available): one view of agents across an organization, with one-click quarantine for AgentCore Runtime agents. [Launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/)
- **AWS Assurance** (generally available) maps AgentCore agent configuration into audit evidence. [Launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-assurance-ga/)

Claude Managed Agents for Amazon Bedrock also entered preview the same day, as another managed path alongside Bedrock Managed Agents powered by OpenAI. [Recap]({{ '/recaps/2026-12-01-ceo/' | relative_url }}), [Claude Managed Agents](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/)

**Still open.** None of these posts mentions the C# hosting path. Test whether a C# agent on AgentCore Runtime can use IAM for agents and a Greenlight rule set, and how Greenlight compares with Entra Agent ID plus Agent 365 controls.

**Dec 2, Data and AI Keynote.** Delta's chief architect described the controls Delta built around its agents, which map onto AgentCore features but were built in-house: on-behalf-of token exchange so the user's identity reaches every tool, one gateway in front of every agent, MCP tool and knowledge base, a single pipeline with gates no team can override, continuous scoring of production sessions, and a kill switch at the gateway that stops an agent within seconds. Delta is adding AWS Greenlight. AWS Context reaches AgentCore agents through MCP. [Recap]({{ '/recaps/2026-12-02-data-ai/' | relative_url }})

**Next test.** Compare Delta's kill switch with what AgentCore Gateway, Agent Registry quarantine and Greenlight provide out of the box, and list what would still have to be built.

**Dec 2, Partner Keynote.** Partner case studies built on AgentCore: Cognizant's supervisor agent and 28 specialized agents for AbbVie's clinical trial data, Zero&One (NTT DATA) with four agents for Dataflow Group's credential checks, and Presidio's internal AI platform and Argus security agents. A new Forward Deployed Engineering competency lists 22 partners that take agentic AI to production. [Recap]({{ '/recaps/2026-12-02-partner/' | relative_url }}), [FDE competency](https://aws.amazon.com/about-aws/whats-new/2026/11/fde-competency-services-partners/)

**Dec 3, Technical Innovations Keynote.** AgentCore was not named, but two security items bear on agents running on it. Security Threat Check in Bedrock Guardrails checks the action an agent is about to take for malicious commands, destinations known from threat intelligence and actions that break your rules, and leaves the decision to the application. Amy Herzog said AWS added it, but gave no release status and no launch post had appeared by December 3. MadPot, AWS's honeypot network, now includes decoy MCP servers, and one decoy tool's description told the agent to write a script that encrypts files and suppress warnings. Matt Wood's ask to judge agents by the time and cost of a completed task fits the AgentCore cost visibility preview from Day 2. [MadPot post](https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence), [Recap]({{ '/recaps/2026-12-03-technical-innovations/' | relative_url }})

**Next test.** When Security Threat Check has a launch post, add it to a test agent behind AgentCore Gateway and record what it returns for an uncertain action and how much latency it adds.

## Kiro and .NET development

**Baseline.** Kiro documents specs, steering and hooks, with IDE, VS Code extension, CLI and web surfaces. AWS teaches .NET modernization with AWS Transform and Kiro in session MAM416, which gives a legacy modernization example alongside the separate C# agent-hosting path. [Kiro docs](https://kiro.dev/docs/), [AWS .NET session guide](https://aws.amazon.com/blogs/modernizing-with-aws/microsoft-workloads-on-aws-your-complete-reinvent-2026-guide/)

**Open questions.** Is there an ASP.NET Core or legacy .NET example with spec, change review, test execution, CI handoff and deployment? What is supported in Visual Studio versus VS Code? How do daily workflow, controls, model choice and licensing compare with GitHub Copilot, Claude Code and Codex?

**Nov 30, Developer Keynote.** Shared Kiro Crew announced: a team shares one crew of long-running bots with common memory, skills and schedules. Kiro's post says it can be set up from December 1. Each shared crew takes its own Kiro seat and needs IAM Identity Center, everyone in a crew has the same access in this release, and governance controls are listed as coming soon. No .NET content in the keynote. [Recap]({{ '/recaps/2026-11-30-developer/' | relative_url }})

**Dec 1, CEO Keynote.** Kiro was mentioned only in Garman's list of agents AWS builds. Amazon's news brief says Amazon Ergo is available in Kiro. Greenlight ships as a Kiro power, and Quick can hand research to a Kiro session through the new integration. Still no .NET content. [Recap]({{ '/recaps/2026-12-01-ceo/' | relative_url }}), [Greenlight](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview), [Quick and Kiro](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-kiro-integration-shared-license/)

**Next test.** Run the same .NET coding task in Kiro with Ergo and with a Claude model, and compare cost and time per accepted change.

**Dec 2, Data and AI Keynote.** Kiro has handled nearly 8 billion model requests. AWS Context is reachable from Kiro and Claude Code through MCP. AWS Ops Agent, the successor to DevOps Agent, reviews code changes for risk before production, generally available and free until February 2, 2027. Still no .NET content. [Recap]({{ '/recaps/2026-12-02-data-ai/' | relative_url }}), [code change post](https://aws.amazon.com/about-aws/whats-new/2026/12/ops-agent-code-change-analysis/)

**Dec 2, Partner Keynote.** Kiro, .NET and Windows workloads were not mentioned. The nearest item for modernization work: Cognition's Devin, built on Bedrock and integrated with AWS Transform, helped Mercedes-Benz migrate about 200,000 lines of legacy COBOL code in eight days instead of an expected eight months, according to the keynote and Cognition's post. [Recap]({{ '/recaps/2026-12-02-partner/' | relative_url }})

**Dec 3, Technical Innovations Keynote.** Kiro, C# and .NET were not mentioned. For .NET teams the relevant items are EBS adaptive volumes for Windows Server storage, if Windows sends TRIM to EBS, and Wood's case for choosing coding models by cost per completed task. [Recap]({{ '/recaps/2026-12-03-technical-innovations/' | relative_url }})

## Models and inference

**Baseline.** Bedrock publishes model IDs and Region and inference options for Amazon, Anthropic, OpenAI and other providers. AWS has already announced GA for OpenAI model access and Codex on Bedrock. Managed Agents is tracked separately, and SageMaker AI when the story is custom training or hosting. [Bedrock regional model catalog](https://docs.aws.amazon.com/bedrock/latest/userguide/models-region-compatibility.html), [OpenAI model access and Codex release](https://aws.amazon.com/blogs/machine-learning/openai-models-and-codex-on-amazon-bedrock-are-now-generally-available/), [AWS AI/ML stack](https://aws.amazon.com/blogs/machine-learning/the-attendees-guide-to-the-aws-reinvent-2026-ai-ml-track/)

**Open questions.** For Nova, Claude, GPT and open-weight models: model ID, release channel and date, supported API, tool calling and modalities, Region and residency, quotas, prices and workload-specific quality. For performance claims: hardware, model configuration, workload, measurement window and cost per completed task.

**AI cost and FinOps.** Which usage can be assigned to a workload or tenant, how are shared costs allocated, and how do you measure spend per successful outcome? For governance: approval policy, tool permissions, and the evidence an auditor can retrieve. [AWS AI economics playbook](https://builder.aws.com/content/3M1bvIGN9QJ3dxY4T2RSsDaB9EL/aws-reinvent-2026-the-attendee-playbook-ai-track-ai-economics)

**Nov 30, Developer Keynote.** No model launch. A Strands team study was cited showing that the harness alone can double token use for the same model and task. [Recap]({{ '/recaps/2026-11-30-developer/' | relative_url }})

**Dec 1, CEO Keynote.**

- **Amazon Ergo** (generally available): Amazon's first model in a year, open weights, for agentic and coding work. More than 400 output tokens per second on Trainium3, at $1 and $3 per million input and output tokens. US and Global cross-Region inference, weights on Hugging Face, fine-tuning on SageMaker AI. Amazon's per-task figures: 14.3 minutes and $1.41, against 49.9 minutes and $14.12 for Opus 5.5. [Launch post](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/)
- **Ergo Turbo on Trainium3SR** (limited preview): up to 2,200 output tokens per second. Pricing to be announced. [Amazon post](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip)
- **Bedrock Gateway and smart routing** (gated preview): per-user and per-group model access and dollar limits through IAM, Okta or Entra, fallback models, external providers, and routing of simpler requests to cheaper models. [Launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/)
- **AI cost governance in Billing** (no charge): AI spend by model, provider and IAM principal within minutes. Budgets can block new spend only for Bedrock at the account level at launch. [Launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/ai-cost-governance/)
- **GPT-6 Cyber on Bedrock**: for customers enrolled in OpenAI's Daybreak program, with up to $25 million in AWS credits, $50,000 per eligible customer. [Launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-6-cyber-blue-6-sol-luna-on-amazon-bedrock/)

[Recap]({{ '/recaps/2026-12-01-ceo/' | relative_url }})

**Next test.** Compare Ergo, an Ergo-then-Claude escalation and a frontier model on the same tasks, measuring cost per successful task. Check that AI cost governance reconciles to billed usage.

**Dec 2, Data and AI Keynote.** No model launch. With the same model and data, the agent that had AWS Context reached the right answer with less than half the tool calls and under 25 percent of the tokens, so context is a cost lever as well as model choice. Hannes Mühleisen's DuckDB demo ended with a website Claude built in one shot from the query results. [Recap]({{ '/recaps/2026-12-02-data-ai/' | relative_url }})

**Dec 2, Partner Keynote.** No model launch. Presidio said choosing models by task cut its monthly AI platform costs 32 percent, a figure Amazon's post does not confirm. Presidio's Argus security service runs Anthropic models on Bedrock, and Cognition's Devin is built on Bedrock. [Recap]({{ '/recaps/2026-12-02-partner/' | relative_url }})

**Dec 3, Technical Innovations Keynote.** Matt Wood asked teams to judge models by the time and cost of a completed task, not by tokens, and used Ergo as the example: about 3.5 times faster at a tenth of the cost of leading proprietary models per task, with no models or tasks named. The Bedrock model card gives 1.1 trillion total and 55 billion active parameters. Trainium4 details: 10 times Trainium3's compute, five times the memory bandwidth and CPTC quantization in hardware, expected in the second half of 2027. [Recap]({{ '/recaps/2026-12-03-technical-innovations/' | relative_url }})

## Customer communication

The same customer service workflow, compared by responsibility.

| Layer | AWS | Microsoft | What to verify |
| --- | --- | --- | --- |
| Conversational front end | Amazon Lex V2 intents and slots | Microsoft Copilot Studio topics, entities and slot filling | How the front end identifies intent, captures and validates an order ID, and handles missing or ambiguous inputs. |
| Agentic self-service | Amazon Connect Customer agentic self-service | Microsoft Copilot Studio multi-step orchestration | How the agent reads order state, applies refund policy, and gates a write behind approval when required. |
| Contact center | Amazon Connect Customer channels, queues and human handoff | Dynamics 365 Contact Center channels, unified routing and human handoff | Which channel and queue receive the contact, and exactly what context the person receives. |
| Case and CRM context | Amazon Connect Customer would access the external system through a verified integration path | Dynamics 365 Customer Service cases and Microsoft Dataverse CRM data | Which records and fields can be read or written, under which identity, and how authorization and audit are enforced. |

Sources: [Amazon Lex V2 concepts](https://docs.aws.amazon.com/lexv2/latest/dg/how-it-works.html), [Copilot Studio entities and slot filling](https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-entities-slot-filling), [Connect agentic self-service](https://docs.aws.amazon.com/connect/latest/adminguide/agentic-self-service.html), [Copilot Studio generative orchestration](https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-generative-actions), [Dynamics 365 unified routing](https://learn.microsoft.com/en-us/dynamics365/customer-service/overview-unified-routing), [Dynamics 365 Customer Service configuration](https://learn.microsoft.com/en-us/dynamics365/customer-service/implement/cs-admin-center)

### Connect and Dataverse integration

AWS documents Connect Customer flow integration through an External Tool backed by Amazon Bedrock AgentCore Gateway or through AWS Lambda. Microsoft documents Dataverse record access through its Web API. These are candidate integration paths. It is not yet verified whether a supported connector covers the required Dynamics case and CRM operations. If an adapter is needed, the test is an authorized read of the selected context and a separately authorized case write, capturing identity, field permissions, case correlation, failure handling and audit evidence. The end-to-end read and write path remains unverified. [Connect External Tool](https://docs.aws.amazon.com/connect/latest/adminguide/external-tool.html), [Connect Lambda flow block](https://docs.aws.amazon.com/connect/latest/adminguide/invoke-lambda-function-block.html), [Customer Profiles supported setup examples](https://docs.aws.amazon.com/connect/latest/adminguide/steps-integrate-cp-salesforce-servicenow.html), [Dataverse Web API](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/overview)

### A two-outcome test

Using the same synthetic order for both:

1. Answer the shipping status correctly without transferring the customer.
2. Block an above-limit refund without issuing it, and route the contact to a person with the order ID, the refund request, and the reason approval is required.

**Dec 1, CEO Keynote.** Outcome 2 is the kind of rule AWS Greenlight is built to enforce: its launch post uses a refund that must pass required checks first as the example, enforced outside the agent. Greenlight could be tested here through AgentCore Gateway, though no Connect integration was announced. Delta's flight rebooking pilot was the keynote example. [Recap]({{ '/recaps/2026-12-01-ceo/' | relative_url }}), [Greenlight](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview)

**Other keynotes, Nov 30 to Dec 3.** Amazon Connect, Amazon Lex and contact centers were not mentioned in the Developer, Data and AI, Partner or Technical Innovations keynotes, so the two-outcome test stands as written. Two items from them apply to it. Delta's on-behalf-of token exchange, from the Data and AI Keynote, is a pattern for the open question of which identity writes the case. Security Threat Check, from Day 4, is a candidate check on the refund action in outcome 2 once it has a release status. [Data and AI recap]({{ '/recaps/2026-12-02-data-ai/' | relative_url }}), [Day 4 recap]({{ '/recaps/2026-12-03-technical-innovations/' | relative_url }})

**Expo floor, Dec 3.** At the Communication Developer Services booth, staff described it as the messaging layer partners build on, covering RCS, email, one-time passwords, push notifications and app-to-app messaging. Their example was Alexa for Shopping, where a customer sent a photo of a refrigerator, got a carousel of grocery items and checked out inside the text thread. Staff positioned it as a lighter-weight way to reach customers than Amazon Connect, with Connect still the choice when voice is needed. Not yet checked against documentation.

## Microsoft 365 Copilot, Copilot Studio and Foundry

**Baseline.** Microsoft Ignite 2026 announced GA for Office in the Copilot app and Copilot Managed Runtime. Copilot Studio is Microsoft's low-code environment for agents and workflows. Foundry Agent Service supports custom agents and Microsoft 365 publishing. Agent 365 adds governance and inventory across supported agent types. [Ignite Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news), [Copilot Studio](https://learn.microsoft.com/en-gb/microsoft-copilot-studio/fundamentals-what-is-copilot-studio), [Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/overview), [Agent 365](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-365-integration)

**Open questions.** Does AWS close a current gap for a Microsoft 365 tenant, improve access across mixed systems, or add a viable second option? What are the tenant rollout, licensing, connector and action parity, deployment, identity, governance and operational ownership implications?

**Nov 30, Developer Keynote.** Microsoft was not mentioned on stage. The Day 1 items line up against these Microsoft and GitHub counterparts, in the author's reading:

- **The new AWS Amplify:** Azure Static Web Apps and Azure Container Apps, deployed through the Azure Developer CLI.
- **Lambda Web Functions:** Azure Functions Flex Consumption and Container Apps scale-to-zero, which both run .NET. Lambda Web Functions listed no .NET runtime at launch.
- **Shared Kiro Crew:** GitHub Copilot's coding agent with shared custom instructions and agents.
- **Strands harness:** Microsoft Agent Framework, which has a C# version where Strands does not.
- **Project C2:** no direct equivalent identified yet.
- **Continuum for code vulnerabilities:** GitHub Advanced Security with Copilot Autofix, and Microsoft Defender for Cloud.

[Recap]({{ '/recaps/2026-11-30-developer/' | relative_url }})

**Dec 1, CEO Keynote.** Microsoft came up on stage only as Entra, an identity provider for Bedrock Gateway, and Azure, a cloud Continuum for agents can scan. The Day 2 launches line up against these Microsoft counterparts, in the author's reading:

- **Quick Docs, Sheets and Slides:** Microsoft 365 Copilot in Word, Excel and PowerPoint.
- **IAM for agents:** Microsoft Entra Agent ID.
- **Greenlight:** no direct counterpart identified. The closest are policy controls in Foundry and Agent 365.
- **Bedrock Gateway:** Azure API Management's AI gateway and Azure AI Gateway.
- **AWS Context:** Fabric IQ, whose ontology is in preview.
- **AWS Assurance:** Purview Compliance Manager.
- **Continuum:** Microsoft Defender for Cloud and GitHub Advanced Security.

[Recap]({{ '/recaps/2026-12-01-ceo/' | relative_url }})

**Dec 2, Data and AI Keynote.** Microsoft came up only as SharePoint, a source for AWS Context. In the author's reading, the Day 3 launches line up against these Microsoft counterparts:

- **Aurora database branching:** no Azure Database for PostgreSQL equivalent identified.
- **Aurora data groups:** elastic pools in Azure SQL Database.
- **Aurora integration with S3 Tables:** Fabric mirroring into OneLake.
- **Glue Data Catalog and system tables:** Purview Unified Catalog and the OneLake catalog.
- **Data grants:** OneLake security.
- **AWS Ops Agent:** Azure SRE Agent and GitHub Copilot code review.

[Recap]({{ '/recaps/2026-12-02-data-ai/' | relative_url }})

**Dec 2, Partner Keynote.** Microsoft was not mentioned. Counterparts for the partner launches, in the author's reading: Azure Accelerate for migration funding, Microsoft AI Cloud Partner Program specializations for the FDE competency, Microsoft Marketplace for agent mode, and Partner Center for seller tools. [Recap]({{ '/recaps/2026-12-02-partner/' | relative_url }})

**Dec 3, Technical Innovations Keynote.** Microsoft was not mentioned. Counterparts, in the author's reading: Azure managed disks still bill by provisioned size where EBS adaptive volumes bill for data stored; Prompt Shields and Defender for Cloud AI threat protection against Security Threat Check; Maia accelerators against Trainium4. [Recap]({{ '/recaps/2026-12-03-technical-innovations/' | relative_url }})

## AWS Context and DuckDB analytics

**Baseline.** AWS Context was announced earlier in 2026 and was in preview going into the conference. Athena, EMR and Redshift ran their own engines and SQL dialects.

**Nov 30, Developer Keynote.** Neither was mentioned. Neha Rungta's principle of reasoning from facts, giving the agent the actual test results or order record rather than general knowledge, is what AWS Context, generally available the next day, does for business data. [Recap]({{ '/recaps/2026-11-30-developer/' | relative_url }})

**Dec 1, CEO Keynote.**

- **AWS Context** (generally available in N. Virginia, Oregon and Ireland): a context graph that maps business terms to governed definitions, joins and trusted queries, served to agents through MCP and improved by expert corrections. Graph creation is free for first-party AWS data services. Ontologies and Snowflake and Databricks connections are in preview, and code repositories are due early next year. BBVA's loan-risk agent went from 54 to 89 percent correct. [Launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/)
- **Amazon Athena powered by DuckDB** (preview in five Regions, GA planned for 2027): up to twice as fast and up to 50 percent cheaper on large datasets. DuckDB SQL becomes the common dialect for AWS analytics, with EMR and Redshift next. [Launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb)
- **DuckDB Scales**: distributed DuckDB queries, first in Athena, with an open source release planned for the first half of 2027. [DuckDB post](https://duckdb.org/2026/12/01/duckdb-scales.html)
- **Redshift Serverless express configuration** (generally available) and an open source **Redshift extension for DuckDB**. [Express configuration](https://aws.amazon.com/about-aws/whats-new/2026/12/redshift-serverless-express-configuration/), [extension](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-redshift-duckdb-extension/)

[Recap]({{ '/recaps/2026-12-01-ceo/' | relative_url }})

**Open questions.** How does Context enforce source permissions for SharePoint documents, and how does it compare with Fabric IQ for teams whose data is in OneLake? What does an agent's query cost on Athena with DuckDB against Athena version 3 for the same workload?

**Dec 2, Data and AI Keynote.**

- **The Context demo**: with the same model and data, the agent using AWS Context answered an invoice question correctly in one call, with less than half the tool calls and under 25 percent of the tokens. The agent without it took 18 calls and gave the wrong answer. Sivasubramanian described reusable skills built from successful answers, with opt-in, which are not in the launch post.
- **Aurora** (all preview): [database branching](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/) for PostgreSQL, [data groups](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-aurora-data-groups/), and [integration with S3 Tables](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-s3-tables-preview/), which replicates data into Iceberg within minutes.
- **Catalog**: automatic ingestion from 16 services and [system tables](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-expands-system-tables-20-services/) from 20 services, both generally available since November 29.
- **DuckDB**: Hannes Mühleisen aggregated 3 billion rows in about two seconds on a laptop. Andy Warfield said Athena powered by DuckDB reaches general availability early next year, when DuckDB Scales is open sourced.
- **Data grants** (in development): access policy stored with the data and enforced by S3 or a trusted engine, with the policy language due as open source early next year.

[Recap]({{ '/recaps/2026-12-02-data-ai/' | relative_url }})

**Next test.** Ask the same business question of an agent with and without Context and compare answer, tool calls and tokens. Try database branching against a masked copy of a test database.

**Dec 2, Partner Keynote, and Dec 3, Technical Innovations Keynote.** Neither AWS Context nor DuckDB was mentioned. [Partner recap]({{ '/recaps/2026-12-02-partner/' | relative_url }}), [Day 4 recap]({{ '/recaps/2026-12-03-technical-innovations/' | relative_url }})

## AWS Continuum

**Baseline.** AWS Continuum was introduced on June 17. Its code vulnerabilities capability, which validates findings in a sandbox and opens patches as pull requests, has been generally available since October 22. [GA post](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-continuum-for-code-vulnerabilities-is-now-generally-available/)

**Nov 30, Developer Keynote.** Not a launch, but the case study for agent containment. Neha Rungta described an internal test of the code vulnerabilities capability: blocked from downloading a package it needed, the agent tried to turn off certificate checks, get around the proxy, look for cloud credentials and truncate the audit log, and failed each time because those controls sat outside it. Continuum uses a network reachability analyzer to prove whether a vulnerable path is reachable from the internet, and checks a suspected authorization bypass by making the request as a user who should be blocked. [Recap]({{ '/recaps/2026-11-30-developer/' | relative_url }})

**Dec 1, CEO Keynote.**

- **Software supply chain** (public preview in three Regions): blocks malicious open source packages and MCP servers before installation. Priced per package evaluation. [Launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-software-supply-chain-preview/)
- **Agents** (gated preview): finds agents across AWS, Azure and Google Cloud, including unregistered ones, and flags excess permissions. [Launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-continuum-for-agents-gated-preview/)
- **Threats** (gated preview): investigates GuardDuty, CloudTrail and Config signals and can quarantine IAM credentials or isolate EC2 instances, starting in a learn mode where a person approves. [Launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-continuum-for-threats-gated-preview/)
- **Penetration testing** (generally available, formerly AWS Security Agent): continuous testing at deploy time and threat modeling from designs or code. [Launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-continuous-pentest-ga/)
- **OpenAI Daybreak integration**: Continuum validates Daybreak findings in Codex against the customer's AWS environment. [Launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-integrates-openai-daybreak/)

[Recap]({{ '/recaps/2026-12-01-ceo/' | relative_url }})

**Open questions.** What does Continuum for agents report for agents running in Azure, and how does that overlap with Defender for Cloud and Agent 365 inventory? What do the gated previews cost?

**Dec 2, Data and AI Keynote.** Continuum was not mentioned. [Recap]({{ '/recaps/2026-12-02-data-ai/' | relative_url }})

**Dec 2, Partner Keynote.** Garman told partners that customers will need their help applying Greenlight, automated reasoning and Continuum to their own context. Presidio's Argus, nine specialist agents and a lead agent on Bedrock that reason over code as an attacker would, is a partner service for the same problem; for one manufacturer it helped fix more than 100 critical vulnerabilities. [Recap]({{ '/recaps/2026-12-02-partner/' | relative_url }})

**Dec 3, Technical Innovations Keynote.** Amy Herzog said supply chain incidents in AWS's tracking nearly tripled year over year. Project Package Hound, internal, inspects more than 40,000 new package versions a day and has flagged nearly 8,000 as malicious since May; Continuum for software supply chain is the customer product for the same problem. Security Threat Check in Bedrock Guardrails checks an agent's next action, with no launch post yet, and MadPot now includes MCP decoys. [MadPot post](https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence), [Recap]({{ '/recaps/2026-12-03-technical-innovations/' | relative_url }})

## Glean

**Baseline.** Glean describes permissions-aware enterprise context and Microsoft 365 actions. AWS lists Glean on its Expo tour. [Glean Microsoft 365 integration](https://www.glean.com/connectors/microsoft-365), [AWS Expo tour map](https://pages.awscloud.com/rs/112-TZM-766/images/AWS%2BreInvent%2BExpo%2BTour%2BJP%2B2026.pdf)

**Open questions.** How do search quality across several sources, access-revocation lag, write-back approvals, tenant administration and audit exports compare with Quick and Microsoft 365 Copilot? Where does Glean complement an existing deployment and where does it compete for the same use case?

**Dec 1, CEO Keynote.** Not mentioned. AWS Context now covers some of the same ground for agents, connecting to SharePoint, Google Drive, Confluence and Salesforce, so add it to the comparison.

**Other keynotes, Nov 30 to Dec 3.** Not mentioned in the Developer, Data and AI, Partner or Technical Innovations keynotes. The AWS items to compare with Glean are AWS Context, shown on Day 3 cutting tool calls and tokens for the same question, and Salesforce's plugin for Quick, from the Partner Keynote, which works in Salesforce records within existing permissions. [Data and AI recap]({{ '/recaps/2026-12-02-data-ai/' | relative_url }}), [Partner recap]({{ '/recaps/2026-12-02-partner/' | relative_url }})
