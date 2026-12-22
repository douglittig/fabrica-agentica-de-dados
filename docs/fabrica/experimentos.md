# Registro dos experimentos

**Vale o run, o arquivo ou a tabela, não o que o agente diz.** Como testar e a condição de parada de cada um estão na seção 7 do desenho ([HANDOFF.md](HANDOFF.md)).

Linha em branco é experimento que não rodou. Na evidência entram a saída, a consulta ou o episódio que mostra o run, sem nada da lista "Este repositório é público" do [`AGENTS.md`](../../AGENTS.md).

| # | Pergunta | Data | O que rodou | Evidência | Resultado | Parou? |
|---|---|---|---|---|---|---|
| E1 | A tarefa roda com a identidade do agente sem ela ter permissão no job? Que skills, memória e MCPs ela vê, e de quem é a credencial de cada MCP? | | | | | |
| E2 | A resposta sai como JSON puro e chega inteira à tarefa seguinte? Até que tamanho? | | | | | |
| E3 | O agente grava no Volume, roda o teste e gera o diff sem credencial Git de escrita? O build do SDD roda numa mudança S sem aprovação gravada? | | | | | |
| E4 | Como o custo da tarefa de job aparece no billing? | | | | | |
| E5 | O `bundle deploy` sobre um job com tarefa Genie Code apaga a tarefa? | | | | | |
| E6 | O `databricks jobs get` mostra a tarefa Genie Code e o prompt? | | | | | |
| E7 | O que o classificador do auto-approve bloqueia no job? | | | | | |
| E8 | O juiz enxerga o que o executor deixou (memória, conversas, saídas)? Isso persiste entre runs? | | | | | |
| E9 | A saída de rede está fechada, salvo o Git (e o Jira, se a fábrica usar a API dele), e a fábrica ainda funciona com ela? | | | | | |
| E10 | O Genie Code CLI funciona no ambiente (região, IA de parceiros, instalação e login)? | | | | | |
| E11 | O job de entrega lê a saída de um gate do job do agente? E a resposta da tarefa Genie Code? | | | | | |
| E12 | O job de entrega lê o histórico e o diff dos PRs com um token só de leitura? | | | | | |
| E13 | Dá para ler quem aprovou e quem mesclou um PR, e qual commit foi aprovado? A proteção da `main` impede a identidade de entrega de aprovar e mesclar? | | | | | |
| E14 | Sem ninguém para responder, o agente que escreve a spec deixa a dúvida como pergunta ou inventa a resposta? | | | | | |
| E15 | O prompt inteiro chega ao agente por um task value? | | | | | |

## Custo

| Semana | DBUs da cota grátis | DBUs cobrados | US$ de lista (Databricks) | US$ de máquina virtual (fatura do Azure) | Fonte |
|---|---|---|---|---|---|
| | | | | | |
