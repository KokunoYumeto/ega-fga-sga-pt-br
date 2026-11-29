# Verificação final dos PDFs

Data: 28 de novembro de 2026. Resultado: os quatro leitores compilam e passam o limite de aproximadamente 2 pt e a inspeção visual amostral. Os números de página abaixo são físicos, contados desde a primeira página do PDF; a numeração impressa e os marcadores marginais da edição francesa são distintos.

## Compilação independente

Cada leitor foi compilado por pdfLaTeX em um diretório temporário que continha somente seu próprio arquivo `.tex`. Foram executados até três passes para estabilizar referências e sumário. Não foi necessário nenhum arquivo dos anexos franceses nem arquivo gráfico externo. Os logs finais estão em `readers/*/logs/pass-3.log`; o recibo de cada leitor, com os hashes do `.tex` e do PDF, está em `readers/*/logs/BUILD.json`. Os logs históricos fora dessas pastas não integram a entrega.

| Leitor | Páginas físicas | Erros | Avisos | Overfull total | Maior excesso | Acima de 2 pt | Underfull |
|---|---:|---:|---:|---:|---:|---:|---:|
| EGA I — corrente | 173 | 0 | 1 | 1 | 0.18645 pt | 0 | 7 |
| EGA I — diplomático | 173 | 0 | 1 | 0 | 0.00000 pt | 0 | 7 |
| EGA II — corrente | 162 | 0 | 1 | 0 | 0.00000 pt | 0 | 6 |
| EGA II — diplomático | 162 | 0 | 1 | 0 | 0.00000 pt | 0 | 7 |

O aviso comum é `LaTeX Font Warning: Size substitutions with differences`, com diferença máxima de 0,43996 pt. Trata-se de escolha de tamanho disponível da fonte; a amostra não mostrou glifos ausentes. Não há erros de compilação, referências indefinidas, rótulos duplicados ou avisos de fórmulas nos marcadores PDF na rodada final. Os avisos de caixas underfull indicam espaços menos preenchidos e são contabilizados acima. O excesso vertical de 0,18645 pt em EGA I corrente está abaixo do limite solicitado.

## Excedentes anteriores e correções de composição

Na primeira prova de EGA I, cada camada tinha uma caixa horizontal excedente de 8,4519 pt na tabela do plano geral da introdução. A montagem passou a iniciar a tabela sem indentação. Depois da integração da tipografia francesa e da revisão do índice, apareceu uma caixa vertical de 7,39592 pt na página física 167, impressa 160, nos dois leitores de I. Essa página foi renderizada e inspecionada. O ajuste de `maxbalancingoverflow` isolado não bastou; mantendo o tipo de 8 pt, a entrelinha do índice terminológico foi fixada em 9,2 pt na montagem. A compilação posterior eliminou o excesso do índice, e as páginas vizinhas também foram inspecionadas.

Nenhuma rodada registrada teve excesso acima de 10 pt; portanto, não havia páginas adicionais exigidas por esse limiar. As provas iniciais estão documentadas em `records/PDF_BASELINE.json` e `records/PDF_COMPOSITION_BASELINE.json`.

A inspeção de EGA I identificou também a primeira frase do parágrafo da abertura do capítulo I ao lado da tabela do sumário histórico. A montagem agora encerra explicitamente o parágrafo da tabela. Foram retirados quatro comandos QED herdados sem testemunho francês e repetições de pontuação imediatamente após fórmulas, sempre fora dos trechos matemáticos canônicos e com cotejo por locus. Os registros de aplicação e a revisão da classe de pontuação estão nos registros `records/wrappers_visual_punctuation_applied/`, `records/wrappers_visual_qed_applied/`, `records/wrappers_final_punctuation_applied/` e `records/final_punctuation/`. As páginas alteradas foram renderizadas de novo e inspecionadas.

Em EGA II, quatro rubricas adicionais de demonstração por camada, nas cópias dos adendos, foram retiradas após confronto com a fonte. As páginas finais recompostas foram inspecionadas. A página física 155, vazia salvo o marcador II 212, corresponde à página explicitamente mantida na fonte francesa do índice.

Pontuação originalmente posterior a um display é composta na linha final da fórmula, sem mudar seu sinal; isso é uma regra exclusiva de montagem, descrita em D009. Títulos matemáticos recebem texto alternativo somente nos marcadores do PDF. As unidades canônicas conservam o TeX matemático auditado, com as emendas explícitas de D005 e as palavras traduzidas dentro de fórmulas devidamente discriminadas.

## Amostra visual final

| Leitor | Páginas físicas inspecionadas | Total | Registro |
|---|---|---:|---|
| EGA I — corrente | 1, 2, 3, 4, 6, 7, 9, 10, 11, 12, 13, 24, 36, 38, 45, 57, 62, 63, 64, 77, 79, 85, 86, 106, 110, 119, 123, 132, 133, 142, 151, 163, 164, 165, 166, 167, 168, 169, 170, 173 | 40 | `records/pdf_I_current/VISUAL_VALIDATION.json` |
| EGA I — diplomático | 1, 2, 3, 4, 5, 6, 7, 9, 10, 12, 13, 15, 19, 24, 28, 32, 37, 43, 49, 54, 58, 61, 63, 64, 71, 77, 79, 85, 86, 89, 93, 94, 100, 105, 110, 111, 114, 119, 120, 126, 128, 133, 139, 142, 150, 152, 156, 161, 164, 165, 166, 167, 168, 169, 170, 171, 172, 173 | 58 | `records/pdf_I_diplomatic/VISUAL_VALIDATION.json` |
| EGA II — corrente | 1, 2, 3, 4, 5, 6, 7, 16, 37, 40, 42, 46, 51, 53, 64, 70, 77, 81, 100, 102, 103, 106, 110, 125, 135, 138, 146, 147, 148, 149, 150, 152, 155, 156, 158, 159, 160, 161, 162 | 39 | `records/final_II/VISUAL_VALIDATION.json` |
| EGA II — diplomático | 1, 2, 3, 4, 5, 6, 7, 16, 37, 40, 42, 46, 51, 53, 64, 70, 77, 81, 100, 102, 103, 106, 110, 125, 135, 138, 146, 147, 148, 149, 150, 152, 155, 156, 158, 159, 160, 161, 162 | 39 | `records/final_II/VISUAL_VALIDATION.json` |

A amostra cobre capas, créditos e direitos, sumários, introdução, corpo matemático, diagramas, notas, índices, bibliografia e adendos. Não foram observados cortes, sobreposições ou glifos ausentes nas páginas aprovadas. Quando uma página já inspecionada foi reutilizada após a recompilação, a identidade dos pixels foi confirmada pelo hash do PNG; páginas alteradas foram inspecionadas novamente. Isso é uma verificação visual amostral, não uma inspeção de todas as páginas nem uma nova prova matemática.

Os hashes finais dos PDFs e a ligação entre cada amostra e seu arquivo estão em `records/FINAL_VISUAL_SUMMARY.json`. Os relatórios locais registram páginas, achados, correções e os resultados por página.
