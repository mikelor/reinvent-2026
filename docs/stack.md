---
title: The enterprise agent stack
permalink: /stack/
summary: "AWS and Microsoft compared by responsibility, from the apps people work in down to models and governance. The table is the pre-event baseline. Changes from the conference are logged at the bottom."
updated: "December 1, 2026"
---

<figure>
  <img src="{{ '/assets/img/enterprise-agent-stack.png' | relative_url }}" alt="Two-column stack comparing AWS and Microsoft across work surfaces, agent authoring, runtimes, data and tools, model access, and governance, followed by a .NET reference workflow: retrieve policy with citations, draft an exception request, human review, submit only if approved.">
  <figcaption>Baseline as of November 25, before the conference.</figcaption>
</figure>

The rows compare responsibilities. A deployed system can use one or several services across the rows. Quick's Microsoft 365 add-ins are the clearest overlap to watch this week because they put an AWS agent inside the same Office apps where Microsoft 365 Copilot operates. [AWS add-ins release](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-quick-microsoft-365-extensions-generally-available/), [Microsoft Ignite 2026 Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news)

| Layer | AWS | Microsoft | What would change a decision |
| --- | --- | --- | --- |
| 1. Work surfaces | AWS Quick web, desktop, mobile and Office add-ins. Quick Sight for dashboards and analytics. | Microsoft 365 Copilot, Copilot Cowork, Office and Teams. | Can users work in their existing app, share a usable artifact, and retain the right permissions and labels? |
| 2. Build and author | Kiro for software development. Quick apps, flows and agents for business users. C# with `AWS.AgentCore.Hosting` for custom agents. | GitHub Copilot for software development. Copilot Studio for business agents and workflows. Microsoft Agent Framework for C# agents. | Can we version and review changes, deploy them with repeatable controls, and use the tools our developers already know? |
| 3. Run agents | AgentCore Runtime and managed capabilities, including Memory and Gateway. Amazon Bedrock Managed Agents powered by OpenAI is a separate path in preview. | Microsoft Foundry Agent Service for custom agents. Copilot Managed Runtime for supported Microsoft 365 and compatible apps. | Who owns agent state, tooling, retries, approvals, and rollback? What can be deployed today in the required region? |
| 4. Context and actions | Quick connectors, Bedrock Knowledge Bases, AgentCore Gateway and MCP, and selected AWS data stores. | Work IQ, Foundry IQ, Microsoft Graph and Retrieval API, Power Platform connectors, Fabric and Azure AI Search. | Does the same answer respect current source permissions? Who authorizes writes, and can we trace them back to the user or agent? |
| 5. Models and compute | Amazon Bedrock model access, with Nova, Claude, OpenAI and other providers. SageMaker AI for custom training and hosting. Trainium and GPU options. | Microsoft Foundry model catalog, including OpenAI and partner models. Azure AI compute and GPU options. | Check the exact model ID, modality, API, quota, deployment type, data location, latency and unit cost. |
| Across layers | IAM and AgentCore Identity and Policy. CloudWatch, CloudTrail, evaluations and Bedrock Guardrails where applicable. | Entra, Agent 365, Purview, Defender, Azure Monitor/Application Insights, and Foundry evaluations where applicable. | Can the customer enforce least privilege, stop an unsafe action, audit the outcome, and attribute spend? |

Sources: [AWS AI stack guide](https://aws.amazon.com/blogs/machine-learning/the-attendees-guide-to-the-aws-reinvent-2026-ai-ml-track/), [AWS .NET deployment guide](https://aws.amazon.com/blogs/developer/building-and-deploying-net-ai-agents-with-amazon-bedrock-agentcore/), [AgentCore release notes](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html), [Bedrock Managed Agents preview](https://aws.amazon.com/about-aws/whats-new/2026/09/bedrock-managed-agents-preview/), [Microsoft agent integrations](https://learn.microsoft.com/en-gb/agent-framework/integrations/by-component/agent-services/), [Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/overview), [Agent 365 integration](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-365-integration), [Microsoft 365 custom agents](https://learn.microsoft.com/microsoft-365/copilot/extensibility/overview-custom-engine-agent).

## One workflow to compare them

The same reference workload is used all week: a .NET agent that retrieves policy with citations, drafts an exception request, and waits for an authorized reviewer before submitting it.

To compare the two platforms fairly, run it as two users with different document permissions, revoke one user's access, and inspect the resulting answer and audit trail. Compare deployment effort, quality, and cost per successful approved case. Use Quick and Copilot Studio to test a business-user path for the same workflow, then compare with a custom C# path on AgentCore and Foundry.

Glean belongs beside the work-surface and context rows for cross-application search, grounding and actions. The same scenario tests its permissions and action identity. [Glean's Microsoft 365 integration](https://www.glean.com/connectors/microsoft-365)

## What the conference changed

Release status is from the vendor launch posts linked in each recap, checked December 2.

| Date | Layer | Change and release status | Source | Decision affected |
| --- | --- | --- | --- | --- |
| Nov 30 | 2. Build and author | Shared Kiro Crew: one set of long-running bots, memory and skills for a team. Available to set up from December 1, with governance controls listed as coming soon. | [Developer Keynote recap]({{ '/recaps/2026-11-30-developer/' | relative_url }}) | Whether agent setup is a team asset that can be reviewed and governed, compared with GitHub Copilot's shared agents and instructions. |
| Nov 30 | 2. Build and author | Strands harness and SDK for Rust, a v0.1.0 developer preview. The harness has been available for Python and TypeScript since September 21. No C# version. | [Developer Keynote recap]({{ '/recaps/2026-11-30-developer/' | relative_url }}) | Which language a custom agent team builds in, and how much context management they write themselves. |
| Nov 30 | 2. Build and author | The new AWS Amplify: hosting, PostgreSQL, sign-in, preview environments and rollback. Available in nine Regions with a free Basic plan. No .NET framework named. | [Developer Keynote recap]({{ '/recaps/2026-11-30-developer/' | relative_url }}) | Where agent-written web apps are deployed and what controls sit between an agent and production. |
| Nov 30 | Across layers | Project C2 (Project Code Confidence), neurosymbolic bug finding for concurrency bugs. Gated preview by invitation. | [Developer Keynote recap]({{ '/recaps/2026-11-30-developer/' | relative_url }}) | How much review a team needs before trusting agent-written concurrent or distributed code. |
| Dec 1 | 5. Models and compute | Amazon Ergo, an open weights model for agents and coding. Generally available on Bedrock at $1 and $3 per million input and output tokens, with weights on Hugging Face. Ergo Turbo on Trainium3SR is in limited preview. | [CEO Keynote recap]({{ '/recaps/2026-12-01-ceo/' | relative_url }}) | Whether a first-party open model is good enough to self-host or fine-tune for coding agents, compared with models in Microsoft Foundry. |
| Dec 1 | 4. Context and actions | AWS Context is generally available, with free context graphs for AWS data services and connectors including SharePoint. Athena powered by DuckDB is in preview. | [CEO Keynote recap]({{ '/recaps/2026-12-01-ceo/' | relative_url }}) | Where business definitions for agents live, compared with Fabric IQ and Foundry IQ. |
| Dec 1 | Across layers | IAM for agents (preview) and AWS Greenlight (preview) for agent identity and rules enforced outside the agent. AWS Assurance is generally available. Bedrock Gateway is in gated preview. | [CEO Keynote recap]({{ '/recaps/2026-12-01-ceo/' | relative_url }}) | How agents are identified, bounded, audited and budgeted, compared with Entra Agent ID, Agent 365, Purview and the Azure AI gateway. |
| Dec 1 | 1. Work surfaces | Quick Docs preview starts in December, and Quick Sheets and Slides previews in January 2027. Attendees get six months of Quick free. | [CEO Keynote recap]({{ '/recaps/2026-12-01-ceo/' | relative_url }}) | Whether Quick competes with Microsoft 365 Copilot inside documents, not only alongside Office. |
| Dec 2 | 4. Context and actions | Three Aurora previews for agents: database branching for PostgreSQL, data groups, and continuous replication into S3 Tables. Data grants, which store access policy with the data, are in development with the policy language due as open source early next year. | [Data and AI Keynote recap]({{ '/recaps/2026-12-02-data-ai/' | relative_url }}) | Whether agents can safely test against production data, and whether one data policy can follow data into every engine and agent-built app. |
| Dec 2 | Across layers | AWS Ops Agent replaces DevOps Agent. Code change risk analysis is generally available and free until February 2, 2027. Networking and FinOps specialists are in preview. | [Data and AI Keynote recap]({{ '/recaps/2026-12-02-data-ai/' | relative_url }}) | Who reviews agent-written changes before production, compared with Azure SRE Agent and GitHub Copilot code review. |
| Dec 2 | 1. Work surfaces | Quick for industries is in preview for seven industries, posted November 29 and presented with life sciences. | [Data and AI Keynote recap]({{ '/recaps/2026-12-02-data-ai/' | relative_url }}) | Whether industry packages give Quick an edge over Microsoft 365 Copilot agents in regulated sectors. |
