# 09 — Experiência do usuário: assistente conversation-first

## 1. Princípio

O usuário conversa com o ASO, não precisa saber a arquitetura interna, selecionar manualmente cada fase ou reexplicar o projeto. A interface mostra contexto e controle suficientes sem transformar a conversa em console de engenharia. A interface existente de Kanban pode permanecer como visualização especializada de software.

## 2. Áreas do produto

| Área | Experiência |
|---|---|
| Conversas | chat persistente, continuidade, pesquisa, anexos, seleção opcional de cérebro |
| Projetos e assuntos | escopo ativo, arquivos/docs, memória, aliases, tarefas e histórico |
| Atividades | fila, progresso por etapa, erros, executor, máquina, evidências, cancelamento |
| Memórias | fatos, fontes, vigência, correção, exclusão, exportação |
| Agentes | perfis, modelos descobertos, estado de conexão, capacidades, limites, custo conhecido |
| Conexões | contas autorizadas, escopos, credenciais referenciadas, revogação |
| Máquinas | online/offline, projetos disponíveis, capacidades, tarefas em execução |
| Automações | gatilho, frequência, ação, escopo, prazo, último resultado, pausar/desativar |
| Aprovações | preview de efeito, origem, destinatário/ambiente, versão, risco, aceitar/recusar |

## 3. Fluxo principal de software

1. Usuário: “Corrija a conexão com iFood no Delivery e faça o build.”
2. ASO resolve projeto e máquina; se ambíguo, pergunta somente o essencial. Mostra escopo escolhido e modo de execução.
3. Atividade assíncrona surge no chat: objetivo, agente, status e botão de cancelar. Usuário pode continuar conversando.
4. Eventos normalizados exibem etapas reais, sem inventar percentuais. Se progresso não quantificável, usar estado e etapa em vez de 75% arbitrário.
5. Resultado: causa confirmada ou hipótese, arquivos/commit, testes executados e exit code, falhas, referências a diff e logs redigidos. Diferenciar build aprovado de integração externa validada. Se API do iFood não foi testada, declarar explicitamente.
6. Merge/deploy aparecem como ação separada e dependem de política e aprovação. Memórias propostas ficam rastreáveis.

## 4. Fluxo de mudança de cérebro

Seleção de modelo e provedor apresenta disponibilidade real. A mudança se aplica a novas interações; tarefa em andamento mantém o executor original. UI pode mostrar “sessão reidratada a partir do histórico do ASO” quando não houver resume nativo. Falha de login/cota não é sucesso; oferecer opção autorizada de trocar perfil ou tentar depois. Não sugerir acesso ilimitado.

## 5. Fluxo de memória

Exibir fatos em linguagem natural, categoria, escopo, origem e status (vigente, histórico, disputado). Permitir corrigir e excluir; mostrar efeito em resumos/índices e limitações de armazenamento externo. Ao trocar projeto, deixar o escopo claro. Usuário não precisa controlar manualmente todo retrieval, mas pode consultar as fontes utilizadas e restringir acesso.

## 6. Estados operacionais

`Na fila`, `Planejando`, `Aguardando aprovação`, `Executando`, `Validando`, `Aguardando nova tentativa`, `Reconciliando`, `Bloqueado`, `Concluído`, `Falhou`, `Cancelamento solicitado`, `Cancelado`. Offline e reconciliação não podem ser apresentados como falha conclusiva ou sucesso sem evidência. Atualizar por SSE com cursor/replay; não depender do browser permanecer aberto.

## 7. UX e acessibilidade

Design limpo, responsivo, foco no chat, navegação lateral curta e área de detalhes sob demanda. Light/dark, contraste adequado, teclado, labels acessíveis, estados vazios e feedback claro. PWA inicial para celular; desktop nativo só quando houver necessidade de integração local que a PWA não atende. Evitar duplicar estados em frontend e backend: servidor é fonte de verdade. Paginar conversas e atividades; carregar artefatos grandes sob demanda. Notificações configuráveis, deduplicadas e sem conteúdo sensível por padrão.

## 8. Critérios de aceite de UX

- Pedir tarefa em linguagem natural sem navegar Kanban.
- Continuar conversando enquanto tarefa executa.
- Acompanhar mesma atividade em outro dispositivo autorizado.
- Identificar executor, projeto, máquina e evidência sem ler logs completos.
- Trocar cérebro sem perder continuidade visível.
- Cancelar tarefa e distinguir solicitação de cancelamento de confirmação.
- Revogar conexão e máquina; verificar/alterar memória.
- Aprovar somente ação específica com preview e destino explícito.

A interface não deve ser reescrita integralmente antes de validar o vertical slice. Começar com chat funcional, atividades e configurações essenciais; iterar após uso real.
