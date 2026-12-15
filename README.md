<div align="center">

# Utkarsh Batham

### Cloud · Platform · DevOps · Security Automation

[![Portfolio](https://img.shields.io/badge/Portfolio-utkarsh698.github.io-0a0a0a?style=flat-square&logo=github&logoColor=white)](https://utkarsh698.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-utkarsh--batham-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/utkarsh-batham)
[![Email](https://img.shields.io/badge/Email-contact-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:udaydeepak1928@gmail.com)
[![Open to Work](https://img.shields.io/badge/Open%20to%20Work-Remote%20Cloud%20%2F%20Platform%20%2F%20DevOps-brightgreen?style=flat-square)](https://www.linkedin.com/in/utkarsh-batham)

</div>

---

I build **distributed systems and cloud infrastructure on AWS** — serverless pipelines, event-driven platforms, security automation, and observability stacks. I start from correctness properties and failure modes, not features: I've formally verified IAM invariants with an SMT solver, load-tested SAGA orchestration past **1,100 req/min**, and had **33 pull requests merged** into upstream projects including Prowler, moto, OpenTelemetry, checkov, and aws-cdk-cli.

The gap between a working demo and a production system lives almost entirely in what you've thought through before writing code — CAP tradeoffs, failure scenarios, blast radius. I document those decisions explicitly, in every repo.

Open to **remote Cloud / Platform / DevOps / Security Automation** roles; applying for an **M.Sc. (Fall 2027)** in distributed systems / security.

---

## Engineering Focus

| Domain | What I Build |
|--------|-------------|
| **Distributed Systems** | SAGA orchestration, event sourcing, idempotency, circuit breakers, compensation paths |
| **Cloud Infrastructure** | AWS serverless, Terraform IaC, CDK, multi-stack deployments, Lambda architecture |
| **Security Automation** | CSPM scanning, event-driven auto-remediation, CIS compliance, IAM least-privilege |
| **Observability** | Structured logging, CloudWatch dashboards, X-Ray tracing, Prometheus/Grafana |
| **Data Engineering** | Kinesis streams, Hive-partitioned S3 data lakes, Athena, real-time analytics |
| **CI/CD & DevOps** | GitHub Actions pipelines, Docker, multi-environment deployments, smoke testing |
| **AI Infrastructure** | RAG pipelines, vector search, FAISS, production retrieval systems |

---

## Open Source & Research

**[33 merged](https://github.com/search?q=is%3Apr+author%3Autkarsh698+is%3Amerged&type=pullrequests)** into upstream projects, **6 in review** — across AWS tooling, cloud-security scanners, and observability. Selected below; [full list](https://github.com/search?q=is%3Apr+author%3Autkarsh698&type=pullrequests).

| Project | Contribution | PR |
|---------|-------------|-----|
| **getmoto/moto** | ECS `RunTask` support for `capacityProviderStrategy` | [#10070](https://github.com/getmoto/moto/pull/10070) ✅ |
| **bridgecrewio/checkov** | Fix `CKV_K8S_40` false-positive on `hostUsers` | [#7580](https://github.com/bridgecrewio/checkov/pull/7580) ✅ |
| **prowler-cloud/prowler** | New M365 Entra conditional-access exclusion-gap check | [#11577](https://github.com/prowler-cloud/prowler/pull/11577) ✅ |
| **open-telemetry/…-python-contrib** | Fix Redis `ClusterPipeline` span metadata | [#4728](https://github.com/open-telemetry/opentelemetry-python-contrib/pull/4728) ✅ |
| **aws/aws-cdk-cli** | Customizable STS role session name | [#1672](https://github.com/aws/aws-cdk-cli/pull/1672) ✅ |
| **grafana/alloy-scenarios** | CloudWatch-metrics scenario (LocalStack, no AWS acct) | [#147](https://github.com/grafana/alloy-scenarios/pull/147) ✅ |
| **aws-samples/well-architected-skills** | Full-review pillar-playbook loading | [#104](https://github.com/aws-samples/sample-well-architected-skills-and-steering/pull/104) ✅ |
| **beenuar/AiSOC** | IAM `UpdateAccessKey` privilege-escalation detection | [#375](https://github.com/beenuar/AiSOC/pull/375) ✅ |
| **imran31415/kube-coder** | HA control plane — remove SPOFs, pod disruption budgets | [#124](https://github.com/imran31415/kube-coder/pull/124) ✅ |
| **Lynpoint/CyberVerse** | Pluggable RAG vector-store backend | [#32](https://github.com/Lynpoint/CyberVerse/pull/32) ✅ |
| **prowler-cloud/prowler** | New `memorydb_cluster_in_transit_encryption_enabled` check | [#12246](https://github.com/prowler-cloud/prowler/pull/12246) ✅ |
| **prowler-cloud/prowler** | New `cognito_user_pool_account_recovery_sms_not_preferred` check | [#12251](https://github.com/prowler-cloud/prowler/pull/12251) ✅ |
| **getmoto/moto** | Cognito: stop inventing an `AccountRecoverySetting` for new pools | [#10143](https://github.com/getmoto/moto/pull/10143) ✅ |
| **getmoto/moto** | EventBridge and Kinesis list pagination (`NextToken`) | [#10144](https://github.com/getmoto/moto/pull/10144), [#10161](https://github.com/getmoto/moto/pull/10161) ✅ |
| **cloud-custodian/cloud-custodian** | Azure: resolve resource lookups in tag values | [#10961](https://github.com/cloud-custodian/cloud-custodian/pull/10961) ✅ |
| **traceopt-ai/traceml** | Windows support: guard `SO_REUSEPORT`, Windows CI smoke test | [#264](https://github.com/traceopt-ai/traceml/pull/264), [#285](https://github.com/traceopt-ai/traceml/pull/285) ✅ |
| **enuno/unifi-mcp-server** | Test coverage 74% → 81% past the CI gate; fixed 2 bugs it surfaced | [#115](https://github.com/enuno/unifi-mcp-server/pull/115) ✅ |
| **Climate-Vision/ClimateVision** | Carbon analytics API + ONNX Runtime inference with PyTorch fallback | [#124](https://github.com/Climate-Vision/ClimateVision/pull/124), [#126](https://github.com/Climate-Vision/ClimateVision/pull/126) ✅ |
| **open-telemetry/…-python-contrib** | Logging: don't unlink log-record factories chained after ours | [#4905](https://github.com/open-telemetry/opentelemetry-python-contrib/pull/4905) ✅ |
| **prowler-cloud/prowler** | New `backup_vaults_lock_enabled` check | [#12249](https://github.com/prowler-cloud/prowler/pull/12249) ✅ |
| **nats-io/nats.py** | Expose the disconnect cause to `disconnected_cb` while reconnecting | [#1100](https://github.com/nats-io/nats.py/pull/1100) ✅ |
| **brekkylab/backlot** | S3 `Range` header parsing matched to behaviour measured on Amazon S3 | [#1709](https://github.com/brekkylab/backlot/pull/1709) ✅ |
| **brekkylab/backlot** | GitHub issue search: negated `label:`/`author:`/`state:`/`is:merged` qualifiers answer as the real API does | [#1879](https://github.com/brekkylab/backlot/pull/1879) ✅ |
| **bridgecrewio/checkov** | Accept `aws:kms:dsse` as valid S3 server-side encryption | [#7634](https://github.com/bridgecrewio/checkov/pull/7634) 🔵 |

<sub>✅ merged · 🔵 in review</sub>

The Grafana Alloy scenario is a representative deep-dive:

**Merged upstream — [grafana/alloy-scenarios #147](https://github.com/grafana/alloy-scenarios/pull/147)**
A CloudWatch-metrics scenario that runs end-to-end against LocalStack with no real AWS account — Grafana Alloy → Prometheus in ~90 seconds. Merged by Grafana DevRel with all 12 CI checks green.

**Formal verification tool — [iamprover](https://github.com/UTKARSH698/iamprover)** · [![PyPI](https://img.shields.io/pypi/v/iamprover?style=flat-square)](https://pypi.org/project/iamprover/)
Encodes AWS IAM policy-evaluation semantics into the Z3 SMT solver and **proves** declared security invariants over all actions and resources — or returns a concrete counterexample (principal, action, resource). Ships a privilege-escalation catalogue, cross-account trust analysis, and a GitHub Action that gates Terraform changes. It applies the preprint below to real cloud policies.

**Formal verification — [security-invariants-rbac](https://github.com/UTKARSH698/security-invariants-rbac)** · [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.20686317-blue?style=flat-square)](https://doi.org/10.5281/zenodo.20686317)
An independent preprint (not peer-reviewed) showing that three role-based access-control invariants — role-permission separation, transaction atomicity under revocation, and gateway policy consistency — each hold per-service but **break under cross-service concurrency**. A TLC-equivalent BFS checker explores the *complete* reachable state space: the buggy design reaches **188,160 distinct states with all three invariants violated**; the fixed design collapses to **4,928 states and holds clean**. Spec, traces, and checker are reproducible.

---

## Featured Projects

### [CloudFlow](https://github.com/UTKARSH698/CloudFlow) — Distributed SAGA Orchestration on AWS
Serverless order processing built around the SAGA pattern using Step Functions, DynamoDB, and AWS CDK. Implements idempotency as a security primitive, DynamoDB-backed circuit breakers shared across the Lambda fleet (cold-start safe), event sourcing with full audit trail, and explicit compensation paths. Load-tested at **1,100+ req/min (P99 < 120ms)** on LocalStack. 50+ tests covering all distributed failure modes.

`Python` `AWS Step Functions` `CDK` `DynamoDB` `SQS` `EventBridge` `X-Ray` `LocalStack`

---

### [CSPM](https://github.com/UTKARSH698/CSPM) — Cloud Security Posture Management
Serverless, event-driven AWS security automation with 23 checks mapped to the **CIS AWS Foundations Benchmark v1.5**. Auto-remediates safe misconfigurations (S3 public access, open security group rules), publishes compliance scores to CloudWatch, and alerts via SNS. IPv4 + IPv6 coverage; port-range aware SG checks that catch TCP 0–65535 rules most tools miss. 87 tests with moto mocks.

`Python` `AWS Lambda` `EventBridge` `Terraform` `IAM` `CloudTrail` `boto3`

---

### [Cloud_Pulse](https://github.com/UTKARSH698/Cloud_Pulse) — Serverless Analytics Pipeline
Lambda Architecture (batch + speed layers) on AWS serverless. Kinesis real-time streaming + SQS/S3/Athena batch path, Cognito JWT auth enforced at API Gateway, Hive-partitioned S3 data lake, React dashboard. **15 Terraform files**, full CI/CD pipeline, **~55ms P50 ingest latency**. Fail-open speed layer: Kinesis failure degrades to stale data, not data loss. Batch path stays within AWS Free Tier; Kinesis streaming runs ~$0.36/day.

`Python` `Kinesis` `Athena` `DynamoDB` `Terraform` `Cognito` `GitHub Actions`

---

### [agrifuture-platform](https://github.com/UTKARSH698/agrifuture-platform) — AI-Powered Agricultural Intelligence Platform
Production full-stack platform with **6 AI modules** (crop intelligence, disease detection, drone terrain analysis, market forecasting, digital twin simulation, conversational AI), live data feeds, Razorpay payments, OTP auth (email + SMS), and multi-language support across 7 Indian languages. **12,500+ lines** of TypeScript/React, deployed on Render with PostgreSQL.

`TypeScript` `React 19` `Node.js` `PostgreSQL` `Google Gemini` `Razorpay` `Express`

---

### [wikiqa-rag-system](https://github.com/UTKARSH698/wikiqa-rag-system) — Production RAG Pipeline
Full-stack retrieval-augmented generation over Wikipedia. Bi-encoder FAISS retrieval + cross-encoder re-ranking (**P@5 from ~0.60 to ~0.80**), source diversity enforcement, SSE token streaming, multi-LLM support (Groq/OpenAI/Anthropic), faithfulness scoring (LLM-as-judge hallucination detection), Prometheus/Grafana observability. Deployable on EC2 free tier.

`Python` `FastAPI` `FAISS` `React 18` `Prometheus` `Grafana` `Docker`

---

<div align="center">

*Distributed systems · Cloud infrastructure · Security automation · Available for remote roles*

</div>
