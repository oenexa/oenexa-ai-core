# OENEXA AI Core — System Architecture Blueprint

> **Stack:** Java 25 LTS (Virtual Threads, ZGC) | Spring Boot 4.1.1 | PostgreSQL 15/17 (`pgvector`) | Redis 7 | Gradle
> **Paired UI:** [`oenexa-ai-web`](../../oenexa-ai-web) (`http://localhost:5173` dev / `:3000` Docker)
> **Workspace Map:** [`AI_AGENT_DEVELOPER_REPO_MAPPING.md`](../../oenexa-architecture/blueprints/AI_AGENT_DEVELOPER_REPO_MAPPING.md)

## 1. System Context & Container Topology

```mermaid
flowchart LR
    UI["oenexa-ai-web (:3000 / :5173)"] -->|/api/* SSE & REST| Core["oenexa-ai-core (:8080, Java 25 Virtual Threads)"]
    Core -->|JDBC| PG["PostgreSQL + pgvector (:5432)"]
    Core -->|RESP| Redis["Redis (:6379)"]
    Core -->|mmap| SSD["NVMe SSD Cache"]
    Core -->|HTTPS / HTTP| LLM["Cloud LLMs (Claude, Gemini, GPT-4o, DeepSeek) & Local Ollama (:11434)"]
```

## 2. Four Clean Hexagonal Modules

| Module | Layer | Responsibility | Verification Gate |
| :--- | :--- | :--- | :--- |
| **`:domain`** | Inner Hexagon | Pure Java 25 records, sealed contracts, domain events (zero frameworks) | Zero-Mock JUnit 5 (100% gate) |
| **`:application`** | Orchestration | Swarm DAG scheduler, 7-layer memory, RAG, MCP v1.0 runtime, LLM router | Zero-Mock JUnit 5 |
| **`:infrastructure`** | Outer Adapters | Spring Data JPA, Flyway migrations, NVMe `MappedByteBuffer` cache, Redis | Zero-Mock JUnit 5 |
| **`:api`** | Inbound Adapters | REST controllers (`/api/v4/*`, `/api/v1/*`), RFC 7807 errors, Actuator probes | Zero-Mock JUnit 5 |

Dependency rule: `:api` & `:infrastructure` depend inward on `:application` and `:domain`; `:domain` has zero external dependencies.

## 3. Feature Architecture Guides

- [01 — Hexagonal Boundaries & 11 Enterprise Layers](architecture/01-hexagonal-and-layers.md)
- [02 — Java 25 Virtual Threads & Autonomous Agent Swarm](architecture/02-virtual-threads-and-agents.md)
- [03 — SSD-First Memory Engine V2 & MCP v1.0](architecture/03-memory-engine-and-mcp.md)
- [Live LLM Production Deployment Guide](deployment/PRODUCTION_DEPLOYMENT_GUIDE.md)

## 4. Non-Negotiable Quality Invariants

- **Zero-Mock Testing:** All tests execute real domain records, concrete services, and in-memory H2/Testcontainers persistence — no Mockito/stubs.
- **File Brevity:** Source files stay strictly under `385–400` lines; **80%+** JaCoCo line/branch coverage enforced on builds.

## Operations, Security & Contributing Baseline

- **Health & Metrics:** `GET /api/health/live`, `GET /api/health/ready`, `GET /metrics` (SLOs: 99.99% uptime, P95 < 50ms, <= 0.01% 5xx).
- **Deployment:** Declarative GitOps reconciliation via ArgoCD (`deploy/base/` and overlays) with signed images and health verification.
- **Security:** mTLS internal transport, TLS 1.3 + AES-256-GCM at rest, dynamic Vault secrets, and confidential reporting to `security@oenexa.com`.
- **Workflow:** Branch as `feat/<ticket>-<slug>` or `fix/<ticket>-<slug>` with Conventional Commits; run repository test suites and PR checks before merge.
