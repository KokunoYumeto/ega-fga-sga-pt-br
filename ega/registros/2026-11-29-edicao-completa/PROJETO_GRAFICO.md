# Projeto gráfico da edição unificada

## Princípio de composição

A edição parte do desenho que predominava nos leitores publicados: página A4,
texto em família Latin Modern, matemática tradicional e organização por capítulos,
parágrafos e enunciados numerados. Um único arquivo,
`ega/comum/preambulo.tex`, define a composição dos dezenove leitores. As unidades
conservam a ordem, os títulos, as introduções, os prefácios, os índices, as
bibliografias e os marcadores de página recebidos. Os ajustes de paginação
pertencem ao preâmbulo ou ao gerador de leitores.

| Elemento | Decisão |
|---|---|
| Papel e corpo | A4; texto principal de 10 pontos; Latin Modern com codificação T1 |
| Área de texto | Margens esquerda 21 mm, direita 23 mm, superior 22 mm e inferior 23 mm |
| Margem documental | Faixa de 17 mm, separada por 3 mm; indicação da parte e da página do impresso |
| Cabeçalho | Título abreviado da obra à esquerda e parte à direita; filete de 0,2 ponto |
| Rodapé | Número da página do novo PDF, ao centro |
| Enunciados | Nome e número herdados; itálico nos enunciados que já o empregam; demonstrações em redondo |
| Seções | Numeração original, títulos em negrito e alinhamento à esquerda |
| Ligações | Azul escuro discreto, sem caixas coloridas; numeração visível preservada |
| Notas próprias | Marca uniforme “N. da E.” em itálico; texto em redondo; rodapé, trecho interno ou bloco conforme a posição herdada |
| Frentes | Frontispício, página comum de créditos, página comum de direitos e sumário |

As abreviações matemáticas e os alfabetos herdados são definidos no preâmbulo.
A variante de `\vphi` de IV.2 é restabelecida ao entrar nessa parte; os grupos
locais dos cumulativos impedem que definições específicas de uma parte mudem a
composição das seguintes. Os diagramas Xy-pic e TikZ são conservados, e seus
números de coordenadas ficam fora do reconhecimento de remissões.

## Matéria inicial, sumários e índices

`frontispicio.tex`, `creditos.tex` e `direitos.tex` são compartilhados pelos
dezenove leitores. Os créditos e os direitos têm o mesmo texto em todos os PDFs.
As frentes próprias dos autores continuam no corpo de cada parte. O cumulativo
apresenta uma única abertura editorial, um sumário geral e uma folha de entrada
para cada uma das oito partes. Os marcadores PDF seguem partes, capítulos e
seções. Os sumários históricos transcritos nas fontes permanecem como documentos
da parte e não substituem o sumário navegável da nova composição.

A coluna dos números de página no sumário tem 2,8 em e a reserva à direita,
4 em. A primeira composição cumulativa mostrou caixas de aproximadamente
4,5 pontos porque a coluna anterior não comportava a paginação de quatro
algarismos; esse ajuste eliminou o problema sem abreviar títulos.

Adotam-se “Sumário”, “Índice de notações”, “Índice terminológico”, “Bibliografia”
e “Errata e adendos” nas aberturas e entradas do sumário. A antiga abertura
“Índice geral” de III.1, que enumera capítulos e parágrafos, passa a “Sumário”.
As mudanças de nome e caixa tipográfica são registradas pelo gerador; títulos
de obras citadas, citações e nomes próprios permanecem intactos.

## Páginas do impresso sem texto e fechos isolados

Na amostra visual e na varredura de todas as páginas foram encontradas folhas
que continham apenas um marcador de página original. O gerador conserva o
marcador e o apresenta junto ao próximo conteúdo, indicando “em branco” quando
a fonte marca expressamente a folha vazia. Quando dois marcadores consecutivos
da mesma parte não têm texto entre si, a faixa de páginas é indicada em conjunto.
As unidades entregues conservam os comandos originais; a transformação ocorre
somente no leitor gerado e é registrada em `records/GERACAO_CUMULATIVOS.tsv`.

O fecho “(Continua.)” de IV.3 é mantido junto à demonstração anterior por uma
regra de paginação. Nenhuma palavra é suprimida para evitar a página isolada.
Esses ajustes não alteram a paginação histórica citada no texto: ela continua
nos marcadores marginais, distinta da paginação do novo PDF.

## Notas, referências e bibliografias

As notas breves mantêm seu rodapé; explicações longas permanecem em bloco no
lugar correspondente. Trechos editoriais inseridos em notas dos autores mantêm
essa relação, sem converter a nota inteira em nota da edição. O inventário
`NOTAS_DA_EDICAO.tsv` registra cada nota externa e seu conteúdo, evitando contar
duas vezes comandos internos ao mesmo bloco.

Quando uma nota vinha imediatamente depois do fechamento de uma lista, seu
marcador ficava sozinho em uma linha. O leitor o prende ao último parágrafo do
item; se esse item termina em equação destacada, o marcador é preso ao texto
que introduz a equação. O texto integral da nota e do enunciado permanece igual,
e cada reposicionamento é registrado pelo gerador.

As ligações numéricas acrescentam uma área clicável ao número impresso.
Âncoras auxiliares não imprimem símbolos nem introduzem equações. Em um leitor
de parte, uma remissão só vira ligação se o destino estiver nessa parte. Nos
cumulativos, os destinos de todas as partes estão disponíveis. Os casos de
numeração defeituosa são decididos localmente e documentados; não se substitui
silenciosamente o número visível.

As chaves internas das bibliografias recebem um prefixo por parte no cumulativo,
para impedir colisões. Os títulos, autores, números e abreviações visíveis das
entradas são preservados. Uma citação que precisa da bibliografia de outra
parte conserva sua forma impressa, como a referência [37] em IV.20.1.13.

## Verificação

Os critérios são compilação sem erros, ausência de caixas acima de cerca de
2 pontos e inspeção visual efetiva de páginas distribuídas de cada PDF. A
verificação dos destinos, das remissões externas das notas, dos marcadores e
das frentes é registrada separadamente da inspeção visual. `PDF_CHECK.md`
identifica as versões, páginas, imagens, resultados e ajustes; os logs finais
e os logs intermediários permanecem distinguíveis em `records/builds/`.

## Chamadas de rodapé junto ao texto

Na inspeção das páginas, algumas chamadas de `\NotaEdicao` apareciam sozinhas
num parágrafo depois de uma lista ou de uma linha em branco. O gerador do
leitor liga essas chamadas ao último parágrafo pertinente. Quando o trecho
termina por uma fórmula ou um diagrama destacado, a chamada acompanha a frase
que o introduz. Os rótulos invisíveis conservam seus destinos. O ajuste é
exclusivamente de composição: não altera as unidades, nenhuma palavra das
notas, nenhum enunciado nem nenhuma fórmula. Cada operação fica em
`records/GERACAO_CUMULATIVOS.tsv`; as páginas atingidas foram reabertas após a
compilação, conforme `PDF_CHECK.md`.
