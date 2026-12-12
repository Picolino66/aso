# 04 — Memória soberana, contexto e aprendizado

## 1. Modelo de memória

A memória é um serviço de domínio independente dos provedores. A fonte primária é PostgreSQL; embeddings e índices são derivados reconstruíveis. O histórico bruto não equivale a conhecimento verdadeiro. O usuário precisa conseguir consultar, corrigir, exportar e excluir memória.

| Camada | Conteúdo | Carregamento |
|---|---|---|
| Working | turno atual, tarefa e observações recentes | imediato e limitado |
| Core | identidade, preferências explícitas, prioridades e assuntos ativos | resumo compacto |
| Episódica | conversas, eventos, resultados e decisões históricas | busca sob demanda |
| Semântica | fatos, entidades, relações, decisões vigentes | filtros e busca híbrida |
| Procedural | skills e procedimentos aprovados | descrição curta; corpo sob demanda |
| Conhecimento externo | docs, código, e-mail, arquivos | consulta à origem ou índice autorizado |

Escopos hierárquicos/relacionais: `global:<owner>`, `project:<id>`, `topic:<id>`, `conversation:<id>`, `task:<id>`. Uma conversa pode referenciar vários escopos sem automaticamente compartilhar seu conteúdo. Tarefas e subagentes só herdam grants explicitamente concedidos. Não usar escopo global como fallback quando a busca não encontra resultado em projeto.

## 2. Registro e proveniência

```json
{
  "id": "mem_example",
  "owner_id": "owner_1",
  "scope_id": "project:delivery",
  "kind": "technical_fact",
  "key": "database.engine",
  "value": {"engine": "PostgreSQL", "version": "16"},
  "source_refs": ["repo:delivery@commit:example#compose.yml"],
  "observed_at": "2026-12-11T12:00:00Z",
  "valid_from": null,
  "valid_to": null,
  "status": "active",
  "verification": "source_observed",
  "sensitivity": "project_internal",
  "revision": 1
}
```

Exemplo fictício. `valid_from` desconhecido não deve ser preenchido por adivinhação. Diferenciar momento observado e vigência do fato; estados `candidate`, `active`, `superseded`, `disputed`, `redacted`. Revisões com fonte e autor. Preferências explicitadas pelo usuário prevalecem sobre inferências, mas facts técnicos exigem evidências atuais. Contradição → nova revisão ou disputa; não apagar histórico automaticamente. O registro não contém tokens, senhas ou chaves privadas.

## 3. Context Engine: fluxo de recuperação

1. Resolver intenção, entidades, projetos e escopos autorizados; se houver colisão de nomes, usar evidências ou pedir esclarecimento.
2. Recuperar regras explícitas, últimos turnos relevantes e resumo da sessão. Separar instruções confiáveis de material externo.
3. Buscar candidatos somente dentro de grants: filtros estruturados, FTS, embeddings e, quando necessário, relações temporais. Excluir registros redigidos e obsoletos em consultas de estado atual; incluir em perguntas históricas.
4. Mesclar rankings (ex.: reciprocal rank fusion), deduplicar e rerank opcional. Ponderar validade, origem, relevância e atualidade conforme intenção. Não privilegiar recência quando o usuário pede uma data antiga.
5. Montar pacote sob orçamento configurável; referenciar artefatos grandes em vez de colá-los. Retornar escopos consultados, referências, lacunas e estimativa de tokens.
6. O modelo pode pedir mais contexto por ferramenta autorizada; o runtime valida novamente. Registrar quais memórias e versões foram entregues, sem copiar conteúdo sensível em logs.

Começar com FTS e filtros; pgvector após benchmark. Usar modelo de embedding versionado e reindexação em background; não misturar dimensões/modelos. Para consultas exatas (nome, código, versão, ID), priorizar correspondência estruturada. Se a confiança for insuficiente, informar desconhecimento. Não transformar retrieval em autorização.

## 4. Documentação e memória por projeto

O catálogo registra projeto, aliases, repositórios, localização por runner, branch/base ref e comandos aprovados. O agente delegado pode ler `AGENTS.md`, `CLAUDE.md`, docs/ADRs e índice estrutural do repo no commit correto. Respeitar instruções locais confiáveis somente no escopo do projeto, subordinadas à política central. Arquivos recuperados da internet, issues e PRs de terceiros são dados não confiáveis.

Persistir resumo de arquitetura, decisões, problemas conhecidos, procedimentos, tarefas pendentes, referências de commits e resultados. Manter documentação versionada no próprio repo como fonte de verdade técnica; o ASO guarda referências e conhecimento derivado. Atualizações de memória não editam automaticamente docs do projeto. Não indexar diretórios secretos, arquivos `.env`, chaves SSH ou dados sem autorização. Cache de índice por commit e invalidação seletiva.

## 5. Consolidação (dreaming)

Pipeline assíncrono: capturar evento autorizado → extrair candidatos estruturados → validar schema e sensibilidade → verificar fontes e conflitos → deduplicar → aceitar/rejeitar/propor revisão → persistir versão → atualizar resumo e índice. Um resultado produzido por agente não vira fato verificado apenas por ser convincente. Extrator pode usar modelo menor, mas aprovação e regras são independentes. Evitar inferir características sensíveis ou preferências permanentes a partir de uma única ocorrência. Retenção e exclusão devem alcançar índices, resumos, caches e sessões controladas pelo ASO; documentar limitações externas e backups.

## 6. Aprendizado procedural

Após tarefa bem-sucedida, registrar evidências e propor skill quando recorrente. Skill é um artefato versionado com objetivo, precondições, inputs, passos, efeitos permitidos, verificadores, falhas e rollback. Estados `draft`, `tested`, `approved`, `deprecated`. Carregar metadata primeiro; conteúdo completo apenas se relevante. Skills que executam comandos ou efeitos externos passam por revisão, sandbox e aprovação explícita. Uma skill nunca amplia seus próprios grants.

```yaml
name: delivery-build-validation
version: 1
scope: project:delivery
status: draft
inputs: [workspace_ref]
steps:
  - resolve_approved_build_command
  - execute_build
  - execute_tests
  - collect_artifacts
checks: [build_exit_code, test_report]
allowed_effects: [workspace.read, build.run, test.run]
```

## 7. Estratégia de avaliação

Implementação inicial própria e simples; avaliar Mem0 como extrator/retriever substituível, Letta para padrões de memória em camadas, Graphiti para relações temporais complexas. Não adotar grafo ou banco vetorial adicional antes de demonstrar necessidade. Medir recall@k, precisão factual, respostas com fonte, atualização temporal, abstenção, vazamento entre escopos, custo e latência. Separar avaliação de retrieval da qualidade da LLM. Usar conjunto inspirado em LongMemEval e casos reais anonimizados. O objetivo é reduzir erros e tokens, não maximizar quantidade de memórias.
