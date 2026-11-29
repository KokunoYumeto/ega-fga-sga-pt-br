# Proveniência, créditos e versões da edição brasileira de EGA

**Consolidação: GPT-6 Astra, OpenAI, ChatGPT Pro mode, 29 de novembro de 2026. O modo não expõe ajuste de esforço.**

Este documento reúne os créditos, as versões, as ressalvas de atribuição e os endereços dos documentos históricos fornecidos com a edição. Substitui a dispersão desses documentos pelas várias árvores antigas; não modifica a autoria que eles registram. As fontes são identificadas pelos caminhos relativos ao pacote recebido e pelos respectivos SHA-256, no inventário ao fim. `REORGANIZACAO.tsv`, na raiz desta edição, dá o destino dos 511 arquivos do manifesto português: 479 de `repo/` e 32 de `leitores_publicados/`.

## A obra original e a fonte francesa

Os *Éléments de géométrie algébrique* são de Alexandre Grothendieck, com a colaboração de Jean Dieudonné, publicados em *Publications mathématiques de l’IHÉS*, de 1960 a 1967. O README histórico também emprega a forma Alexander Grothendieck; trata-se da mesma atribuição, preservada aqui sem substituir os nomes que figuram nas obras. Os originais são indicados no [NUMDAM](https://www.numdam.org/journals/PMIHES/). Os registros específicos fornecem:

| Parte | Publicação original indicada | Registro |
| --- | --- | --- |
| EGA I | *Publications Mathématiques de l’IHÉS* 4 (1960) | [NUMDAM](https://numdam.org/item/PMIHES_1960__4__5_0/) |
| EGA II | *Publications Mathématiques de l’IHÉS* 8 (1961), p. 5–222 | [NUMDAM](https://numdam.org/item/PMIHES_1961__8__5_0/) |
| EGA IV, terceira parte | *Publications Mathématiques de l’IHÉS* 28 (1966) | [NUMDAM](https://numdam.org/item/PMIHES_1966__28__5_0/) |
| EGA IV, quarta parte | *Publications Mathématiques de l’IHÉS* 32 (1967) | [NUMDAM](https://numdam.org/item/PMIHES_1967__32__5_0/) |

A fonte francesa desta consolidação é a versão **ega-fr-2026-11-15** do projeto [ega-fr](https://github.com/KokunoYumeto/ega-fr), fornecida no pacote `EGA_PTBR_EDICAO_COMPLETA_1_FRANCES`, em `editions/2026-10-24-r20/`. Ela distingue a camada corrigida, `current/`, da diplomática, `diplomatic/`. A conferência francesa histórica é creditada a **Claude Opus 5.5, esforço max, novembro de 2026**. Esses créditos não atribuem a transcrição, a tradução ou as correções aos autores da obra original.

## A tradução inglesa de EGA usada como referência

A referência inglesa e a estrutura TeX herdadas procedem do projeto humano [ryankeleti/ega](https://github.com/ryankeleti/ega). A versão de comparação registrada é **3d7afe28c99d1887ccdb85acf2ca1afd93fb1971**, também abreviada nos registros como **3d7afe2**. O [texto dessa versão](https://github.com/ryankeleti/ega/tree/3d7afe28c99d1887ccdb85acf2ca1afd93fb1971) e os [créditos por seção](https://github.com/ryankeleti/ega/blob/3d7afe28c99d1887ccdb85acf2ca1afd93fb1971/README.md) identificam o trabalho herdado.

Os colaboradores nomeados são **Mateo Carmona, Tim Holzschuh, Tim Hosgood, Ryan Keleti, Thiago Solovera & Nery e Wayne Yang**. A tradução inglesa conserva essa autoria. A tradução brasileira, suas adições, correções e composição produzidas por IA não lhes são atribuídas. A atribuição não constitui autorização nem endosso.

O README geral e `ATTRIBUTION_EGA_II.md` especificam o uso como referência para **EGA II**. Os `SOURCES.md` do capítulo I de EGA I, das partes 3 e 4 de EGA IV e do componente IV.19.4 também registram a comparação com essa tradução e, onde declarado, a origem da estrutura TeX. Esses registros locais são preservados com seu alcance próprio; não se infere deles uma autoria humana da tradução portuguesa nem uma versão histórica de incorporação diferente da versão de comparação expressamente indicada.

Os oito hashes dos módulos de EGA II são créditos de versão herdados, transcritos dos registros de atribuição. Não são apresentados como novas obtenções desses módulos nesta sessão.

| Módulo inglês | SHA-256 da versão utilizada, segundo o registro herdado |
| --- | --- |
| ega2/ega2-1.tex | e0cd7f6f310016864cd704bb30676943e8ee1112da5c1472f258fdce423bcfc5 |
| ega2/ega2-2.tex | cd8a877c40a52f28e34b6bf77d95e72bf7c37c5f2f4b023cba3d6e33c616a53d |
| ega2/ega2-3.tex | fde6787d42eab0d48631614fc2dbb3684ad85e93660a43e57ca3f34617d5ff18 |
| ega2/ega2-4.tex | 70211d5a81218a79a76fe60b44c123f282f55478f15a904bbfc6a53f4b11754d |
| ega2/ega2-5.tex | bd1f105edff73ad2b44ef222e890ce7163fcd20ef751f5ad86b889d40afcbd31 |
| ega2/ega2-6.tex | 0e68ef6d8b559156970a2eeaea6615b88822223863296010e0427c9a3a7467a7 |
| ega2/ega2-7.tex | 4a171c0af108e753a5a419ee462cca0055ff7519823dcfbefff83727e073f19f |
| ega2/ega2-8.tex | 1bf7b87b61a1c376b5e99510798dd06c13ee12b94d7554349c46636f3dd8408e |

## FGA e os créditos históricos compartilhados

Os *Fondements de la géométrie algébrique* são de Alexandre Grothendieck. A tradução humana inglesa de **Tim Hosgood**, no projeto [thosgood/fga](https://github.com/thosgood/fga), foi uma fonte de referência da coleção brasileira. Seu projeto reconhece as correções de **Steve Hnizdur** e o apoio técnico de **Jon Sterling**. A versão **9976dd5f8e2ddcb388f0a07f3aa334f120d1019f**, abreviada como **9976dd5**, identifica o [texto inglês usado na comparação de procedência](https://github.com/thosgood/fga/tree/9976dd5f8e2ddcb388f0a07f3aa334f120d1019f); o registro adverte que ela **não estabelece a versão histórica exata incorporada inicialmente**.

A autoria da tradução inglesa permanece com seu tradutor. A tradução brasileira, as correções e a composição posteriores foram produzidas por IA e não são atribuídas a Tim Hosgood, Steve Hnizdur ou Jon Sterling. A atribuição não constitui autorização nem endosso. O documento de FGA aparecia também ao lado de leitores de EGA IV; seu crédito é preservado por essa razão, sem inserir FGA no corpus de EGA entregue aqui.

O README geral fornecido inclui ainda os seguintes créditos de outras obras da coleção. Eles permanecem como documentação histórica; seus textos não fazem parte desta edição de EGA:

- **SGA 3:** dirigido por **Michel Demazure e Alexander Grothendieck**, *Lecture Notes in Mathematics* 152, Springer, 1970. A tradução começou, em 2026, com os rascunhos da reedição de **Philippe Gille e Patrick Polo** e foi trazida ao texto impresso de 1970 em novembro de 2026. O README declara que nada da reedição permanece. As exposições VIII e IX foram cotejadas frase por frase em **27 de novembro de 2026**, por **GPT-6 Astra, OpenAI, modo ChatGPT Pro**. O aviso de direitos de 1970 foi traduzido e seguido do aviso da edição.
- **SGA 4½:** **Pierre Deligne**, *Cohomologie étale* (1977). A fonte é a edição francesa impressa de 1977, com a edição espanhola como testemunho de tradução. Os registros nomeiam **GPT-5.6 Sol** para a tradução e declaram reprodução dos leitores byte a byte.
- **SGA 5:** dirigido por **Alexander Grothendieck**, com a colaboração de **Ion Bucur, Charles Houzel, Luc Illusie, Jean-Pierre Jouanolou e Jean-Pierre Serre**; editado por **Luc Illusie**. O README registra o volume completo de 322 páginas e as correções da conferência do francês com o impresso que um script pôde situar, em **15 de novembro de 2026**.

## Tradução, correções e montagem por IA

A tradução é **AI-translated**; as correções são **AI-produced corrections**. Não se afirma tradução nem revisão humana do português. O responsável pela publicação não é apresentado como tradutor. A autoria das obras originais e das contribuições humanas herdadas permanece com seus titulares.

O README geral e os registros de atribuição creditam a tradução anterior a **OpenAI Codex, GPT-5.6 Sol e GPT-6.1 Sol, esforço Ultra**, e as verificações, correções e montagem a **GPT-6 Astra, esforço Ultra**. Os registros nomeiam **GPT-5.6 Sol** especificamente para a montagem e revisão de **EGA III, primeira parte**, cujos leitores foram compilados de forma reproduzível e inspecionados página por página.

Há uma diferença textual nos registros locais do capítulo I de EGA I: seus `SOURCES.md` e `RIGHTS_NOTICE.md` nomeiam **GPT-6 Sol e GPT-6.1 Sol** no texto herdado, com **GPT-6 Astra** nas correções, esforço **Ultra**. Conserva-se aqui essa atribuição local exatamente como documentada, ao lado da atribuição geral a GPT-5.6 Sol; não se escolhe silenciosamente uma delas nem se transfere esse esforço histórico à sessão atual.

### As cinco execuções de 28 de novembro de 2026

Todas são creditadas a **GPT-6 Astra, OpenAI, ChatGPT Pro mode**, com o nível de esforço não exposto pelo modo. A verificação antes da publicação é de **Claude Opus 5.5, Anthropic, esforço max**. O arquivo `VERIFICACAO_DA_PUBLICACAO.md` de cada execução documenta a recompilação e a verificação feitas naquela etapa.

| Execução | Trabalho registrado |
| --- | --- |
| EGA I e II | Completou EGA I, capítulo 0, de 0.4.4.3 ao fim, e trechos diplomáticos; confrontou o capítulo I, EGA II e índices herdados com o francês; completou as camadas diplomáticas e montou os leitores. A verificação antes da publicação corrigiu um título francês na bibliografia de EGA I. |
| EGA III | Traduziu a segunda parte; confrontou a primeira parte com o francês corrigido; aplicou o padrão de 19 de novembro e montou os leitores. |
| EGA IV, primeira parte | Traduziu o que faltava, confrontou as unidades já traduzidas com o francês corrigido e montou os leitores das duas camadas. |
| EGA IV, segunda parte | Completou a tradução de 4.5.5 ao fim do §7, com bibliografia, índices e sumário; confrontou a parte herdada; completou a camada diplomática e montou os leitores. |
| EGA IV, partes 3 e 4 | Confrontou a terceira parte e o texto herdado da quarta; traduziu a quarta de 21.12.13 a 21.15.9, a matéria final e a terceira lista de erratas e aditamentos; completou a camada diplomática e montou os leitores. |

Os documentos da etapa ficam no pacote recebido em `EGA_PTBR_EDICAO_COMPLETA_4_FEITO/execucoes_20261128/`, separados por execução. O padrão terminológico aplicado era o de **19 de novembro de 2026**. A fonte francesa utilizada era **ega-fr-2026-11-15**.

### Esta consolidação

**GPT-6 Astra, OpenAI, ChatGPT Pro mode**, em **29 de novembro de 2026**, realiza a unificação terminológica, a reorganização, o projeto comum, o tratamento das notas e erratas, as referências e os leitores cumulativos. O modo não expõe ajuste de esforço. O registro corrente não herda a designação Ultra das execuções anteriores. A tradução das notas matemáticas conserva o crédito da elaboração francesa a **OpenAI Codex, GPT-6 Astra, esforço Ultra**; traduzi-las não equivale a verificar de novo todas as demonstrações. Os eventos efetivamente realizados ficam em `CHECK_EVENTS.tsv`.

## Versões e publicações históricas

Os números de páginas abaixo pertencem aos leitores de **28 de novembro de 2026**, usados como entrada. A paginação da edição recomposta é informada em `LEIAME_EGA.md` e nos registros de compilação atuais.

| Parte | Páginas de cada camada na entrada | Publicação de entrada |
| --- | ---: | --- |
| I | 173 | v2026-11-28-ega1-ega2 |
| II | 162 | v2026-11-28-ega1-ega2 |
| III, primeira parte | 114 | v2026-11-28-ega3-ega4-1 |
| III, segunda parte | 65 | v2026-11-28-ega3-ega4-1 |
| IV, primeira parte | 185 | v2026-11-28-ega3-ega4-1 |
| IV, segunda parte | 164 | v2026-11-28-ega4-completo |
| IV, terceira parte | 175 | v2026-11-28-ega4-completo |
| IV, quarta parte | 252 | v2026-11-28-ega4-completo |

O arquivo `CITATION.cff` fornecido é um registro histórico, em formato **CFF 1.2.0**, do conjunto intitulado *EGA–FGA–SGA em português brasileiro: prévia de trabalho validada*, tipo **dataset**, versão **2026-08-27-preview.1**, data de publicação **2026-08-27**. Seus autores listados são **Grothendieck, Alexandre** e **EGA/FGA/SGA contributors**; a mensagem pede citar as obras originais e a versão da edição brasileira. Esses dados não são apresentados como a data ou o título da consolidação de 29/11.

Outras versões citadas no README são **v2026-09-07-preview.1** (seções isoladas de EGA), **v2026-09-23-preview.2** (EGA III, primeira parte), **v2026-09-23-preview.3** (SGA 4½), **v2026-10-24-fga.1** (FGA completo e partes A/B), **v2026-10-26-ega-iv3** (EGA IV, terceira parte), **v2026-11-15-sga5** e **v2026-11-27-sga3-1970.1**. O README também menciona a edição de FGA de **15 de outubro de 2026**, anterior à de **24 de outubro de 2026**. Os endereços de cada publicação e de cada PDF mencionado constam do inventário de links abaixo.

O parágrafo antigo «Estado» ainda dizia que EGA era parcial, embora a seção «EGA» e o relato de 28/11 no mesmo README declarassem EGA completo. Conserva-se a informação como divergência histórica de documentação; a descrição vigente toma a cobertura completa demonstrada pelos dezesseis leitores fornecidos. Nenhum crédito ou versão é apagado por essa atualização de estado.

## Direitos

Os direitos sobre as obras originais pertencem a seus autores ou aos representantes ou herdeiros deles. Nossas traduções, correções e composição tipográfica foram produzidas por IA. Não têm autor humano e, em nosso entendimento, não são protegidas por direitos autorais; se ainda assim existir algum direito nosso, ele é dedicado ao domínio público sob CC0 1.0. Todo este trabalho reproduz ou traduz as obras originais, de modo que nada aqui publicado concede licença ou autoriza qualquer reprodução, tradução ou outro uso delas. Estas edições são publicadas para fins educativos e sem fins lucrativos, e não reivindicamos nenhum direito que não temos. Se você detém direitos sobre alguma destas obras e se opõe à sua publicação aqui, abra uma issue no GitHub e nós a retiraremos.

A dedicação indicada é [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.pt-br). A via de contato publicada é a [página de issues do repositório](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/issues). Os avisos herdados esclarecem também que os direitos sobre contribuições humanas permanecem com seus titulares, que os avisos de terceiros e autorizações já concedidas continuam aplicáveis, e que o acesso gratuito aos originais no [NUMDAM](https://www.numdam.org/) não autoriza, por si só, tradução, adaptação ou republicação. A antiga presunção de ausência de oposição dos titulares não foi apresentada como autorização obtida.

## Como ler o mapa de reorganização

Cada linha de `REORGANIZACAO.tsv` identifica o arquivo de entrada por seu caminho no pacote e pelo SHA-256 conferido contra `MANIFEST.tsv`. As fontes de conteúdo apontam às unidades que as incorporam. Um leitor antigo aponta ao leitor completo que o substitui. Os preâmbulos e auxiliares de referência apontam a `ega/comum/preambulo.tex` e, quando pertinente, aos leitores que recebem os destinos gerados. Os frontispícios editoriais apontam ao esquema comum; os preliminares dos autores permanecem nas unidades de cada parte. Os documentos de créditos e versões apontam a este documento, e os avisos de direitos também a `ega/comum/direitos.tex`.

O mapa distingue identidade do corpo, desconsiderados comentários e espaços, de correspondência por marcador de incorporação, por rótulo ou por âncora textual. As antigas versões de fragmentos da introdução de EGA I são substituídas pela introdução integral publicada; não se alega que todo fragmento de trabalho seja idêntico à última redação. O arquivo `the.bib` era mantido apenas como referência segundo o README de origem; a bibliografia composta correspondente está na unidade indicada. As notas de fonte de EGA I e os componentes das erratas permanecem no corpo e nos apêndices apontados, com os tratamentos editoriais registrados nos catálogos próprios.

Os caminhos e links históricos são informação de proveniência. Os destinos atuais são os do mapa. Não se copiam e-mails nem caminhos de máquinas locais, e não se entregam cópias inalteradas dos documentos de entrada.

### Referência bibliográfica auxiliar

O arquivo herdado `repo/editions/EGA_I_chapter_I_current/the.bib` era conservado apenas para referência, conforme o README adjacente. Seu cabeçalho declara que foi escrito para essas edições e dedicado ao domínio público sob **CC0 1.0**. Contém **39 chaves**: I-1 a I-22; II-23 a II-26; III-27 a III-29; IV-30, IV-31, IV-32, IV-34, IV-37, IV-41, IV-42, IV-43 e IV-44; e SGA1. As 38 referências de EGA estão nas bibliografias das partes, apontadas no mapa. Não se reproduz uma cópia auxiliar concorrente dessas bibliografias.

A entrada adicional **SGA1** é preservada aqui com seus dados: **A. Grothendieck (editor), *Revêtements étales et groupe fondamental (SGA 1)*, Lecture Notes in Mathematics, volume 224, Springer-Verlag, 1971**. Ela é uma referência do arquivo auxiliar herdado; SGA 1 não é acrescentado ao corpus desta edição. O título francês conserva sua língua.

<!-- INVENTARIO_GERADO -->

## Inventário dos documentos de origem

Foram lidos os **49 documentos Markdown/CFF** do manifesto português, correspondentes a **23 conteúdos distintos por SHA-256**. Arquivos com o mesmo identificador têm bytes idênticos; todos os caminhos permanecem enumerados. Os hashes abaixo foram recalculados e conferidos contra o manifesto.

| Documento | Caminho no pacote recebido | SHA-256 |
| --- | --- | --- |
| DOC-01 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/leitores_publicados/EGA_IV3_current/ATTRIBUTION_EGA_II.md` | `64cc32b2500b724e6862cd32e3992eb9f490712b0c2e6de9e249d1b0d58dada5` |
| DOC-02 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/leitores_publicados/EGA_IV3_current/ATTRIBUTION_FGA.md` | `8082705fa9e36a8974a196edb05994a5cd9ee797e40f25df4fd56ef5e2a97df7` |
| DOC-01 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/leitores_publicados/EGA_IV3_diplomatic/ATTRIBUTION_EGA_II.md` | `64cc32b2500b724e6862cd32e3992eb9f490712b0c2e6de9e249d1b0d58dada5` |
| DOC-02 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/leitores_publicados/EGA_IV3_diplomatic/ATTRIBUTION_FGA.md` | `8082705fa9e36a8974a196edb05994a5cd9ee797e40f25df4fd56ef5e2a97df7` |
| DOC-01 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/leitores_publicados/EGA_IV4_current/ATTRIBUTION_EGA_II.md` | `64cc32b2500b724e6862cd32e3992eb9f490712b0c2e6de9e249d1b0d58dada5` |
| DOC-02 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/leitores_publicados/EGA_IV4_current/ATTRIBUTION_FGA.md` | `8082705fa9e36a8974a196edb05994a5cd9ee797e40f25df4fd56ef5e2a97df7` |
| DOC-01 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/leitores_publicados/EGA_IV4_diplomatic/ATTRIBUTION_EGA_II.md` | `64cc32b2500b724e6862cd32e3992eb9f490712b0c2e6de9e249d1b0d58dada5` |
| DOC-02 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/leitores_publicados/EGA_IV4_diplomatic/ATTRIBUTION_FGA.md` | `8082705fa9e36a8974a196edb05994a5cd9ee797e40f25df4fd56ef5e2a97df7` |
| DOC-01 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/ATTRIBUTION_EGA_II.md` | `64cc32b2500b724e6862cd32e3992eb9f490712b0c2e6de9e249d1b0d58dada5` |
| DOC-02 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/ATTRIBUTION_FGA.md` | `8082705fa9e36a8974a196edb05994a5cd9ee797e40f25df4fd56ef5e2a97df7` |
| DOC-03 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/CITATION.cff` | `c624e4e7aa38ff1d600c4b0bc8cac1356f4829e65fc7d013faf2348e311b2289` |
| DOC-04 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/README.md` | `50856df799d11158c75d9fc3b34b94c148215b0121da8dd0198f3afe1a006364` |
| DOC-05 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/RIGHTS_NOTICE.md` | `44aaee65912814748104403e91b75e1ae94ef7eeb75ebac333e7f143a6f84fe8` |
| DOC-06 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_II_current/README.md` | `fb89048c8215a317062519030981be092fa31e86c6b4367b282981229528112f` |
| DOC-07 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_II_current/RIGHTS_NOTICE.md` | `0b5f8505f058213f06358fc213321341f8a581e1fed10eff5c75e9e87188964e` |
| DOC-08 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_II_current/SOURCES.md` | `90291a70feca8d5133ac09ec1eb7beae2e6ec8b739d147119b2f690b907666d3` |
| DOC-09 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_II_diplomatic/README.md` | `740bdbddbb031f84b90207628a331bf61dd6528faaa50b439f6c20ab5bcb90ea` |
| DOC-07 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_II_diplomatic/RIGHTS_NOTICE.md` | `0b5f8505f058213f06358fc213321341f8a581e1fed10eff5c75e9e87188964e` |
| DOC-08 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_II_diplomatic/SOURCES.md` | `90291a70feca8d5133ac09ec1eb7beae2e6ec8b739d147119b2f690b907666d3` |
| DOC-01 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_IV_3_sections_current/ATTRIBUTION_EGA_II.md` | `64cc32b2500b724e6862cd32e3992eb9f490712b0c2e6de9e249d1b0d58dada5` |
| DOC-02 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_IV_3_sections_current/ATTRIBUTION_FGA.md` | `8082705fa9e36a8974a196edb05994a5cd9ee797e40f25df4fd56ef5e2a97df7` |
| DOC-10 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_IV_3_sections_current/README.md` | `a4ba4e82ebe05bc73cc0edbfe9d49e12877f1578a3063411bf3c8aa9a379f65c` |
| DOC-11 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_IV_3_sections_current/RIGHTS_NOTICE.md` | `ce8d19bcceec18e575d4089a849e37efceacfe495c3c8b13ae7dab894e53cb2b` |
| DOC-12 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_IV_3_sections_current/SOURCES.md` | `bb4ae9ce2fb6d3091b00080da618d435079dd8815e47b8317e1af4975950b59d` |
| DOC-01 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_IV_3_sections_diplomatic/ATTRIBUTION_EGA_II.md` | `64cc32b2500b724e6862cd32e3992eb9f490712b0c2e6de9e249d1b0d58dada5` |
| DOC-02 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_IV_3_sections_diplomatic/ATTRIBUTION_FGA.md` | `8082705fa9e36a8974a196edb05994a5cd9ee797e40f25df4fd56ef5e2a97df7` |
| DOC-13 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_IV_3_sections_diplomatic/README.md` | `1881320a4f6dcc97eb175921531045292e43e957d0150820592e4b42753acf6b` |
| DOC-11 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_IV_3_sections_diplomatic/RIGHTS_NOTICE.md` | `ce8d19bcceec18e575d4089a849e37efceacfe495c3c8b13ae7dab894e53cb2b` |
| DOC-12 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_IV_3_sections_diplomatic/SOURCES.md` | `bb4ae9ce2fb6d3091b00080da618d435079dd8815e47b8317e1af4975950b59d` |
| DOC-01 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_IV_4_sections_current/ATTRIBUTION_EGA_II.md` | `64cc32b2500b724e6862cd32e3992eb9f490712b0c2e6de9e249d1b0d58dada5` |
| DOC-02 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_IV_4_sections_current/ATTRIBUTION_FGA.md` | `8082705fa9e36a8974a196edb05994a5cd9ee797e40f25df4fd56ef5e2a97df7` |
| DOC-14 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_IV_4_sections_current/README.md` | `90e506f7c39081b83e02cd8251d2ad34e160c98fdebc907d9ab4bb729ae8a803` |
| DOC-11 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_IV_4_sections_current/RIGHTS_NOTICE.md` | `ce8d19bcceec18e575d4089a849e37efceacfe495c3c8b13ae7dab894e53cb2b` |
| DOC-15 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_IV_4_sections_current/SOURCES.md` | `b6a7c7c6a14a4839c20af42c153f1cb9174040435e45f1a54f6d097f7fb6b5f9` |
| DOC-01 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_IV_4_sections_diplomatic/ATTRIBUTION_EGA_II.md` | `64cc32b2500b724e6862cd32e3992eb9f490712b0c2e6de9e249d1b0d58dada5` |
| DOC-02 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_IV_4_sections_diplomatic/ATTRIBUTION_FGA.md` | `8082705fa9e36a8974a196edb05994a5cd9ee797e40f25df4fd56ef5e2a97df7` |
| DOC-16 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_IV_4_sections_diplomatic/README.md` | `bb6e404bd4f0bd795f1b777e3114d398dfa9601bcb007f30909983a3d390f44c` |
| DOC-11 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_IV_4_sections_diplomatic/RIGHTS_NOTICE.md` | `ce8d19bcceec18e575d4089a849e37efceacfe495c3c8b13ae7dab894e53cb2b` |
| DOC-15 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_IV_4_sections_diplomatic/SOURCES.md` | `b6a7c7c6a14a4839c20af42c153f1cb9174040435e45f1a54f6d097f7fb6b5f9` |
| DOC-17 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_I_chapter_I_current/README.md` | `e050cb66343da97b0c0f7fde996af3327b0673d0ceb16b2fb5bee1d4374bb967` |
| DOC-18 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_I_chapter_I_current/RIGHTS_NOTICE.md` | `ecce101ac4e95105b60ce976d385e2e9f4ff544e547ad5a9150d54c14b53a5f0` |
| DOC-19 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_I_chapter_I_current/SOURCES.md` | `7c27d7cf4628fb159d60c97a0aecbbec8af3293ef1de66d5c83d218dba7e1fba` |
| DOC-20 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_I_chapter_I_diplomatic/README.md` | `c38737a879a35feb91080a16c0a57f22f3e857ecf1f710a698612f23cba13947` |
| DOC-18 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_I_chapter_I_diplomatic/RIGHTS_NOTICE.md` | `ecce101ac4e95105b60ce976d385e2e9f4ff544e547ad5a9150d54c14b53a5f0` |
| DOC-19 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/editions/EGA_I_chapter_I_diplomatic/SOURCES.md` | `7c27d7cf4628fb159d60c97a0aecbbec8af3293ef1de66d5c83d218dba7e1fba` |
| DOC-21 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/source_components/EGA_IV4_section_19_4/README.md` | `458f5dbff5b3c3f34c0ab5e71f6c37aa736c7a8a427b5c456f5e1a26b70bdc42` |
| DOC-07 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/source_components/EGA_IV4_section_19_4/RIGHTS_NOTICE.md` | `0b5f8505f058213f06358fc213321341f8a581e1fed10eff5c75e9e87188964e` |
| DOC-22 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/source_components/EGA_IV4_section_19_4/SOURCES.md` | `392263f6ef0ee7f26358075e5a3d843a4b9f139650e7db9742b9e1d618a7b9c1` |
| DOC-23 | `EGA_PTBR_EDICAO_COMPLETA_2_PORTUGUES/repo/sources/EGA_I/LEIAME_DA_ARVORE.md` | `3c3555e0e97627b3e77a11e779d354e59f311ec4aabba341d0c9742df3a5b019` |

## Endereços externos herdados

Cada endereço abaixo foi preservado dos documentos de origem. Esta lista registra a proveniência e não afirma uma nova verificação da disponibilidade de cada sítio. Os documentos que o citam são identificados pelo inventário anterior. Ela inclui publicações de outros corpora que o README geral documentava.

| Identificador | Endereço | Documentos |
| --- | --- | --- |
| URL-001 | [https://creativecommons.org/publicdomain/zero/1.0/deed.pt-br](https://creativecommons.org/publicdomain/zero/1.0/deed.pt-br) | DOC-04; DOC-05; DOC-07; DOC-18 |
| URL-002 | [https://github.com/KokunoYumeto/ega-en](https://github.com/KokunoYumeto/ega-en) | DOC-04 |
| URL-003 | [https://github.com/KokunoYumeto/ega-fga-es](https://github.com/KokunoYumeto/ega-fga-es) | DOC-04 |
| URL-004 | [https://github.com/KokunoYumeto/ega-fga-sga](https://github.com/KokunoYumeto/ega-fga-sga) | DOC-04 |
| URL-005 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br](https://github.com/KokunoYumeto/ega-fga-sga-pt-br) | DOC-03 |
| URL-006 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/issues](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/issues) | DOC-05; DOC-07; DOC-18 |
| URL-007 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases) | DOC-04 |
| URL-008 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-09-23-preview.3/01_SGA4half_PTBR_Atual.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-09-23-preview.3/01_SGA4half_PTBR_Atual.pdf) | DOC-04 |
| URL-009 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-10-24-fga.1/001_FGA_PTBR_CURRENT.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-10-24-fga.1/001_FGA_PTBR_CURRENT.pdf) | DOC-04 |
| URL-010 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-10-24-fga.1/004_FGA_PTBR_A_CURRENT.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-10-24-fga.1/004_FGA_PTBR_A_CURRENT.pdf) | DOC-04 |
| URL-011 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-10-24-fga.1/007_FGA_PTBR_B_CURRENT.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-10-24-fga.1/007_FGA_PTBR_B_CURRENT.pdf) | DOC-04 |
| URL-012 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-10-24-fga.1/010_FGA_PTBR_PRINTED.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-10-24-fga.1/010_FGA_PTBR_PRINTED.pdf) | DOC-04 |
| URL-013 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-10-24-fga.1/013_FGA_PTBR_A_PRINTED.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-10-24-fga.1/013_FGA_PTBR_A_PRINTED.pdf) | DOC-04 |
| URL-014 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-10-24-fga.1/016_FGA_PTBR_B_PRINTED.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-10-24-fga.1/016_FGA_PTBR_B_PRINTED.pdf) | DOC-04 |
| URL-015 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-15-sga5/SGA5_PTBR_ATUAL.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-15-sga5/SGA5_PTBR_ATUAL.pdf) | DOC-04 |
| URL-016 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-27-sga3-1970.1/SGA3_TOMO_II_VIII_IX_PTBR_1970.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-27-sga3-1970.1/SGA3_TOMO_II_VIII_IX_PTBR_1970.pdf) | DOC-04 |
| URL-017 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-27-sga3-1970.1/SGA3_TOMO_II_VIII_IX_PTBR_1970_LaTeX.zip](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-27-sga3-1970.1/SGA3_TOMO_II_VIII_IX_PTBR_1970_LaTeX.zip) | DOC-04 |
| URL-018 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega1-ega2/EGA_II_PTBR_CURRENT.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega1-ega2/EGA_II_PTBR_CURRENT.pdf) | DOC-04 |
| URL-019 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega1-ega2/EGA_II_PTBR_DIPLOMATIC.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega1-ega2/EGA_II_PTBR_DIPLOMATIC.pdf) | DOC-04 |
| URL-020 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega1-ega2/EGA_I_PTBR_CURRENT.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega1-ega2/EGA_I_PTBR_CURRENT.pdf) | DOC-04 |
| URL-021 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega1-ega2/EGA_I_PTBR_DIPLOMATIC.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega1-ega2/EGA_I_PTBR_DIPLOMATIC.pdf) | DOC-04 |
| URL-022 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega3-ega4-1/EGA_III1_PTBR_CURRENT.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega3-ega4-1/EGA_III1_PTBR_CURRENT.pdf) | DOC-04 |
| URL-023 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega3-ega4-1/EGA_III1_PTBR_DIPLOMATIC.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega3-ega4-1/EGA_III1_PTBR_DIPLOMATIC.pdf) | DOC-04 |
| URL-024 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega3-ega4-1/EGA_III2_PTBR_CURRENT.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega3-ega4-1/EGA_III2_PTBR_CURRENT.pdf) | DOC-04 |
| URL-025 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega3-ega4-1/EGA_III2_PTBR_DIPLOMATIC.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega3-ega4-1/EGA_III2_PTBR_DIPLOMATIC.pdf) | DOC-04 |
| URL-026 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega3-ega4-1/EGA_IV1_PTBR_current.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega3-ega4-1/EGA_IV1_PTBR_current.pdf) | DOC-04 |
| URL-027 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega3-ega4-1/EGA_IV1_PTBR_diplomatic.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega3-ega4-1/EGA_IV1_PTBR_diplomatic.pdf) | DOC-04 |
| URL-028 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega4-completo/EGA_IV2_PTBR_CURRENT.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega4-completo/EGA_IV2_PTBR_CURRENT.pdf) | DOC-04 |
| URL-029 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega4-completo/EGA_IV2_PTBR_DIPLOMATIC.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega4-completo/EGA_IV2_PTBR_DIPLOMATIC.pdf) | DOC-04 |
| URL-030 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega4-completo/EGA_IV3_PTBR_CURRENT.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega4-completo/EGA_IV3_PTBR_CURRENT.pdf) | DOC-04 |
| URL-031 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega4-completo/EGA_IV3_PTBR_DIPLOMATIC.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega4-completo/EGA_IV3_PTBR_DIPLOMATIC.pdf) | DOC-04 |
| URL-032 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega4-completo/EGA_IV4_PTBR_CURRENT.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega4-completo/EGA_IV4_PTBR_CURRENT.pdf) | DOC-04 |
| URL-033 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega4-completo/EGA_IV4_PTBR_DIPLOMATIC.pdf](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-28-ega4-completo/EGA_IV4_PTBR_DIPLOMATIC.pdf) | DOC-04 |
| URL-034 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/tag/v2026-09-07-preview.1](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/tag/v2026-09-07-preview.1) | DOC-04 |
| URL-035 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/tag/v2026-09-23-preview.2](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/tag/v2026-09-23-preview.2) | DOC-04 |
| URL-036 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/tag/v2026-09-23-preview.3](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/tag/v2026-09-23-preview.3) | DOC-04 |
| URL-037 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/tag/v2026-10-26-ega-iv3](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/tag/v2026-10-26-ega-iv3) | DOC-04 |
| URL-038 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/tag/v2026-11-28-ega1-ega2](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/tag/v2026-11-28-ega1-ega2) | DOC-04 |
| URL-039 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/tag/v2026-11-28-ega3-ega4-1](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/tag/v2026-11-28-ega3-ega4-1) | DOC-04 |
| URL-040 | [https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/tag/v2026-11-28-ega4-completo](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/tag/v2026-11-28-ega4-completo) | DOC-04 |
| URL-041 | [https://github.com/KokunoYumeto/ega-fga-sga-vi](https://github.com/KokunoYumeto/ega-fga-sga-vi) | DOC-04 |
| URL-042 | [https://github.com/KokunoYumeto/ega-fr](https://github.com/KokunoYumeto/ega-fr) | DOC-04 |
| URL-043 | [https://github.com/KokunoYumeto/ega-ko](https://github.com/KokunoYumeto/ega-ko) | DOC-04 |
| URL-044 | [https://github.com/KokunoYumeto/ega-zh-hans-cn](https://github.com/KokunoYumeto/ega-zh-hans-cn) | DOC-04 |
| URL-045 | [https://github.com/KokunoYumeto/fga-en](https://github.com/KokunoYumeto/fga-en) | DOC-04 |
| URL-046 | [https://github.com/KokunoYumeto/fga-fr](https://github.com/KokunoYumeto/fga-fr) | DOC-04 |
| URL-047 | [https://github.com/KokunoYumeto/fga-ko](https://github.com/KokunoYumeto/fga-ko) | DOC-04 |
| URL-048 | [https://github.com/KokunoYumeto/fga-zh-hans-cn](https://github.com/KokunoYumeto/fga-zh-hans-cn) | DOC-04 |
| URL-049 | [https://github.com/KokunoYumeto/sga-en](https://github.com/KokunoYumeto/sga-en) | DOC-04 |
| URL-050 | [https://github.com/KokunoYumeto/sga-es](https://github.com/KokunoYumeto/sga-es) | DOC-04 |
| URL-051 | [https://github.com/ryankeleti/ega](https://github.com/ryankeleti/ega) | DOC-03 |
| URL-052 | [https://github.com/ryankeleti/ega/blob/3d7afe28c99d1887ccdb85acf2ca1afd93fb1971/README.md](https://github.com/ryankeleti/ega/blob/3d7afe28c99d1887ccdb85acf2ca1afd93fb1971/README.md) | DOC-01; DOC-08; DOC-12; DOC-15; DOC-19; DOC-22 |
| URL-053 | [https://github.com/ryankeleti/ega/tree/3d7afe28c99d1887ccdb85acf2ca1afd93fb1971](https://github.com/ryankeleti/ega/tree/3d7afe28c99d1887ccdb85acf2ca1afd93fb1971) | DOC-01; DOC-03; DOC-04; DOC-08; DOC-12; DOC-15; DOC-19; DOC-22 |
| URL-054 | [https://github.com/thosgood/fga](https://github.com/thosgood/fga) | DOC-03 |
| URL-055 | [https://github.com/thosgood/fga/tree/9976dd5f8e2ddcb388f0a07f3aa334f120d1019f](https://github.com/thosgood/fga/tree/9976dd5f8e2ddcb388f0a07f3aa334f120d1019f) | DOC-02; DOC-03; DOC-04 |
| URL-056 | [https://numdam.org/item/PMIHES_1960__4__5_0/](https://numdam.org/item/PMIHES_1960__4__5_0/) | DOC-19 |
| URL-057 | [https://numdam.org/item/PMIHES_1961__8__5_0/](https://numdam.org/item/PMIHES_1961__8__5_0/) | DOC-01; DOC-08 |
| URL-058 | [https://numdam.org/item/PMIHES_1966__28__5_0/](https://numdam.org/item/PMIHES_1966__28__5_0/) | DOC-12 |
| URL-059 | [https://numdam.org/item/PMIHES_1967__32__5_0/](https://numdam.org/item/PMIHES_1967__32__5_0/) | DOC-15; DOC-22 |
| URL-060 | [https://www.numdam.org/](https://www.numdam.org/) | DOC-05; DOC-07; DOC-18 |
| URL-061 | [https://www.numdam.org/journals/PMIHES/](https://www.numdam.org/journals/PMIHES/) | DOC-04 |

## Links relativos herdados e substituição

São links de arquivos e pastas do repositório histórico. Mantém-se o endereço escrito no documento de origem; quando o alvo pertence à entrada de EGA, indica-se o destino desta edição. Links de FGA, SGA ou registros não incluídos neste manifesto permanecem identificados como históricos, sem inventar arquivos na árvore atual.

| Identificador | Link no documento | Documentos | Destino atual ou âmbito histórico |
| --- | --- | --- | --- |
| REL-001 | `ATTRIBUTION_EGA_II.md` | DOC-04 | ega/comum/PROVENIENCIA.md |
| REL-002 | `ATTRIBUTION_FGA.md` | DOC-04 | ega/comum/PROVENIENCIA.md |
| REL-003 | `EGA_II_pt_BR_current.tex` | DOC-06 | ega/II/corrente/EGA_II_PTBR_CURRENT.tex |
| REL-004 | `EGA_II_pt_BR_diplomatic.tex` | DOC-09 | ega/II/diplomatica/EGA_II_PTBR_DIPLOMATIC.tex |
| REL-005 | `EGA_I_PT_BR.tex` | DOC-17 | ega/I/corrente/EGA_I_PTBR_CURRENT.tex |
| REL-006 | `RIGHTS_NOTICE.md` | DOC-04 | ega/comum/PROVENIENCIA.md; ega/comum/direitos.tex |
| REL-007 | `RIGHTS_NOTICE.md` | DOC-06 | ega/comum/PROVENIENCIA.md; ega/comum/direitos.tex |
| REL-008 | `RIGHTS_NOTICE.md` | DOC-09 | ega/comum/PROVENIENCIA.md; ega/comum/direitos.tex |
| REL-009 | `RIGHTS_NOTICE.md` | DOC-17 | ega/comum/PROVENIENCIA.md; ega/comum/direitos.tex |
| REL-010 | `RIGHTS_NOTICE.md` | DOC-21 | ega/comum/PROVENIENCIA.md; ega/comum/direitos.tex |
| REL-011 | `SOURCES.md` | DOC-06 | ega/comum/PROVENIENCIA.md |
| REL-012 | `SOURCES.md` | DOC-09 | ega/comum/PROVENIENCIA.md |
| REL-013 | `SOURCES.md` | DOC-17 | ega/comum/PROVENIENCIA.md |
| REL-014 | `SOURCES.md` | DOC-21 | ega/comum/PROVENIENCIA.md |
| REL-015 | `editions/EGA_II_current/README.md` | DOC-04 | ega/comum/PROVENIENCIA.md |
| REL-016 | `editions/EGA_II_diplomatic/README.md` | DOC-04 | ega/comum/PROVENIENCIA.md |
| REL-017 | `editions/EGA_IV1_current/` | DOC-04 | ega/IV1/ |
| REL-018 | `editions/EGA_IV1_diplomatic/` | DOC-04 | ega/IV1/ |
| REL-019 | `editions/EGA_IV2_current/` | DOC-04 | ega/IV2/ |
| REL-020 | `editions/EGA_IV2_diplomatic/` | DOC-04 | ega/IV2/ |
| REL-021 | `editions/EGA_IV_3_sections_current/README.md` | DOC-04 | ega/comum/PROVENIENCIA.md |
| REL-022 | `editions/EGA_IV_3_sections_diplomatic/README.md` | DOC-04 | ega/comum/PROVENIENCIA.md |
| REL-023 | `editions/EGA_IV_4_sections_current/` | DOC-04 | ega/IV4/ |
| REL-024 | `editions/EGA_IV_4_sections_diplomatic/` | DOC-04 | ega/IV4/ |
| REL-025 | `editions/EGA_I_chapter_I_current/README.md` | DOC-04 | ega/comum/PROVENIENCIA.md |
| REL-026 | `editions/EGA_I_chapter_I_diplomatic/README.md` | DOC-04 | ega/comum/PROVENIENCIA.md |
| REL-027 | `editions/EGA_I_current/` | DOC-04 | ega/I/ |
| REL-028 | `editions/EGA_I_diplomatic/` | DOC-04 | ega/I/ |
| REL-029 | `editions/FGA_PTBR_A_CURRENT/` | DOC-04 | link histórico do repositório; corpus ou registros fora dos arquivos EGA incluídos neste manifesto |
| REL-030 | `editions/FGA_PTBR_A_PRINTED/` | DOC-04 | link histórico do repositório; corpus ou registros fora dos arquivos EGA incluídos neste manifesto |
| REL-031 | `editions/FGA_PTBR_B_CURRENT/` | DOC-04 | link histórico do repositório; corpus ou registros fora dos arquivos EGA incluídos neste manifesto |
| REL-032 | `editions/FGA_PTBR_B_PRINTED/` | DOC-04 | link histórico do repositório; corpus ou registros fora dos arquivos EGA incluídos neste manifesto |
| REL-033 | `editions/FGA_PTBR_CURRENT/` | DOC-04 | link histórico do repositório; corpus ou registros fora dos arquivos EGA incluídos neste manifesto |
| REL-034 | `editions/FGA_PTBR_PRINTED/` | DOC-04 | link histórico do repositório; corpus ou registros fora dos arquivos EGA incluídos neste manifesto |
| REL-035 | `editions/FGA_current/README.md` | DOC-04 | link histórico do repositório; corpus ou registros fora dos arquivos EGA incluídos neste manifesto |
| REL-036 | `editions/FGA_diplomatic/README.md` | DOC-04 | link histórico do repositório; corpus ou registros fora dos arquivos EGA incluídos neste manifesto |
| REL-037 | `section_19_4.tex` | DOC-21 | ega/IV4/corrente/unidade_005.tex |
| REL-038 | `source_components/EGA_IV4_section_19_4/README.md` | DOC-04 | ega/comum/PROVENIENCIA.md |
| REL-039 | `sources/EGA_I/` | DOC-04 | ega/I/ |
| REL-040 | `sources/EGA_III_1/` | DOC-04 | ega/III1/ |
| REL-041 | `sources/EGA_III_2/` | DOC-04 | ega/III2/ |
| REL-042 | `sources/EGA_III_registro_20261128/` | DOC-04 | link histórico do repositório; corpus ou registros fora dos arquivos EGA incluídos neste manifesto |
| REL-043 | `sources/EGA_IV_1_registro_20261128/` | DOC-04 | link histórico do repositório; corpus ou registros fora dos arquivos EGA incluídos neste manifesto |
| REL-044 | `sources/EGA_IV_2_registro_20261128/` | DOC-04 | link histórico do repositório; corpus ou registros fora dos arquivos EGA incluídos neste manifesto |
| REL-045 | `sources/EGA_IV_3_4_registro_20261128/` | DOC-04 | link histórico do repositório; corpus ou registros fora dos arquivos EGA incluídos neste manifesto |
| REL-046 | `sources/EGA_I_II_registro_20261128/` | DOC-04 | link histórico do repositório; corpus ou registros fora dos arquivos EGA incluídos neste manifesto |
| REL-047 | `sources/SGA_3_Tome_II` | DOC-04 | link histórico do repositório; corpus ou registros fora dos arquivos EGA incluídos neste manifesto |
| REL-048 | `sources/SGA_3_Tome_II/cotejo_1970_20261127` | DOC-04 | link histórico do repositório; corpus ou registros fora dos arquivos EGA incluídos neste manifesto |
| REL-049 | `sources/SGA_5` | DOC-04 | link histórico do repositório; corpus ou registros fora dos arquivos EGA incluídos neste manifesto |
