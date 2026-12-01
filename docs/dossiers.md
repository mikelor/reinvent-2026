---
title: Product dossiers
permalink: /dossiers/
summary: "Where each product stood going into the conference and the questions this report is trying to answer about it. Conference changes are added as they are verified."
updated: "December 1, 2026"
---

Baseline as of November 24, 2026. For each change, the aim is to record release status, Regions, prerequisites, pricing basis, who benefits, and what still needs a test.

## AWS Quick

**Baseline.** AWS renamed Amazon Quick to AWS Quick on November 9. Older references use Amazon Quick or Amazon Quick Suite. The Microsoft 365 add-ins for Word, Excel, PowerPoint and Outlook reached GA in August. November updates covered the browser experience, updated Office add-ins, building and running flows from chat, and multi-agent orchestration. [Rename](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-quick-aws-quick/), [Microsoft 365 add-ins](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-quick-microsoft-365-extensions-generally-available/), [November web update](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-launches-new-web-experience-updated-browser-extension-microsoft-365-add-ins/), [Flows and orchestration](https://aws.amazon.com/blogs/machine-learning/new-in-aws-quick-more-capable-flows-an-updated-web-experience-and-agents-that-work-together/)

**Open questions.** How does in-app task completion compare with Microsoft 365 Copilot, and agent authoring with Copilot Studio? What do live permissions, action approvals, audit, sharing, deployment and entitlements look like? How much of the value comes from cross-application context versus Office-native editing?

## Amazon Bedrock AgentCore

**Baseline.** AgentCore supports deployment and operation of custom agents. AWS published a C# hosting path with `AWS.AgentCore.Hosting` in August. Runtime V2 became the default for new runtimes where supported in November, and the managed harness added Strands defaults and lifecycle hooks. OpenAI-powered Bedrock Managed Agents is a distinct preview path as of this baseline. [C# deployment](https://aws.amazon.com/blogs/developer/building-and-deploying-net-ai-agents-with-amazon-bedrock-agentcore/), [Runtime V2](https://aws.amazon.com/about-aws/whats-new/2026/11/new-agentcore-runtime-default/), [harness update](https://aws.amazon.com/blogs/machine-learning/amazon-bedrock-agentcore-harness-adds-strands-harness-defaults-built-in-tools-and-lifecycle-hooks/), [Managed Agents preview](https://aws.amazon.com/about-aws/whats-new/2026/09/bedrock-managed-agents-preview/)

**Open questions.** For a C# agent, what are the supported framework, packaging and regional requirements? Where does state live, how do tools get credentials, what telemetry is available, how is policy evaluated, and what does migration from an existing runtime take? How does this compare with Foundry Agent Service?

**Nov 30, Developer Keynote.** AgentCore Gateway, Policy (with rules in Cedar or Dogwood) and Runtime session isolation were presented as the containment layer for agents. Nothing new was announced for AgentCore itself. [Recap]({{ '/recaps/2026-11-30-developer/' | relative_url }})

## Kiro and .NET development

**Baseline.** Kiro documents specs, steering and hooks, with IDE, VS Code extension, CLI and web surfaces. AWS teaches .NET modernization with AWS Transform and Kiro in session MAM416, which gives a legacy modernization example alongside the separate C# agent-hosting path. [Kiro docs](https://kiro.dev/docs/), [AWS .NET session guide](https://aws.amazon.com/blogs/modernizing-with-aws/microsoft-workloads-on-aws-your-complete-reinvent-2026-guide/)

**Open questions.** Is there an ASP.NET Core or legacy .NET example with spec, change review, test execution, CI handoff and deployment? What is supported in Visual Studio versus VS Code? How do daily workflow, controls, model choice and licensing compare with GitHub Copilot, Claude Code and Codex?

**Nov 30, Developer Keynote.** Shared Kiro Crew announced: a team shares one crew of long-running bots with common memory, skills and schedules. Kiro's post says it can be set up from December 1. Each shared crew takes its own Kiro seat and needs IAM Identity Center, everyone in a crew has the same access in this release, and governance controls are listed as coming soon. No .NET content in the keynote. [Recap]({{ '/recaps/2026-11-30-developer/' | relative_url }})

## Models and inference

**Baseline.** Bedrock publishes model IDs and Region and inference options for Amazon, Anthropic, OpenAI and other providers. AWS has already announced GA for OpenAI model access and Codex on Bedrock. Managed Agents is tracked separately, and SageMaker AI when the story is custom training or hosting. [Bedrock regional model catalog](https://docs.aws.amazon.com/bedrock/latest/userguide/models-region-compatibility.html), [OpenAI model access and Codex release](https://aws.amazon.com/blogs/machine-learning/openai-models-and-codex-on-amazon-bedrock-are-now-generally-available/), [AWS AI/ML stack](https://aws.amazon.com/blogs/machine-learning/the-attendees-guide-to-the-aws-reinvent-2026-ai-ml-track/)

**Open questions.** For Nova, Claude, GPT and open-weight models: model ID, release channel and date, supported API, tool calling and modalities, Region and residency, quotas, prices and workload-specific quality. For performance claims: hardware, model configuration, workload, measurement window and cost per completed task.

**AI cost and FinOps.** Which usage can be assigned to a workload or tenant, how are shared costs allocated, and how do you measure spend per successful outcome? For governance: approval policy, tool permissions, and the evidence an auditor can retrieve. [AWS AI economics playbook](https://builder.aws.com/content/3M1bvIGN9QJ3dxY4T2RSsDaB9EL/aws-reinvent-2026-the-attendee-playbook-ai-track-ai-economics)

**Nov 30, Developer Keynote.** No model launch. A Strands team study was cited showing that the harness alone can double token use for the same model and task. [Recap]({{ '/recaps/2026-11-30-developer/' | relative_url }})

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

## Microsoft 365 Copilot, Copilot Studio and Foundry

**Baseline.** Microsoft Ignite 2026 announced GA for Office in the Copilot app and Copilot Managed Runtime. Copilot Studio is Microsoft's low-code environment for agents and workflows. Foundry Agent Service supports custom agents and Microsoft 365 publishing. Agent 365 adds governance and inventory across supported agent types. [Ignite Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news), [Copilot Studio](https://learn.microsoft.com/en-gb/microsoft-copilot-studio/fundamentals-what-is-copilot-studio), [Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/overview), [Agent 365](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-365-integration)

**Open questions.** Does AWS close a current gap for a Microsoft 365 tenant, improve access across mixed systems, or add a viable second option? What are the tenant rollout, licensing, connector and action parity, deployment, identity, governance and operational ownership implications?

## Glean

**Baseline.** Glean describes permissions-aware enterprise context and Microsoft 365 actions. AWS lists Glean on its Expo tour. [Glean Microsoft 365 integration](https://www.glean.com/connectors/microsoft-365), [AWS Expo tour map](https://pages.awscloud.com/rs/112-TZM-766/images/AWS%2BreInvent%2BExpo%2BTour%2BJP%2B2026.pdf)

**Open questions.** How do search quality across several sources, access-revocation lag, write-back approvals, tenant administration and audit exports compare with Quick and Microsoft 365 Copilot? Where does Glean complement an existing deployment and where does it compete for the same use case?
