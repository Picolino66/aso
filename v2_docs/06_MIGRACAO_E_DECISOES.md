# 06 — Migração do ASO atual e decisões técnicas

## 1. Evidências conhecidas

A inspeção anterior identificou os seguintes pontos na branch `main`. Confirmar o SHA atual e comportamento com testes; os caminhos podem ter mudado.

| Caminho atual | Observação | Direção |
|---|---|---|
| `src/aso/execution/cli_provider.py` | executa CLI em worktree, coleta diff, falha com diff vazio | extrair transporte e preservar executor de engenharia |
| `src/aso/execution/jobs.py` | fila persistida, workers no processo; execução interrompida por reboot vira falha | manter legado; spike de workflow durável |
| `src/aso/api/execucao_assincrona.py` | handlers específicos de orquestração; feature flag | adicionar API v2 sem quebrar v1 |
| `src/aso/agents/contract.py` | TaskEnvelope v1 com ask/execute, tipos de engenharia | adaptador de compatibilidade, envelope universal separado |
| `src/aso/control/agent_ask.py` | abstração CLI/LLM, schemas, perguntas em contexto de engenharia | reaproveitar transporte e normalização; não acoplar conversa a cards |
| `src/aso/execution/codex_discovery.py` | descoberta por App Server JSON-RPC | expandir por adapter de capacidades/sessões |
| `src/aso/agents/context_builder.py` | contexto priorizado para tarefas | avaliar integração ao novo Context Engine |
| `src/aso/execution/catalog.py` | catálogo existente | preservar perfil e ampliar capacidades sem duplicação |
| `src/aso/execution/worktree.py` | isolamento Git | manter dentro da capability software |
| `src/aso/governance/` | ContextBus, decisões e patches | preservar governança técnica; não reutilizar invariantes F1–F7 como políticas universais |
| `src/aso/observability/` | logs, métricas, eventos | ampliar correlação e redação |
| `src/aso/db/`, `migrations/`, `tests/` | persistência e regressão | migrações aditivas e proteção de comportamento |

Links: [README](https://github.com/Picolino66/aso/blob/main/README.md), [executor](https://github.com/Picolino66/aso/blob/main/src/aso/execution/cli_provider.py), [jobs](https://github.com/Picolino66/aso/blob/main/src/aso/execution/jobs.py), [contract](https://github.com/Picolino66/aso/blob/main/src/aso/agents/contract.py), [Codex discovery](https://github.com/Picolino66/aso/blob/main/src/aso/execution/codex_discovery.py). Não é uma auditoria exaustiva.

## 2. Estratégia de transição

1. Preservar main; criar branch v2 e registrar baseline. Não renomear tudo de imediato.
2. Introduzir portas de `BrainProvider`, `AgentExecutor`, `ToolAdapter`, `WorkflowEngine`, `PolicyEngine`, `MemoryRepository` e fachadas em torno do legado. Garantir teste de contrato e integração real mínima.
3. Adicionar storage de conversas/tarefas com migrations não destrutivas. Reutilizar catálogo de projetos e executores via interface; evitar IDs duplicados.
4. Criar fluxo conversacional e delegação simples; para mudança de software, encaminhar via fachada ao módulo atual quando apropriado. Para build/consulta, caminho sem requisito de diff.
5. Validar runtime durável em paralelo. Introduzir adapter e feature flag; drenar jobs legados antes de migrar, nunca executar duas filas sobre a mesma tarefa. Manter mapeamento de IDs e histórico.
6. Acrescentar memória e ferramentas com autorização. Integrar UI v2 inicialmente como rota independente. Só promover como default após gates.
7. Evoluir capacidade de software, eliminar duplicações e mover componentes conforme testes permitam. Descontinuar v1 apenas com decisão explícita e plano de compatibilidade.

Rollback: toggles por capacidade, reversão de release sem apagar dados v2, migrations aditivas compatíveis; backup antes de operações irreversíveis. Não fazer dual-write sem estratégia de consistência/reconciliação. Definir source of truth por entidade em cada fase.

## 3. ADRs iniciais propostos

| ID | Decisão proposta | Alternativas / condição de aceitação |
|---|---|---|
| V2-001 | evoluir ASO incrementalmente | greenfield ou fork; confirmar custo/acoplamento pela auditoria |
| V2-002 | monólito modular inicialmente | microserviços somente por demanda operacional |
| V2-003 | separar cérebro, agente e ferramenta | harness único acoplado; testar contracts e providers |
| V2-004 | memória canônica PostgreSQL, FTS + pgvector se útil | Mem0/Letta/Graphiti como componentes, comparar benchmark |
| V2-005 | DBOS candidato a runtime durável | fila atual, Temporal, LangGraph; validar crash, operação e licença |
| V2-006 | ACP + interfaces oficiais, MCP para ferramentas | wrappers CLI como fallback; verificar matriz real |
| V2-007 | gateway próprio mínimo, testar OpenClaw/Hermes | fork/incorporação; comparar segurança, duplicação de memória e manutenção |
| V2-008 | deny-by-default, aprovação vinculada ao efeito | permissões globais; rejeitar por risco |
| V2-009 | runner local primeiro, remoto posteriormente | SSH direto, filas; testar reconexão e cancelamento |
| V2-010 | skills versionadas e promoção controlada | autoexecução de skills geradas; rejeitar |
| V2-011 | API v2 aditiva e UI conversation-first | reescrever UI/API de uma vez; rejeitar sem evidência |
| V2-012 | roteamento por regras inicialmente, adaptativo por métricas | multiagente universal; rejeitar custo sem evidência |

Status de todos: proposto. Cada ADR aceito deve documentar contexto, opções, dados de benchmark, tradeoffs, decisão, consequência, reversibilidade e data. Agente pode discordar com evidência, não por preferência sem justificativa.

## 4. Referências a investigar (não dependências obrigatórias)

| Projeto / documentação | O que avaliar |
|---|---|
| [OpenClaw](https://github.com/openclaw/openclaw) / [docs](https://docs.openclaw.ai/) | gateway, dispositivos, sessões, memória e ACP |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | skills, memória, loop de aprendizado, canais |
| [OpenHuman](https://github.com/tinyhumansai/OpenHuman) | eficiência do harness; reproduzir benchmarks antes de concluir |
| [Thoth](https://github.com/tokwalabs/Thoth) | assistente local-first e conhecimento conectado |
| [Letta](https://github.com/letta-ai/letta) | memória hierárquica, blocos e consolidação |
| [Mem0](https://github.com/mem0ai/mem0) | extração, atualização e retrieval |
| [Graphiti](https://github.com/getzep/graphiti) | temporalidade e grafo |
| [DBOS Python](https://github.com/dbos-inc/dbos-transact-py) | durabilidade, filas, schedules, PostgreSQL |
| [Temporal](https://docs.temporal.io/) | workflows duráveis distribuídos |
| [LangGraph](https://github.com/langchain-ai/langgraph) | grafo de agente e checkpoints |
| [ACP](https://agentclientprotocol.com/) | sessões e eventos entre cliente e agente |
| [MCP](https://modelcontextprotocol.io/) | ferramentas e recursos |
| [A2A](https://a2a-protocol.org/) | colaboração entre agentes independentes |
| [Claude Code](https://code.claude.com/docs/) | execução programática, permissões, sessões |
| [Codex](https://developers.openai.com/codex/) | App Server, SDK, CLI |
| [Antigravity](https://antigravity.google/docs/) | interfaces oficiais e subagentes |
| [Agent Skills](https://agentskills.io/) | formato portável de skills |
| [LongMemEval](https://github.com/xiaowu0162/LongMemEval) | avaliação de memória |
| [Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | contexto progressivo |
| [Building effective agents](https://www.anthropic.com/research/building-effective-agents) | simplicidade, workflows e autonomia |

As referências vêm da pesquisa anterior e são pontos de partida. Confirmar disponibilidade, versões atuais, licenças e termos antes de incorporar código ou instalar dependências; não pressupor que todas as capacidades anunciadas funcionem na conta/ambiente real. Não reproduzir números de marketing como desempenho medido do ASO.
