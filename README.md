# Solution Architect Agent — AWS Bedrock

An AI-powered Solution Architect agent that takes client requirements (meeting transcripts, RFPs, emails) and generates complete, multi-option cloud architecture proposals in under 60 seconds — backed by private knowledge base context, security review, cost analysis, and implementation roadmaps.

Built for a cloud consulting practice handling DevOps, multi-cloud, migration, and AI solutions.

> **What used to take a Senior SA 2–4 hours of manual research now takes under 60 seconds.**

---

## The Problem

No single consultant can read every AWS case study, whitepaper, architecture pattern, and best practice. Architecture proposals required hours of manual research, carried the risk of missing better solutions or cost traps, and produced generic recommendations disconnected from past project learnings. After client onboarding, optimization opportunities slipped through as focus shifted to delivery.

We evaluated existing tools — the closest was JUTEQ Cloud Architect Agent, but it's experimental and too generic for consulting-specific context. Nothing in the market did what we needed.

---

## Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                        DATA INGESTION PIPELINE                       │
│                                                                      │
│  ┌───────────┐    ┌────────────────┐    ┌──────────────────────┐    │
│  │  Fathom   │───▸│  Lambda        │───▸│  Amazon S3           │    │
│  │  (Meeting │    │  (cron/webhook │    │  (Knowledge Base     │    │
│  │  Records) │    │   pulls API,   │    │   Data Source)       │    │
│  └───────────┘    │   formats &    │    │                      │    │
│                   │   stores)      │    │  ├── clients/        │    │
│  ┌───────────┐    └────────────────┘    │  │   └── <client>/   │    │
│  │  Manual   │─────────────────────────▸│  │       ├── sow     │    │
│  │  Uploads  │  (playbooks, gotchas,    │  │       ├── arch    │    │
│  │  (SOWs,   │   compliance docs,       │  │       └── notes   │    │
│  │   RFPs)   │   reference guides)      │  ├── gotchas/        │    │
│  └───────────┘                          │  ├── reference/      │    │
│                                         │  ├── compliance/     │    │
│                                         │  └── internal/       │    │
│                                         └──────────┬───────────┘    │
│                                                     │               │
│                              ┌───────────────────┐  │               │
│                              │  Scheduled Lambda  │  │               │
│                              │  (cron re-sync     │◀─┘               │
│                              │   triggers KB      │                  │
│                              │   data ingestion)  │                  │
│                              └────────┬──────────┘                  │
└───────────────────────────────────────┼──────────────────────────────┘
                                        ▼
┌──────────────────────────────────────────────────────────────────────┐
│                     BEDROCK KNOWLEDGE BASE                           │
│                                                                      │
│  ┌─────────────────┐    ┌──────────────────┐    ┌────────────────┐  │
│  │  S3 Data Source  │───▸│  Titan Text      │───▸│  S3 Vectors    │  │
│  │  (raw documents) │    │  Embeddings V2   │    │  (vector store)│  │
│  │                  │    │  (chunking +     │    │                │  │
│  │                  │    │   embedding)     │    │  90% cheaper   │  │
│  │                  │    │                  │    │  than OpenSearch│  │
│  └─────────────────┘    └──────────────────┘    └────────────────┘  │
│                                                                      │
│  Chunking Strategy: Hierarchical                                     │
│  (preserves document context for better retrieval quality)           │
└──────────────────────────────────────┬───────────────────────────────┘
                                       │
                                       ▼
┌──────────────────────────────────────────────────────────────────────┐
│                     BEDROCK SA AGENT                                  │
│                                                                      │
│  Model: Claude Sonnet 4 (Global)                                     │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────┐      │
│  │                  17 Built-in Capabilities                   │      │
│  │                                                             │      │
│  │  • Multi-option architecture generation (always 3 options)  │      │
│  │  • Gap detection (what client didn't ask but needs)         │      │
│  │  • Cost analysis with per-service Bill of Materials         │      │
│  │  • Security architecture (Cognito, IAM, VPC, encryption)   │      │
│  │  • Well-Architected Framework gap analysis                  │      │
│  │  • Vendor lock-in assessment                                │      │
│  │  • Implementation roadmap with phased dependencies          │      │
│  │  • Follow-up question generation                            │      │
│  │  • Data flow diagram generation                             │      │
│  │  • Compliance mapping (HIPAA, SOC2, PCI-DSS)               │      │
│  │  • Team skill-level awareness (avoids overwhelming clients) │      │
│  │  • Past project pattern matching via Knowledge Base         │      │
│  │  • Service anti-pattern detection                           │      │
│  │  • DR/HA recommendation                                     │      │
│  │  • Monitoring architecture suggestion                       │      │
│  │  • Migration pathway analysis                               │      │
│  │  • Source citation from Knowledge Base documents            │      │
│  └─────────────────────────────────┬───────────────────────────┘      │
│                                    │                                  │
│  Tools:                            │                                  │
│  ├── Knowledge Base Retrieval      │                                  │
│  └── Web Search (latest AWS docs)  │                                  │
└────────────────────────────────────┼──────────────────────────────────┘
                                     │
                                     ▼
┌──────────────────────────────────────────────────────────────────────┐
│                          OUTPUT                                      │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │  Structured Architecture Proposal                             │    │
│  │                                                               │    │
│  │  1. Three architecture options with trade-offs                │    │
│  │  2. Security design (built into every recommendation)         │    │
│  │  3. Per-service cost estimate + Bill of Materials              │    │
│  │  4. Data flow diagrams                                        │    │
│  │  5. Phased implementation roadmap                             │    │
│  │  6. Well-Architected gap analysis                             │    │
│  │  7. Follow-up questions for next client meeting               │    │
│  │  8. Knowledge Base source citations                           │    │
│  └──────────────────────────────────────────────────────────────┘    │
│                                                                      │
│  Supports multi-turn follow-up conversations                         │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Knowledge Base Structure

The agent's power comes from private consulting context that Claude can't find on the internet:

```
s3://sa-agent-knowledge-base/
│
├── clients/
│   └── <client-name>/
│       ├── transcripts/       # Fathom meeting transcripts (auto-ingested via Lambda)
│       ├── sow/               # Statements of work, contracts
│       ├── architecture/      # Architecture decisions, diagrams
│       └── outcomes/          # Project results, lessons learned
│
├── gotchas-and-lessons/
│   ├── cost-traps.md          # Real-world cost surprises (NAT Gateway, data transfer, etc.)
│   ├── migration-pitfalls.md  # What went wrong on past migrations
│   └── service-limitations.md # Things AWS docs don't tell you
│
├── reference/
│   ├── well-architected/      # AWS Well-Architected Framework
│   ├── reference-architectures/# Proven patterns for common use cases
│   └── decision-guides/       # When to use X vs Y
│
├── compliance/
│   ├── hipaa/                 # HIPAA architectural requirements
│   ├── soc2/                  # SOC2 controls mapping
│   └── pci-dss/               # PCI-DSS architecture guides
│
└── internal/
    ├── playbooks/             # How we deliver (templates, processes)
    ├── effort-benchmarks/     # How long things actually take
    └── pricing/               # Our pricing models and margins
```

The agent combines this private knowledge with Claude's built-in AWS expertise and real-time web search to generate recommendations that are both technically sound and specific to our consulting context.

---

## POC Results

Tested with a real-world scenario:

> *"A small SaaS company — 4 developers, Python stack, no AWS experience, $500/month budget, 1,000 daily active users — needs to deploy a web application."*

**Agent produced in under 60 seconds:**

| Option | Approach | Est. Cost | Complexity |
|--------|----------|-----------|------------|
| A — Cost-Optimized | Serverless (Lambda + DynamoDB + API Gateway) | $50–150/mo | Low |
| B — Balanced  | App Runner + RDS PostgreSQL | $85–140/mo | Low-Medium |
| C — Performance-Optimized | ECS Fargate + Aurora + ElastiCache | $350–500/mo | High |

**What the agent got right without being told:**
- Recommended Option B as best fit for a 4-person team with no AWS experience
- Avoided complex services (EKS, Kafka) that would overwhelm the team's skill level
- Included complete security architecture (Cognito, JWT, VPC, encryption, IAM)
- Generated data flow diagrams showing how services connect
- Produced a detailed Bill of Materials with per-service cost breakdown
- Created a 4-phase implementation roadmap with dependencies
- Ran a Well-Architected Framework gap analysis, flagged missing DR, monitoring, and compliance
- Separated "what client asked for" from "what we recommend they also consider"
- Generated 7 specific follow-up questions for the next client meeting
- Cited sources from the Knowledge Base (Well-Architected Framework, Serverless Lens)

---

## Technology Stack

| Component | Choice | Why |
|-----------|--------|-----|
| AI Brain | Amazon Bedrock Agent | Fully managed, serverless, pay-per-use, no infra to maintain |
| Reasoning Model | Claude Sonnet 4 (Global) | Best quality-to-cost ratio for complex SA reasoning |
| Knowledge Base | Bedrock Knowledge Base + S3 data source | Managed RAG pipeline — auto chunking, embedding, retrieval |
| Document Storage | Amazon S3 | Private documents — playbooks, gotchas, client transcripts |
| Vector Store | Amazon S3 Vectors | **90% cheaper than OpenSearch Serverless**, pay-per-use, no minimum |
| Embeddings | Amazon Titan Text Embeddings V2 | Low cost, converts documents to searchable vectors |
| Chunking | Hierarchical | Preserves document context → better retrieval quality |
| Transcript Ingestion | Lambda + Fathom API | Cron-triggered Lambda pulls meeting transcripts, formats, stores to S3 |
| KB Sync | Scheduled Lambda (cron) | Periodically re-syncs Knowledge Base when new documents land in S3 |
| Web Search | Bedrock tool | Fetches latest AWS content beyond what's in the Knowledge Base |

---

## Cost

### POC Cost (What this actually cost to build and test)

| Component | Cost | Notes |
|-----------|------|-------|
| S3 storage | ~$0.05 | Few MB of PDFs and markdown |
| S3 Vectors | ~$0.10–0.50 | Pay-per-use, no minimum |
| Titan Embeddings V2 | ~$0.10–0.20 | One-time document ingestion |
| Claude Sonnet 4 | ~$1–3 | ~10–15 test queries |
| Bedrock Agent | $0.00 | No invocation fee |
| Bedrock Knowledge Base | $0.00 | No separate fee |
| IAM roles/policies | $0.00 | Free |
| **Total POC** | **~$1.50–4.00** | **Entire agent built and tested for under $6** |

### Production Monthly Cost

| Usage | Claude Tokens | S3 + Vectors | CloudWatch | **Total** |
|-------|--------------|-------------|------------|-----------|
| Idle | $0.00 | ~$0.10 | ~$0.01 | **~$0.11** |
| Light (25–40 queries) | ~$8–15 | ~$0.50–1 | ~$1–2 | **~$10–18** |
| Normal (50–75 queries) | ~$15–35 | ~$1–2 | ~$2–3 | **~$18–40** |
| Heavy (100+ queries) | ~$35–70 | ~$2–3 | ~$3–5 | **~$40–78** |

**Key cost decision:** S3 Vectors instead of OpenSearch Serverless saves ~$350/month in baseline costs. OpenSearch charges even at zero usage. S3 Vectors doesn't.

---

## Business Impact

| Before (Manual) | After (SA Agent) |
|-----------------|-----------------|
| 2–4 hours per architecture proposal | Under 60 seconds |
| Risk of missing better solutions | Agent searches broader than any single person |
| Generic proposals | Grounded in past projects and real gotchas |
| Security as an afterthought | Security built into every recommendation |
| Single architecture suggestion | Always 3 options with trade-offs |
| Knowledge stays in people's heads | Knowledge captured in KB, grows with every project |
| Missing follow-up questions | Agent generates specific questions from gaps it finds |

---

## Data Ingestion Flow

```
Meeting happens
      │
      ▼
Fathom AI transcribes the recording
      │
      ▼
Lambda (cron-triggered)
├── Pulls transcript from Fathom API
├── Formats into structured markdown
├── Stores in S3: clients/<client-name>/transcripts/
└── Tagged with client name, date, meeting type
      │
      ▼
Scheduled Lambda (cron)
├── Detects new/updated documents in S3
└── Triggers Bedrock Knowledge Base re-sync
      │
      ▼
Bedrock Knowledge Base
├── Hierarchical chunking of new documents
├── Titan Embeddings V2 generates vectors
└── Vectors stored in S3 Vectors
      │
      ▼
Agent now has the latest client context
for next query
```

---

## Current Status & Roadmap

### ✅ Built and Working
- Bedrock Agent with Claude Sonnet 4 + 17 SA capabilities
- Knowledge Base with S3 data source + S3 Vectors
- Hierarchical chunking for context-preserving retrieval
- Web search tool for latest AWS content
- Fathom → Lambda → S3 transcript ingestion pipeline
- Scheduled KB re-sync via cron Lambda
- Multi-turn follow-up conversation support
- POC validated with real client scenarios

###  Next Steps
| Priority | Feature |
|----------|---------|
| 1 | Expand Knowledge Base — upload remaining gotchas, benchmarks, playbooks |
| 2 | Slack integration — slash command interface for daily SA team use |
| 3 | Chat UI — Streamlit or internal web app for non-Slack users |
| 4 | Deploy on live client requirements |
| 5 | Feedback loop — project outcomes fed back into KB after each engagement |
| 6 | Cost calculator + architecture diagram generation as separate agent tools |

---

## Important Note

This agent doesn't replace human judgment. It acts as a well-read Senior Architect that does exhaustive research and structured analysis in seconds. The SA team reviews, refines, and makes the final call on what goes to the client.

---

## Tech Stack

`Amazon Bedrock` · `Claude Sonnet 4` · `Bedrock Knowledge Base` · `S3 Vectors` · `Titan Embeddings V2` · `AWS Lambda` · `Amazon S3` · `Fathom AI` · `Python` · `Serverless`

---

## Author

**[Dikshita Deshmukh](https://www.linkedin.com/in/dikshita-deshmukh-7491941b8/)** — DevOps Engineer
