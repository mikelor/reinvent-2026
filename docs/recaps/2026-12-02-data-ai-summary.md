---
layout: recap
title: "Data and AI Keynote summary"
permalink: /recaps/2026-12-02-data-ai-summary/
day: 3
when: "Wednesday, December 2, 8:30 a.m. PT"
venue: "The Venetian, Las Vegas"
speakers: "Swami Sivasubramanian, with Andy Warfield, Hannes Mühleisen (DuckDB Labs), Britney Doncaster (Delta), Francessca Vasquez and Marianne Johnson (Cox Automotive)"
replay: "https://youtu.be/ELLEbQ2o83M"
slackcast: "https://podslacker.com/slackcasts/AWS%20reInvent%202026/data_ai_keynote_aws_reinvent_2026_ELLEbQ2o83M_page.html"
summary: "Agents are built on data, and the data infrastructure has to change for them: Aurora previews for agent-driven development, a catalog and DuckDB for analytics, data grants in development, AWS Context as a building block, and AWS Ops Agent."
alt_url: /recaps/2026-12-02-data-ai/
alt_label: "Read the recap"
---

## Keynote highlights

### Agents are built on data

- **The frame.** Swami Sivasubramanian said companies have quadrupled their AI use cases without improving success rates, and blamed data infrastructure designed for people, not agents working at machine speed. The keynote covered databases, analytics and context. ([33:14](https://youtu.be/ELLEbQ2o83M?t=1994), [40:06](https://youtu.be/ELLEbQ2o83M?t=2406))

### Databases: Aurora for agent-driven development

- **Database branching for Aurora PostgreSQL.**{: .product} Each agent gets an isolated, masked copy-on-write branch of production that scales to zero when idle. In preview in three Regions, with no charge for branching itself. ([43:14](https://youtu.be/ELLEbQ2o83M?t=2594), [launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/))
- **Data groups for Aurora.**{: .product} More than a thousand small databases in one cluster, each with its own encryption key and restore, movable in seconds. In preview in a test environment in one Region. ([45:30](https://youtu.be/ELLEbQ2o83M?t=2730), [launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-aurora-data-groups/))
- **Aurora PostgreSQL integration with S3 Tables.**{: .product} Continuous replication into Iceberg tables within minutes, with no pipeline to build. In preview. ([47:18](https://youtu.be/ELLEbQ2o83M?t=2838), [launch post](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-s3-tables-preview/))

### Analytics: the catalog, DuckDB and data grants

- **A catalog built for agents.**{: .product} Andy Warfield described automatic registration across 16 services and more than 100 system tables from 20 services as Iceberg tables in your account. Both were posted November 29. ([55:52](https://youtu.be/ELLEbQ2o83M?t=3352), [system tables post](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-expands-system-tables-20-services/))
- **DuckDB live.** Hannes Mühleisen aggregated 3 billion rows in about two seconds on a MacBook. Athena powered by DuckDB is in preview, and DuckDB Scales is due as open source when it reaches general availability early next year. ([66:49](https://youtu.be/ELLEbQ2o83M?t=4009), [73:01](https://youtu.be/ELLEbQ2o83M?t=4381))
- **Data grants.**{: .product} In development: access policy stored with the data, enforced by S3 or by an engine the policy trusts. AWS plans to open source the policy language early next year. ([77:43](https://youtu.be/ELLEbQ2o83M?t=4663))

### Delta: the preflight checklist

- **Agentic Foundations.** Britney Doncaster described Delta's checklist: data readiness, the user's identity on every call, one gateway and one pipeline with gates no team can override, end-to-end tracing and a kill switch built before the first agent shipped. Delta is adding AWS Greenlight. ([84:26](https://youtu.be/ELLEbQ2o83M?t=5066), [87:51](https://youtu.be/ELLEbQ2o83M?t=5271))

### Context: meaning as infrastructure

- **AWS Context.**{: .product} Agents "don't fail for lack of data. They fail for lack of meaning." In a demo, the agent with Context gave the right answer with less than half the tool calls and under 25 percent of the tokens. Graphs are free to create and store for AWS data services. ([92:25](https://youtu.be/ELLEbQ2o83M?t=5545), [94:23](https://youtu.be/ELLEbQ2o83M?t=5663), [Context post](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/))
- **Quick for industries.**{: .product} Industry packages for Quick, presented with life sciences. The November 29 post lists seven industries in preview. ([106:03](https://youtu.be/ELLEbQ2o83M?t=6363), [launch post](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-for-industry-verticals-preview/))
- **AWS Ops Agent.**{: .product} The successor to DevOps Agent, with change review and specialists for AI workloads, architecture, networking and FinOps on shared context. Code change risk analysis is generally available, and networking and FinOps are in preview. ([111:05](https://youtu.be/ELLEbQ2o83M?t=6665), [Ops Agent blog](https://aws.amazon.com/blogs/mt/aws-ops-agent-evolution-of-aws-devops-agent/))

### Customer lessons

- **Three shifts.** Francessca Vasquez's lessons: Rio Tinto mapped a 30-year-old system with agents before changing it, the NBA defined accuracy with basketball experts, and Marsh built audit controls in from day one. ([113:41](https://youtu.be/ELLEbQ2o83M?t=6821))
- **Cox Automotive.** Marianne Johnson said Cox's 8,000 engineers are 40 percent faster toward a goal of 20 times, after pausing to build identity and guardrails first: "freedom in a framework". ([117:36](https://youtu.be/ELLEbQ2o83M?t=7056), [121:05](https://youtu.be/ELLEbQ2o83M?t=7265))

### What was missing

- **.NET.** No mention of C#, .NET or Windows workloads. SharePoint was the only Microsoft product named.
- **Prices and dates.** Most previews have no price, data groups run in a preview environment only, and data grants have no date.

## Day 3 announcements

| Area / Product | Feature / Announcement | Description | Insight and observations | Competitive landscape |
| --- | --- | --- | --- | --- |
| Databases / Amazon Aurora | [Database branching for Aurora PostgreSQL](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/) ([43:14](https://youtu.be/ELLEbQ2o83M?t=2594)) | Preview in US East (Ohio), Europe (Frankfurt) and Asia Pacific (Mumbai), Aurora PostgreSQL 17 and later. Copy-on-write branches of a production database with dynamic data masking, encryption and IAM inherited, compute that scales to zero, and deletion when the time-to-live expires. No charge for branching itself. | Removes the wait for a masked copy of production, which is what keeps agents on stale test data. Check how masking rules are defined before giving agents branches with real customer data. The CI integration shown on stage is not in the post. | No Azure Database for PostgreSQL equivalent identified. Neon and Supabase offer Postgres branching. |
| Databases / Amazon Aurora | [Data groups](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-aurora-data-groups/), [cluster groups for Aurora MySQL](https://aws.amazon.com/about-aws/whats-new/2026/12/announcing-database-cluster-groups-amazon-aurora-mysql-preview/) ([45:30](https://youtu.be/ELLEbQ2o83M?t=2730)) | Data groups: preview in the RDS Database Preview Environment, US East (Ohio), PostgreSQL only. More than a thousand groups per cluster, each with its own KMS key and restore, moved between clusters in seconds. Cluster groups for Aurora MySQL: preview in nine Regions, free during preview. | Aimed at the many small, mostly idle databases agents create, and at multi-tenant SaaS. A preview environment is for testing only. | Elastic pools in Azure SQL Database and Azure Cosmos DB for PostgreSQL address multi-tenant density. |
| Databases and analytics / Aurora and S3 Tables | [Aurora PostgreSQL integration with S3 Tables](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-s3-tables-preview/) ([47:18](https://youtu.be/ELLEbQ2o83M?t=2838)) | Preview in commercial Regions with both services, provisioned and Serverless, PostgreSQL 16.4, 17.4 and 18.3 or later. Continuous replication into Iceberg tables within minutes, including updates, deletes and schema changes, with column filters and Glue Data Catalog registration. | Replaces a pipeline most teams build by hand. Column filters are the control for keeping personal data out of the lake. | Fabric mirroring of Azure Database for PostgreSQL into OneLake. |
| Analytics / AWS Glue Data Catalog | [Automatic metadata ingestion and semantic search](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-data-catalog-semantic-search/), [system tables for 20 services](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-expands-system-tables-20-services/) ([55:52](https://youtu.be/ELLEbQ2o83M?t=3352)) | Generally available, posted November 29. One-click ingestion from 16 services in 32 Regions, and more than 100 system tables from 20 services delivered as Iceberg tables in S3 Tables in your account. Charged per request and for authored metadata, and system tables bill as S3 Tables storage and queries. | The useful idea is that agents can query operational metadata like any other data. The rebuilt catalog core and its ten times throughput were described on stage only. | Microsoft Purview Unified Catalog and the OneLake catalog. |
| Analytics / Amazon Athena | [Athena powered by DuckDB](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb) ([73:01](https://youtu.be/ELLEbQ2o83M?t=4381)) | Preview from Day 2 in five Regions. On stage, general availability early next year, with DuckDB Labs open sourcing DuckDB Scales at the same time. | The live demo, 3 billion rows in two seconds on a laptop, made the case that most queries do not need a cluster. | Microsoft Fabric's SQL analytics endpoints and warehouse. |
| Data governance / Amazon S3 | Data grants ([77:43](https://youtu.be/ELLEbQ2o83M?t=4663)) | In development. Policy stored with the data. S3 enforces whole-object access and, for finer rules, refuses the request and names the engines trusted to filter. The policy language will be open sourced as a reference early next year. | The most important idea of the day for governing agents, but not a product yet. It would let one policy follow data into any engine or agent-built app. | OneLake security, which defines data access roles once in OneLake for Fabric engines to enforce. |
| Operations / AWS Ops Agent | [Ops Agent blog](https://aws.amazon.com/blogs/mt/aws-ops-agent-evolution-of-aws-devops-agent/), [code change risk analysis](https://aws.amazon.com/about-aws/whats-new/2026/12/ops-agent-code-change-analysis/), [domain expertise](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-adds-domain-expertise/) ([111:05](https://youtu.be/ELLEbQ2o83M?t=6665)) | DevOps Agent becomes Ops Agent with no action needed. Code change risk analysis and AI workload operations are generally available. Code change analysis is free until February 2, 2027. Networking (10 Regions) and FinOps (US East, N. Virginia) are in preview, and architecture runs in all commercial Regions. Also constellations for cross-team incidents and directed mitigation plans. | Called generally available on stage, but parts are previews. One setup, permission model and bill across specialists is the practical gain. Nubank, Audible and Swissport are named users. | Azure SRE Agent for operations, and GitHub Copilot code review for change review. |
| Productivity / AWS Quick | [Quick for industries](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-for-industry-verticals-preview/) ([106:03](https://youtu.be/ELLEbQ2o83M?t=6363)) | Preview in 12 Regions, posted November 29. Plugins, agents, skills and connectors for automotive, financial services, legal, life sciences, oil and gas, power and utilities, and telco. Life sciences includes more than 500 open datasets and partners such as Benchling and Causaly. | Presented as starting with life sciences, but seven industries launched together. | Microsoft's industry clouds and Microsoft 365 Copilot agents. |
| Data / AWS Context | [AWS Context](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/) ([94:23](https://youtu.be/ELLEbQ2o83M?t=5663)) | Generally available from Day 2 in three Regions, free to create and store graphs for supported AWS data services. Today's demo: the right answer with less than half the tool calls and under 25 percent of the tokens. | Shown on stage as cheaper as well as more accurate, which is the argument most likely to win budget. Reusable skills from successful answers were described on stage but are not in the post. | Fabric IQ, with its ontology in preview. |
