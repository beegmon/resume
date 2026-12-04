# Brandon Graham

Remote only (US, Pacific time) | LinkedIn: https://www.linkedin.com/in/brgraham/

## Professional Summary

Principal-level infrastructure engineer with 20+ years across AWS, GCP, bare metal, and air-gapped customer environments. I start from fundamentals and move fast, and I treat infrastructure as a product I own, from architecture to keystroke to on-call. I have done that alone at startups, and on larger teams I bring teammates along as we learn and grow together.

## Technical Competencies

**Cloud and Infrastructure:** AWS (EC2, EKS, ECS, S3, RDS, Lambda@Edge, CloudFront, WAF, Control Tower, Organizations, VPC, Transit Gateway, Direct Connect, Route53, GovCloud) | GCP (GKE, CloudSQL) | Kubernetes (EKS, GKE, k3s, bare metal) | Docker | Linux | Bare Metal Provisioning | Hybrid and Multi-Cloud Architecture

**Platform Engineering and Automation:** Terraform (Cloud Enterprise, Atlantis) | Ansible | GitOps (Argo CD, Kargo) | Helm | Kustomize | just | GitHub Actions | CI/CD Pipeline Design | Infrastructure-as-Code | Self-Service Provisioning | Account Vending | Air-Gapped Delivery (Replicated, Zarf)

**Observability and Reliability:** Grafana | Alloy | Loki | Mimir | Prometheus | VictoriaMetrics | Vector | OpenTelemetry | Monitoring and Alert Design | On-Call and Incident Response | Capacity Planning | Cost Optimization

**Networking, Security, and Compliance:** VPC Architecture | VPC Endpoints | Load Balancing (F5 BIG-IP, ALB, NLB, HAProxy) | WAF and Bot Mitigation | Cloudflare Workers | Tailscale | Secrets Management (HashiCorp Vault, HSM Key Custody) | LDAP | Active Directory | Entra ID | Okta | SAML | OIDC | SOC 2 Type II | Vulnerability Management

**AI Infrastructure, Data, and Languages:** Amazon Bedrock | Amazon SageMaker | Open-Weight Model Deployment (Qwen, DeepSeek) | GPU Benchmarking (NVIDIA RTX PRO 6000 Blackwell) | PostgreSQL (CloudNativePG, PgPool, sharding) | MySQL | DynamoDB | Python | Go | Bash | Terraform HCL

## Professional Experience

### Principal Infrastructure Engineer | AllSpice
April 2026 – Present

*Series A, Git-based collaboration platform for hardware design teams, hosted or self-hosted.*

- Own infrastructure, security, and customer deployment across AWS-hosted tenants, AWS GovCloud, and customer self-hosted Linux installations in defense, aerospace, and semiconductor manufacturing, supporting 20 engineers.
- Carried the infrastructure function alone for four of the first eight months, then helped hire and onboard today's team. Reviews and weekly knowledge transfer move each system to the team, so no system depends on one person.
- Led the rollout of the development team's Rust rebuild, set to replace the current Git platform, to every production tenant, GovCloud included. Every deploy passed health checks.
- Cut new customer deployment from a full day to two hours by automating per-tenant AWS account provisioning. Rebuilt alerting so paging fell from more than two pages a week to four a month while deployed infrastructure doubled.
- Shipped an edge router that fingerprints clients with JA4 and applies CrowdSec WAF rules and rate limits, so scraper traffic no longer overloads the public pages.
- Found and closed privilege-escalation paths from CI into production AWS accounts in eight staged steps, then replayed 311 real CI sign-ins with zero failures.
- Ran the company's second SOC 2 audit, a Type II, from kickoff to a clean report with no findings. Answer customer security questionnaires and the infrastructure questions on CISO and sales calls.
- Containerized DRCY, a production AI design review agent. Built a SageMaker evaluation pipeline on RTX PRO 6000 Blackwell GPUs to compare open-weight and frontier models.

### Senior DevOps Engineer | Monad Foundation
April 2025 – January 2026

*Foundation behind Monad, a high-performance blockchain network whose nodes are run by outside operators.*

- Operated hybrid Kubernetes infrastructure on bare metal and AWS EKS across four providers, with a team in US, EU, and Asia time zones.
- Refactored the Terraform codebase into a data-driven architecture with input validation, environment isolation, and GitOps deployment through Atlantis. The design caught misconfiguration before runtime and prevented partial applies.
- Engineered an observability pipeline for 300+ nodes, built on Vector, VictoriaMetrics, and Grafana with Python enrichment. The pipeline became the primary health view for the DevOps team and leadership.
- Troubleshot operator failures at the packet level with tcpdump, diagnosing MTU fragmentation, asymmetric UDP flows, and firewall misconfiguration for hundreds of external node operators.
- Wrote a knowledge base of undocumented errors and fixes for the team and outside operators, which the foundation later adopted into the official docs.

### Principal Site Reliability Engineer | Edge & Node
August 2024 – March 2025

*Core developer of The Graph, a decentralized service for indexing and querying blockchain data.*

- Analyzed Google CloudSQL usage across 10TB+ of sharded PostgreSQL and designed a resizing and pruning plan projected to save $360K a year.
- Won approval to move IPFS off three self-hosted clusters to a managed provider, projected to cut monthly cost from $6,000 to $500. Built a Cloudflare Worker translation layer, tested in pre-production, so dependent services could switch with no code changes.

### Co-Founder and Lead Consultant | VeriHash
December 2021 – October 2026

*Blockchain infrastructure company that ran 15,000 Gnosis validators (about 15% of that network at peak) and 150+ Ethereum validators, including through the Ethereum Merge.*

- Designed and operated 8 bare metal and cloud Kubernetes clusters across the US, EU, and Asia with Terraform and Helm. A custom Tailscale mesh connected the clusters before Tailscale shipped an official Kubernetes operator.
- Redesigned a single-cloud Kubernetes deployment into a multi-cloud architecture that cost about 30% less to run.
- Ran validator key custody with offline encrypted storage and HSM-backed remote signing through Web3Signer, plus self-hosted PostgreSQL to prevent double signing.

### Technical Lead Cloud Engineer | Redfin
March 2022 – June 2024

*Real estate brokerage with a high-traffic listings website.*

- Led the on-premises to AWS migration of a Java monolith, 35 days ahead of schedule and $150K under budget. AWS presented as another datacenter, so the application needed no changes.
- Consolidated 50+ AWS accounts into Control Tower with OU-based governance, baseline security enforcement, and Okta single sign-on, then replaced inter-VPC Transit Gateway routing with VPC endpoints at zero downtime.
- Reverse-engineered undocumented F5 BIG-IP logic for bot detection and traffic routing and rebuilt the ruleset as AWS WAF rules, IP lists, and bot controls deployed through Terraform and Lambda@Edge.
- Exposed bots as about 30% of measured visitors after the WAF cutover. Removing that traffic cut edge and network costs by at least $30K to $40K a month and database load by about 20%.
- Restructured AWS resource allocation for $340K in annual savings. Introduced Infrastructure-as-Code practices that cut ongoing cloud management work by about 1 FTE.

### Principal Infrastructure Engineer | SurveyMonkey
August 2018 – November 2021

*Online survey platform.*

- Joined as a senior cloud engineer after earlier AWS migration attempts had stalled. Taught development teams the cloud patterns the migration needed and earned promotion to Principal.
- Deployed the multi-region Transit Gateway backbone connecting 30+ AWS accounts across two US regions, the EU, and Asia, live in production on day one of the cloud migration.
- Built a data-driven internal developer platform on Terraform Cloud Enterprise and an account vending machine that gave development teams secure-by-default, self-service AWS environments. Five teams ran pre-production and production on the platform.

### Earlier Experience

- **Saildrone** | Infrastructure Engineering Lead | April 2016 – August 2018. Ocean data drone startup. First infrastructure hire; moved production onto Kubernetes on AWS and raised availability from 90.6% to 99.4%.
- **Funding Circle US** | Senior Infrastructure Engineer | October 2015 – April 2016. Small business lending marketplace.
- **MyFitnessPal** | Senior DevOps Engineer | October 2014 – June 2015.
- **Pinterest** | Site Reliability Engineer | July 2013 – July 2014.
- **Intel** | Network, Security, and Lead Hadoop Infrastructure Engineer | June 2008 – July 2013.
- **Lowe's** | Systems Administrator | March 2007 – June 2008.
- **Providence Health** | Systems Administrator | August 2005 – August 2006.
- **Graham & Associates** | Founder | January 1999 – March 2007. Regional IT consultancy serving 15 clients.

Full history on [LinkedIn](https://www.linkedin.com/in/brgraham/).

## Education

Southern Oregon University, Bachelor of Science, Computer Science. Concentration: Computer Security and Information Assurance
