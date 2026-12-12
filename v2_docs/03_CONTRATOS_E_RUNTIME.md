# 03 — Contratos, provedores, sessões e runtime

## 1. Separar cérebro de executor

**BrainProvider** interpreta pedidos, conversa, propõe ações. **AgentExecutor** executa trabalhos especializados e pode possuir suas próprias ferramentas. Ambos podem usar o mesmo produto (Claude, Codex) mas com perfis de segurança e sessões distintos. O cérebro não recebe shell amplo por padrão. Provedor que não permite restringir efeitos não é elegível para cérebro com ferramentas sensíveis.

Portas conceituais (pseudocódigo, não API real):

```python
class BrainProvider(Protocol):
    async def capabilities(self, profile_id: str) -> BrainCapabilities: ...
    async def stream_turn(self, request: BrainTurn) -> AsyncIterator[BrainEvent]: ...
    async def cancel(self, invocation_id: str) -> None: ...

class AgentExecutor(Protocol):
    async def discover(self) -> ExecutorCapabilities: ...
    async def start(self, request: TaskEnvelopeV2) -> ExecutionHandle: ...
    async def events(self, handle: ExecutionHandle, cursor: str | None) -> AsyncIterator[RunEvent]: ...
    async def cancel(self, handle: ExecutionHandle) -> CancelResult: ...
    async def reconcile(self, handle: ExecutionHandle) -> ExecutionStatus: ...

class ToolAdapter(Protocol):
    async def describe(self) -> ToolDescriptor: ...
    async def invoke(self, authorized_call: AuthorizedToolCall) -> ToolResult: ...
```

Use discriminated unions e JSON Schema/Pydantic para eventos e requests; validação também nas fronteiras remotas. Identidade, grants, autorizações e limites são atribuídos pelo runtime, nunca confiados ao payload gerado pela LLM.

## 2. Envelope de tarefa universal

Exemplo conceitual de nova versão, sem quebrar `TaskEnvelope` v1:

```json
{
  "schema_version": "2",
  "task_id": "task_123",
  "attempt_id": "attempt_1",
  "kind": "software.change",
  "scope_id": "project:delivery",
  "objective": "Investigar e corrigir a conexão do iFood",
  "acceptance": ["Causa documentada", "Testes definidos executados", "Build validado"],
  "workspace_ref": "project-location:delivery:pc-01",
  "context_refs": ["doc:integration-guide@sha256:example", "memory:known-issue"],
  "provider_profile_id": "claude-local-dev",
  "budget": {"max_attempts": 2, "deadline_seconds": 1800},
  "allowed_effects": ["workspace.read", "worktree.write", "test.run"],
  "required_evidence": ["diff", "build_exit_code", "test_report"],
  "correlation_id": "turn_123"
}
```

`allowed_effects` é calculado por código, não uma autorização autodeclarada. Um agente recebe apenas referências resolvidas e dados autorizados. Campos secretos são passados por broker seguro ou ambiente isolado conforme necessidade, nunca pelo prompt. `kind` extensível: `conversation.ask`, `research.read`, `tool.invoke`, `software.change`, `software.build`, `software.review`, `workflow.run`, `monitor.check`. O contrato legado permanece com adaptador; documentar compatibilidade por tipo.

## 3. Sessões

ASO `conversation_id` e `task_id` são canônicos. `agent_session` associa provedor, perfil, dispositivo, versão, ID nativo e escopo. Não compartilhar automaticamente sessões entre projetos. Resume nativo só com mesmo provedor/perfil/escopo e capacidade suportada. Se sessão externa expirar ou provedor mudar, reidratar contexto autorizado a partir de mensagens, resumo, tarefas e referências; não prometer reproduzir raciocínio interno do outro modelo. Uma tarefa já executando mantém o executor original até terminar ou ser explicitamente interrompida e replanejada.

## 4. Integrações candidatas

| Provedor | Interface preferida a investigar | Fallback |
|---|---|---|
| Codex | App Server / SDK; já há descoberta por JSON-RPC no ASO | CLI `exec` e/ou ACP compatível |
| Claude Code | Agent SDK ou interface headless oficial, ACP quando disponível | CLI suportado |
| Google Antigravity / Gemini CLI | interface oficial headless / ACP conforme versão | CLI suportado |
| OpenCode / outros | interface programática/ACP documentada | CLI com contrato próprio |
| Modelos via API / locais | API oficial ou compatível validada | sem acesso a ferramentas por padrão |

Não inferir que assinatura pessoal, login local ou plano comercial permitem todos os usos. Confirmar autenticação, cotas, termos, modelos, restrições e modo de execução. Não simular lista de modelos; usar descoberta oficial quando possível. Quando não disponível, catálogo configurável e teste explícito de disponibilidade.

Matriz de capacidades por perfil: `stream`, `resume`, `cancel`, `structured_output`, `tool_control`, `model_discovery`, `reasoning_effort`, `usage`, `sandbox`, `approval_events`, `reconcile`, `auth_type`. Desconhecido é diferente de falso e de zero. Preferir SDK nativo quando oferecer ganho medido; ACP normaliza sessões e eventos de agentes; MCP conecta ferramentas; A2A somente para agentes remotos independentes quando houver demanda real. Não tratar protocolos como equivalentes.

## 5. Estado de tarefa

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> planning
    planning --> awaiting_approval
    planning --> ready
    awaiting_approval --> ready: aprovado
    awaiting_approval --> cancelled: negado/expirado
    ready --> running
    running --> verifying
    verifying --> succeeded
    verifying --> retry_wait: falha transitória
    running --> retry_wait: falha recuperável
    retry_wait --> ready
    running --> reconciling: perda de runner/estado incerto
    reconciling --> verifying: efeito confirmado
    reconciling --> ready: repetição comprovadamente segura
    reconciling --> blocked: efeito desconhecido
    running --> cancelling
    cancelling --> cancelled: encerramento confirmado
    cancelling --> reconciling: sem confirmação
    running --> failed: falha definitiva
    verifying --> failed: validação falhou
    queued --> cancelled
```

Estados terminais exigem evidências. `cancel_requested` não é `cancelled`. `blocked` representa intervenção necessária. Transições devem ser atômicas, versionadas, auditadas e testadas. Retry com backoff/jitter, orçamento, classificação de falhas e limite de tempo. Não repetir automaticamente ações cujo efeito externo é desconhecido.

## 6. Workflow durável

Avaliar DBOS com PostgreSQL em um spike; manter porta `WorkflowEngine` e fila existente durante transição. Cada etapa recebe chave estável de idempotência (workflow/step/operação) e registra tentativas separadas. A invocação externa é efeito de uma etapa, não parte de código reexecutado sem proteção. Utilize outbox/inbox, quando necessário, para persistir estado e eventos de forma transacional. Não prometer exactly-once para subprocessos, e-mails e APIs externas sem suporte do destino.

Exemplo: aplicar correção → registrar branch/commit → build em workspace da correção → testes → revisão → resultado. Se cair durante o build, verificar processo/artifacts e só reexecutar se seguro. Se cair depois de enviar um e-mail, reconciliar usando identificador externo; sem confirmação, bloquear reenvio automático.

## 7. Runner distribuído

O runner local é o primeiro adaptador. Posteriormente, runner remoto se conecta por saída autenticada TLS, registra identidade própria, capacidades, versões, heartbeat, projetos e disponibilidade. O servidor central concede uma lease com prazo e fencing token; o runner valida escopo e política, recusa tarefas fora de sua autorização, registra stdout/stderr redigidos e artefatos. Após reconexão, reconcilia IDs de execução e resultados. Não repetir tarefa automaticamente em outro host sem confirmar exclusividade e efeitos.

Regras: comandos parametrizados, sem interpolação shell; cwd resolvido dentro de raízes permitidas e validação de symlinks; processos em grupo isolado com limites; cancelar árvore de processos quando suportado; sandbox de OS/container para código não confiável; isolamento de ambientes e segredos por tarefa. Worktree não é sandbox. Não usar socket Docker ou acesso root por padrão.

## 8. Evidências e roteamento

Resultados estruturados devem conter `status`, `exit_code` quando aplicável, `artifact_refs`, `evidence_refs`, `warnings`, `usage` (ou desconhecido), `provider_run_id`, `started_at`, `finished_at`. Um build sem diff é válido; uma correção sem diff pode ser válida apenas quando diagnóstico explica ausência de alteração e atende critérios. Não inventar testes.

Roteador inicialmente por regras explícitas e preferências. Evitar cascatas de LLM. Chamadas determinísticas usam código. Multiagente somente quando dependências ou risco justificarem; revisão independente configurável. Evoluir por métricas reais (sucesso por classe, custo, tempo, retrabalho), respeitando escolha manual e capacidade disponível.
