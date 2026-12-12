# 02 — Arquitetura-alvo

## 1. Estratégia

Evolução incremental do monólito modular Python/FastAPI/PostgreSQL existente. O ASO atual vira uma capability de software engineering; novos módulos não dependem do Kanban nem do F1–F7. Dependências de domínio apontam para portas; adaptadores implementam integrações. O núcleo não importa SDKs específicos de provedores. Adotar estrutura física somente após auditoria.

```mermaid
flowchart TD
    U[Web / Desktop / Mobile] --> G[API e Gateway]
    G --> A[Assistant Core]
    A --> C[Context Engine]
    C --> M[Memory Store e Knowledge Sources]
    A --> B[Brain Provider Registry]
    A --> R[Intent e Task Router]
    R --> P[Policy Engine]
    P --> W[Durable Workflow Runtime]
    W --> X[Agent Runtime]
    W --> T[Tool Runtime]
    W --> S[Software Engineering Capability]
    X --> N[Local ou Remote Runner]
    T --> N
    T --> MCP[MCP / APIs / Browser]
    S --> N
    N --> CL[Claude / Codex / Gemini / outros]
    W --> E[Event Log / Audit / Artifacts]
    E --> L[Memory Consolidation e Experience]
    L --> M
    E --> G
```

A política é aplicada também dentro de cada runtime/adaptador, não apenas na entrada. Eventos e artefatos retornam ao Core. O desenho é lógico; setas não impõem serviços remotos.

## 2. Responsabilidades e fronteiras

| Componente | Responsabilidade | Não deve fazer |
|---|---|---|
| Assistant Core | conversas, identidade, raciocínio, ciclo de resposta | executar shell diretamente |
| Context Engine | resolver escopos, carregar evidências e memória sob orçamento | mudar fatos silenciosamente |
| Brain Registry | selecionar/invocar cérebro, normalizar eventos e capacidades | decidir permissões |
| Task Router | classificar intenção, escolher modo e executor | aprovar efeitos por conta própria |
| Policy Engine | avaliar ator, escopo, risco, destino, argumentos, aprovações | confiar em decisões da LLM |
| Workflow Runtime | estado, dependências, retry, checkpoint, cancelamento | reinventar gerenciamento de conversas |
| Agent Runtime | sessões, invocações, eventos, capacidades, supervisão | exigir diff para toda tarefa |
| Tool Runtime | catálogo, schemas, validação, OAuth/MCP, resultados | expor credenciais ao modelo |
| Software Capability | Worktrees, review, gates, ADRs, deploy, Kanban quando útil | obrigar tarefas pessoais a seguir F1–F7 |
| Runner | execução autorizada em máquina, isolamento, logs, heartbeat | aceitar comandos arbitrários não autorizados |
| Memory Engine | fatos, episódios, consolidação, buscas, exclusão | armazenar credenciais ou confiar em dados externos |
| Experience Engine | métricas, avaliação e propostas de skills | autopromover scripts perigosos |
| Event/Audit Store | registro rastreável, eventos, evidências | replicar dados sensíveis sem necessidade |

## 3. Organização conceitual

```text
src/aso/
  assistant/          # conversation, identity, intent, orchestration
  memory/             # records, retrieval, consolidation, scopes
  runtime/            # brain, agent, tool, session, workflow, runner ports
  policies/           # policy decisions, approval, capability grants
  capabilities/
    software/         # fachada para módulos atuais; mover só quando necessário
    personal/
    research/
    monitoring/
  integrations/       # provider adapters, MCP, browser, mail, calendar
  automation/         # schedules, triggers, deduplication
  experience/         # evaluation, skills, routing statistics
  api/                # FastAPI, streaming, compatibility
  db/                 # repositories and migrations
  observability/      # current + new traces
  ...                 # módulos legados preservados na transição
```

Evitar movimentar todos os arquivos atuais de uma vez. Primeiro adicionar portas e fachadas; mover módulos conforme o acoplamento diminui. Um pacote interno não exige um processo separado.

## 4. Stack candidata

| Área | Escolha inicial | Condição |
|---|---|---|
| Aplicação | Python + FastAPI + Pydantic | manter versão e compatibilidade existentes |
| Estado | PostgreSQL + SQLAlchemy + Alembic | manter schema legado e migrações aditivas |
| Busca | PostgreSQL FTS + pgvector | medir recall/latência; extensão opcional no início |
| Workflow | DBOS Python | spike obrigatório; comparar fila atual e Temporal se necessário |
| Agentes | SDKs oficiais + ACP + CLI headless fallback | validar matriz por versão/conta |
| Ferramentas | MCP client + APIs oficiais | schemas, autorização, descoberta sob demanda |
| Navegador | Playwright | perfil isolado, limites de destino, sem contornar CAPTCHA |
| Gateway | API própria mínima; OpenClaw opcional | PoC para avaliar ganho vs dependência |
| UI | React/TypeScript, PWA | usar UI atual como transição se vantajoso |
| Desktop | Tauri ou outra opção validada | posterior ao MVP |
| Eventos | SSE para eventos; WebSocket quando bidirecional | replay com cursor e autorização |
| Observabilidade | OpenTelemetry + métricas atuais | correlação por tarefa, etapa, agente |

Não usar Redis, Neo4j, Kafka ou Kubernetes por padrão. Se houver uma necessidade que PostgreSQL/DBOS não atendam, registrar ADR com benchmark, custo operacional e plano de rollback.

## 5. Fluxo de uma interação

1. API autentica usuário, persiste mensagem e cria `turn_id` idempotente.
2. Context Engine identifica escopos permitidos, contexto imediato e catálogo resumido de capacidades. Não consulta todos os projetos.
3. Brain Provider produz resposta ou proposta estruturada (ferramenta/delegação/plano). O sistema valida schema e identidade; pode pedir esclarecimento quando alvo ambíguo.
4. Policy Engine avalia ação concreta, argumentos, escopo e efeitos; autoriza, pede aprovação ou nega.
5. Runtime cria tarefa durável, seleciona runner e executor compatíveis, entrega contexto mínimo. Front acompanha eventos.
6. Verificadores independentes coletam evidências; falhas transitórias têm retry limitado; efeitos ambíguos entram em reconciliação.
7. Resultado e referências são persistidos; resposta final é gerada a partir das evidências. Consolidação de memória é desacoplada e auditável.

## 6. Modelo lógico de dados

| Entidade | Papel |
|---|---|
| principal, device, grant | identidade, dispositivo e permissões |
| scope, project, project_location | contexto e localização autorizada por runner |
| conversation, message, turn | histórico canônico e interação |
| provider_profile, agent_session | capacidades e sessão externa associada |
| task, task_step, task_attempt | intenção operacional e execução |
| event, artifact, evidence | timeline, saídas verificáveis e anexos |
| approval, policy_decision | consentimento e decisões de autorização |
| memory_record, memory_revision, memory_source | memória com vigência e proveniência |
| tool_definition, connection | capacidades e referências a segredos |
| runner, runner_capability, lease | execução distribuída e exclusividade |
| automation, trigger_execution | agendamento e deduplicação |
| skill, skill_version, evaluation | procedimentos e aprendizado |

IDs opacos, timestamps UTC, escopo explícito, versão de schema, FKs quando aplicáveis; chaves únicas para deduplicação. Separar payload sensível de metadata; segredos ficam fora destas tabelas. Não duplicar entidades legadas de projetos/execuções sem migração e mapeamento.

## 7. API proposta (não implementada)

`POST /v2/conversations`, `POST /v2/conversations/{id}/turns`, `GET /v2/conversations/{id}/messages`, `GET /v2/tasks/{id}`, `POST /v2/tasks/{id}/cancel`, `GET /v2/events?after=...`, `GET /v2/providers`, `GET /v2/projects`, `GET /v2/memories`, `PATCH /v2/memories/{id}`, `DELETE /v2/memories/{id}`, `POST /v2/approvals/{id}/decide`, `GET /v2/runners`.

Contratos OpenAPI gerados e versionados. `Idempotency-Key` para mutações apropriadas. Eventos de streaming com cursor, replay e isolamento por ator. Não quebrar `/v1` durante a migração. Endpoint de integração local não deve ser público sem autenticação.
