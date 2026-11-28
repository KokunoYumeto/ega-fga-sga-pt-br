# Decisões de execução

## D01 — Precedência terminológica
A revisão b e DOUBT_DECISIONS_20261119.tsv prevalecem sobre o plano anterior. Usa-se **suave** para *lisse*. Uma escolha assinalada como low ou held não é imposta. O termo da edição permanece em cada ocorrência herdada, mesmo quando há variação interna: por exemplo, valoração em 2.8.1.1 e valuação em outras unidades. As ocorrências são registradas individualmente.

## D02 — Ordem e divisão do trabalho
Após elaborar MAPA.tsv, as seções 5, 6 e 7 foram atribuídas a trabalhadores em paralelo, cada um lendo e traduzindo sua faixa na ordem francesa; o trabalho principal completou §4. A integração conserva exatamente a sequência da fonte. A escolha conciliou a ordem editorial exigida com a execução paralela, sem sobreposição de unidades.

## D03 — Alcance dos eventos
Tradução, cotejo editorial e comparação de TeX não são demonstrações independentes. CHECK_EVENTS.tsv distingue o transporte como contexto das verificações pontuais efetivamente feitas. As observações matemáticas dizem respeito somente aos passos explicitamente identificados; não certificam os teoremas ou o volume inteiro. Refinamentos discutidos nos registros não foram inseridos silenciosamente no texto dos autores.

## D04 — Manifesto ausente
GLOSSARIO_pt-BR_20261119 não contém MANIFEST.tsv. Os quatro manifestos presentes foram lidos e todos os seus 821 registros tiveram tamanho e SHA-256 verificados, sem divergências. Não foi inventado um manifesto de origem para o quinto diretório.

## D05 — Identificadores literais
Os identificadores de cada camada francesa são preservados literalmente, inclusive a variação histórica entre chaves como IV.2.x e IV.2.4.x. Não há renumeração global. Sete lugares do trecho herdado receberam os ReaderTargets que a fonte atual usa em lugar de labels simples; as alterações estão em CAMBIOS.tsv.

## D06 — RESPELL e a fonte mais recente
A própria nota de 15 de novembro manda cotejar novamente cada restauração com o francês e conservar a leitura correta. As vírgulas de frase de 11761 e 11811 foram restauradas fora das fórmulas nas duas camadas. As outras oito propostas acrescentariam pontuação dentro de fórmula ou diagrama que a fonte fornecida não contém; não foram aplicadas como substituições literais. A notação da fonte mais recente prevalece, inclusive em 11761, cujo should_read também continha uma notação anterior de produto tensorial.

## D07 — Um arquivo LaTeX por leitor
O bloco de definições de preamble-base.tex fornecido foi incorporado, sem alteração de seu conteúdo, ao preâmbulo de cada arquivo autossuficiente. Isso conserva as macros exigidas e evita depender de outro arquivo local. Configuração de idioma, fontes de texto, margens e ambientes portugueses são ajustes do leitor; não modificam o texto traduzido. As macros antigas não usadas, como kres e isoto, não foram empregadas no corpo.

## D08 — Escopo da árvore e proibição de cópias de fontes
A árvore entregue abrange integralmente EGA IV, segunda parte: as unidades nas duas camadas e as edições montadas. As demais partes do repositório fornecido não foram copiadas. As unidades portuguesas herdadas que fazem parte desta edição são incluídas por serem explicitamente necessárias à entrega; não são incluídos os arquivos franceses, scans, pacotes recebidos ou cópias integrais dos documentos de referência. Créditos herdados são conservados com seu âmbito próprio.

## D09 — Esforço e atribuição
O modo solicitado é GPT-6 Astra, OpenAI, ChatGPT Pro mode. O parâmetro de esforço desta execução não foi exposto, e os eventos não o inventam. Os esforços Ultra/max/medium nomeados nos créditos anteriores permanecem vinculados às respectivas execuções documentadas.

## D10 — Contagem de palavras
TRADUCCION.tsv foi recontado por um único algoritmo lexical: retira matemática (conservando palavras em text/mbox), comentários e comandos estruturais, retira nomes dos demais comandos e conta sequências de letras Unicode, admitindo hífen e apóstrofo internos. Não é a mesma medida de tokens TeX usados em alguns registros de trabalho nem a estimativa de 92.800 palavras do pedido. As duas contagens não são equiparadas. As 38 contrapartes diplomáticas ausentes são distinguidas das 86 unidades de tradução nova nas duas camadas.

## D11 — Decisões locais e observações da fonte
Os registros em records/section5, records/section6, records/section7, records/existing_2_4_2_8 e records/targeted_review detalham os casos locais. Uma suspeita inicial acerca da remissão 2.7.1(xvi) a (xv) foi retirada após verificar o argumento de descida de finitude nas fibras. O texto manteve essa remissão. Os controles finais são documentados em README.md e PDF_CHECK.md.

## D12 — Harmonização contextual final
As 98 propostas listadas antes da edição em records/global_term_review/PROPOSALS.tsv foram aplicadas por linha, com verificação de que nenhuma fórmula mudou. Incluem livre de torção, irredondante, afirmação, o fecho, completamento como substantivo e C.Q.D. O termo composto direto foi alinhado a produto direto no sentido de produto de anéis/corpos já usado em IV2.4.3.7; as três construções femininas por camada receberam a expressão nominal adequada. Os sete usos adjetivos de completado(s) por camada foram conservados. Todas as 130 ocorrências de fibra(s) por camada dizem respeito a fibras de morfismos, incluindo fibras formais; não foram trocadas por talo.

## D13 — Localização dos eventos estreitos
Dos 581 blocos numerados, 577 têm seu identificador principal diretamente na tabela de eventos; quatro são localizados por seus identificadores subordinados explícitos (2.5.8.7, 2.7.1.1, 5.12.9 e 5.13.2). Essa ligação identifica os passos efetivamente examinados e não inventa uma verificação das demonstrações inteiras.

## D14 — Paginação e evidência visual
A ausência de overfull não impede que um rótulo de enunciado ou demonstração fique sozinho no fim da página. A inspeção encontrou esses casos na primeira versão de 162 páginas. A primeira reserva de cinco linhas antes de cada rótulo corrigiu os rótulos, mas ainda podia separar um título de subseção de seu primeiro parágrafo. A solução final condiciona Needspace ao estado de ligação após título definido pela classe, conserva a composição com fundo irregular e alinha títulos à esquerda. Os ajustes estão somente nas definições de apresentação; nenhum texto ou fórmula foi alterado para melhorar uma quebra de página. Os leitores finais têm 164 páginas e nenhuma ocorrência candidata na varredura integral. As amostras finais têm 34 páginas por camada; 25 imagens correntes e 23 diplomáticas são reutilizadas somente porque a identidade de bytes com imagens anteriormente examinadas foi comprovada e registrada. Os PDFs, imagens e pareceres anteriores foram preservados como histórico, sem apresentá-los como inspeção de uma versão posterior diferente.
