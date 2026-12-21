# OENEXA AI Core — Live LLM & Production Deployment Guide

## 1. Universal Live LLM Gateway (`OenexaLiveLlmGatewayService.java`)

Replaces synthetic offline fallbacks (`ChatResponseSynthesisEngine` / simulated swarm delays) with non-blocking `java.net.http.HttpClient` calls:

| Provider | Endpoint | Models / Mode | Config Env Var |
| :--- | :--- | :--- | :--- |
| **Anthropic** | `https://api.anthropic.com/v1/messages` | Claude 3.5 Sonnet | `ANTHROPIC_API_KEY` |
| **OpenAI** | `https://api.openai.com/v1/chat/completions` | GPT-4o, o3-mini | `OPENAI_API_KEY` |
| **DeepSeek** | `https://api.deepseek.com/chat/completions` | DeepSeek V3, DeepSeek R1 | `DEEPSEEK_API_KEY` |
| **Google Gemini** | `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash` | Gemini 2.5 Flash | `GEMINI_API_KEY` |
| **Local Ollama** | `http://localhost:11434/api/generate` | `deepseek-r1:8b`, `llama3.3` (air-gapped) | Auto-detected |

Each virtual-thread persona in `OenexaAgentThreadOrchestratorService.java` (`ARCHITECT`, `SOFTWARE_ENGINEER`, `SECURITY`, `QA`, `DEVOPS`, `DATA_ENGINEER`) routes live prompts directly through the gateway.

## 2. Production Stack Deployment

1. Copy `.env.production.example` to `.env.production` and set at least one cloud LLM key (or run `ollama run deepseek-r1:8b` locally).
2. Build and start containers:
   ```bash
   docker compose -f docker-compose.prod.yml --env-file .env.production up -d --build
   ```
   Starts `oenexa-postgres` (`:5432`), `oenexa-redis` (`:6379`), `oenexa-ai-core` (`:8080`), and `oenexa-ai-web` (`:5173` / `:80`).
3. Verify probes & UI:
   ```bash
   docker compose -f docker-compose.prod.yml ps
   curl -s http://localhost:8080/actuator/health
   ```
   - Web UI: `http://localhost:5173` | OpenAPI / Swagger UI: `http://localhost:8080/swagger-ui.html`
