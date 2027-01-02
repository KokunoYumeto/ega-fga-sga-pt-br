# EGA, FGA e SGA em português brasileiro: traduções de obras de Grothendieck

Traduções para o português brasileiro de obras de Alexander Grothendieck e de seus colaboradores: os *Fondements de
la géométrie algébrique* (FGA), completos; os *Éléments de géométrie algébrique* (EGA, redigidos com a
colaboração de Jean Dieudonné), completos, de EGA I a EGA IV; e partes do *Séminaire de géométrie algébrique du Bois
Marie* (SGA): SGA 4½ (*Cohomologie étale*, de Pierre Deligne) completo, as exposições VIII e IX de SGA 3 e SGA 5
completo.

## Como foi feito

A tradução, as correções e a composição são produzidas por IA. A tradução foi feita por modelos de OpenAI Codex
(GPT-5.6 Sol e GPT-6.1 Sol, esforço Ultra); GPT-6 Astra (esforço Ultra) fez verificações, correções e a montagem. Os
registros nomeiam GPT-5.6 Sol para a tradução de SGA 4½ e para a montagem e revisão das edições de EGA III, primeira
parte. As exposições VIII e IX de SGA 3 foram cotejadas frase por frase com a impressão de 1970 por GPT-6 Astra
(OpenAI, modo ChatGPT Pro) em novembro de 2026.

Em 28 de novembro de 2026, GPT-6 Astra (OpenAI, modo ChatGPT Pro) traduziu a segunda parte de EGA III e o que faltava da primeira parte de EGA IV a partir do francês corrigido (ega-fr-2026-11-15), confrontou com ele a primeira parte de EGA III e as unidades já traduzidas de EGA IV, aplicou o padrão de terminologia de 19 de novembro e montou os leitores; Claude Opus 5.5 (Anthropic, esforço max) os recompilou e verificou antes da publicação (VERIFICACAO_DA_PUBLICACAO.md nos registros). No mesmo dia, GPT-6 Astra (OpenAI, modo ChatGPT Pro) traduziu o que faltava da segunda parte de EGA IV (de 4.5.5 ao fim do §7, com a bibliografia, os índices e o sumário) e da quarta parte (de 21.12.13 a 21.15.9, com a matéria final e a terceira lista de erratas e aditamentos), confrontou com o francês corrigido a terceira parte e o que já estava traduzido da segunda e da quarta, fez as edições diplomáticas que faltavam e montou os leitores; Claude Opus 5.5 (Anthropic, esforço max) os recompilou e verificou antes da publicação (VERIFICACAO_DA_PUBLICACAO.md nos registros). Com isso, EGA IV está completo. Ainda no mesmo dia, GPT-6 Astra (OpenAI, modo ChatGPT Pro) traduziu o que faltava de EGA I (o capítulo 0 de 0.4.4.3 ao fim, e trechos da camada diplomática) a partir do francês corrigido, confrontou com ele o capítulo I, EGA II e os índices herdados, fez as edições diplomáticas que faltavam e montou os leitores de EGA I e EGA II; Claude Opus 5.5 (Anthropic, esforço max) os recompilou e verificou antes da publicação e corrigiu um título francês na bibliografia de EGA I (VERIFICACAO_DA_PUBLICACAO.md nos registros). Com isso, EGA está completo, de EGA I a EGA IV.

Em 29 de novembro de 2026, GPT-6 Astra (OpenAI, modo ChatGPT Pro) reuniu EGA numa só edição: composição, terminologia e forma de nota comuns a todas as partes, as notas matemáticas da edição francesa traduzidas e completadas, as três listas de erratas cotejadas, os leitores cumulativos e as fontes em `ega/`. Claude Opus 5.5 (Anthropic, esforço max) retirou da camada diplomática as notas da edição, que são escritas por IA, recompilou os nove leitores diplomáticos, verificou a edição e a publicou.

Em 22 e 23 de dezembro de 2026, Claude Opus 5.6 (Anthropic, esforço max) comparou a tradução inteira de SGA 4½ com o francês verificado, parágrafo por parágrafo, mudou-a em 476 lugares, traduziu as passagens que faltavam, tomou as fórmulas do francês verificado e compôs de novo os três livros, com glossário e aparato ([lista das mudanças](sources/SGA_4half/MUDANCAS_DA_TRADUCAO_20261223.tsv)).

Textos de referência: para EGA II, a tradução inglesa humana do projeto ryankeleti/ega; para FGA, a tradução inglesa
de Tim Hosgood; para SGA 3, a impressão de 1970 (a tradução foi feita inicialmente a partir dos rascunhos da reedição
de Philippe Gille e Patrick Polo); para SGA 4½, a edição francesa impressa de 1977 e o
francês verificado de [sga-fr](https://github.com/KokunoYumeto/sga-fr), com a edição espanhola como testemunho de
tradução (veja «Fontes e créditos»).

Várias obras têm duas edições separadas: a edição corrigida (ou atual), com as correções registradas, e a edição
diplomática, que segue o texto impresso; em EGA, a edição diplomática não traz notas da edição. Os leitores de EGA III, primeira parte, foram compilados de forma reproduzível e
inspecionados página por página.

## Estado

A coleção é parcial: FGA, EGA, SGA 4½ e SGA 5 estão completos; SGA 3, em parte (veja «Conteúdo»). Pode
haver erros.

## Outras edições de EGA, FGA e SGA

EGA:

- Francês: [ega-fr](https://github.com/KokunoYumeto/ega-fr): transcrição completa do texto impresso, em edição
  diplomática e edição corrigida.
- Inglês: [ega-en](https://github.com/KokunoYumeto/ega-en): tradução completa (introdução, capítulos 0–IV).
- Espanhol: [ega-fga-es](https://github.com/KokunoYumeto/ega-fga-es): tradução completa (introdução, capítulos 0–IV).
- Vietnamita: [ega-fga-sga-vi](https://github.com/KokunoYumeto/ega-fga-sga-vi): EGA II, EGA III, primeira parte, e o
  capítulo I de EGA I; outras partes só em seções isoladas.
- Coreano: [ega-ko](https://github.com/KokunoYumeto/ega-ko): EGA I–III; da parte 1 de EGA IV, o capítulo 0,
  §§14–23, e o capítulo IV, §1.
- Chinês simplificado: [ega-zh-hans-cn](https://github.com/KokunoYumeto/ega-zh-hans-cn): EGA I–III; da parte 1 de
  EGA IV, o capítulo 0, §§14–23, e o capítulo IV, §1.

FGA: [fga-fr](https://github.com/KokunoYumeto/fga-fr) (francês, transcrição completa),
[fga-en](https://github.com/KokunoYumeto/fga-en) (inglês), [ega-fga-es](https://github.com/KokunoYumeto/ega-fga-es)
(espanhol), [ega-fga-sga-vi](https://github.com/KokunoYumeto/ega-fga-sga-vi) (vietnamita),
[fga-ko](https://github.com/KokunoYumeto/fga-ko) (coreano) e
[fga-zh-hans-cn](https://github.com/KokunoYumeto/fga-zh-hans-cn) (chinês simplificado): todas completas.

SGA:

- Francês: [sga-fr](https://github.com/KokunoYumeto/sga-fr): SGA 4, SGA 4½, SGA 5, SGA 6 e SGA 7; para SGA 1, 2 e 3, veja ali
  onde se encontra o texto francês.
- Inglês: [sga-en](https://github.com/KokunoYumeto/sga-en): completa (SGA 1–7 e SGA 4½); de SGA 6, só a última parte
  foi conferida integralmente com o texto francês.
- Espanhol: [sga-es](https://github.com/KokunoYumeto/sga-es): completa (SGA 1–7 e SGA 4½, treze livros).
- Vietnamita: [ega-fga-sga-vi](https://github.com/KokunoYumeto/ega-fga-sga-vi): ainda sem volumes de SGA.

Todas as edições de EGA, FGA e SGA deste projeto estão listadas em
[ega-fga-sga](https://github.com/KokunoYumeto/ega-fga-sga).

## Conteúdo

### FGA

Revisão de 2 de dezembro de 2026, comparada página a página com o francês corrigido e com os escaneamentos, com um apêndice das 348 correções do impresso: [edição corrigida, PDF](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-12-02-fga/FGA_PTBR_CORRIGIDA_2026-12-02.pdf) (169 páginas) · [edição conforme o impresso, PDF](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-12-02-fga/FGA_PTBR_CONFORME_IMPRESSO_2026-12-02.pdf) (147 páginas) · [fontes LaTeX](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-12-02-fga/FGA_PTBR_fontes_2026-12-02.zip) · [registros](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-12-02-fga/FGA_PTBR_VI_records_2026-12-02.zip) ([notas](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/tag/v2026-12-02-fga)).

Edição anterior, de 24 de outubro de 2026; cada leitor tem o LaTeX direto e o pacote completo de fontes editáveis.

| Volume | Edição corrigida | Edição diplomática |
|---|---|---|
| Volume integral: oito exposições, erratas e comentários de 1962 | [PDF](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-10-24-fga.1/001_FGA_PTBR_CURRENT.pdf) · [fontes](editions/FGA_PTBR_CURRENT/) | [PDF](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-10-24-fga.1/010_FGA_PTBR_PRINTED.pdf) · [fontes](editions/FGA_PTBR_PRINTED/) |
| Parte A: exposições 149, 182, 190 e 195 | [PDF](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-10-24-fga.1/004_FGA_PTBR_A_CURRENT.pdf) · [fontes](editions/FGA_PTBR_A_CURRENT/) | [PDF](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-10-24-fga.1/013_FGA_PTBR_A_PRINTED.pdf) · [fontes](editions/FGA_PTBR_A_PRINTED/) |
| Parte B: exposições 212, 221, 232 e 236 e comentários de 1962 | [PDF](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-10-24-fga.1/007_FGA_PTBR_B_CURRENT.pdf) · [fontes](editions/FGA_PTBR_B_CURRENT/) | [PDF](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-10-24-fga.1/016_FGA_PTBR_B_PRINTED.pdf) · [fontes](editions/FGA_PTBR_B_PRINTED/) |

A edição anterior, de 15 de outubro de 2026, está em [editions/FGA_current](editions/FGA_current/README.md) e
[editions/FGA_diplomatic](editions/FGA_diplomatic/README.md).

### EGA

Os *Éléments de géométrie algébrique* completos, de EGA I a EGA IV, quarta parte, numa só edição (29 de novembro de
2026): oito partes, cada uma em duas camadas, com composição, terminologia e forma de nota comuns, e um leitor
cumulativo de cada camada.

- **Edição diplomática**, o texto como foi impresso, com as notas dos autores e as erratas onde os autores as
  imprimiram, sem notas da edição: [EGA completo](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_PTBR_COMPLETO_DIPLOMATIC.pdf) (1257 páginas);
  por parte: [I](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_I_PTBR_DIPLOMATIC.pdf) · [II](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_II_PTBR_DIPLOMATIC.pdf) · [III, 1](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_III1_PTBR_DIPLOMATIC.pdf) · [III, 2](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_III2_PTBR_DIPLOMATIC.pdf) · [IV, 1](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_IV1_PTBR_DIPLOMATIC.pdf) · [IV, 2](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_IV2_PTBR_DIPLOMATIC.pdf) · [IV, 3](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_IV3_PTBR_DIPLOMATIC.pdf) · [IV, 4](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_IV4_PTBR_DIPLOMATIC.pdf).
- **Edição corrigida**, o francês corrigido, as erratas incorporadas e as notas da edição («N. da E.», escritas por IA):
  [EGA completo](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_PTBR_COMPLETO_CURRENT.pdf) (1270 páginas); por parte: [I](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_I_PTBR_CURRENT.pdf) · [II](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_II_PTBR_CURRENT.pdf) · [III, 1](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_III1_PTBR_CURRENT.pdf) · [III, 2](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_III2_PTBR_CURRENT.pdf) · [IV, 1](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_IV1_PTBR_CURRENT.pdf) · [IV, 2](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_IV2_PTBR_CURRENT.pdf) · [IV, 3](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_IV3_PTBR_CURRENT.pdf) · [IV, 4](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_IV4_PTBR_CURRENT.pdf).
- [Notas matemáticas](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-29-ega-edicao-completa/EGA_PTBR_NOTAS_MATEMATICAS.pdf) (27 páginas): as 54 notas da edição francesa,
  traduzidas, e 21 notas desta edição, todas escritas por IA.
- Fontes LaTeX em [ega/](ega/) (veja [LEIAME_EGA.md](LEIAME_EGA.md)); as fontes e todos os registros também na versão
  [v2026-11-29-ega-edicao-completa](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/tag/v2026-11-29-ega-edicao-completa). Os registros das execuções de 28 de
  novembro estão em [ega/registros/2026-11-28](ega/registros/2026-11-28/); os desta edição, em
  [ega/registros/2026-11-29-edicao-completa](ega/registros/2026-11-29-edicao-completa/).
- As versões anteriores de cada parte continuam nas [publicações do GitHub](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases).

### SGA

- SGA 4½ (*Cohomologie étale*), completo, versão de 23 de dezembro de 2026
  ([notas](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/tag/v2026-12-23-sga4half)):
  [texto de leitura](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-12-23-sga4half/SGA4half_PTBR_texto_de_leitura.pdf) (209 páginas) ·
  [texto como no impresso](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-12-23-sga4half/SGA4half_PTBR_diplomatico.pdf) (209 páginas) ·
  [texto corrigido com aparato](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-12-23-sga4half/SGA4half_PTBR_corrigido_aparato.pdf) (233 páginas) ·
  [fontes LaTeX](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-12-23-sga4half/SGA4half_PTBR_fontes.zip) · [fonte no repositório](sources/SGA_4half).
- SGA 3, tomo II, exposições VIII (grupos diagonalizáveis) e IX (grupos de tipo multiplicativo), no texto da
  impressão de 1970, cotejado frase por frase com ela (27 de novembro de 2026), com a matéria preliminar e o índice de
  notações do tomo:
  [PDF](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-27-sga3-1970.1/SGA3_TOMO_II_VIII_IX_PTBR_1970.pdf) ·
  [LaTeX](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-27-sga3-1970.1/SGA3_TOMO_II_VIII_IX_PTBR_1970_LaTeX.zip) ·
  [fontes](sources/SGA_3_Tome_II) ·
  [registros do cotejo](sources/SGA_3_Tome_II/cotejo_1970_20261127).
- SGA 5, completo (322 páginas), com as correções da verificação do texto francês com o impresso que um script
  pôde situar (15 de novembro de 2026):
  [PDF](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases/download/v2026-11-15-sga5/SGA5_PTBR_ATUAL.pdf) ·
  [fontes](sources/SGA_5).

As versões anteriores estão nas [publicações do GitHub](https://github.com/KokunoYumeto/ega-fga-sga-pt-br/releases).

## Glossário

Os termos desta tradução estão reunidos em glossários, que qualquer pessoa pode aproveitar em outras traduções:

- [as decisões terminológicas, francês–português](https://github.com/KokunoYumeto/mathematical-glossaries/blob/main/lists/ega-fga-sga_french-portuguese-brazil.tsv) (OpenAI Codex, GPT-5.6 Sol, reasoning effort ultra, 2026-08 – 2026-09)
- [as palavras de EGA tal como foram usadas](https://github.com/KokunoYumeto/mathematical-glossaries/blob/main/lists/ega_french-portuguese-brazil_as-used.tsv) (GPT-6 Astra (ChatGPT Pro mode), 2026-11-29)
- [o vocabulário fundamental, com as fontes](https://github.com/KokunoYumeto/mathematical-glossaries/blob/main/lists/ega-sga_core-vocabulary_french-portuguese-brazil.tsv) (Claude Fable 5.2, effort max, Claude Opus 5.5, effort medium, 2026-11-19)

Todos os nossos glossários juntos: [procurar uma palavra](https://kokunoyumeto.github.io/mathematical-glossaries/) · [todas as listas com palavras portuguesas](https://github.com/KokunoYumeto/mathematical-glossaries/blob/main/languages/portuguese-brazil.md) · [a coleção completa](https://github.com/KokunoYumeto/mathematical-glossaries).

## Fontes e créditos

- EGA: Alexander Grothendieck, com a colaboração de Jean Dieudonné, *Éléments de géométrie algébrique*,
  *Publications mathématiques de l'IHÉS* (1960–1967), no [NUMDAM](https://www.numdam.org/journals/PMIHES/).
- EGA II: a referência inglesa e a estrutura TeX vêm da tradução humana
  [ryankeleti/ega](https://github.com/ryankeleti/ega/tree/3d7afe28c99d1887ccdb85acf2ca1afd93fb1971) (versão 3d7afe2),
  cujos colaboradores são Mateo Carmona, Tim Holzschuh, Tim Hosgood, Ryan Keleti, Thiago Solovera & Nery e Wayne Yang
  ([ATTRIBUTION_EGA_II.md](ATTRIBUTION_EGA_II.md)).
- FGA: Alexander Grothendieck, *Fondements de la géométrie algébrique*; a tradução inglesa de
  [Tim Hosgood](https://github.com/thosgood/fga/tree/9976dd5f8e2ddcb388f0a07f3aa334f120d1019f) (versão 9976dd5), que
  agradece as correções de Steve Hnizdur e o apoio técnico de Jon Sterling ([ATTRIBUTION_FGA.md](ATTRIBUTION_FGA.md)).
- SGA 3: dirigido por Michel Demazure e Alexander Grothendieck (Lecture Notes in Mathematics 152, Springer, 1970);
  esta edição segue o texto dessa impressão. A tradução foi feita inicialmente, em 2026, a partir dos rascunhos da
  reedição de Philippe Gille e Patrick Polo, e foi trazida ao texto de 1970 em novembro de 2026; nada da reedição
  permanece. O aviso de direitos da impressão de 1970 está traduzido, seguido do aviso de direitos desta edição.
- SGA 4½: Pierre Deligne, *Cohomologie étale* (Lecture Notes in Mathematics 569, 1977), com a colaboração de
  J.-F. Boutot, A. Grothendieck, L. Illusie e J.-L. Verdier; a composição LaTeX do texto francês do qual se traduziu é de
  Daniel Miller ([cópia que resta](https://github.com/NomiL/sga4.5)).
- SGA 5: dirigido por Alexander Grothendieck, com a colaboração de Ion Bucur, Charles Houzel, Luc Illusie,
  Jean-Pierre Jouanolou e Jean-Pierre Serre; editado por Luc Illusie.
- As traduções para o português não são atribuídas aos tradutores citados.

## Direitos

Na medida em que o editor detenha direitos sobre as traduções, as correções e a composição produzidas por IA, eles
são dedicados ao domínio público sob [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.pt-br). Isso
não afeta os direitos sobre as obras originais nem sobre as traduções humanas citadas, e não concede permissão para
usá-las. Aviso completo: [RIGHTS_NOTICE.md](RIGHTS_NOTICE.md).
