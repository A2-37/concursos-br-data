# Good first issues

Tarefas pequenas e bem delimitadas para quem está chegando. Cada uma deve
virar uma issue própria no GitHub (use os templates em
`.github/ISSUE_TEMPLATE/`) e um PR pequeno. Regra que vale para todas:
**só fonte oficial, incerto = `null` + nota, rode `npm test`**.

## Dados (só JSON + fonte oficial)

1. **Adicionar um edital municipal/estadual da sua cidade/UF** com link
   oficial do órgão ou da banca, seguindo
   [`examples/edital.exemplo.json`](../examples/edital.exemplo.json).
2. **Conferir uma ficha existente contra a fonte** e atualizar
   `fontes[].acessado_em`/`atualizado_em` (ou corrigir o que mudou por
   retificação, citando a retificação em `notas`).
3. **Preencher `requisitos_resumo` da GMI** a partir do edital oficial na
   FSADU (hoje é `null`), resumindo sem copiar o texto do edital.
4. **Adicionar ficha `aguardando_autorizacao`** de um concurso com pedido
   oficial publicado — vagas/salário/datas `null`, explicando em `notas`
   que pedido não é autorização.
5. **Traduzir o dicionário de dados** (`docs/dicionario-de-dados.md`) para
   inglês em `docs/data-dictionary.en.md`, mantendo os nomes dos campos.

## Código (API JS / explorador)

6. **`filtrar` por `municipio`** na API JS, com teste em `tests/api.test.mjs`
   e tipo em `src/index.d.ts`.
7. **Ordenação no explorador** (`index.html`): select para ordenar cards por
   data da prova, salário ou vagas, tratando `null` como “por último”.
8. **Botão “copiar JSON da ficha”** em cada card do explorador, usando
   `navigator.clipboard` com fallback silencioso.
9. **Exportar CSV** dos resultados filtrados no explorador (download via
   `Blob`, sem dependências), escapando aspas e quebras de linha.
10. **Função `inscricoesEncerrandoEm(editais, dias, referencia)`** na API:
    editais cujo fim de inscrição cai na janela, com testes.

## MCP / validador / testes

11. **Tool MCP `filtrar_editais` com paginação** (`limite`/`deslocamento`)
    no stub, documentada em `mcp/README.md` e coberta em `tests/mcp.test.mjs`.
12. **Aviso (não erro) no validador** para ficha com `atualizado_em` há mais
    de 90 dias, para sinalizar fonte possivelmente vencida.
13. **Teste de que o fallback do `index.html` confere com
    `data/editais.json`** (parse do bloco `FALLBACK-DATA`), falhando se
    alguém esquecer de rodar `scripts/build-derived.py`.
14. **Exemplo em Python** (`examples/uso.py`) consumindo o dataset com
    stdlib, espelhando `examples/uso.mjs`.

## Docs

15. **FAQ curto** (`docs/faq.md`): por que `null` e não `0`, por que blog de
    curso não é fonte, como citar o dataset, o que fazer se a fonte sair
    do ar.
