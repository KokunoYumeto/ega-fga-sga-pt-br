# PDF_CHECK — verificação concluída

28 de novembro de 2026. Ferramentas: pdfLaTeX, PyMuPDF e inspeção direta das
imagens renderizadas. Revisores: GPT-6 Astra, modo ChatGPT Pro, execução
central e revisores paralelos identificados nos registros individuais.

## Logs completos

| Leitor | Páginas | Erros | Avisos LaTeX/pacotes | Overfull | Underfull |
| --- | ---: | ---: | ---: | ---: | ---: |
| EGA_III1_PTBR_CURRENT | 114 | 0 | 0 | 0 | 2 |
| EGA_III1_PTBR_DIPLOMATIC | 114 | 0 | 0 | 0 | 2 |
| EGA_III2_PTBR_CURRENT | 65 | 0 | 0 | 0 | 3 |
| EGA_III2_PTBR_DIPLOMATIC | 65 | 0 | 0 | 0 | 3 |

Cada TeX foi copiado sozinho para um diretório e processado duas vezes.
O arquivo entregue coincide byte a byte com aquele compilado. Os PDFs são
A4. Não há erro, glifo ausente, aviso LaTeX/pacote ou overfull. Os dois/três
underfull são diagnósticos de justificação de linhas, com badness máximo
1325/2707, e estão preservados nos logs.

As quatro compilações iniciais também tiveram zero overfull. Assim, o
conjunto de páginas com excesso superior a 10 pt antes de correção é vazio.
O máximo de excesso final é 0 pt, abaixo do limite de aproximadamente 2 pt.
Nenhum texto ou fórmula dos autores foi alterado para satisfazer esse limite.

## Páginas finais efetivamente vistas

| Leitor | Páginas físicas do arquivo PDF | Quantidade |
| --- | --- | ---: |
| Parte 1 — CURRENT | 1, 2, 3, 4, 12, 28, 44, 54, 60, 76, 92, 106, 109, 111, 114 | 15 |
| Parte 1 — DIPLOMATIC | 1, 2, 3, 4, 12, 28, 44, 54, 60, 76, 92, 106, 109, 111, 114 | 15 |
| Parte 2 — CURRENT | 1, 2, 3, 11, 23, 35, 47, 59, 65 | 9 |
| Parte 2 — DIPLOMATIC | 1, 2, 3, 11, 23, 35, 47, 59, 65 | 9 |

Total: **48 imagens finais**, renderizadas a 120 dpi, abertas e examinadas.
Na parte 1, a amostra cobre preliminares, listas, álgebra homológica,
diagramas, o início do capítulo III, morfismos próprios, índices e referências.
Na parte 2 cobre a abertura, cálculos e sequências de §6, o corpo de §7,
sumário e erratas. Em ambas, capa, direitos e créditos foram inspecionados.

Não se observaram cortes de equações ou tabelas, sobreposições, colisões com
notas/rodapé, caracteres faltantes ou texto fora das margens nessa amostra.
A página 106 da parte 1 é a folha branca histórica 160, mantida conforme a
fonte. A repetição “(13.2.4) Observações (13.2.4)” foi conferida com a
estrutura francesa e conservada, sem supressão editorial silenciosa.

## Observações iniciais e correções confirmadas

**V01 — continuação isolada dos créditos.** A primeira inspeção da parte 2
encontrou três linhas finais na página física 4. Foram reduzidos somente
os espaços entre títulos e itens dos créditos, mantendo fonte de 9 pt e
todo o conteúdo. A reinspeção da página 3 confirmou que os créditos cabem
integralmente e não colidem com o rodapé.

**V02 — paginação histórica e digital.** Os números do sumário impresso
ultrapassam o total de páginas digitais. Foram mantidos como referências
históricas; a nota editorial da página 2 esclarece a distinção. A reinspeção
confirmou a nota e a integridade do sumário. A parte 2 ficou com 65 páginas
por edição após a compactação dos créditos.

O registro anterior de 16 imagens foi conservado no relatório da parte 2,
explicitamente marcado como versão superada. Seus nomes e hashes não
afirmam existência atual daqueles arquivos. Os hashes atuais identificam
os PDFs e PNGs finais.

## Evidências e limites

- records/pdf_part1_current/REVIEW.md: 15 páginas e hashes atuais.
- records/pdf_part1_diplomatic/REVIEW.md: 15 páginas, observações e hashes.
- records/pdf_part2/REVIEW.md: 18 páginas finais, encerramento de V01/V02
  e histórico da primeira inspeção.
- logs/final/*.json: contagens completas e SHA-256 dos PDFs.
- logs/final/*.log: logs da segunda passagem, sem caminhos locais ou contatos.
- pdf_check/: imagens finais efetivamente examinadas.

A leitura de imagens é uma amostra distribuída, não uma inspeção visual de
todas as 358 páginas. A contagem de caixas excedentes cobre o build inteiro.
A auditoria de matemática cobre integralmente os fontes TeX, mas certifica
fidelidade textual e não a validade das demonstrações.
