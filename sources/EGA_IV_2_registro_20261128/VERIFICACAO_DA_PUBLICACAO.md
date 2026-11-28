# Verificação da publicação (28 de novembro de 2026)

Claude Opus 5.5 (Anthropic), esforço max, antes da publicação de EGA IV, partes 2, 3 e 4:

- recompilou com pdfLaTeX os seis leitores (três passagens cada): EGA IV, segunda parte, 164 páginas (corrigida e
  diplomática); terceira parte, 175 páginas (idem); quarta parte, 252 páginas (idem). Em todos: nenhum erro, nenhuma
  caixa overfull (contadas no log por script), nenhuma referência indefinida, nenhum caractere ausente. Os leitores
  da terceira e da quarta partes usam o pacote pdfrender, que faz parte do TeX Live;
- comparou cada leitor com o francês corrigido de que foi traduzido (camada corrigida; a diplomática dá números
  equivalentes): palavras fora das fórmulas, contando a matéria preliminar da edição, 88.312 portuguesas para 89.222
  francesas na segunda parte, 101.993 para 99.290 na terceira, 135.616 para 133.880 na quarta; das fórmulas do
  francês, 18.860 de 18.865, 21.680 de 21.692 e 28.315 de 28.334 estão literalmente na tradução, e as demais só têm
  traduzidas as palavras dentro de caixas de texto (\text{et}, \text{pour}, «indice de Kronecker»); os 692 rótulos
  da segunda parte e os 984 da quarta são idênticos aos do francês, e a terceira tem os 662 do francês e mais 25
  próprios (âncoras de seções e de demonstrações); nenhuma palavra funcional francesa restante na prosa, salvo nomes
  (Institut des Hautes Études Scientifiques), títulos bibliográficos citados na língua original e uma nota que cita o
  impresso francês;
- leu lado a lado com o francês o lema 2.7.1.1 e a introdução do §7 da segunda parte e o teorema de Ramanujam-Samuel
  (21.14.1) com o início de sua demonstração, na quarta parte; olhou páginas dos leitores;
- verificou que nenhum arquivo publicado contém caminhos locais, nomes ou endereços.
