# EGA em português brasileiro — edição completa unificada

**GPT-6 Astra, OpenAI, modo ChatGPT Pro; o modo não expõe configuração de esforço.**

Entrega de 29 de novembro de 2026. As oito partes têm uma edição corrente e uma
diplomática, agora com composição, créditos, direitos, terminologia, notas e
navegação comuns. O pacote contém os dezesseis leitores individuais, os dois
cumulativos, o volume de notas matemáticas, fontes editáveis e auditorias.

## O que foi concluído

| Objeto | Contagem |
| --- | --- |
| Partes / camadas / unidades | 8 / 2 / 222 |
| Leitores PDF e fontes únicos | 19 |
| Notas matemáticas | 75 = 54 traduzidas + 19 reexames + 2 notas de errata |
| Notas próprias nos volumes | 373 |
| Entradas das três listas de errata | 221 = 24 + 79 + 118 |
| Entradas francesas do glossário | 568 |
| Linhas da concordância | 9444 |
| Arquivos mapeados na reorganização | 511 |
| Rótulos franceses presentes / exigidos | 12804 / 12804 |
| Fórmulas francesas inventariadas | 271798 |
| Fórmulas estritamente idênticas no pareamento local | 270884 |
| Fórmulas idênticas retirando só navegação | 271502 |
| Remissões numéricas vinculadas nos volumes — ocorrências | 22609 |
| Remissões nos fontes das notas | 377 |
| Eventos registrados | 3351 |
| Registros de alterações | 25467 |


A fonte francesa contém efetivamente **54 notas**, e não 49. Todas foram
traduzidas e mantidas na ordem recebida. O inventário dos achados contém
43 linhas: 37 eventos das execuções anteriores, quatro achados dos seus
relatórios, um achado novo desta edição e um reexame já coberto pela nota
francesa de I.5.3.9. Esses registros foram reexaminados e reunidos em 19 notas
adicionais, com decisões documentadas quando uma suspeita não se confirmou
ou já era explicada por outra nota. Não são 43 achados independentes.
Duas notas adicionais surgiram do cotejo das erratas.

O inventário editorial registra 373 notas externas. As 203 entradas herdadas
correspondem a 201 notas externas e duas ocorrências internas ao mesmo bloco;
as duas internas continuam documentadas e não inflam a contagem final. Há
90 notas locais das listas 1–2, 76 da lista 3 e seis espelhamentos entre camadas.
As 109 notas dos autores identificadas pelo inventário não são contadas como
notas da edição.

A revisão terminológica registra 706 substituições em sua passagem principal,
697 nas unidades e nove nas notas, com simulações anteriores à aplicação.
Os ajustes posteriores das notas têm registros próprios. Os 14 resíduos
terminológicos são títulos protegidos, não variantes editáveis pendentes.
Os glossários antigos sem lema francês identificável ficam em catálogo separado;
não se inventaram equivalentes franceses para completar o levantamento.

## Compilação aceita

A fase aceita é `records/builds/entrega/`: três passagens por leitor, sem erros,
sem caixas acima de 2 pontos e sem destinos PDF inválidos. Os avisos remanescentes
são avisos de expansão de fontes do pdfTeX; os logs permitem distingui-los de
referências ausentes ou erros. A inspeção visual e suas páginas estão em
`PDF_CHECK.md`. Os logs de fases anteriores documentam o trabalho e não definem
o estado dos PDFs entregues.

O conjunto aceito reúne os quinze leitores sem alteração da fase
`release_final` e as quatro reconstruções finais de I e dos cumulativos.
`records/builds/entrega/COMPOSICAO_FASE.tsv` identifica a origem real de cada
compilação, os hashes dos fontes e dos PDFs. Não se repetiu a compilação dos
quinze leitores cujos fontes permaneceram idênticos.

| Leitor | Páginas | Erros | Avisos | Caixas > 2 pt | Máximo (pt) |
| --- | --- | --- | --- | --- | --- |
| EGA_I_PTBR_CURRENT | 168 | 0 | 0 | 0 | 0 |
| EGA_I_PTBR_DIPLOMATIC | 169 | 0 | 0 | 0 | 0 |
| EGA_II_PTBR_CURRENT | 155 | 0 | 1 | 0 | 0 |
| EGA_II_PTBR_DIPLOMATIC | 155 | 0 | 1 | 0 | 0 |
| EGA_III1_PTBR_CURRENT | 118 | 0 | 0 | 0 | 0 |
| EGA_III1_PTBR_DIPLOMATIC | 118 | 0 | 0 | 0 | 0 |
| EGA_III2_PTBR_CURRENT | 66 | 0 | 1 | 0 | 0 |
| EGA_III2_PTBR_DIPLOMATIC | 66 | 0 | 1 | 0 | 0 |
| EGA_IV1_PTBR_CURRENT | 188 | 0 | 2 | 0 | 0 |
| EGA_IV1_PTBR_DIPLOMATIC | 187 | 0 | 2 | 0 | 0 |
| EGA_IV2_PTBR_CURRENT | 166 | 0 | 2 | 0 | 0 |
| EGA_IV2_PTBR_DIPLOMATIC | 164 | 0 | 2 | 0 | 0 |
| EGA_IV3_PTBR_CURRENT | 175 | 0 | 0 | 0 | 0 |
| EGA_IV3_PTBR_DIPLOMATIC | 174 | 0 | 0 | 0 | 0 |
| EGA_IV4_PTBR_CURRENT | 251 | 0 | 3 | 0 | 0.34708 |
| EGA_IV4_PTBR_DIPLOMATIC | 249 | 0 | 3 | 0 | 0.34708 |
| EGA_PTBR_COMPLETO_CURRENT | 1270 | 0 | 2 | 0 | 0.34708 |
| EGA_PTBR_COMPLETO_DIPLOMATIC | 1265 | 0 | 2 | 0 | 0.34708 |
| EGA_PTBR_NOTAS_MATEMATICAS | 27 | 0 | 3 | 0 | 0 |


## Como ler e recompilar

Abra os PDFs em `pdf/`. Mantenha `EGA_PTBR_NOTAS_MATEMATICAS.pdf` e
`EGA_PTBR_COMPLETO_CURRENT.pdf` na mesma pasta para as ligações das notas.
As remissões entre partes funcionam nos cumulativos; nos leitores individuais,
somente destinos da própria parte recebem ligação.

Com uma instalação de TeX Live que inclua os pacotes usuais de matemática,
Latin Modern, português, Xy-pic, TikZ-cd e hyperref, os leitores podem ser
compilados diretamente a partir da pasta que contém cada `.tex`, em três
passagens de `pdflatex`. Para reconstruir todos a partir da raiz desta edição:

```bash
python scripts/generate_readers.py
python scripts/integrate_notes.py
python scripts/build_readers.py --phase recompilacao --passes 3 --workers 4
```

Esses três passos usam apenas os fontes entregues e os pacotes do TeX Live.
As unidades são os fontes editáveis; os leitores únicos incorporam seus corpos.
O preâmbulo e as três frentes continuam compartilhados. A execução de auditorias
contra as edições de origem requer também os anexos fornecidos, extraídos em
`input/` no diretório pai. Não execute `prepare_edition.py` sobre as unidades
editadas: ele documenta a reorganização inicial.

## Scripts e registros

`generate_readers.py` monta os 18 leitores de EGA; `integrate_notes.py` monta
as 75 notas; `build_readers.py` compila e registra os resultados;
`audit_pdf_navigation.py` confere destinos e ligações; `render_pdf_samples.py`
produz imagens de inspeção. `link_references.py`, os aplicadores locais e os
scripts de `records/link_audit/` documentam a resolução das remissões.
`standardize_edition_notes.py`, `mirror_edition_notes.py`, `apply_errata12.py`
e os aplicadores de `records/errata3/` e `records/notes_final/` documentam as
notas. Os scripts de terminologia e de cotejo final ficam junto dos respectivos
registros. `consolidate_final_records.py` reúne as tabelas; este relatório é
produzido por `write_final_reports.py`; `package_edition.py` empacota sem alterar
os arquivos e escreve o manifesto SHA-256.

`accept_final_build.py` reúne as compilações aceitas; `write_pdf_check.py`
reconcilia as imagens examinadas com os hashes finais; `final_delivery_gate.py`
confere a consistência dos leitores, tabelas e checkpoints antes da embalagem.
A relação completa dos programas, incluindo auxiliares históricos, está em
`records/delivery_audit/SINTAXE_PYTHON.tsv`.

`AUDITORIA.tsv` resume cada parte e camada. As tabelas detalhadas conservam
identificadores, lugares, métodos, testemunhos e motivos. Uma comparação de
fórmulas ou uma tradução não é apresentada como demonstração matemática:
`CHECK_EVENTS.tsv` explicita o tipo de cada verificação. A história da execução,
incluindo ajustes intermediários e os checkpoints, está em
`records/HOW_THE_RUN_WORKED.md`.

As fontes originais recebidas e as extrações de obras externas não foram
recopiadas no pacote. As fontes derivadas desta edição, os excertos necessários
às decisões, os registros e as imagens de verificação fazem parte da entrega.
