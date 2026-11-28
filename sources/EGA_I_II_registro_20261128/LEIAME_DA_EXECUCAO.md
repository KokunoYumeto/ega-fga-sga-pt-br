# EGA I e II em português brasileiro — entrega concluída

Edição corrente e diplomática, concluída em 28 de novembro de 2026. Tradução e correções produzidas por GPT-6 Astra, OpenAI, ChatGPT Pro mode; o nível de esforço desta execução não foi exposto. A tradução é **AI-translated** e as correções são **AI-produced corrections**. Os créditos humanos e de IA herdados, suas versões, links e escopo permanecem nos registros e nos leitores.

## Resultado e cobertura

EGA I contém a introdução, o capítulo 0 inteiro até **0.7.8.3**, o capítulo I, a bibliografia, os índices herdados revistos, as notas editoriais e as erratas publicadas. EGA II contém as oito seções, bibliografia, índices, sumário e errata. Há uma versão corrente e uma diplomática de cada leitor.

Foram verificados os 867 itens dos quatro manifestos fornecidos: 50 do francês, 801 da árvore portuguesa, 8 do padrão e 8 dos registros anteriores, sem divergências iniciais de tamanho ou SHA-256. O glossário novo de 115 entradas foi consultado segundo sua precedência. O inventário inicial está em `records/SOURCE_MANIFEST_VERIFICATION.tsv`.

O mapa final tem **4.282 linhas**, cobrindo os **40 arquivos franceses pertinentes** — 20 por camada — e registra **zero etiquetas ou seções fornecidas sem correspondência**. Inclui rótulos, alvos definidos por `EGAReaderTarget`, títulos sem rótulo e componentes completos. Os índices de EGA I são distinguidos no mapa porque o pacote francês não contém seu original.

### Texto traduzido nesta execução

- Continuação de capítulo 0, de 0.4.4.3 a 0.7.8.3: **21 arquivos por camada**, 42 ao todo, com **158 unidades numeradas novas**. As contagens de prosa registradas são 12.774 palavras na corrente e 12.773 na diplomática, excluídas fórmulas.
- Lacuna adicional descoberta na diplomática: **12 arquivos** de 0.1–0.2, com 4.350 palavras registradas, adaptados por cotejo direto com a camada impressa.
- Demais passagens recompostas ou traduzidas: 11 registros de front matter, bibliografia e passagens variantes de capítulo I, somando 1.933 palavras.
- `TRADUCCION.tsv`: **65 registros**, com soma de **31.830 palavras**. As duas camadas são contadas separadamente; esse total não é a contagem de palavras únicas do volume.

O capítulo 0 completo contém **59 arquivos e 258 unidades numeradas por camada**, alinhadas em 303 intervalos incluindo títulos. O cotejo final confirmou 322 rótulos explícitos, cinco alvos de leitor, 68 marcadores das páginas originais 11–78, 25 etiquetas de fórmula e nove notas de autor por camada. Contra 5.805 trechos matemáticos franceses, a corrente tem 5.807 e a diplomática 5.805: as únicas diferenças classificadas são cinco traduções de palavras dentro de fórmulas por camada e as três emendas correntes de D005. Não há divergência nova sem disposição.

Os corpos de capítulo I foram cotejados nas dez seções, inclusive as passagens e provas variantes. O corpo de EGA II foi reconferido após as aplicações: **15.068 trechos matemáticos correntes e 15.056 diplomáticos**, correspondentes às respectivas fontes; 198 marcadores de página por camada; 289 etiquetas de fórmula na corrente e 288 na diplomática. A nota de verificação especifica a tradução de palavras dentro de fórmulas e distingue a montagem do leitor das unidades canônicas.

### Índices e notas

Os **348 verbetes dos índices de EGA I** — 94 de notação e 254 terminológicos — foram conservados na mesma ordem. **71 entradas** receberam correções de notação ou remissão, após leitura de 190 loci do corpo francês, incluindo 32 com diferenças de camada. Os 101 destinos distintos dos hyperlinks existem nas duas camadas portuguesas. Não foi necessário um sufixo diferente para a diplomática. Uma notação herdada não localizada no corpo permanece expressamente identificada como tal, sem equivalência inventada; ver D004 e `records/index_I/REVIEW.md`.

As notas e emendas da edição foram preservadas. D005 identifica as correções portuguesas posteriores justificadas que não foram desfeitas apenas para reproduzir uma leitura francesa defeituosa; a diplomática conserva as leituras impressas e as notas pertinentes. A demonstração corrigida herdada de I.5.3.9 permanece em bloco editorial identificado, além da tradução diplomática da demonstração impressa.

## Trabalho anterior reconciliado

Foram tratados **1.432 registros**: 1.118 HAND (1.021 correntes e 97 diplomáticos) e 314 RESPELL. Os veredictos são **18 transportados**, **1.125 já presentes** e **289 não aplicáveis à tradução**, sempre com razão individual. Foram aplicados 35 patches de pontuação relacionados às disposições. As repetições de IDs de entrada receberam um sufixo de ocorrência para manter cada linha rastreável; os 1.432 IDs finais são distintos. Os itens de EGA IV ficaram fora do escopo.

## Padrão, registro e tipografia

Prevaleceu a revisão b do padrão: **suave**, planicidade, pré-esquema, sequência exata, imagem inversa, cobertura para recouvrement, recobrimento para revêtement, talo para a fibra de feixe e íntegro para intègre. A inversão antiga de suave para liso no APPLY_PLAN não foi aplicada.

A primeira passada teve 309 mudanças; a leitura contextual acrescentou 128, e a conferência das cópias dos adendos acrescentou duas ocorrências de íntegro. Duas correções complementares restituíram ádico; 22 ocorrências foram uniformizadas como invertível/invertíveis após leitura dos loci franceses. O registro on/nous foi tratado por 2.117 patches mínimos, contando a passagem principal e as cópias finais dos adendos; as primeiras pessoas autorais foram preservadas. A ênfase local recebeu 956 patches, além do alinhamento dos ambientes e rubricas à fonte francesa. Esses números contam patches, não palavras nem resultados matemáticos.

A varredura final percorreu **200 arquivos TeX** da árvore, dos leitores e dos componentes de montagem, fora de fórmulas, comentários e identificadores. Encontrou **zero formas proibidas remanescentes**. Integral foi mantido no sentido de integralidade e fecho integral; fibra foi mantida para fibras de morfismos. O relatório contextual registra essas distinções.

As duas decisões de baixa confiança foram mantidas sem normalização: **400 ocorrências de anneau de valuation** e **42 de schéma en groupes**. Cada ocorrência entregue, inclusive as repetições nos leitores e nas entradas derivadas, tem arquivo, locus e linha no glossário. `ESTANDAR_APLICADO.tsv` distingue as ocorrências deliberadamente mantidas dos resíduos proibidos, que são zero.

## Leitores e PDF check

| Leitor | Páginas físicas | Erros | Avisos | Overfull total | Maior excesso | Acima de 2 pt | Underfull |
|---|---:|---:|---:|---:|---:|---:|---:|
| EGA I — corrente | 173 | 0 | 1 | 1 | 0.18645 pt | 0 | 7 |
| EGA I — diplomático | 173 | 0 | 1 | 0 | 0.00000 pt | 0 | 7 |
| EGA II — corrente | 162 | 0 | 1 | 0 | 0.00000 pt | 0 | 6 |
| EGA II — diplomático | 162 | 0 | 1 | 0 | 0.00000 pt | 0 | 7 |

Cada leitor foi compilado isoladamente com seu único `.tex`. A revisão visual foi encerrada nas amostras descritas em `PDF_CHECK.md`, com reinspeção dos trechos corrigidos. O único aviso por leitor é uma substituição de tamanho de fonte de até 0,43996 pt. Não há caixas acima de 2 pt; o pequeno excesso de 0,18645 pt em I corrente está discriminado. Nenhuma prova registrada teve excesso acima de 10 pt.

Os **114 controles textuais de créditos, direitos, versões, links e escopo passaram**. O parágrafo de direitos solicitado aparece literalmente nos quatro leitores; os oito pares de módulo/SHA-256 herdados de EGA II constam de ambas as camadas. A verificação final também não encontrou endereços de e-mail ou caminhos locais absolutos nos arquivos textuais selecionados da entrega.

## Registros da entrega

| Registro | Linhas de dados |
|---|---:|
| `CAMBIOS.tsv` | 19.818 |
| `TRADUCCION.tsv` | 65 |
| `HECHO_REVISADO.tsv` | 1.432 |
| `GLOSARIO_REGISTRO.tsv` | 510 |
| `CHECK_EVENTS.tsv` | 7.731 |

| Tipo de mudança | Registros |
|---|---:|
| assembly | 2.833 |
| correction carried | 57 |
| own comparison | 14.465 |
| respelling | 35 |
| standard | 2.428 |

As mudanças de cópias derivadas são registradas por hashes integrais e pelos componentes usados; as decisões editoriais estão nos loci das unidades. Por isso, a quantidade de registros de mudança não deve ser interpretada como quantidade de emendas matemáticas independentes.

| Tipo efetivo de verificação | Eventos |
|---|---:|
| carried as background without fault found | 5.091 |
| computation or formal certificate | 46 |
| refuted, with the refined statement's id | 4 |
| targeted proof check | 5 |
| used and rechecked in this run | 2.585 |

Os eventos são classificados pelo que de fato ocorreu. Tradução, cotejo de fórmulas, inspeção visual e testes estruturais não são apresentados como uma demonstração nova do tratado. Os poucos testes matemáticos direcionados e os contraexemplos têm enunciados e disposições próprios. Nenhuma verificação integral de todas as provas é reivindicada.

## Organização dos arquivos

- `tree/worktree/pt_BR/CURRENT/` e `DIPLOMATIC/`: unidades canônicas de EGA I.
- `tree/repo/editions/EGA_II_current/` e `EGA_II_diplomatic/`: unidades de EGA II e entradas independentes.
- `tree/repo/editions/EGA_I_chapter_I_current/` e `EGA_I_chapter_I_diplomatic/`: entradas monolíticas do capítulo I, sincronizadas com as unidades revistas.
- `readers/`: quatro fontes independentes, PDFs, listas de componentes e logs sanitizados.
- `records/assembly/`: front matter herdado utilizado na montagem e sufixos de índices, bibliografia e errata.
- `records/`: relatórios, disposições, resultados de cotejo, amostras visuais e registros de aplicação.
- `scripts/`: programas de montagem, aplicação, consolidação, verificação e empacotamento.

Os documentos gerais herdados do repositório também mencionam outras obras da coleção. Seus créditos foram conservados; somente EGA I e II integram o corpo desta entrega. Não se incluem as fontes francesas, os glossários de entrada, digitalizações, extrações francesas brutas ou ZIPs de checkpoints anteriores. `PACKAGE_MANIFEST.json` informa tamanho e SHA-256 de cada arquivo empacotado; o ZIP foi validado por CRC.

## Como compilar e verificar

Na raiz desta entrega, com Python 3 e um TeX Live padrão que inclua os pacotes usados (AMS, Babel, Latin Modern, Palatino, mathrsfs, Xy-pic, TikZ-CD, hyperref, geometry, marginnote, multicol e microtype):

```bash
python scripts/assemble_readers.py
python scripts/build_readers.py
python scripts/verify_delivery.py
```

Também é possível copiar somente um `.tex` de `readers/` para outro diretório e executar pdfLaTeX duas ou três vezes. Os leitores já incorporam o preâmbulo, macros, bibliografia e diagramas; não precisam de BibTeX nem dos anexos. As datas internas de geração podem alterar o hash de um PDF recompilado, e versões de fontes podem alterar a paginação.

`sync_tree.py` atualiza as entradas monolíticas depois da montagem. `update_map.py` refaz o mapa contra os anexos; `held_glossary.py` registra as ocorrências mantidas; `merge_records.py` consolida as tabelas; `finalize_standard.py` resume a aplicação do padrão; `finalize_reports.py` escreve estes relatórios; `package_result.py` cria o ZIP e seu manifesto. Os scripts de aplicação de patches documentam a execução e esperam seus estados de entrada: não devem ser reaplicados indiscriminadamente à árvore final. Os cotejos que leem francês esperam os anexos originais no diretório irmão `input/`; esses anexos não são necessários para montar ou compilar os leitores.

Decisões de escopo, variantes, emendas e composição: `OPEN_DECISIONS.md`. Histórico dos checkpoints de 45 minutos: `records/CHECKPOINTS.tsv`. A versão final contém os componentes e registros dos checkpoints, atualizados, sem incorporar os ZIPs anteriores.
