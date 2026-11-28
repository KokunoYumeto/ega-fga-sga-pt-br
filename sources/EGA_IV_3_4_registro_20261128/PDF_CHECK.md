# Verificação final dos PDFs

Data: 28 de novembro de 2026. Os quatro PDFs foram construídos com pdfLaTeX, duas passagens por leitor. Os resultados abaixo vêm dos logs finais, e os hashes identificam exatamente os PDFs inspecionados. Compilar e inspecionar a apresentação não valida as demonstrações matemáticas.

## Resultados dos logs

| Leitor | Páginas | Saída | Overfull | >2 pt | Underfull | Avisos LaTeX | Outros avisos |
| --- | --- | --- | --- | --- | --- | --- | --- |
| EGA_IV3_PTBR_CURRENT | 175 | 0 | 0 | 0 | 0 | 8 | 0 |
| EGA_IV3_PTBR_DIPLOMATIC | 175 | 0 | 0 | 0 | 0 | 8 | 0 |
| EGA_IV4_PTBR_CURRENT | 252 | 0 | 0 | 0 | 3 | 8 | 0 |
| EGA_IV4_PTBR_DIPLOMATIC | 252 | 0 | 0 | 0 | 3 | 8 | 0 |

Não há caixa `Overfull`, inclusive acima dos limites de 2 pt e 10 pt. Nos primeiros builds completos registrados em `logs/baseline/` e `logs/initial/`, também não houve página com excesso acima de 10 pt; portanto o conjunto de páginas obrigatório por esse critério é vazio. A contagem não foi obtida ocultando avisos: `hfuzz` e `vfuzz` são zero. Um teste temporário controlado de caixa excedente confirmou que o detector registrava uma caixa de 255 pt; esse teste não integra os leitores.

Os 8 avisos LaTeX por leitor são exclusivamente `Marginpar ... moved`, correspondentes aos números marginais das páginas francesas. IV4 apresenta 3 avisos de parágrafo `Underfull` por camada, em dois locais; foram examinadas as páginas físicas 144–146 e 188–190. O espaçamento mais solto permanece legível, sem exceder a caixa do texto. Não há aviso final de pacote, substituição de fonte ou pdfTeX, nem destino interno apontando para uma página inexistente.

## Amostra efetivamente vista

Foram renderizadas e examinadas **92 páginas**, cobrindo aberturas, intervalos distribuídos pelo livro, todas as localizações indicadas pelos avisos e as aberturas das matérias finais. Cada pasta contém os PNGs, folhas de contato, `PAGES.tsv`, `PDF_STATS.json` e `VISUAL_REVIEW.md`. As folhas de contato foram vistas; páginas sensíveis também foram ampliadas individualmente. A amostragem não equivale a examinar visualmente todas as 854 páginas dos quatro PDFs.

### EGA_IV3_PTBR_CURRENT

- PDF: 175 páginas; amostra: 20 páginas, todas aprovadas.
- Páginas físicas vistas: 1, 2, 3, 4, 18, 36, 53, 71, 88, 105, 123, 140, 158, 169, 170, 171, 172, 173, 174, 175.
- SHA-256: `765563659c38cc03dc199909867ef0bf9a8a34ab840d298b95220ac9bbea5bfc`.
- Links PDF: 1341; destinos internos com página inválida: 0.

### EGA_IV3_PTBR_DIPLOMATIC

- PDF: 175 páginas; amostra: 20 páginas, todas aprovadas.
- Páginas físicas vistas: 1, 2, 3, 4, 18, 36, 53, 71, 88, 105, 123, 140, 158, 169, 170, 171, 172, 173, 174, 175.
- SHA-256: `c49b6bbd443cc19b190283c3947793fd7060b4b7174ad4135aa26ee64023f79e`.
- Links PDF: 1340; destinos internos com página inválida: 0.

### EGA_IV4_PTBR_CURRENT

- PDF: 252 páginas; amostra: 26 páginas, todas aprovadas.
- Páginas físicas vistas: 1, 2, 3, 26, 51, 76, 101, 126, 144, 145, 146, 152, 177, 188, 189, 190, 202, 227, 229, 230, 232, 236, 237, 239, 240, 252.
- SHA-256: `4ddc5a18d3abdd11fac13a6b6bf76cbf478089ba1027ab1321f00700e48ac992`.
- Links PDF: 842; destinos internos com página inválida: 0.

### EGA_IV4_PTBR_DIPLOMATIC

- PDF: 252 páginas; amostra: 26 páginas, todas aprovadas.
- Páginas físicas vistas: 1, 2, 3, 26, 51, 76, 101, 126, 144, 145, 146, 152, 177, 188, 189, 190, 202, 227, 229, 230, 232, 236, 237, 239, 240, 252.
- SHA-256: `d1146ae40307e9359cf7785026408f7d51392b849939db0970d8547f2a40fd9d`.
- Links PDF: 836; destinos internos com página inválida: 0.

## Correção encontrada e reexaminada

Na primeira inspeção final de IV3, as páginas físicas 174 e 175 de ambas as camadas mostravam “Páginas” unido à primeira entrada do sumário continuado. A montagem agora insere uma quebra de parágrafo após esse cabeçalho, como já ocorria na primeira página do sumário. O texto autoral, suas palavras e referências não foram alterados. As quatro imagens anteriores e os hashes antigos estão em `pdf_qa_before_fix/`; os leitores foram recompilados, renderizados e reexaminados. As demais imagens foram comparadas com a amostra já examinada para confirmar que permaneciam iguais.

As páginas físicas 172 de IV3 e 236/239 de IV4 são brancos intencionais, correspondentes às páginas históricas 252, 340 e 344, explicitamente presentes nas fontes. Seus marcadores marginais foram preservados. O colofão de IV4 foi examinado em detalhe: negrito, versaletes, acentos e números de impressão são legíveis.

## Configurações de diagramação

O leitor usa A4, corpo 10 pt, margens esquerda 21 mm/direita 23 mm/superior 22 mm/inferior 23 mm, Latin Modern, hifenização brasileira, `emergencystretch=4em`, tolerância 2000 e rodapé não forçado a preencher a página. A expansão de microtype está desativada para evitar falhas de expansão de fontes. Os marcadores históricos têm área marginal própria. As regras de quebras e os estilos são de leitor; nenhuma fórmula é reduzida, omitida ou reescrita para caber na página.

Os títulos que contêm fórmulas recebem alternativas textuais somente nos marcadores do PDF, sem mudar o título impresso. Os exemplos conservam cabeçalho em itálico e corpo romano. O colofão usa os próprios glifos de versalete Latin Modern com traço PDF discreto, preservando o negrito sem substituição por romano. A macro-base francesa está inalterada, verificada por SHA-256. Os rótulos, referências e alvos canônicos são mantidos; a repetição histórica do erratum 53 conserva o texto e utiliza somente o primeiro destino canônico.

## Evidência reproduzível

`scripts/build_readers.py` registra retorno, número de páginas, todas as categorias de avisos, caixas excedentes e hashes de `.tex`, macro-base e PDF. `scripts/render_pdf_check.py` seleciona a amostra e as páginas de avisos, renderiza as imagens e verifica a faixa dos destinos internos. `scripts/reader_body_sync.py` verifica 190 componentes contra a árvore final, admitindo somente as alternativas de marcador PDF e as duas quebras de parágrafo de sumário explicitamente documentadas. `FINAL_AUDIT.tsv` confirma que fontes, PDFs, registros de compilação e imagens inspecionadas correspondem aos mesmos arquivos finais.
