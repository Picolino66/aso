# 05 — Segurança, autonomia e operação

## 1. Modelo de ameaça

Ativos: credenciais, arquivos pessoais, e-mails, código, tokens dos CLIs, dados de projeto, memória, sessões, máquinas e servidores. Ameaças: prompt injection de site/e-mail/documento, agente comprometido, supply chain de plugins, comandos destrutivos, vazamento de contexto, roubo de identidade de runner, replay, abuso de OAuth, escalonamento de privilégio, duplicação de efeitos, DoS/custo e persistência indevida de segredos. Tratar toda saída externa como não confiável; não confiar em um texto por conter palavras como “system” ou “approved”.

## 2. Política de autorização

Deny by default. O Policy Engine avalia principal, identidade do serviço/runner, escopo, operação, argumentos canônicos, destino, sensibilidade, riscos e grants. A autorização é feita novamente na execução, incluindo chamadas de ferramentas originadas por subagentes quando a integração permitir. Se o agente nativo não permitir interposição, usar sandbox e grants do ambiente para limitar efeitos; não executar com privilégio irrestrito. Aprovação não pode ser emitida por LLM nem reutilizada para ação diferente.

| Efeito | Política inicial sugerida |
|---|---|
| Leitura de memória/projeto permitido | automática dentro do escopo |
| E-mail/agenda em leitura | conexão OAuth e grant explícito |
| Pesquisa web pública | automática com isolamento e limites |
| Build/teste com comando cadastrado | automático em workspace isolado |
| Escrita em worktree | automática para tarefa autorizada |
| Merge/push para branch protegida | aprovação específica e gates |
| Envio de e-mail/publicação externa | aprovação com destinatário e conteúdo |
| Deploy em produção | aprovação vinculada a versão/destino e rollback |
| Exclusão destrutiva / alterações de credenciais | aprovação reforçada ou negar |
| Pagamento/transferência financeira | não suportar no MVP |
| Alterar próprias permissões e auditoria | negar ao agente |

Grants com validade, capacidades e raízes permitidas. Aprovações vinculadas a hash do payload canônico, principal, task/step, prazo e uso único; alterar parâmetros relevantes invalida aprovação. Registrar decisão e razão. Diferenciar solicitação de autorização para conectar conta e autorização de uma ação individual.

## 3. Segredos, acesso e privacidade

- Referências a segredos em configurações; material real em keyring/cofre/secret manager apropriado. Criptografia em repouso quando aplicável, TLS em trânsito, rotação e revogação. OAuth com menores scopes possíveis. Não pedir que a pessoa cole tokens de sessão em chat.
- Auth forte para UI/API e runner, tokens de curta duração, proteção CSRF para sessão web, rate limit e ACL por objeto. Não expor API de dev sem autenticação à internet. Segmentar perfis de navegador e contas.
- Isolamento real de código e ferramentas: worktree é isolamento git, não de OS. Preferir usuário não privilegiado, container/namespace ou sandbox compatível, filesystem e rede mínimos, limites de CPU/RAM/tempo. Sem acesso a Docker socket, home integral ou root por padrão. Mitigar path traversal e symlink escape.
- Redigir secrets antes de persistir stdout, stderr, prompts e artefatos; limitar retenção e acesso. Não assumir redaction perfeita: minimizar captura de dados sensíveis. Dados enviados a LLM remota devem estar autorizados; registrar destino/provedor, sem replicar segredos.
- Ferramentas web com proteção SSRF, bloqueio de destinos privados/metadados salvo allowlist explícita, validação de redirects, downloads isolados e tamanho limitado. Nunca desativar controles do navegador para contornar autenticação ou CAPTCHA.

## 4. Prompt injection e plugins

Separar canais de instrução: política confiável e pedido autenticado versus conteúdo não confiável. Delimitar e rotular fontes. Um MCP server pode retornar instruções maliciosas; suas descrições e schemas também são superfície de ataque. Instalar plugins somente por escolha do operador, verificar versões/licença/proveniência e limitar permissões. Não usar texto de ferramenta para autorizar novas ferramentas. Agentes não podem registrar servidores MCP, instalar dependências globais ou mudar grants sozinhos. Testar exfiltração indireta e encadeamentos de ferramentas.

## 5. Operação 24/7

Loops determinísticos/eventos: webhook, cron, probes, fila de jobs; LLM só quando interpretação/planejamento necessário. Agendamentos persistentes com timezone explícito (armazenar UTC), política de missed runs e deduplicação. Rate limit por destino, circuito aberto quando provedor indisponível, backoff limitado e orçamento diário por perfil. Não repetir alertas sem mudança relevante; permitir snooze e cancelamento. A automação deve ter escopo e prazo configuráveis e revogação imediata.

Status do runner: online, degraded, offline, quarantined. Registrar heartbeat, versão e capacidade. Nenhum job em máquina desligada deve parecer concluído. Queue com timeout e reconciliação. Serviço central ativo não significa todos os computadores disponíveis.

## 6. Observabilidade e recuperação

Correlacionar `conversation_id`, `turn_id`, `task_id`, `step_id`, `attempt_id`, `runner_id`, `provider_run_id`. Métricas: latência até primeiro token, latência de retrieval, filas, uso de CPU/RAM, falhas, custo conhecido, retries, efeitos bloqueados, aprovações, recuperação e vazamentos. Eventos de usuário e auditoria de segurança têm políticas de retenção independentes. Logs não armazenam raciocínio privado nem conteúdo bruto por padrão.

Backups criptografados do PostgreSQL e artefatos essenciais, restauração testada, migrações reversíveis quando possível. Antes de migrar: backup, ensaio em cópia e verificação de rollback. Define RPO/RTO com base em medição; não inventar garantias. Testes de crash e rede antes de habilitar rotinas críticas.

## 7. Gate de segurança

Bloquear release se houver vazamento entre escopos, execução sem autorização, reuso de aprovação inválida, exfiltração por ferramenta, segredo em logs de teste, cancelamento falsamente reportado, duplicação de efeito externo em cenário de crash ou rollback sem teste. Casos reproduzíveis no CI com fakes; integração real em ambiente isolado. Aprovação humana não substitui sandbox e validação.
