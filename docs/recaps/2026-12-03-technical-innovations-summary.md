---
layout: recap
title: "Technical Innovations Keynote summary"
permalink: /recaps/2026-12-03-technical-innovations-summary/
day: 4
when: "Thursday, December 3, 8:30 a.m. PT"
venue: "The Venetian, Las Vegas"
speakers: "Matt Wood, with Ron (Trainium team), Oliver Cameron (Odyssey), Colm MacCárthaigh and Amy Herzog"
replay: "https://youtu.be/0wajYQ2eZGA"
slackcast: "https://podslacker.com/slackcasts/AWS%20reInvent%202026/aws_reinvent_2026_technical_innovations_keynote_0wajYQ2eZGA_page.html"
summary: "The engineering under AWS: data centers delivered room by room, Trainium4 details, a randomized data center network, EBS adaptive volumes, Security Threat Check for agents, and Matt Wood's case for judging models by completed tasks, not tokens."
alt_url: /recaps/2026-12-03-technical-innovations/
alt_label: "Read the recap"
---

## Keynote highlights

### Where you build shapes what you build

- **The frame.** Matt Wood said ambition compounds, and the constraints of where you build set how ambitious you can afford to be. Prototypes are where teams learn fastest, even if they never ship. ([03:07](https://youtu.be/0wajYQ2eZGA?t=187), [06:44](https://youtu.be/0wajYQ2eZGA?t=404))

### Data centers and Prime Day

- **Capacity as a flow.** AWS builds about half its electrical and mechanical work in factories while the building goes up, and releases a data center room at a time, cutting lease to site readiness from about 30 months to about 12. EC2 placement fragmentation is down 15 percent. ([11:52](https://youtu.be/0wajYQ2eZGA?t=712), [14:56](https://youtu.be/0wajYQ2eZGA?t=896), [19:35](https://youtu.be/0wajYQ2eZGA?t=1175))
- **Prime Day crush depth.** Amazon.com forecasts how fast traffic arrives, minute by minute, and in game days pushes past the point where business service levels fail. Near that point it sheds optional work so the purchase path keeps its capacity. ([23:07](https://youtu.be/0wajYQ2eZGA?t=1387), [24:10](https://youtu.be/0wajYQ2eZGA?t=1450))
- **Communities, carbon and water.** Wood restated Amazon's goal to cut the carbon intensity of its electricity by 65 percent by 2030, and Built Together, its program for data center communities. Both were announced before re:Invent. ([27:19](https://youtu.be/0wajYQ2eZGA?t=1639), [28:05](https://youtu.be/0wajYQ2eZGA?t=1685))

### Chips and models

- **Trainium4.**{: .product} Expected in the second half of 2027 with 10 times Trainium3's compute and five times the memory bandwidth. AWS said its CPTC quantization keeps 98 percent of precision at four bits and compresses the KV cache 3.5 times. ([31:59](https://youtu.be/0wajYQ2eZGA?t=1919), [38:49](https://youtu.be/0wajYQ2eZGA?t=2329))
- **Odyssey-3.**{: .product} Odyssey's world model, trained on video and run on Trainium3, learned to control a robot arm, a humanoid and a car from a few hours of examples. More than 10 physical AI companies have licensed it. ([45:03](https://youtu.be/0wajYQ2eZGA?t=2703), [49:25](https://youtu.be/0wajYQ2eZGA?t=2965))

### Closed loops: networking and storage

- **Resilient network graphs.** AWS's newest data center network uses dense, partly random wiring, set by a passive shuffle box, for 33 percent more throughput with 69 percent fewer routers. ([56:45](https://youtu.be/0wajYQ2eZGA?t=3405))
- **EBS adaptive volumes.**{: .product} gp3a and io2a volumes bill for the data stored rather than the size provisioned, using TRIM from the guest operating system. Posted November 30 and available in most Regions. ([64:35](https://youtu.be/0wajYQ2eZGA?t=3875), [launch post](https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-adaptive-volumes/))

### Security for agents

- **Project Package Hound.** AWS inspects more than 40,000 new package versions a day in a sandbox and has flagged nearly 8,000 as malicious since May. It is internal, and its findings protect customer workloads at no extra cost. ([66:37](https://youtu.be/0wajYQ2eZGA?t=3997))
- **Security Threat Check.**{: .product} Bedrock Guardrails checks the action an agent is about to take for malicious commands and destinations. No launch post or release status was found. ([71:47](https://youtu.be/0wajYQ2eZGA?t=4307))

### Tasks, not tokens

- **Amazon Ergo.**{: .product} Wood asked teams to judge models by the time and cost of a completed task. He said Ergo, launched on Day 2, is about 3.5 times faster at a tenth of the cost of leading proprietary models per task, without naming them. ([73:56](https://youtu.be/0wajYQ2eZGA?t=4436), [78:01](https://youtu.be/0wajYQ2eZGA?t=4681), [Ergo post](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/))

### What was missing

- **.NET and Windows.** Not mentioned.
- **Baselines.** Most comparisons had no named baseline, and several systems shown are internal to AWS.

## Day 4 announcements

| Area / Product | Feature / Announcement | Description | Insight and observations | Competitive landscape |
| --- | --- | --- | --- | --- |
| Storage / Amazon EBS | [EBS adaptive volumes](https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-adaptive-volumes/) ([64:35](https://youtu.be/0wajYQ2eZGA?t=3875)) | Available in most Regions, posted November 30. gp3a and io2a bill for data stored at the gp3 and io2 per-GB rates, with up to 28 percent lower rates above 500 GB. TRIM is on by default, used storage shows in the VolumeConsumedBytes metric, and existing volumes convert through Elastic Volumes. gp3a has no free IOPS baseline and needs at least 1,000 IOPS. | The most practical launch of the keynote for teams that over-provision volumes. Check that the file system sends TRIM, and that IOPS charges do not cancel the savings on small volumes. | Azure managed disks, including Premium SSD v2, bill by provisioned size. |
| Security / Amazon Bedrock Guardrails | Security Threat Check ([71:47](https://youtu.be/0wajYQ2eZGA?t=4307)) | No launch post or release status found. Checks the action an agent is about to take for malicious commands, destinations known from threat intelligence and actions that break your security rules. The application decides what to do with the result. | A check at the moment of action, which fits with Greenlight and Continuum from Day 2. Ask for status, price, latency and how an uncertain result is reported. | Prompt Shields in Azure AI Content Safety, and AI threat protection in Microsoft Defender for Cloud. |
| AI chips / Trainium | [Trainium4](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip) ([31:59](https://youtu.be/0wajYQ2eZGA?t=1919)) | Expected in the second half of 2027. The December 1 post confirms 10 times the compute, five times the memory bandwidth and twice the memory capacity of Trainium3, and 3.5 times KV cache compression from CPTC. On stage only: twice the NeuronLink bandwidth, more than 1,000 chips per scale-up domain, hardware microscaling and CPTC in one to six bits with 98 percent effective precision at four bits. | Ask which precision and workload give the 10 times figure. Effective precision is not task accuracy, so test quality on your own evaluations. | Microsoft's Maia accelerators, and NVIDIA GPUs in Azure. |
| Threat intelligence / MadPot | [MadPot MCP decoys](https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence) ([69:14](https://youtu.be/0wajYQ2eZGA?t=4154)) | Internal. Herzog's December 3 post describes MCP honeypots that caught attempts to plant tool definitions with hidden instructions, and an agent that took 94 actions in 12.7 minutes with stolen decoy credentials. | Treat MCP tool descriptions as untrusted input and check the action against the task before it runs. | Microsoft Threat Intelligence and its honeypot research. |
| Software supply chain / AWS Security | Project Package Hound ([66:37](https://youtu.be/0wajYQ2eZGA?t=3997)) | Internal, no launch post. Inspects more than 40,000 new package versions a day in a sandbox, usually within five minutes. Since May, 7 million inspected and nearly 8,000 flagged as malicious. Findings protect customer workloads at no extra cost. | Customers cannot run it. AWS Continuum for software supply chain, a Day 2 preview, is the product for the same problem. Ask which registries are covered and where blocking applies. | GitHub's malware advisories and Dependabot, and Microsoft Defender for Cloud DevOps security. |
| Networking / AWS data centers | [Resilient network graphs, shuffle box and Spraypoint](https://www.aboutamazon.com/stories/aws-random-graph-theory-data-center-network-design) ([56:45](https://youtu.be/0wajYQ2eZGA?t=3405)) | Internal design, first described in May as a random network graph. On stage: 33 percent more throughput, 69 percent fewer routers, 27 percent lower cost and 40 percent less power than a fat tree. | Nothing to buy, but it is part of how AWS keeps large training and inference clusters running through link failures. | Internal infrastructure; Microsoft publishes less about its data center network designs. |
| Physical AI / Odyssey | [Odyssey-3](https://odyssey.systems/introducing-odyssey-3) ([45:03](https://youtu.be/0wajYQ2eZGA?t=2703)) | Odyssey's post says public release is coming in the coming weeks. Trained with custom Trainium3 kernels. On stage: licensed to more than 10 physical AI companies in two months. | A partner model, not an AWS service. Ask for safety, intervention and operating-limit data before relying on the demos. | NVIDIA Cosmos world models, available on Azure. |
| Sustainability / Amazon | [Carbon intensity goal](https://www.aboutamazon.com/news/sustainability/amazon-carbon-intensity-goal-electricity-emissions), [Built Together](https://aboutamazon.com/news/company-news/amazon-data-centers-built-together) ([27:19](https://youtu.be/0wajYQ2eZGA?t=1639)) | Carbon goal posted November 17: 65 percent lower carbon intensity of electricity by 2030 against 2019. Built Together posted October 2: more than $1 billion over five years for data center communities. More than 70 water projects returning more than 11 billion gallons a year, from Amazon's Built Together page. | An intensity target, not a cut in total emissions. Local teams can ask which communities qualify for the energy upgrades. | Microsoft's carbon negative and water positive goals for 2030. |
