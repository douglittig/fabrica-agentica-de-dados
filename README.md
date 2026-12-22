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

## O que tem aqui

O que cada episódio usa entra aqui quando ele é gravado.

| Caminho | Conteúdo |
|---|---|
| [`AGENTS.md`](AGENTS.md) | Instruções que o agente lê ao trabalhar neste repositório |
| [`.agents/skills/`](.agents/skills) | As 11 skills `sdd-*`, numa versão fixa |
| [`docs/fabrica/HANDOFF.md`](docs/fabrica/HANDOFF.md) | Qual parte do desenho da fábrica ler em cada tarefa |
| [`docs/fabrica/experimentos.md`](docs/fabrica/experimentos.md) | Registro dos experimentos |
| [`docs/fabrica/decisoes.md`](docs/fabrica/decisoes.md) | Decisões e seus motivos |

O código genérico da fábrica, as skills e os gates nascem e mudam no [`genie-code-agent-spec`](https://github.com/douglittig/genie-code-agent-spec).

## Licença e créditos

Licença [MIT](LICENSE): pode usar, adaptar e vender, desde que o aviso de copyright e a licença acompanhem as cópias.

O SDD usado aqui nasceu de uma adaptação do [AgentSpec](https://github.com/luanmorenommaciel/agentspec), de Luan Moreno, e traz partes adaptadas do [TLC Spec-Driven](https://github.com/tech-leads-club/agent-skills), de Felipe Rodrigues (Tech Leads Club), sob CC-BY-4.0. Quem reutilizar as skills mantém também esses créditos, que estão em [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
