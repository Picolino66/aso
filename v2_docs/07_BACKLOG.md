# 07 — Backlog de implementação

## Convenções

Estados: `TODO`, `IN_PROGRESS`, `BLOCKED`, `REVIEW`, `DONE`. Todos os itens começam como `TODO`; nenhum foi implementado por este pacote. Prioridade P0 = indispensável ao incremento; P1 = expansão; P2 = evolução. Os identificadores são estáveis, não representam necessariamente cards da esteira legada. Uma tarefa DONE exige diff/commit, evidências de testes, documentação atualizada e riscos conhecidos. Dividir tarefas grandes quando necessário, mantendo dependências rastreáveis.

## A — Auditoria e preparação (P0)

| ID | Tarefa / entregável | Depende | Critério de aceite |
|---|---|---|---|
| A01 | Inventário do repositório, regras locais, branch e SHA | — | `AUDIT.md` com caminhos, símbolos, estado local e matriz KEEP/ADAPT/REPLACE/NEW; sem alteração destrutiva |
| A02 | Baseline de testes e execução atual | A01 | comandos reais, resultado e ambiente; falhas preexistentes separadas; sem secrets |
| A03 | Mapa de contratos e entidades existentes | A01 | dependências, APIs, migrations, ContextBus, catálogo e jobs mapeados; source of truth definido |
| A04 | Modelo de ameaça e ADRs iniciais | A01,A03 | riscos, permissões, alternativas, rollback e decisões pendentes registrados |

## P — Provas de conceito (P0 antes da decisão correspondente)

| ID | Tarefa / entregável | Depende | Critério de aceite |
|---|---|---|---|
| P01 | Codex App Server + Claude headless/SDK: sessão, streaming, cancelamento | A01,A04 | matriz real por perfil/versão, prompts de teste sem dados pessoais, registro de autenticação e erros; fakes para perfis indisponíveis |
| P02 | ACP e Antigravity/Gemini: capacidades e adapter mínimo | A01,A04 | compatibilidade verificada; demonstrar session/cancel quando disponíveis; fallback documentado |
| P03 | DBOS vs fila atual: checkpoint e crash/restart | A02,A04 | execução interrompida retomada/reconciliada sem efeito duplicado; custo operacional e ADR |
| P04 | OpenClaw/Hermes vs gateway mínimo | A04 | mesmo cenário de chat + delegação mock; medir latência, contexto, controle de permissões, dependências e duplicação de estado |
| P05 | FTS vs FTS+pgvector e candidato Mem0 | A03,A04 | dataset fixo, recall/precisão/latência/custo; isolamento e atualizações temporais |

Spikes não devem substituir o vertical slice por meses de experimentação. Timebox cada hipótese, documentar o que não foi possível testar e escolher implementação reversível.

## M — MVP / vertical slice (P0)

| ID | Tarefa / entregável | Depende | Critério de aceite |
|---|---|---|---|
| M01 | Portas e schemas: brain, agent, tool, task, event, policy | A03,A04 | contratos versionados; fakes; v1 permanece compatível; testes de validação |
| M02 | Identidade, conversas, mensagens e turnos persistentes | M01 | migration aditiva; restart mantém histórico; requests idempotentes; ACL de objeto |
| M03 | Brain Registry + dois perfis de provedor | M01,P01 | streaming e resposta estruturada; seleção manual; trocar perfil sem perder histórico; indisponibilidade explícita |
| M04 | Intent Router + projeto e contexto mínimos | M02,M03 | resolve aliases, pede esclarecimento quando ambíguo, injeta somente escopo autorizado |
| M05 | Task Router e delegação local via fachada do ASO | M01,M04 | tarefa recebe projeto, executor e grants; execução mock e integração real quando disponível; status persistente |
| M06 | Chat e acompanhamento de execução | M02,M05 | UI mínima, eventos, resultado e referência de evidência; tarefa não bloqueia chat; cancelamento distinguido de solicitação |
| M07 | Build/test sem exigência de diff | M05 | comando cadastrado e permitido, exit code e artefatos; sem LLM obrigatória; falha não vira sucesso |
| M08 | Alteração de software em worktree + verificação | M05,M07 | diff/commit preservado; teste no ref correto; revisão opcional por risco; sem push/deploy automático |
| M09 | Aprovações e auditoria de efeitos | M01,M05 | deny-by-default, hash do payload, expiração, revogação, testes negativos |
| M10 | Gate MVP ponta a ponta | M06,M07,M08,M09 | cenário Delivery em fixture local, dois provedores quando disponíveis, isolamento e regressão v1; limitações registradas |

**Definition of Done do MVP:** pedido conversacional → projeto resolvido → agente → evidência → resposta, com controle do usuário e sem vazamento. M01 inclui política mínima antes de qualquer chamada externa; M09 fortalece e valida aprovações. Não esperar M09 para impedir ações perigosas.

## R — Runtime durável e sessões (P0 para operação contínua)

| ID | Tarefa / entregável | Depende | Critério de aceite |
|---|---|---|---|
| R01 | Adapter WorkflowEngine e escolha DBOS ou alternativa | M01,P03 | ADR com resultado do spike; jobs persistidos com estados e tentativas |
| R02 | Etapas, checkpoint, idempotência e reconciliação | R01 | crash em pontos críticos não duplica efeito; estado desconhecido bloqueia retry |
| R03 | Cancelamento e controle de subprocessos | R01,M05 | mata árvore quando suportado; status só terminal após evidência; teste de timeout |
| R04 | Sessões nativas e troca de cérebro | M03,P01 | resume quando suportado, reidratação quando não; tarefa ativa preserva executor |
| R05 | Migração da fila legada e replay de eventos | R02,R03 | feature flag, drain, sem dupla execução, cursor e dedup; rollback testado |
| R06 | Limites de custo, tempo, concorrência e retries | R02 | orçamento aplicado por código; uso desconhecido não exibido como zero |

## K — Memória e contexto (P0/P1)

| ID | Tarefa / entregável | Depende | Critério de aceite |
|---|---|---|---|
| K01 | Modelo de scope e memory records/revisions/sources | M02 | migração, CRUD, ACL e testes de isolamento; sem segredos |
| K02 | Recuperação FTS e contexto compacto | K01,M04 | top-k filtrado por escopo; fontes e orçamento; não confunde projetos |
| K03 | Busca híbrida e avaliação pgvector | K02,P05 | ganho mensurável ou rejeição por ADR; modelo de embedding versionado |
| K04 | Memória temporal e resolução de contradições | K01,K02 | fato antigo preservado; consulta atual retorna fato vigente; disputa explícita |
| K05 | Consolidação assíncrona / dreaming | K04,R01 | candidatos verificados e deduplicados; revisões rastreáveis; sem bloqueio do chat |
| K06 | Conhecimento de projeto e índice por commit | K02,M08 | docs referenciadas no ref correto; invalidação seletiva; arquivos secretos excluídos |
| K07 | Gestão de memória pelo usuário | K01,K05 | editar, exportar, excluir; derivados/caches tratados; limitações de retenção documentadas |
| K08 | Gate de memória e troca de provedor | K02,K04,K07,R04 | suíte temporal e entre sessões; vazamento zero no corpus de teste |

## T — Ferramentas e integrações (P1)

| ID | Tarefa / entregável | Depende | Critério de aceite |
|---|---|---|---|
| T01 | Tool Registry e schemas, lazy discovery | M01,M09 | validação de argumentos e grants; catálogo resumido; resultados estruturados |
| T02 | MCP client com trust boundaries | T01 | servidores allowlisted; autorização por tool; timeout, limites e prompt injection testados |
| T03 | Filesystem e browser isolados | T01,M09 | path/SSRF/symlink guard; perfil separado; leitura autorizada e logs |
| T04 | E-mail e agenda somente leitura | T01 | OAuth mínimo, revogação, fontes e teste de conteúdo hostil |
| T05 | Escrita externa controlada | T04,R02,M09 | aprovação vinculada ao payload, preview e reconciliação; teste de duplicação |
| T06 | Catálogo de conexões e gestão de credenciais | T01 | UI de conexão/revogação; secrets no cofre; nenhum segredo no prompt |

## D — Runners e operação distribuída (P1)

| ID | Tarefa / entregável | Depende | Critério de aceite |
|---|---|---|---|
| D01 | Runner local desacoplado | M05,R03 | registro de capacidades, raiz autorizada, execução isolada, eventos |
| D02 | Runner remoto: identidade, TLS, heartbeat | D01,M09 | enrollment autorizado, revogação e offline explícito |
| D03 | Leases, fencing e roteamento por máquina | D02,R02 | duas máquinas não executam efeito conflitante; reconciliação após perda de rede |
| D04 | Logs, artifacts e acesso mobile | D03,M06 | streaming/replay sem dados cruzados; PWA acessa mesma tarefa |
| D05 | Backup, restore, deploy e atualização segura | R05,D02 | exercício de recuperação documentado, rollback, sem exposição de dev mode |

## E — Experiência, automação e evolução (P1/P2)

| ID | Tarefa / entregável | Depende | Critério de aceite |
|---|---|---|---|
| E01 | Scheduler persistente e triggers | R02,M09 | timezone, missed runs, dedup, desativação e limites |
| E02 | Monitoramento determinístico + alerta | E01,T01 | probe sem LLM; investigação somente leitura; alerta deduplicado |
| E03 | Experience Registry | M08,R06 | métricas por tarefa/provedor/versão; sucesso validado por evidências |
| E04 | Skills versionadas e promoção controlada | K05,E03 | draft/test/approve, sem expansão de grants, rollback de versão |
| E05 | Roteamento adaptativo | E03 | comparação com regras baseline; override manual; benefício medido |
| E06 | Interface completa conversation-first | M10,K07,T06,D04 | UX de conversas, atividades, memória, conexões, máquinas e aprovações |
| E07 | Desktop/voz/canais adicionais | E06 | somente após ADR de necessidade e testes de privacidade e segurança |
| E08 | A2A e plugins de terceiros | T02,D03 | demanda concreta, protocolo suportado, revisão de permissões |

## Ordem sugerida dos primeiros incrementos

1. A01–A04 → P01–P04 (em paralelo quando seguro) → ADRs mínimos.
2. M01–M06 → fluxo simples comprovado. Em paralelo, P05 e K01–K02.
3. M07–M10 + R01–R04 → MVP de desenvolvimento com segurança e recuperação.
4. K03–K08 + R05–R06 → memória e runtime maduros.
5. T01–T06 + D01–D05 → integrações e máquinas.
6. E01–E08 → proatividade, aprendizado e refinamento.

A ordem pode mudar por dependência observada. Não implementar todos os itens simultaneamente. Antes de cada merge: testes relevantes, revisão de segurança, migrations e compatibilidade, documentação de evidência e rollback.
