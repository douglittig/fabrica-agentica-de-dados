# Fábrica agêntica de dados

Construção, em público, de uma fábrica agêntica de dados no Azure Databricks, com o Genie Code. A meta é ter os controles que uma empresa exige: identidade separada, saída de rede fechada, custo medido e prova antes de produção.

Este repositório é o registro da série **Fábrica Agêntica no Databricks**, do [canal do Douglas Littig](https://www.youtube.com/@DouglasGLittig). Cada episódio de construção monta uma peça e mostra o que funcionou, o que quebrou e quanto custou.

> **Estado:** nada rodou ainda. O que roda, passa ou falha entra em [`docs/fabrica/experimentos.md`](docs/fabrica/experimentos.md), com data e evidência.

## A ideia

Fábrica agêntica é um processo padronizado por onde toda mudança passa. Agentes executam etapas; pessoas definem as regras, os checks e quanta autonomia cada etapa tem.

**sinal → triagem → spec → implementação → review → verificação → entrega → monitoramento → novo sinal**

A fábrica roda sobre o SDD, desenvolvimento guiado por spec: a mudança vira spec antes de virar código. O caminho segue o artigo da Anthropic [*The path to an AI-native SDLC*](https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start): preparar a base, combinar metas, achar onde o trabalho mais espera e só então automatizar.

## Regras

1. **Custo na tela.** Todo episódio de construção mostra os DBUs e os dólares gastos.
2. **Erro na tela.** Todo episódio de construção tem uma prova com condição de parada: um experimento ou um teste que precisa passar. Se parar, o episódio vai ao ar assim mesmo, e o próximo parte da correção.
3. **Fato técnico só da documentação oficial,** conferida na semana da gravação.
4. **Código público.** Prompts, testes e configurações ficam em repositório público, sem segredo e sem identificador de ambiente.

Todo agente que decide ou julga passa primeiro à mão e depois em sombra, só como sugestão. Nenhum sai da sombra nesta temporada.

## Mapa da temporada

Perguntas na ordem prevista. A ordem e o conteúdo podem mudar conforme o resultado dos experimentos. Os códigos E1 a E15 são os experimentos de [`experimentos.md`](docs/fabrica/experimentos.md). E5, E6, E13, E14 e E15 ainda não têm episódio definido.

### Parte 1 · Base

| Pergunta | O que monto | O que vou testar |
|---|---|---|
| O agente já trabalha comigo toda semana? | Genie Code no navegador e no terminal, um `AGENTS.md` curto, o mapa do repositório e um dono | E10: o CLI funciona no ambiente? |
| O agente vira tarefa de job: quem ele é? | Tarefa Genie Code num job, service principals e *Run as* | E1: com que identidade e credenciais ele roda? E8: o que fica de memória entre runs? |
| O que o agente não pode fazer? | Saída de rede fechada e busca na web desligada | E9: `curl`, `pip` e busca na web são barrados? E7: o que o auto-approve bloqueia? |
| Quanto custa um agente rodando sozinho? | Consulta de custo em `system.billing` e orçamento | E4: como a tarefa aparece no billing? E2: a resposta chega inteira à tarefa seguinte? |
| Como o agente confere o próprio trabalho? | Testes e validação do bundle num comando, e CI | E3: ele testa e gera o diff sem credencial Git de escrita? E11: a entrega lê a saída do gate? |

### Parte 2 · Metas e gargalo

| Pergunta | O que monto | O que vou testar |
|---|---|---|
| Como ir mais rápido sem baixar a régua? | Metas de velocidade, qualidade e custo; três classes de risco; um conjunto de falhas reais para avaliar os agentes | As metas e as classes de risco passam nos testes? |
| Onde o meu trabalho espera? | Linha de base: o tempo de cada etapa, da issue à produção, e o total da issue ao PR mesclado | E12: dá para ler o histórico de PRs com um token só de leitura? |

### Parte 3 · O SDD por dentro

Cada skill constrói uma peça da própria fábrica.

| Pergunta | Skill ou gate | O que deve sair |
|---|---|---|
| Como o SDD decide o tamanho da mudança? | `sdd-workflow` | O tamanho (pequeno, médio, grande ou complexo) e as etapas de cada um |
| Como um pedido vira spec? | `sdd-define` | Spec com critérios verificáveis |
| Como registrar uma decisão de arquitetura? | `sdd-staff-engineer` | Um ADR da fábrica |
| Como quebrar a spec em tarefas que o agente executa? | `sdd-po` | Histórias, tarefas e matriz de testes |
| Como cada tarefa vira um componente no Databricks? | `sdd-design` | Desenho de jobs, bundles, tabelas e Volumes |
| Como o agente constrói com prova? | `sdd-build` | Código, provas e relatório do build |
| Quem mais olha o código? | `sdd-code-reviewer` | Review numa sessão separada |
| Como fechar a feature? | `sdd-ship` | Feature arquivada e issue fechada |
| Como o Jira acompanha sozinho? | `sdd-doc` | Comentário e transição a cada etapa |
| E se o requisito mudar no meio? | `sdd-iterate` | Spec, plano e desenho atualizados em cascata |
| Como ir do branch ao merge sem atalho? | `sdd-dev-workflow` | Branch, validação, review, PR e merge |
| Que regra o agente não pula? | `sdd-gates` | Checagens em código, fora do alcance do agente |

### Parte 4 · As estações

| Estação | Pergunta | O que vou testar |
|---|---|---|
| Sinal | De onde vem o trabalho? | Só issue de autor permitido dispara a fábrica? |
| Triagem | O agente tria como eu? | Quanto a triagem do agente bate com a minha, em issues reais? |
| Spec | Como a triagem vira spec? | O gate aceita os critérios escritos pelo agente? |
| Implementação | O agente escreve o patch? | O patch sai com provas, sem credencial Git de escrita? |
| Review | Quem julga é quem fez? | O juiz acha o erro sem saber quem escreveu? |
| Verificação | O dado está certo? | Contagem, chaves, duplicidade e reprocessamento batem no resultado da tabela? |
| Entrega | Quem entrega é quem gera? | Outro job abre o PR, e só uma pessoa aprova? |
| Monitoramento | O ciclo fecha? | O alerta de produção volta como sinal? |

## O que tem aqui

| Arquivo | Conteúdo |
|---|---|
| [`AGENTS.md`](AGENTS.md) | Instruções que o agente lê ao trabalhar neste repositório |
| [`docs/fabrica/HANDOFF.md`](docs/fabrica/HANDOFF.md) | Qual parte do desenho da fábrica ler em cada tarefa |
| [`docs/fabrica/experimentos.md`](docs/fabrica/experimentos.md) | Registro dos experimentos |
| [`docs/fabrica/decisoes.md`](docs/fabrica/decisoes.md) | Decisões e seus motivos |

O código genérico da fábrica, as skills `sdd-*` e os gates nascem e mudam no [`genie-code-agent-spec`](https://github.com/douglittig/genie-code-agent-spec).

## Créditos

O SDD usado aqui nasceu de uma adaptação do [AgentSpec](https://github.com/luanmorenommaciel/agentspec), de Luan Moreno, e traz partes adaptadas do [TLC Spec-Driven](https://github.com/tech-leads-club/agent-skills), de Felipe Rodrigues (Tech Leads Club). A lista completa, com as licenças, está nos [avisos de terceiros](https://github.com/douglittig/genie-code-agent-spec/blob/main/THIRD_PARTY_NOTICES.md) do `genie-code-agent-spec`.
