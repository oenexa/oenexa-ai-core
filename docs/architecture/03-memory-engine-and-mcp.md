# SSD-First Memory Engine V2 & MCP v1.0

> Part of [`oenexa-ai-core` Architecture](../../ARCHITECTURE.md).

## 1. Memory Hierarchy (Effective Working Capacity)

Designed so `64 GB RAM + 4 TB NVMe Gen5 SSD` performs like `500 GB–1 TB` of effective context across 10M+ file repositories:

| Tier | Layer | Latency | Storage Substrate | Role |
| :--- | :--- | :--- | :--- | :--- |
| **L1** | Execution Cache | `< 1 ns` | SRAM / Registers | Active matrix & running tokens |
| **L2** | Hot Context Window | `< 50 ns` | Pinned Heap Ring Buffer | Frequent embeddings & sliding turns |
| **L3** | Working Memory | `< 100 ns` | JVM Heap / Off-Heap | Active repo files, AST graphs, agents |
| **L4** | Compressed Pool | `< 5 us` | ZSTD + INT8 Quantization | Semi-active compressed context (`64GB -> 200GB+`) |
| **L5** | NVMe Virtual Memory | `< 25 us` | Zero-Copy `MappedByteBuffer` | Historical conversations & vector mmap |
| **L6** | Permanent Knowledge | `1–15 ms` | PostgreSQL `pgvector` / Qdrant / MinIO | Source code, ADRs, runbooks, RAG chunks |

## 2. Deterministic Pipeline & Policies

1. **Lookup & Cascade Promotion:** Probes `L1 -> L2 -> RAM -> Compressed -> NVMe SSD -> Knowledge` and promotes hits upward.
2. **Prefetch Engine:** Predicts related AST files (`UserService` $\to$ `UserRepository`, `JwtService`) asynchronously on Virtual Threads.
3. **Context Compression (`100 MB -> 10–30 MB`):** Line deduplication, token pruning, embedding clustering, FP32-to-INT8 quantization, dictionary encoding.
4. **Multi-Factor Eviction:** $\text{PriorityScore} = 0.30 \times \text{Freq} + 0.35 \times \text{Recency} + 0.20 \times \text{Imp} + 0.15 \times \text{Usage}$ demoting cold items after `24h` (Compressed), `7d` (SSD), and `30d` (Knowledge Store).

## 3. Model Context Protocol (MCP v1.0)

| Endpoint | Function |
| :--- | :--- |
| `GET /api/v4/mcp/tools` | Lists MCP tools (`ast_analyzer`, `security_scanner`, `test_synthesizer`, `code_refactoring`, `architecture_diagram`, `voice_transcriber`, `svg_generator`) |
| `POST /api/v4/mcp/tools/execute` | Executes structured tool invocation |
| `GET /api/v4/mcp/resources` | Resolves `file://`, `workspace://`, and `memory://` URIs |
| `GET /api/v4/mcp/prompts` | Retrieves role-validated prompt templates |
| `POST /api/v4/mcp/rpc` | JSON-RPC 2.0 handler (`tools/list`, `tools/call`, `resources/list`, `resources/read`, `prompts/list`) |
