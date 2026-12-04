# Wilmer Andrés Erazo Reyes

**Senior Backend & AI Systems Engineer** — Cali, Colombia  
[Portfolio & Research Wing](https://wilmer-erazo.github.io) · [LinkedIn](https://www.linkedin.com/in/wilmer-andr%C3%A9s-erazo-reyes-8647761b2/) <!-- guardrails:ignore -->

---

I design and operate high-concurrency distributed backend systems in **Go** (serving **15M+ active users** at **99%+ uptime** on GCP) and build **deterministic infrastructure for AI systems**: fail-closed tool & secret guardrails, citation-verified retrieval pipelines, and reproducible evaluation gates wired directly into CI.

### Flagship Open-Source Systems

| Repository | Focus | Verified Engineering Signals |
|---|---|---|
| [**agent-guardrails**](https://github.com/wilmer-erazo/agent-guardrails) | Deterministic, fail-closed safety & policy gate for tool-using AI agents | Python 3.11+ · **0 runtime dependencies** · Secret/PII/entropy scanner, declarative tool policy (`allow` / `deny` / `ask`), cumulative spend ledger, append-only audit log, `pre-commit` & `PreToolUse` hooks (`40/40` tests) |
| [**rag-with-receipts**](https://github.com/wilmer-erazo/rag-with-receipts) | Retrieval-augmented QA that answers only with verbatim-verified citations or abstains | Python 3.11+ · **0 runtime dependencies** · Hybrid BM25 + dense RRF, deterministic claim verifier (no LLM-as-judge), CI eval gate (`93.5%` citation precision · `100%` faithfulness · `97.6%` abstention accuracy · `5.1 ms` p95) |

### Research Wing — Kaggle Arena & Academic R&D

- **Generalist Gaming Agents (GARC / Kaggle, Dec 2026 – Feb 2027)** *(Active Competition — code & ablation postmortem open post-deadline)*: Designing dual-speed real-time control architectures (20 Hz visual reflex & anti-stuck bandit + asynchronous multimodal planning on offline 96 GB GPU) across 32 unseen browser games without pausing gameplay.
- **EAiFi Platform — SINGBIO Research Group (Universidad de Caldas)**: Multilingual academic peer-review and research workflow platform built with Next.js, TypeScript, Prisma, PostgreSQL/Supabase, AWS, and Playwright + Axe-core accessibility gates ([Live Platform](https://eaifi-platform.vercel.app)).
- **Peer-Reviewed Publication (ACOFI 2019 · MinCiencias CvLAC)**: *"Videojuego serio inmersivo de realidad aumentada como apoyo en el tratamiento de fobias específicas"* — Systems & Computing Engineering, Universidad de Caldas.

### Core Stack

- **Distributed Systems & Backend:** Go, Python, TypeScript / Node.js, Elixir, REST, asynchronous event-driven pipelines, idempotency, backpressure, CQRS, 5+ years of production on-call ownership.
- **Cloud & Data:** Google Cloud Platform (GKE, Cloud Spanner, Pub/Sub, BigQuery, Cloud Run), AWS (Bedrock, Aurora RDS, DynamoDB, SQS, S3, Cognito), Cloudflare Workers, PostgreSQL (`pgvector` / `halfvec`).
- **AI Engineering & Reliability:** Deterministic tool-call gates, hybrid RAG with citation verification and calibrated abstention, reproducible evaluation harnesses in CI/CD, Playwright + Axe automated verification.
