# Hexagonal Boundaries & 11 Enterprise Layers

> Part of [`oenexa-ai-core` Architecture](../../ARCHITECTURE.md).

## 1. Hexagonal Rings (`Ring 4 -> Ring 2 -> Ring 1`)

- **Ring 4 — Primary Adapters (`:api`):** `AutonomousAgentEcosystemController` (`/api/v4/agents/*`), `EnterpriseMemoryHierarchyController` (`/api/v4/memory/*`), `ModelContextProtocolController` (`/api/v4/mcp/*`), `IntelligentChatController` (`/api/v1/chat/*`), `EnterpriseSubscriptionController` (`/api/v1/billing/*`), `EnterpriseVoiceController` (`/api/v1/voice/*`), `EnterpriseMediaController` (`/api/v1/media/*`), `AiSoftwareEngineerController` (`/api/v1/engineer/*`).
- **Ring 3 — Secondary Adapters (`:infrastructure`):** Spring Data JPA (`PostgreSQL`), Flyway migrations (`V1`–`V6`), NIO `MappedByteBuffer` NVMe cache, Redis adapter.
- **Ring 2 — Application Services (`:application`):** `EnterpriseAgentEcosystemService`, `EnterpriseMemoryHierarchyService`, `ModelContextProtocolService`, `IntelligentConversationService`, `EnterpriseSubscriptionService`, `EnterpriseVoiceService`, `EnterpriseMediaService`, `AiSoftwareEngineerService`.
- **Ring 1 — Domain Core (`:domain`):** Pure immutable records & contracts (`AutonomousAgentEcosystemDomain`, `EnterpriseMemoryHierarchyDomain`, `ModelContextProtocolDomain`, `ChatDomain`, `SubscriptionDomain`, `VoiceDomain`, `MediaDomain`, `AiEngineerDomain`).

## 2. Standardized 11-Layer Pattern

| # | Layer | Package | Canonical Implementations / Examples |
| :--- | :--- | :--- | :--- |
| 1 | Controller | `api/controller` | REST & SSE controllers |
| 2 | Service | `application/service` | Use-case orchestrators & cognitive pipelines |
| 3 | Repository | `infrastructure/persistence/repository` | Spring Data JPA interfaces |
| 4 | Entity | `infrastructure/persistence/entity` | PostgreSQL JPA entities |
| 5 | DTO | `api/dto` | Boundary payloads wrapped in `ApiResponse<T>` |
| 6 | Mapper | `{application,infrastructure}/mapper` | `AuthDtoMapper`, `ChatDtoMapper`, `ChatMessageEntityMapper`, etc. |
| 7 | Validation | `application/validation` | `AuthValidator`, `ChatValidator`, `KnowledgeValidator`, `MemoryValidator`, etc. |
| 8 | Configuration | `{infrastructure,api}/config` | `AuthDomainConfig`, `AgentBrainConfig`, `OenexaWebMvcConfig`, etc. |
| 9 | Exceptions | `domain/exception`, `api` | `AuthDomainException`, etc. mapped to RFC 7807 `GlobalErrorHandler` |
| 10 | Security | `application/security` | Multi-tenant domain guards (`AuthSecurityPolicy`, `AgentSecurityPolicy`, etc.) |
| 11 | Tests | `*/src/test` | Zero-Mock JUnit 5 suites (`797` ecosystem verification suite) |
