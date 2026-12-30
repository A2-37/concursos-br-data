# Como contribuir — concursos-br-data

Obrigado pelo interesse! Este dataset só vale alguma coisa se cada ficha
for **verificável na fonte oficial**. Contribuição boa aqui é pequena,
citada e validada.

## O que aceitamos

- **Novo edital** com link oficial do órgão ou da banca.
- **Correção** de ficha existente (retificação, nova data, status mudou),
  sempre com a fonte oficial da mudança.
- **Melhoria de código/docs** (API JS, MCP, explorador, validador, testes).
- Comece pelas [good first issues](docs/good-first-issues.md).

## O que não aceitamos

- Questões, provas, gabaritos ou texto republicado de edital.
- Número sem fonte oficial (blog de curso/notícia não é fonte).
- Vaga/salário/data “estimados”: incerto é `null` + explicação em `notas`.
- Edição manual de `data/bancas.json`, `data/cargos.json`, `data/index.json`
  ou do fallback embutido em `index.html` (são gerados).

## Adicionando ou corrigindo um edital

1. Copie o formato de [`examples/edital.exemplo.json`](examples/edital.exemplo.json)
   e confira os campos no [dicionário de dados](docs/dicionario-de-dados.md)
   e em [`schema/edital.schema.json`](schema/edital.schema.json).
2. `id` estável em kebab-case, ex.: `pc-to-2026-oficial-investigador`.
   Nunca reutilize um id para outro concurso.
3. `link_oficial` e cada item de `fontes` devem ser páginas do órgão ou da
   banca, com `acessado_em` = data em que você conferiu.
4. Salário é o valor da fonte (base/subsídio inicial); adicionais e
   incertezas vão em `notas`. `0` só se a fonte disser que não há.
5. Status honesto: pedido de vagas não é `autorizado`; autorização não é
   `edital_publicado`. Na dúvida, status mais conservador + nota.
6. Regenere os derivados e valide:

   ```bash
   python3 scripts/build-derived.py
   python3 scripts/validate.py
   npm test
   ```

7. Abra o PR preenchendo o template (fonte oficial, o que mudou, como
   conferiu). Um edital por PR facilita a revisão.

## Mexendo no código

- Sem dependências novas sem discutir antes: o projeto roda com Python
  stdlib + Node ≥ 18 puros, de propósito.
- Toda função nova da API/MCP precisa de teste em `tests/`.
- Rode `npm test` antes de abrir o PR; o CI roda a mesma coisa.

## Revisão

Mantenedores conferem a fonte oficial citada antes de mesclar. Se a fonte
sair do ar ou mudar, a ficha é corrigida com nota — histórico fica no git.

## Código de conduta

Seja respeitoso e direto; critique a ficha/fonte, não a pessoa. Veja
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
