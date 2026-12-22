# Avisos de terceiros

As skills `sdd-*` deste repositório são cópia, sem alteração, das do [`genie-code-agent-spec`](https://github.com/douglittig/genie-code-agent-spec) no commit [`e83008e`](https://github.com/douglittig/genie-code-agent-spec/tree/e83008e0e1f117dfc8a55be84c9d29a945c2dd3d), de Douglas Littig. Parte delas foi adaptada de trabalho de terceiros. Os avisos abaixo valem para os arquivos indicados e precisam acompanhar qualquer cópia deles; o restante do repositório segue a [licença MIT](LICENSE).

---

## AgentSpec — MIT License

O workflow de Spec-Driven Development destas skills nasceu de uma adaptação do [AgentSpec](https://github.com/luanmorenommaciel/agentspec), de Luan Moreno (v2.1, abril/2026): as cinco fases (Brainstorm → Define → Design → Build → Ship), o Iterate, o Clarity Score, o File Manifest e os templates de artefato. O conteúdo foi traduzido para PT-BR e adaptado para o Genie Code.

Arquivos derivados do AgentSpec:

- `.agents/skills/sdd-build/SKILL.md`, `.agents/skills/sdd-build/BUILD_REPORT_TEMPLATE.md`
- `.agents/skills/sdd-ship/SKILL.md`, `.agents/skills/sdd-ship/SHIPPED_TEMPLATE.md`
- `.agents/skills/sdd-iterate/SKILL.md`
- `.agents/skills/sdd-code-reviewer/SKILL.md`

Arquivos com trechos ou estrutura derivados do AgentSpec:

- `.agents/skills/sdd-dev-workflow/SKILL.md`, `.agents/skills/sdd-dev-workflow/pr-template.md`: trechos do comando `create-pr`
- `.agents/skills/sdd-doc/SKILL.md`, `.agents/skills/sdd-staff-engineer/SKILL.md`: estrutura dos agentes

```
MIT License

Copyright (c) 2026 AgentSpec Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## TLC Spec-Driven — CC-BY-4.0 (texto) / MIT (scripts)

Partes do workflow SDD são adaptadas do [TLC Spec-Driven](https://github.com/tech-leads-club/agent-skills) (`tlc-spec-driven` v4.1.0, de Felipe Rodrigues, Tech Leads Club). O texto das skills do Tech Leads Club é licenciado sob [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) (CC-BY-4.0); o código é MIT (Copyright (c) 2026 Tech Leads Club). As ideias foram traduzidas para PT-BR e adaptadas para o Genie Code e para engenharia de dados no Databricks.

Adaptado do TLC Spec-Driven, com mudanças:

- `.agents/skills/sdd-workflow/SKILL.md`: tamanho da feature (*auto-sizing*), contrato de execução, raio de ação (*blast radius*, aqui com regras do Databricks) e retomada de sessão.
- `.agents/skills/sdd-define/SKILL.md`, `.agents/skills/sdd-define/DEFINE_TEMPLATE.md`: critérios EARS (em PT-BR), rubrica de requisitos implícitos (reescrita para dados), gate de fechamento e áreas cinzentas.
- `.agents/skills/sdd-po/SKILL.md`, `.agents/skills/sdd-po/TASKS_TEMPLATE.md`: task atômica com teste e gate, dependência que só aponta para trás, matriz de testes (*Test Coverage Matrix*), níveis de gate (*Gate Check Commands*), uma prova por critério (*Checks*) e o plano conferido por script antes da aprovação.
- `.agents/skills/sdd-design/SKILL.md`, `.agents/skills/sdd-design/DESIGN_TEMPLATE.md`: abordagens confirmadas antes dos componentes, análise do que já existe para reaproveitar, regra numa camada que o teste alcança (*where the rules run*), riscos com mitigação, estratégia de erro, componentes e decisões técnicas com o motivo, reescritos para componentes do Databricks.
- `.agents/skills/sdd-workflow/PROVAS.md`: formato de prova por critério (`Run`, linha esperada com marcador de passou, prova solta, `Build`), matriz de testes padrão e antipadrões de teste, reescritos para PySpark e bundles. Substitui o `custom-test-generator`, que era derivado do AgentSpec.
