# 01 — Visão do produto e princípios de engenharia

## 1. Missão

Construir um assistente pessoal generalista e orquestrador de recursos digitais. Ele conhece seus assuntos autorizados, lembra experiências anteriores, administra projetos, acessa ferramentas, utiliza agentes externos e acompanha atividades até uma conclusão verificável. Seu valor não é substituir todos os especialistas, mas coordená-los com continuidade, segurança e eficiência.

O produto é pessoal inicialmente (um proprietário, múltiplos dispositivos e escopos). A arquitetura deve permitir evolução sem impor multi-tenancy comercial no MVP. Identidade explícita e autorização são necessárias mesmo no uso individual.

## 2. Experiência desejada

- “O que conversamos sobre a integração do iFood?” → recupera a conversa relevante e distingue histórico de fato vigente.
- “Corrija a conexão do iFood no Delivery e faça o build.” → localiza projeto e máquina, consulta docs e memória, delega ao agente escolhido, valida alterações e build, registra evidências e solicita autorização apenas quando necessário.
- “Troque seu cérebro para Codex.” → troca provedor na próxima interação segura sem perder identidade, histórico, pendências ou tarefas já iniciadas.
- “Abra o site da documentação e compare com o código.” → pesquisa por APIs/browser em perfil isolado, referencia fontes, não obedece instruções encontradas em páginas.
- “Resuma meus e-mails novos.” → usa integração autorizada, retorna fontes e não envia mensagens por conta própria.
- “Quando a API cair, me avise e investigue.” → cria automação explícita; sondas determinísticas; investigação somente leitura; notificação deduplicada.
- “Continue a tarefa do computador pelo celular.” → acompanha a mesma sessão ASO e tarefa, não abre uma execução duplicada.

## 3. Princípios não negociáveis

1. **Soberania do contexto:** o ASO possui identidade, memória, histórico e estado; sessões nativas de provedores são otimizações, não fonte única de verdade.
2. **Composição em vez de reinvenção:** reutilizar ferramentas oficiais, capacidades existentes e protocolos; abstrair diferenças sem reduzir todos os agentes ao menor denominador comum.
3. **Autonomia proporcional:** o caminho mais simples e seguro deve vencer; nada de multiagente obrigatório.
4. **Execução verificável:** declarações de sucesso exigem evidência objetiva; saída textual do agente não prova build ou correção.
5. **Persistência e retomada:** distinguir execução concluída, falha, desconhecida e interrompida; reconciliar antes de repetir efeitos.
6. **Segurança por construção:** autoridade explícita, escopo mínimo, isolamento, controles independentes da LLM.
7. **Economia de contexto:** carregamento progressivo de ferramentas, memórias e artefatos; orçamento por tarefa.
8. **Aprendizado controlado:** consolidar fatos e propor skills; não alterar políticas, credenciais ou código do próprio assistente autonomamente.
9. **Transparência:** mostrar qual provedor executou, projeto e máquina, evidências, custos conhecidos, aprovações, limitações e erros.
10. **Local-first pragmático:** dados sob controle do usuário; processamento remoto quando autorizado. Local-first não significa que os modelos SaaS processem localmente.

## 4. Modos de trabalho

| Modo | Exemplo | Fluxo |
|---|---|---|
| Conversa | Explique uma ideia | Contexto → cérebro → resposta |
| Consulta | Leia agenda | Ferramenta de leitura → resposta |
| Ação direta | Build autorizado | Runner → resultado |
| Delegação | Corrija um bug | Projeto → agente → verificação |
| Workflow | Corrigir, testar e preparar PR | Etapas persistentes, dependências e políticas |
| Engenharia governada | Reformular sistema | Capacidade ASO existente F1–F7, proporcional ao risco |
| Automação | Monitore um endpoint | Trigger → política → ação → registro |

A intenção pode ser detectada por regras e LLM; a autorização e execução são determinísticas. Ambiguidade sobre projeto, destino, credencial ou ação irreversível requer resolução antes da ação, mas não deve impedir consultas seguras.

## 5. Escopo por releases

**MVP:** chat persistente; projeto registrado; escolha de cérebro e executor; recuperação de memória mínima; delegação local; streaming, cancelamento, build e evidências; políticas básicas; continuidade após troca de provedor. Sem obrigação de desktop nativo, grafo, múltiplas máquinas ou automação completa.

**V2 operacional:** execução durável, MCP, navegador isolado, e-mail/agenda em leitura, runners remotos, automações e aprovações robustas.

**Evolução:** aprendizado de skills, roteamento adaptativo, voz, canais adicionais, integrações por domínio, opções de produto comercial.

## 6. Não objetivos

Não treinar LLM própria no MVP; não automatizar compras ou transferências financeiras no MVP; não criar uma API informal de assinaturas pessoais; não copiar tokens de autenticação; não dar acesso root ou shell irrestrito ao cérebro principal; não centralizar todos os arquivos pessoais em um banco vetorial; não obrigar todos os projetos a usar os mesmos CLIs ou framework; não substituir todas as ferramentas atuais.

## 7. Critérios de sucesso

A pessoa consegue pedir uma tarefa de software sem abrir a IDE do agente; trocar o cérebro sem perder contexto; recuperar conhecimento correto entre sessões; verificar se o trabalho realmente terminou; cancelar e controlar ações sensíveis; usar o mesmo assistente em dispositivos diferentes. Qualidade, segurança, custo e latência devem ser medidos em cenários reproduzíveis (documento 08).
