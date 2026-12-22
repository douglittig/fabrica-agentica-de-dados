# Desenho da fábrica

O desenho completo (regras, decisões, experimentos, plano em degraus, contratos e segurança) é o *handoff* do repositório `genie-code-agent-spec`. Este arquivo aponta para uma versão fixa dele, para a construção não mudar de base sem registro.

- **Versão em uso:** commit `e83008e`, de 22/12/2026
- **Para ler:** [handoff-genie-code.md](https://github.com/douglittig/genie-code-agent-spec/blob/e83008e0e1f117dfc8a55be84c9d29a945c2dd3d/docs/fabrica-agentica/handoff-genie-code.md)

Para ler uma seção só, no terminal (aqui, a 10):

```bash
curl -fsSL https://raw.githubusercontent.com/douglittig/genie-code-agent-spec/e83008e0e1f117dfc8a55be84c9d29a945c2dd3d/docs/fabrica-agentica/handoff-genie-code.md | sed -n '/^## 10\./,/^## 11\./p'
```

No workspace, com a saída de rede fechada, leia o mesmo arquivo pelo Git Folder do `genie-code-agent-spec`, neste commit.

## O que ler em cada tarefa

| Tarefa | Seção |
|---|---|
| Qualquer uma | [10 · Regras de segurança](https://github.com/douglittig/genie-code-agent-spec/blob/e83008e0e1f117dfc8a55be84c9d29a945c2dd3d/docs/fabrica-agentica/handoff-genie-code.md#10-regras-de-segurança-inegociáveis) |
| Entender a ideia e as regras R1 a R13 | [1 · A ideia](https://github.com/douglittig/genie-code-agent-spec/blob/e83008e0e1f117dfc8a55be84c9d29a945c2dd3d/docs/fabrica-agentica/handoff-genie-code.md#1-a-ideia) e [2 · Regras de projeto](https://github.com/douglittig/genie-code-agent-spec/blob/e83008e0e1f117dfc8a55be84c9d29a945c2dd3d/docs/fabrica-agentica/handoff-genie-code.md#2-regras-de-projeto-as-13-convergências-como-regra) |
| Mexer em job, identidade ou permissão | [3 · Arquitetura alvo](https://github.com/douglittig/genie-code-agent-spec/blob/e83008e0e1f117dfc8a55be84c9d29a945c2dd3d/docs/fabrica-agentica/handoff-genie-code.md#3-arquitetura-alvo) |
| Propor mudança no desenho | [4 · Decisões fechadas](https://github.com/douglittig/genie-code-agent-spec/blob/e83008e0e1f117dfc8a55be84c9d29a945c2dd3d/docs/fabrica-agentica/handoff-genie-code.md#4-decisões-fechadas-não-rediscutir-sem-fato-novo), D1 a D16 |
| Escolher entre CLI, navegador e job | [6 · Quem faz o quê](https://github.com/douglittig/genie-code-agent-spec/blob/e83008e0e1f117dfc8a55be84c9d29a945c2dd3d/docs/fabrica-agentica/handoff-genie-code.md#6-quem-faz-o-quê-cli-ui-e-jobs) |
| Rodar um experimento | [7 · Experimentos](https://github.com/douglittig/genie-code-agent-spec/blob/e83008e0e1f117dfc8a55be84c9d29a945c2dd3d/docs/fabrica-agentica/handoff-genie-code.md#7-experimentos-o-que-não-sabemos) e o [kit de cada um](https://github.com/douglittig/genie-code-agent-spec/blob/e83008e0e1f117dfc8a55be84c9d29a945c2dd3d/fabrica/experimentos/README.md) |
| Saber o que vem antes do quê | [8 · Plano em degraus](https://github.com/douglittig/genie-code-agent-spec/blob/e83008e0e1f117dfc8a55be84c9d29a945c2dd3d/docs/fabrica-agentica/handoff-genie-code.md#8-plano-em-degraus) |
| Escrever schema, prompt ou consulta de custo | [9 · Contratos e modelos](https://github.com/douglittig/genie-code-agent-spec/blob/e83008e0e1f117dfc8a55be84c9d29a945c2dd3d/docs/fabrica-agentica/handoff-genie-code.md#9-contratos-e-modelos) |

## O que muda aqui

- Onde o handoff diz `ambiente/experimentos.md` e `ambiente/decisoes.md`, o registro público fica em [`experimentos.md`](experimentos.md) e [`decisoes.md`](decisoes.md), sem identificador de ambiente.
- O `<repo_fabrica>` do handoff é um clone privado do `genie-code-agent-spec`, com os valores reais em `ambiente/`. Não é este repositório, e `ambiente/` nunca entra aqui.

## Trocar de versão

Desenho e skills mudam juntos, no mesmo PR:

1. Trocar o commit em todos os links deste arquivo.
2. Substituir as pastas `sdd-*` de `.agents/skills/` pelas do commit novo, sem alteração.
3. Trocar o commit e conferir os créditos em [`THIRD_PARTY_NOTICES.md`](../../THIRD_PARTY_NOTICES.md).
4. Registrar em [`decisoes.md`](decisoes.md) o commit novo e o que mudou.
