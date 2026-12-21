# Java 25 Virtual Threads & Autonomous Agent Swarm

> Part of [`oenexa-ai-core` Architecture](../../ARCHITECTURE.md).

## 1. Concurrency Model (Virtual Threads vs. OS Threads)

Because LLM, vector, and network I/O dominate `95%+` of execution time, each agent task runs on an isolated Java 25 Virtual Thread:

- **Heap Footprint:** `~1–2 KB` dynamic continuation stack vs. `~1 MB` upfront OS thread stack (`500x–1,000x` less RAM).
- **Yield Latency:** `10–50 ns` JVM continuation unmount vs. `1–2 us` OS kernel context switch, eliminating carrier thread pinning.

## 2. Execution Strategies & 10-Agent DAG

```mermaid
graph TD
    Goal["Directive"] --> PM["1. Product Manager"] --> Arch["2. System Architect"]
    Arch --> Eng["3. Software Engineer"] & Data["7. Data Engineer"] & Res["6. Research"]
    Eng --> Sec["4. Security"] --> DevOps["5. DevOps"]
    Eng & Data & DevOps --> QA["8. QA & Verification"]
    QA --> Fin["9. Financial Analyst"] --> CS["10. Customer Support"]
    QA -.->|"Test Failure"| SelfHeal["Self-Healing Reflection"] -.-> Eng
```

- **`PARALLEL_MAX_SPEED`:** Dispatches agent virtual threads concurrently behind a structured barrier (`4.5x–5.5x` speedup: $S = \frac{\sum T_{\text{seq}}}{\max(T_{\text{agent}}) + T_{\text{barrier}}}$).
- **`PHASED_PIPELINE`:** Runs dependency-ordered stages (*Stage 1 Architecture/Research* $\to$ *Stage 2 Engineering/Security/Data* $\to$ *Stage 3 QA/DevOps*), isolating individual agent exceptions (`FAILED` status) without aborting peer threads.

## 3. Swarm & Cognitive Improvement Endpoints

| Endpoint | Responsibility |
| :--- | :--- |
| `POST /api/v4/agents/swarm/execute` | Dispatch `PARALLEL_MAX_SPEED` or `PHASED_PIPELINE` virtual-thread swarm |
| `GET /api/v4/agents/swarm/threads` | Query active/historical thread telemetry & memory metrics |
| `GET /api/v4/agents/swarm/{swarmId}` | Fetch speedup calculation and synthesized artifacts |
| `GET /api/v4/agents` | Return active agent persona schemas |

- **Self-Learning Loop:** Dynamic pattern weighting ($\text{Weight} = \frac{\text{Success}}{\text{Success} + \text{Failure}}$), `0.85` logic audit baseline, and 7-stage refinement (*Analyze -> Detect -> Solve -> Verify -> Learn -> Upgrade -> Apply*).
- **Core Code Anchors:**
  - Domain: [`OenexaAutonomousProblemSolverDomain.java`](../../domain/src/main/java/com/oenexa/domain/model/cognitive/OenexaAutonomousProblemSolverDomain.java), [`OenexaVNextDomain.java`](../../domain/src/main/java/com/oenexa/domain/model/cognitive/OenexaVNextDomain.java)
  - Engine & UI: [`OenexaAutonomousProblemSolverEngine.java`](../../application/src/main/java/com/oenexa/application/cognitive/OenexaAutonomousProblemSolverEngine.java), [`OenexaAutonomousLifecycleOrchestrator.java`](../../application/src/main/java/com/oenexa/application/cognitive/OenexaAutonomousLifecycleOrchestrator.java), [`OenexaAutonomousEngineeringSystem.java`](../../application/src/main/java/com/oenexa/application/vnext/OenexaAutonomousEngineeringSystem.java), [`OenexaAutonomousIssueHandlingController.java`](../../api/src/main/java/com/oenexa/api/controller/OenexaAutonomousIssueHandlingController.java), [`OenexaVNextEngineeringController.java`](../../api/src/main/java/com/oenexa/api/controller/OenexaVNextEngineeringController.java), and [`autonomousIssueHandlingService.ts`](../../../oenexa-ai-web/src/services/autonomousIssueHandlingService.ts)
