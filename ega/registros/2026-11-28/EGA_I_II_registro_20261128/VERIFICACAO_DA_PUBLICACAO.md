# Verificação da publicação (28 de novembro de 2026)

Claude Opus 5.5 (Anthropic), esforço max, antes da publicação de EGA I e EGA II:

- recompilou com pdfLaTeX os quatro leitores (três passagens cada): EGA I, 173 páginas (corrigida e diplomática);
  EGA II, 162 páginas (idem). Nenhum erro, nenhuma referência indefinida, nenhum caractere ausente; uma caixa overfull
  de 0,19 pt em EGA I corrigida (as caixas contadas no log por script), nenhuma nos outros três;
- comparou cada leitor com o francês corrigido de que foi traduzido (camada corrigida): palavras fora das fórmulas,
  contando a matéria preliminar, as notas e os índices da edição, 86.769 portuguesas para 79.337 francesas em EGA I
  (o pacote francês não contém os índices de EGA I) e 76.721 para 76.227 em EGA II; das fórmulas do francês, 17.047
  de 17.086 em EGA I e 15.678 de 15.702 em EGA II estão literalmente na tradução; das demais, a maioria só tem
  traduzidas as palavras dentro de caixas de texto, ou ganhou a pontuação final da frase que o impresso traz; em
  EGA I, 5.5.11, a edição corrigida escreve $(s)$ onde o francês imprime $(0)$, com nota do tradutor (para a origem
  duplicada de $\operatorname{Spec}(K[s])$ o ideal primo pertinente é $(s)$; $(0)$ é o ponto genérico), e a
  diplomática conserva $(0)$; todos os 974 rótulos franceses de EGA I e os 942 de EGA II estão na tradução, que tem
  mais 61 e 2 próprios; nenhuma palavra funcional francesa na prosa, salvo nomes, títulos bibliográficos e notas que
  citam o impresso;
- corrigiu um título na bibliografia de EGA I (as duas camadas e as cópias da árvore): a uniformização de registro da
  execução tinha escrito «Sur la dimension homologique des anneaux e des modules noethériens» (Serre); o título
  francês é «... des anneaux et des modules noethériens». O retorno completo, na versão, guarda os arquivos como a
  execução os entregou;
- leu lado a lado com o francês 0.7.2.1 e 0.7.2.2 (capítulo 0, traduzido nesta execução) e a passagem de 5.5.11;
  olhou páginas dos leitores;
- verificou que nenhum arquivo publicado contém caminhos locais, nomes ou endereços.
