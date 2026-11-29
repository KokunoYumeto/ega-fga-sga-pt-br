# EGA IV, partes 3 e 4 — edição brasileira concluída

Entrega de 28 de novembro de 2026. GPT-6 Astra, OpenAI, modo ChatGPT Pro. A tradução portuguesa é **AI-translated**; as correções são **AI-produced corrections**. Os créditos humanos herdados, seus escopos, versões e links permanecem nos leitores e nos registros da edição.

## Resultado e cobertura

A continuação de IV4, de **21.12.13 até 21.15.9**, e as cinco unidades de matérias finais estão traduzidas nas camadas **CURRENT** e **DIPLOMATIC**. Isso inclui bibliografia 41–44, índice de notações, índice terminológico, sumário e a terceira lista de erratas e aditamentos. A inserção histórica do erratum 53 e os componentes auxiliares das páginas 358–361 foram preservados e sincronizados.

Todo IV3 (§§8–15) e o IV4 anteriormente existente (§§16–20 e §21 até 21.12.12) foram comparados com as respectivas fontes francesas fornecidas. O §19 francês está dentro de `ega4-18-fr.tex`; ele não constitui uma lacuna. Como não foi fornecida uma árvore diplomática de IV3, ela foi derivada da portuguesa corrente com aplicação explícita das diferenças francesas diplomáticas. A camada diplomática conserva as leituras impressas da sua fonte.

Os **865** itens dos manifestos foram verificados por tamanho e SHA-256. `MAPA.tsv` contém **3.790** entradas: **3.748** rótulos/unidades e **42** entradas de arquivo, sem correspondência pendente. O mapeamento compreende 696 rótulos e 9 arquivos por camada de IV3 e 1.178 rótulos e 12 arquivos por camada de IV4. A sincronização final verifica **190** componentes entre a árvore e os leitores. Os **251** marcadores históricos de página de IV3, de 5 a 255, estão completos em cada camada.

### Colação de fórmulas e estrutura

| Escopo | CURRENT | DIPLOMATIC | Resultado |
| --- | ---: | ---: | --- |
| IV3: 512 unidades numeradas por camada | 21.522 trechos matemáticos | 21.524 trechos matemáticos | Nenhuma divergência residual |
| IV4 existente: 711 unidades por camada | 24.594 trechos matemáticos | 24.539 trechos matemáticos | Nenhuma divergência residual segundo NOTATION_EGA |
| IV4 novo: 21.12.13–21.15.9 | 2.042 trechos matemáticos | 2.040 trechos matemáticos | Nenhuma divergência residual |
| IV4: cinco unidades finais | 1.698 trechos matemáticos | 1.698 trechos matemáticos | Nenhuma divergência residual |

Essas são contagens dos escopos dos comparadores, e não uma contagem de teoremas ou uma certificação matemática. As notas editoriais portuguesas permanecem na edição e são explicitamente excluídas da igualdade com o corpo autoral francês. O comparador de IV4 existente admite somente as equivalências documentadas de NOTATION_EGA, além de espaços e palavras traduzidas em argumentos textuais. As **12.798** verificações de estrutura e referências de IV4 passaram. A revisão independente das referências em prosa de IV3 conta a multiplicidade de cada número em **1.024** unidades/camadas: **2.744** ocorrências francesas por camada, sem perdas.

O novo trecho de IV4 recebeu uma segunda leitura integral, unidade a unidade, contra o francês. A triagem de comprimento da prosa em **2.446** unidades/camadas existentes não encontrou os déficits grandes definidos pelo seu limiar; ela é um indício complementar de cobertura, não substitui a colação textual nem prova equivalência semântica por si só.

## Leitores e compilação

| Leitor | Páginas | Saída | Overfull | >2 pt | Underfull | Avisos LaTeX | Outros avisos |
| --- | --- | --- | --- | --- | --- | --- | --- |
| EGA_IV3_PTBR_CURRENT | 175 | 0 | 0 | 0 | 0 | 8 | 0 |
| EGA_IV3_PTBR_DIPLOMATIC | 175 | 0 | 0 | 0 | 0 | 8 | 0 |
| EGA_IV4_PTBR_CURRENT | 252 | 0 | 0 | 0 | 3 | 8 | 0 |
| EGA_IV4_PTBR_DIPLOMATIC | 252 | 0 | 0 | 0 | 3 | 8 | 0 |

Todos os leitores compilaram em duas passagens finais, com **zero erro, zero overfull e zero caixa acima de 2 pt**. Cada leitor tem 8 avisos de deslocamento de `marginpar`, relativos aos números marginais da fonte. IV4 tem ainda 3 avisos `Underfull` por camada. Não há avisos finais de pacote, substituição de fonte ou pdfTeX. As páginas correspondentes foram incluídas na inspeção visual.

Foram efetivamente examinadas **92 páginas renderizadas**: 20 em cada IV3 e 26 em cada IV4. A inspeção corrigiu, na montagem, a união indevida do cabeçalho “Páginas” com a primeira entrada dos dois sumários continuados de IV3. As quatro imagens anteriores à correção estão preservadas; as imagens finais foram novamente verificadas. `PDF_CHECK.md` dá páginas, método, hashes, resultados e limites da amostra. Os logs históricos podem registrar tentativas anteriores; o resultado entregue é o de `logs/final/`.

### Compilar os arquivos entregues

Entre na pasta do leitor escolhido e execute duas vezes o comando correspondente, por exemplo:

```sh
pdflatex -interaction=nonstopmode -halt-on-error EGA_IV4_PTBR_CURRENT.tex
pdflatex -interaction=nonstopmode -halt-on-error EGA_IV4_PTBR_CURRENT.tex
```

O mesmo procedimento vale para `EGA_IV3_PTBR_CURRENT.tex`, `EGA_IV3_PTBR_DIPLOMATIC.tex` e `EGA_IV4_PTBR_DIPLOMATIC.tex`, nas respectivas pastas de `readers/`. Cada leitor incorpora todo o corpo em um único `.tex`; a única entrada local é `preamble-base.tex`, entregue ao lado e preservada sem mudanças. Os dois arquivos de atribuição também acompanham cada leitor para resolver os links locais dos créditos.

É necessário um TeX Live normalmente configurado com pdfLaTeX, Latin Modern, Babel português brasileiro, AMS, Xy-pic, TikZ, enumitem, xparse/xstring, microtype, xurl, pdfrender e hyperref. A compilação dos leitores não depende de Python, do ZIP de entrada, de rede ou de arquivos temporários desta execução. A árvore `repo/editions/` oferece também as quatro montagens modulares.

## Registros e contagens

| Registro | Linhas | O que a contagem representa |
| --- | --- | --- |
| CAMBIOS.tsv | 15.821 | Etapas de edição e montagem; inclui o histórico e os espelhos do repositório. |
| TRADUCCION.tsv | 47 | Unidades/camadas novas e passagens retraduzidas. |
| HECHO_REVISADO.tsv | 9.178 | Entradas herdadas com veredicto individual. |
| GLOSARIO_REGISTRO.tsv | 583 | Escolhas, testemunhos e ocorrências das decisões suspensas. |
| ESTANDAR_APLICADO.tsv | 68 | Regras e escopos com contagens encontradas/alteradas. |
| CHECK_EVENTS.tsv | 16.784 | Eventos com tipo e resultado explicitados. |

As **9.178** entradas anteriores compreendem **7.720** entradas hand e **1.458** linhas físicas RESPELL. Todas têm veredicto e evento com o ID exato:

| Veredicto | Entradas |
| --- | --- |
| carried | 4.061 |
| already in | 3.883 |
| does not apply to a translation | 1.234 |

“Carried” descreve o transporte conferido até a unidade final; entradas históricas sobrepostas não significam correções novas distintas. `CAMBIOS.tsv` registra as etapas efetivas, inclusive reversões e montagem de espelhos. `merge_records.py` elimina apenas linhas integralmente idênticas; os registros por escopo permanecem em `records/`. `RECORD_COUNTS.json` discrimina os arquivos que alimentam cada tabela. `SUMMARY_COUNTS.json` reúne os totais finais.

### Unidades traduzidas e palavras

| Escopo | Linhas de TRADUCCION | Palavras CURRENT | Palavras DIPLOMATIC |
| --- | --- | --- | --- |
| Continuação IV4: 21.12.13–21.15.9 | 8 | 9.365 | 9.362 |
| Matérias finais IV4 | 10 | 7.996 | 7.997 |
| Variantes de prosa IV3 DIPLOMATIC | 27 | 0 | 128 |
| Passagens corrigidas IV4 CURRENT | 2 | 857 | 0 |

As 47 linhas correspondem a 18 unidades/camadas completas novas de IV4, 27 variantes de prosa diplomática de IV3 e 2 passagens corrigidas de IV4 retraduzidas. As palavras são contagens operacionais da prosa extraída por cada script, com os trechos matemáticos excluídos. Não se trata de um total lexical único do livro: as duas camadas se sobrepõem, e as linhas de variantes contam somente a variante registrada.

## Norma, notas, atribuição e decisões

A norma revisada prevalece sobre o APPLY_PLAN antigo: **lisse → suave**, com **suavidade**, além de planicidade, pré-esquema, sequência exata e imagem inversa. Cobertura/recobrimento, íntegro/integral e fibra/talo foram tratados conforme o francês de cada ocorrência. O registro conserva a forma impessoal de `on`, a primeira pessoa do plural dos autores, os presentes e os futuros efetivos da fonte, `resp.`, `cf.` e a ênfase autoral. As 10 varreduras finais de formas substituídas deram zero ocorrências residuais; os quatro casos de latim `ipso facto` permanecem explicitamente classificados como exceções.

As decisões **held/low** sobre anéis de valorização e esquemas em grupos não foram impostas: as formas herdadas ficam conservadas, com ocorrências registradas para aplicação futura. O novo termo histórico **nítido**, para `net`, está documentado como reversível e sem testemunho canônico português fornecido.

A revisão de preservação conferiu **90** notas/camadas: 78 completas sem alteração além de espaços, 2 corpos herdados completos com material editorial atribuído e 10 notas autorais com alterações de linguagem ou marcação conferidas. Conservou também **19** comentários herdados e **15** refinamentos relocados, e realizou **84** verificações de créditos. Nenhuma nota herdada ficou ausente ou abreviada. Os nomes humanos, versões, links e escopos permanecem; a tradução portuguesa e as correções por IA não são atribuídas a esses colaboradores humanos. O parágrafo de direitos solicitado aparece literalmente uma vez na abertura de cada leitor.

As decisões relevantes estão em `OPEN_DECISIONS.md` e nos relatórios por escopo. Em particular:

- **21.12.15:** uma frase de ambas as fontes francesas inverte a direção entre generalização e especialização. A tradução conserva a leitura fornecida; a verificação pontual e a formulação refinada estão registradas fora do texto autoral.
- **8.7.4:** o corpo segue a referência francesa 8.4.4; a correção portuguesa herdada 8.4.6(ii) permanece em nota de edição identificada.
- **19.7.1.17 e 21.5.8:** as notas e explicações herdadas permanecem completas, com atribuição explícita, ao lado das leituras francesas completas ou no espaço editorial adequado.
- **900 instruções antigas undo_spelling:** a exigência posterior de seguir o TeX francês final e NOTATION_EGA prevalece, com decisão individual em cada linha. Outras propostas históricas incompatíveis com a fonte final também recebem justificativa individual.
- **Erratum 53:** sua repetição histórica de 21.4.9–21.4.13 permanece; os destinos canônicos do PDF são definidos na primeira ocorrência para evitar destinos duplicados.

## Natureza dos eventos de verificação

| Tipo registrado | Eventos |
| --- | --- |
| carried as background without fault found | 14.230 |
| used and rechecked in this run | 2.552 |
| targeted proof check | 1 |
| refuted, with refined statement IV.21.12.15.proof.specialization | 1 |

Os resultados distinguem tradução, comparação textual, referência preservada e verificação matemática. O evento de prova pontual e a refutação subsequente se referem somente à frase de 21.12.15. **Não se reivindica demonstração independente de qualquer teorema completo nem certificado formal da matemática.**

## Organização e scripts

- `tree/worktree/pt_BR/`: quatro árvores portuguesas nas convenções da edição.
- `tree/repo/editions/`: quatro edições modulares, com créditos e suporte.
- `readers/`: quatro arquivos LaTeX únicos, PDFs e dependências locais.
- `records/`: registros de cada etapa e comparações finais; filas iniciais estão identificadas como históricas e resolvidas.
- `logs/final/`: logs finais saneados, estatísticas, hashes e contagens de caixas; outras subpastas conservam o histórico.
- `pdf_qa/` e `pdf_qa_before_fix/`: imagens e observações da inspeção final e da correção visual localizada.
- `scripts/`: programas de edição, montagem, auditoria, renderização, relatórios e empacotamento.

Os pontos de entrada de montagem são `assemble_readers.py` e `build_readers.py`. A inspeção usa `render_pdf_check.py` (PyMuPDF e Pillow). As verificações finais usam `map_task.py`, `root_translation_audit.py`, `final_standard_audit.py`, `prose_coverage_audit.py`, `reader_body_sync.py`, `audit_prior_entries.py`, `preservation_review.py`, `iv3_reference_review.py` e `final_audit.py`. `record_assembly.py` e `merge_records.py` consolidam os registros; `write_final_reports.py` produz estes relatórios; `package_checkpoint.py` gera o arquivo com manifesto SHA-256. `SCRIPT_INDEX.tsv` inventaria todos os programas e seus propósitos.

Para repetir auditorias contra a fonte, coloque o conteúdo do ZIP fornecido uma única vez em uma pasta `input/` irmã da pasta desta entrega. A compilação dos leitores prescinde dessa fonte. Os programas de mutação histórica documentam passos sucessivos, não um pipeline idempotente para execução indiscriminada; o ponto de partida de compilação é a árvore final entregue. `prepare_local_tex.py` documenta apenas o reparo do ambiente TeX excepcionalmente não configurado desta execução; ele não é necessário num TeX Live normal.

`FINAL_AUDIT.tsv` contém **57 verificações finais aprovadas**. Os caminhos dos registros são relativos; os logs não contêm endereços de email nem caminhos privados. O arquivo final inclui os materiais produzidos e a documentação dos checkpoints, sem incorporar ZIPs anteriores, livros-fonte, extrações integrais francesas, arquivos anexados alheios à entrega ou caches de execução. Os arquivos de crédito e a macro-base são conservados como dependências e registros expressamente necessários. `ARTIFACT_MANIFEST.tsv` identifica por tamanho e SHA-256 cada arquivo empacotado.
