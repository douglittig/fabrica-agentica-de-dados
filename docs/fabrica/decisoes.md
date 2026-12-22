# Decisões

Decisões desta construção. As decisões do desenho (D1 a D16) ficam na seção 4 do handoff ([HANDOFF.md](HANDOFF.md)).

## Donos

| Papel | Pessoa |
|---|---|
| Responsável pela implantação | Douglas Littig |
| Patrocinador | Douglas Littig |

É um time de uma pessoa. Numa empresa, são duas: o patrocinador decide a prioridade, e o responsável conduz a implantação.

## Registro

| Registrada em | Decisão | Motivo |
|---|---|---|
| 22/12/2026 | O código genérico da fábrica, as skills `sdd-*` e os gates nascem e mudam no `genie-code-agent-spec` | Skill, gate e fábrica mudam juntos; em repositórios separados, sairiam de sincronia (D15) |
| 22/12/2026 | O handoff entra por link fixado num commit | Uma segunda versão do texto ficaria desatualizada sem ninguém ver |
| 22/12/2026 | Nenhum agente sai da sombra nesta temporada | Antes de ganhar autonomia, o agente precisa de um número que mostre que ele pode |
| 22/12/2026 | As 11 skills `sdd-*` ficam em `.agents/skills/`, cópia do `genie-code-agent-spec` no commit [`e83008e`](https://github.com/douglittig/genie-code-agent-spec/tree/e83008e0e1f117dfc8a55be84c9d29a945c2dd3d) | O repositório registra com que versão do método cada peça foi construída. Trocar de versão segue o [HANDOFF.md](HANDOFF.md#trocar-de-versão) |
| 22/12/2026 | Licença MIT | Qualquer pessoa pode usar, desde que mantenha o crédito |
