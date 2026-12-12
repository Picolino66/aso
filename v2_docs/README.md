# ASO 2.0 — documentação de partida

**Proposta arquitetural e especificação de trabalho** | 11/12/2026 | v0.1

Objetivo: transformar o ASO atual em um assistente universal que possui memória independente, usa agentes já instalados, opera ferramentas e coordena trabalhos de ponta a ponta. A versão existente permanece como capacidade de engenharia de software.

## Como usar

Copie este diretório para `docs/v2/` (ou entregue os arquivos juntos ao agente). Preserve o `AGENTS.md` existente. Envie o conteúdo de `00_PROMPT_INICIAL.md` ao agente e peça que leia os demais documentos. A sequência de leitura é:

| Arquivo | Finalidade |
|---|---|
| [00_PROMPT_INICIAL.md](00_PROMPT_INICIAL.md) | Instrução operacional inicial |
| [01_VISAO_PRODUTO.md](01_VISAO_PRODUTO.md) | Visão, princípios, casos de uso e limites |
| [02_ARQUITETURA.md](02_ARQUITETURA.md) | Arquitetura-alvo, fronteiras, fluxos e stack |
| [03_CONTRATOS_E_RUNTIME.md](03_CONTRATOS_E_RUNTIME.md) | Contratos, sessões, provedores, workflows e runners |
| [04_MEMORIA_E_CONTEXTO.md](04_MEMORIA_E_CONTEXTO.md) | Memórias, recuperação, escopos e aprendizado |
| [05_SEGURANCA_E_OPERACAO.md](05_SEGURANCA_E_OPERACAO.md) | Modelo de ameaça, permissões, operação e recuperação |
| [06_MIGRACAO_E_DECISOES.md](06_MIGRACAO_E_DECISOES.md) | Reaproveitamento, ADRs, transição e referências |
| [07_BACKLOG.md](07_BACKLOG.md) | Tarefas com dependências e critérios de aceite |
| [08_BENCHMARKS_E_VALIDACAO.md](08_BENCHMARKS_E_VALIDACAO.md) | Método experimental e gates de entrega |
| [09_EXPERIENCIA_USUARIO.md](09_EXPERIENCIA_USUARIO.md) | UX conversacional, estados e fluxos |

## Status da documentação

Este pacote é uma especificação proposta, não uma auditoria integral do código nem uma implementação. Baseia-se no objetivo descrito pelo usuário, na arquitetura conhecida do ASO e em arquivos centrais anteriormente inspecionados. As escolhas de DBOS, ACP, SDKs, OpenClaw, Mem0 e demais dependências são candidatas a validação, não resultados de testes executados. Os nomes de módulos, endpoints, schemas, thresholds e políticas aqui sugeridos podem evoluir por ADR. Não foram feitas alterações no repositório.

## Regra principal

**A LLM é intercambiável; identidade, memória, políticas, tarefas e resultados pertencem ao ASO.**
