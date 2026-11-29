# EGA em português brasileiro

Esta edição reúne os *Éléments de géométrie algébrique*, de Alexandre
Grothendieck, com a colaboração de Jean Dieudonné, em oito partes, cada uma nas
camadas corrente e diplomática. A corrente acompanha a edição francesa corrigida
e as emendas brasileiras explicitamente documentadas. A diplomática mantém a leitura recebida do impresso, sem correções e sem notas da
edição: o texto, as notas dos autores, as erratas onde os autores as imprimiram e
o aparato (frentes, sumários, índices, bibliografias).

## Leitores

Os números abaixo são páginas dos novos PDFs. As páginas do impresso francês
continuam identificadas nas margens e permanecem a referência das citações.

| Parte | Corrente | Diplomática |
| --- | --- | --- |
| I | 168 | 165 |
| II | 155 | 154 |
| III1 | 118 | 117 |
| III2 | 66 | 66 |
| IV1 | 188 | 187 |
| IV2 | 166 | 164 |
| IV3 | 175 | 173 |
| IV4 | 251 | 248 |


O leitor completo corrente tem **1270 páginas**;
o diplomático, **1257 páginas**.
Ambos seguem a ordem de publicação de I a IV.4, com um sumário geral e
marcadores PDF por parte, capítulo e seção. Conservam-se as frentes próprias,
bibliografias, índices e sumários históricos de cada parte.

O volume **Notas matemáticas**, com **27 páginas**,
contém as 54 notas efetivamente presentes na fonte francesa, 19 notas oriundas
do reexame das execuções de 28 de novembro e dos achados reunidos nesta edição,
e duas notas adicionais sobre as listas
de errata: 75 notas. Cada acréscimo distingue o enunciado dos autores do passo
auxiliar examinado, identifica a origem e explicita seu argumento ou
contraexemplo. A tradução das notas francesas foi cotejada quanto às fórmulas;
esse trabalho de tradução não é designado como nova prova de todos os resultados.

## Organização e critérios

Os fontes estão em `ega/`: arquivos comuns em `comum/`, oito partes com pastas
`corrente/` e `diplomatica/`, cumulativos em `completo/` e notas em `notas/`.
Cada leitor tem um `.tex` único, além dos arquivos comuns necessários à sua
compilação. As unidades permanecem editáveis e ordenadas. `REORGANIZACAO.tsv`
identifica a substituição ou incorporação de cada arquivo de EGA do repositório
recebido, com hashes e método de correspondência.

A terminologia segue a prioridade do padrão, do glossário decidido de 19 de
novembro, dos glossários anteriores e do uso majoritário da edição. As decisões
antes abertas foram encerradas com testemunhos identificados, ou explicitamente
como “derived, not attested” quando as fontes não assentaram uma forma.
Sentidos distintos continuam distintos, incluindo fibra, talo e germe, e
recobrimento e cobertura. Títulos de obras, citações francesas, nomes próprios
e texto dentro de fórmulas foram protegidos na passagem terminológica.

As notas próprias usam a marca **N. da E.** e estão somente na camada corrente;
o inventário (`NOTAS_DA_EDICAO.tsv`) conserva seus textos e lugares. A entrega de
29 de novembro punha notas da edição também na diplomática, inclusive explicações
reproduzidas da corrente; foram retiradas dela (`DIPLOMATICA_SEM_NOTAS.tsv`), e a
diplomática não tem notas da edição. Na corrente, em IV.11.2.9, a nota
antiga que dizia adotar uma leitura divergente foi conservada e seguida de uma
explicação da contradição. O adendo de Raynaud, Lista 3 B53, permanece inteiro
na lista diplomática; sua duplicação editorial no corpo foi retirada após
conferência de identidade com as substituições terminológicas registradas.
A corrente conserva a incorporação e as duas posições têm destinos distintos.

As versões fornecidas das três listas de errata foram cotejadas entrada por
entrada: 221 entradas. Não se realizou novo cotejo de fac-símiles.
O resultado distingue incorporação no corpo, explicação local, prescrição
linguística inaplicável ao português e a instrução que não pode ser seguida
literalmente. A redação das listas permanece nas duas camadas. Cada diferença
de fórmula em relação à fonte francesa tem motivo e localização próprios;
fórmulas citadas somente em notas não são usadas para declarar identidade do
corpo. Âncoras e ligações invisíveis são contadas separadamente.

Nos cumulativos, as remissões entre partes conduzem aos lugares conferidos.
Nos individuais, as remissões a outras partes conservam apenas o texto.
Os números defeituosos identificados na leitura fornecida permanecem visíveis; quando há destino
identificável, a decisão de navegação é registrada. Casos sem alvo unívoco e
citações de obras externas permanecem sem ligação fictícia.

## Como a edição foi feita e créditos

**Obra original.** Alexandre Grothendieck, com a colaboração de Jean Dieudonné, *Éléments de géométrie algébrique*, Publications Mathématiques de l'IHÉS: 4 (1960), 8 (1961), 11 (1961), 17 (1963), 20 (1964), 24 (1965), 28 (1966) e 32 (1967). Originais: [NUMDAM](https://www.numdam.org/). Francês de referência: [ega-fr-2026-11-15](https://github.com/KokunoYumeto/ega-fr/releases/tag/ega-fr-2026-11-15), edição `2026-10-24-r20`, camadas corrente e diplomática.

**Referência inglesa e estrutura TeX herdada.** Tradução humana de [ryankeleti/ega](https://github.com/ryankeleti/ega/tree/3d7afe28c99d1887ccdb85acf2ca1afd93fb1971), utilizada como texto de referência para EGA II e registrada também nas fontes herdadas de EGA I, IV.3 e IV.4. Colaboradores: Mateo Carmona, Tim Holzschuh, Tim Hosgood, Ryan Keleti, Thiago Solovera & Nery, Wayne Yang. Versão de comparação: `3d7afe28c99d1887ccdb85acf2ca1afd93fb1971`; as contribuições específicas constam dos [créditos por seção](https://github.com/ryankeleti/ega/blob/3d7afe28c99d1887ccdb85acf2ca1afd93fb1971/README.md). A tradução inglesa mantém sua autoria humana; não se atribui a esses colaboradores a tradução brasileira. A atribuição não constitui autorização ou endosso.

**FGA, outra obra da coleção.** A obra original, *Fondements de la géométrie algébrique*, é de Alexandre Grothendieck. Sua tradução inglesa humana por [Tim Hosgood](https://github.com/thosgood/fga/tree/9976dd5f8e2ddcb388f0a07f3aa334f120d1019f) é uma referência da edição de FGA. O projeto reconhece correções de Steve Hnizdur e apoio técnico de Jon Sterling. Versão comparada: `9976dd5f8e2ddcb388f0a07f3aa334f120d1019f`, sem identificar a versão histórica exata inicialmente incorporada. A autoria inglesa permanece com seu tradutor; não se lhe atribui a tradução brasileira de FGA ou de EGA. Esta atribuição não constitui autorização nem endosso.

**Tradução e correções produzidas por IA.** A tradução anterior é de OpenAI Codex, GPT-5.6 Sol e GPT-6.1 Sol, esforço Ultra; verificações, correções e montagem por GPT-6 Astra, esforço Ultra. As fontes históricas de EGA I registram também “GPT-6 Sol e GPT-6.1 Sol”, formulação preservada aqui como atribuição herdada. Conferência francesa: Claude Opus 5.5, Anthropic, esforço max, novembro de 2026. O responsável pela publicação não traduziu o texto; não se afirma revisão humana. A tradução é *AI-translated*; as correções são *AI-produced corrections*.

**Conclusão de 28 de novembro de 2026.** Cinco execuções de GPT-6 Astra, OpenAI, modo ChatGPT Pro: `EGA_PTBR_I_II_FINISH`, `EGA_PTBR_III_FINISH`, `EGA_PTBR_IV1_FINISH`, `EGA_PTBR_IV2_FINISH` e `EGA_PTBR_IV3_IV4_FINISH`. Verificação antes da publicação: Claude Opus 5.5, Anthropic, esforço max. Notas matemáticas francesas: OpenAI Codex, GPT-6 Astra, esforço Ultra.

**Unificação desta edição.** GPT-6 Astra, OpenAI, modo ChatGPT Pro, 29 de novembro de 2026: composição comum, revisão editorial, tradução das notas e verificações documentadas. O modo não expõe uma configuração de esforço; nenhuma é atribuída a esta execução. A autoria das obras originais e das contribuições humanas permanece com seus autores.

**Camada diplomática sem notas da edição.** Claude Opus 5.5, Anthropic, esforço max, 29 de novembro de 2026: retirou da camada diplomática as notas da edição (as notas «N. da E.», as explicações reproduzidas da corrente e uma nota de rodapé editorial sem a marca), recompilou os nove leitores diplomáticos com pdfLaTeX, em três passagens, sem erros e sem caixas acima de 2 pontos, examinou páginas e publicou a edição. As notas continuam na camada corrente e no volume de notas matemáticas.

## Direitos

Os direitos sobre as obras originais pertencem a seus autores ou aos representantes ou herdeiros deles. Nossas traduções, correções e composição tipográfica foram produzidas por IA. Não têm autor humano e, em nosso entendimento, não são protegidas por direitos autorais; se ainda assim existir algum direito nosso, ele é dedicado ao domínio público sob CC0 1.0. Todo este trabalho reproduz ou traduz as obras originais, de modo que nada aqui publicado concede licença ou autoriza qualquer reprodução, tradução ou outro uso delas. Estas edições são publicadas para fins educativos e sem fins lucrativos, e não reivindicamos nenhum direito que não temos. Se você detém direitos sobre alguma destas obras e se opõe à sua publicação aqui, abra uma issue no GitHub e nós a retiraremos.

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.pt-br) 
[Issues do projeto](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/issues)

## Verificação e arquivos de auditoria

Os dezenove leitores compilaram em três passagens, sem erros e sem caixas
acima de cerca de 2 pontos. Os nove leitores diplomáticos foram recompilados
depois da retirada das notas (`AUDITORIA_LOGS_DIPLOMATICA.tsv`); as páginas
examinadas em `PDF_CHECK.md` referem-se às compilações da entrega. A verificação incluiu imagens efetivamente examinadas
de todos os leitores, remissões PDF, frentes comuns e controle de páginas
sem conteúdo. As páginas e os limites da amostra são registrados em
`PDF_CHECK.md`. Os inventários e eventos acompanham a edição; eles permitem
distinguir preservação textual, decisão editorial, cotejo mecânico e prova
dirigida, sem atribuir a um procedimento o alcance de outro.
