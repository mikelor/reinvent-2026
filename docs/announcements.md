---
title: Announcements by layer
permalink: /announcements/
summary: "Every launch from the Developer, CEO, Data and AI, Partner and Technical Innovations keynotes, placed on the five-layer stack Matt Garman used to organize his keynote, with release status from the launch posts."
updated: "December 3, 2026"
class: by-layer
---

<figure>
  <a href="{{ '/assets/img/keynote-announcement-map.png' | relative_url }}"><img src="{{ '/assets/img/keynote-announcement-map.png' | relative_url }}" alt="Slide titled AWS re:Invent 2026 Keynote Announcements. Six rows, from top to bottom: Security and Governance, 05 Agentic Applications, 04 Agent Platform, 03 Inference, 02 Data Foundation, 01 AI Chips and Compute Infrastructure. Each row holds announcement chips colored by status: green for generally available, blue for preview, outlined for gated or limited preview, dashed for coming later."></a>
  <figcaption>The layers follow the anchor slide Matt Garman returned to throughout the CEO Keynote. <a href="{{ '/assets/files/reinvent-2026-keynote-announcement-map.pptx' | relative_url }}" download>Download the slide (PowerPoint, 38 KB)</a>, where each chip links to its launch post and the speaker notes list replay timestamps.</figcaption>
</figure>

Status is from the linked launch posts, checked December 3. Items are placed where they were presented on stage. Garman covered IAM for agents, Greenlight and Assurance under the agent platform as "trust in depth", although they are also governance controls. His stack has no developer-tools layer, so Kiro and Amplify sit with the applications. Day 3 items that were posted before the keynote, such as the catalog and system tables, are labeled Day 3 because that is where they were presented. "Day 3 Partner" marks launches presented in the Partner Keynote on the afternoon of December 2. "Day 4" marks the Technical Innovations Keynote on December 3, which was mostly about how AWS builds and runs its infrastructure, so it added only two items. Full context is in the [Day 1]({{ '/recaps/2026-11-30-developer/' | relative_url }}), [Day 2]({{ '/recaps/2026-12-01-ceo/' | relative_url }}), [Day 3 Data and AI]({{ '/recaps/2026-12-02-data-ai/' | relative_url }}), [Day 3 Partner]({{ '/recaps/2026-12-02-partner/' | relative_url }}) and [Day 4 Technical Innovations]({{ '/recaps/2026-12-03-technical-innovations/' | relative_url }}) recaps.

## Security and governance

- **AWS Continuum for software supply chain.** Day 2, preview. Blocks malicious open source packages and MCP servers before they are installed. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-software-supply-chain-preview/))
- **Security Threat Check in Bedrock Guardrails.** Day 4, no launch post or release status found. Checks the action an agent is about to take for malicious commands, destinations known from threat intelligence and actions that break your security rules. ([replay, 100:04](https://youtu.be/21BVC7VKge8?t=6004))
- **AWS Continuum for agents.** Day 2, gated preview. Finds agents running across AWS, Azure and Google Cloud, including unregistered ones, and flags permissions broader than the agent's job. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-continuum-for-agents-gated-preview/))
- **AWS Continuum for threats.** Day 2, gated preview. Investigates GuardDuty, CloudTrail and Config signals and can quarantine IAM credentials or isolate EC2 instances, with a person approving each action at first. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-continuum-for-threats-gated-preview/))
- **AWS Continuum for penetration testing.** Day 2, generally available. Continuous penetration testing at deploy time and threat modeling from designs or code. Formerly AWS Security Agent. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-continuous-pentest-ga/))
- **AWS Continuum with OpenAI Daybreak.** Day 2, available. Continuum validates and prioritizes Daybreak findings in Codex against the customer's AWS environment. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-integrates-openai-daybreak/))

## 05 Agentic applications

- **Shared Kiro Crew.** Day 1, available from December 1. A team shares one crew of long-running bots with common memory, skills and schedules. Governance controls are listed as coming soon. ([Kiro post](https://kiro.dev/blog/crew-for-teams/))
- **The new AWS Amplify.** Day 1, available in nine Regions. Hosting, PostgreSQL, sign-in, preview environments, gradual deployments and rollback in one service, with a free Basic plan. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/))
- **Quick Docs.** Day 2, preview from December. Documents where agents edit alongside people. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-docs-preview/))
- **Quick Sheets and Quick Slides.** Day 2, preview in January 2027. Spreadsheets and presentations built for people and agents to work on together. ([Amazon post](https://www.aboutamazon.com/news/aws/aws-quick-ai-for-work))
- **Six months of Quick for attendees.** Day 2, re:Invent offer, claimed through a QR code shown on stage. ([replay, 146:02](https://youtu.be/QIuhcK_r9MQ?t=8762))
- **Quick for industries.** Day 3, preview in 12 Regions, posted November 29. Industry plugins, agents, skills and connectors for seven industries, including life sciences. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-for-industry-verticals-preview/))
- **Agentic MAP in AWS Transform.** Day 3 Partner, available since November 17. Migration Acceleration Program benefits run as one agentic workflow, from deal qualification to partner cash and customer credits paid from usage data. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/11/map-integration-with-aws-transform/))
- **AWS Marketplace agent mode.** Day 3 Partner, available since November 19. Customers and their agents search by use case, check vendor compliance with Drata and Vanta evidence and buy with a person confirming, including through MCP. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-marketplace/aws-marketplace-agent-mode-expansion/))
- **Partner Central seller tools in Quick.** Day 3 Partner, available since November 20. AI-assisted Marketplace listings, agentic co-sell and funding eligibility through Quick and a Partner Central MCP server. ([APN post](https://aws.amazon.com/blogs/apn/new-ai-powered-capabilities-in-aws-partner-central/))
- **AWS Ops Agent.** Day 3. The successor to AWS DevOps Agent. Code change risk analysis is generally available and free until February 2, 2027, and the networking and FinOps specialists are in preview. ([Ops Agent blog](https://aws.amazon.com/blogs/mt/aws-ops-agent-evolution-of-aws-devops-agent/), [code change post](https://aws.amazon.com/about-aws/whats-new/2026/12/ops-agent-code-change-analysis/))

## 04 Agent platform

- **Strands harness for Rust.** Day 1, developer preview (v0.1.0). Rust joins Python and TypeScript for the Strands harness and SDK. ([Strands post](https://strandsagents.com/blog/strands-agents-rust-harness-sdk/))
- **Project C2 (Project Code Confidence).** Day 1, gated preview. Agents and automated reasoning find concurrency bugs, each with a test that reproduces it. ([product page](https://aws.amazon.com/ai/agentic-ai/c2/))
- **AWS IAM for agents.** Day 2, preview. Each agent gets its own verifiable identity on top of its IAM role, and CloudTrail records actions against it. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/))
- **AWS Greenlight.** Day 2, preview. Uses automated reasoning to find gaps and conflicts in agent rules, then enforces approved rules outside the agent. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview))
- **CloudWatch Omni agent experiments.** Day 2, available. Tests a new agent version against your datasets and evaluators and gives a pass or fail verdict before release. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/cloudwatch-omni-agent-observability-v2/))
- **AWS Assurance.** Day 2, generally available in five Regions. Collects audit evidence continuously, including how each agent is set up, and maps it to more than 15 compliance frameworks. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-assurance-ga/))

## 03 Inference

- **Amazon Ergo.** Day 2, generally available. An open weights model for agentic and coding work, at more than 400 output tokens per second and $1 and $3 per million input and output tokens on Bedrock. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/))
- **Ergo Turbo.** Day 2, limited preview. Ergo on Trainium3 and Trainium3SR at up to 2,200 output tokens per second. Pricing to be announced. ([Amazon post](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip))
- **Amazon Bedrock Gateway and smart routing.** Day 2, gated preview. Ties each request to a user, controls model access and enforces dollar budgets. Smart routing sends simpler requests to cheaper models. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/))
- **AI cost governance in AWS Billing.** Day 2, available at no charge. AI spend by model, provider and IAM principal within minutes, with budgets that alert or, for Bedrock, stop spend. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/ai-cost-governance/))
- **GPT-6 Cyber on Bedrock.** Day 2, available to eligible customers enrolled in OpenAI's Daybreak program, with up to $25 million in AWS credits. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-6-cyber-blue-6-sol-luna-on-amazon-bedrock/))

## 02 Data foundation

- **Amazon Athena powered by DuckDB.** Day 2, preview in five Regions. Up to twice as fast and up to 50 percent cheaper on large datasets than Athena version 3. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb))
- **DuckDB Scales.** Day 2, available first in Athena, with an open source release planned for the first half of 2027. Runs one DuckDB query across many machines. ([DuckDB post](https://duckdb.org/2026/12/01/duckdb-scales.html))
- **AWS Context.** Day 2, generally available in three Regions. A context graph that maps business terms to governed definitions for agents, free to create for AWS data services. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/))
- **Redshift Serverless express configuration.** Day 2, generally available. Runs SQL in about two seconds with no compute or networking setup. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/redshift-serverless-express-configuration/))
- **AWS Glue Graviton workers.** Generally available, announced November 29 and highlighted on Day 2. Up to 30 percent faster at a 10 percent lower price than x86 workers. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-graviton-processors-lower-costs/))
- **Database branching for Aurora PostgreSQL.** Day 3, preview in three Regions. Each agent gets an isolated, masked copy-on-write branch of production that scales to zero when idle. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/))
- **Data groups for Amazon Aurora.** Day 3, preview in the RDS Database Preview Environment. More than a thousand small databases in one cluster, each with its own encryption key and restore. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-aurora-data-groups/))
- **Aurora PostgreSQL integration with S3 Tables.** Day 3, preview. Continuous replication into Iceberg tables within minutes, with no pipeline to build. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-s3-tables-preview/))
- **Glue Data Catalog ingestion and system tables.** Day 3, generally available, posted November 29. Automatic metadata ingestion from 16 services and more than 100 system tables from 20 services as Iceberg tables in your account. ([catalog post](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-data-catalog-semantic-search/), [system tables post](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-expands-system-tables-20-services/))
- **Data grants.** Day 3, in development. Access policy stored with the data and enforced by S3 or by an engine the policy trusts. The policy language is due as open source early next year. ([replay, 77:43](https://youtu.be/ELLEbQ2o83M?t=4663))

## 01 AI chips and compute infrastructure

- **Nitro v7 on EC2 C9gn.** Day 2, preview. Up to 1.6 Tbps per Nitro card, and C9gn instances with up to 600 Gbps of network bandwidth. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/ec2-c9gn-instances-preview/))
- **Graviton5 instances.** Day 2. I9g, I9ge, X9g and X9gd are generally available, and X9gdz for chip design is in preview. ([X9g post](https://aws.amazon.com/about-aws/whats-new/2026/12/memory-optimized-ec2-x9g-x9gd-instances/), [I9g post](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-i9g-and-i9ge-instances/))
- **P7-VeraRubin UltraServers and P7-Rubin instances.** Day 2, generally available through EC2 Capacity Blocks. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-p7-verarubin-rubin-available/))
- **Trainium3SR.** Day 2, limited preview. An SRAM-based chip that works with Trainium3 to speed up response generation. ([Amazon post](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip))
- **Trainium4 UltraServers.** Announced in 2025, with an update on Day 2: on track for 10 times Trainium3's compute, expected in production in the second half of 2027. On Day 4, more detail: five times the memory bandwidth, twice the memory capacity, more than 1,000 chips per scale-up domain and CPTC quantization in hardware. ([replay, 60:43](https://youtu.be/QIuhcK_r9MQ?t=3643), [Day 4 replay, 60:11](https://youtu.be/21BVC7VKge8?t=3611), [Amazon post](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip))
- **EBS adaptive volumes.** Day 4, available in most Regions, posted November 30. gp3a and io2a volumes bill for the data stored rather than the size provisioned, using TRIM from the guest operating system. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-adaptive-volumes/))

## Partner programs

These were announced or presented at the Partner Keynote. They are programs rather than products in the stack, so they are not on the slide.

- **Forward Deployed Engineering competency.** Day 3 Partner, launched November 29 with 22 services partners that take agentic AI from pilot to production. Free Skill Builder pathways lead to FDE Validated and FDE Advanced credentials. ([launch post](https://aws.amazon.com/about-aws/whats-new/2026/11/fde-competency-services-partners/), [pathways](https://aws.amazon.com/blogs/apn/new-fde-pathways-for-aws-partners-get-ready-for-production-agentic-ai-delivery/))
- **Open Data and Interoperability category.** Day 3 Partner, posted November 19. A new AWS Data Competency category for software partners that keep customer data open to any engine or agent. ([APN post](https://aws.amazon.com/blogs/apn/new-categories-and-benefits-for-aws-data-competency-partners/))
- **Salesforce plugin for AWS Quick.** Day 3 Partner, beta. Quick agents work in Salesforce within existing permissions. ([Salesforce post](https://www.salesforce.com/news/stories/salesforce-aws-trusted-business-context-for-ai/))
- **Mission 44.** Day 3 Partner, announced December 2. AWS is principal partner of Lewis Hamilton's foundation, aiming to reach 50,000 young people with training and job placements. ([press release](https://press.aboutamazon.com/aws/2026/12/mission-44-and-aws-opening-pathways-into-the-careers-of-the-future))
- **Partnerships for Good.** Day 3 Partner. Matches partners with social enterprises in education, health and climate, with AWS funding part of the work. ([program page](https://aws.amazon.com/partners/programs/community-impact/))

## Shown but not new

These appeared in the keynotes but launched earlier, so they are not on the slide: Lambda Web Functions (October 12), AWS Continuum for code vulnerabilities (generally available October 22), AWS Emulator (November 11) and Nitro Sandboxes (November).

From the Day 4 Technical Innovations Keynote, these are internal systems, partner work or earlier commitments rather than products in the stack:

- **Resilient network graphs, the shuffle box and Spraypoint.** AWS's data center network design, first described in May. ([replay, 84:59](https://youtu.be/21BVC7VKge8?t=5099))
- **Project Package Hound.** AWS's internal package scanning, whose findings protect customer workloads at no extra cost. ([replay, 94:53](https://youtu.be/21BVC7VKge8?t=5693))
- **MadPot MCP decoys.** Honeypots that look like MCP servers. ([Amazon post](https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence))
- **Odyssey-3.** Odyssey's world model, trained on Trainium3, with public release due in the coming weeks. ([Odyssey post](https://odyssey.systems/introducing-odyssey-3))
- **Carbon intensity goal and Built Together.** Amazon's 2030 electricity goal (November 17) and its program for data center communities (October 2). ([carbon goal post](https://www.aboutamazon.com/news/sustainability/amazon-carbon-intensity-goal-electricity-emissions), [Built Together post](https://aboutamazon.com/news/company-news/amazon-data-centers-built-together))
