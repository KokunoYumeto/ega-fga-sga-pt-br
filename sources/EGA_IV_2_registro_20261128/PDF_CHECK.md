# Controle final dos leitores PDF de EGA IV.2

## Resultado

Os dois leitores finais têm **164 páginas**, compilam sem erros e não apresentam caixas excedentes (`overfull`). A varredura automatizada das 164 páginas de cada PDF não encontrou candidatos a títulos isolados. A amostra visual final de **34 páginas por camada** está aprovada quanto à apresentação, com uma observação não impeditiva de espaçamento na página física 85. As inspeções efetivamente realizadas e os reaproveitamentos de imagens idênticas estão discriminados abaixo.

Esta conclusão está vinculada aos arquivos e hashes identificados neste relatório. A compilação, a varredura de paginação e a inspeção visual têm escopos distintos; nenhuma delas constitui verificação das demonstrações matemáticas.

## Arquivos finais identificados

| Camada | Arquivo | Páginas | Bytes |
|---|---|---:|---:|
| Corrigida — CURRENT | `readers/current/EGA_IV2_PTBR_CURRENT.pdf` | 164 | 1.896.660 |
| Diplomática — DIPLOMATIC | `readers/diplomatic/EGA_IV2_PTBR_DIPLOMATIC.pdf` | 164 | 1.908.816 |

SHA-256 recalculados dos PDFs finais, coincidentes com os registros visuais aprovados:

- **CURRENT:** `f882d85cd6e53f0f68233c95d95fb499e5086aad4a3ce88205ea4509699ef226`.
- **DIPLOMATIC:** `84d8e2affc8d1e92110037704e5751358f20dcb233a92fe37b015bccc29add9f`.

Evidências: `audit/BUILD_FINAL.json`, `records/visual_current_approved/INSPECTION.tsv` e `records/visual_diplomatic_approved/INSPECTION.tsv`.

## Compilação final e avisos restantes

Foram realizadas três passagens de pdfLaTeX por camada. Todas terminaram com código de saída zero. A tabela resume a terceira passagem, estável:

| Camada | Erros | Overfull total | Acima de 2 pt | Acima de 10 pt | Avisos de marginpar | Underfull |
|---|---:|---:|---:|---:|---:|---:|
| CURRENT | 0 | 0 | 0 | 0 | 9 | 1 |
| DIPLOMATIC | 0 | 0 | 0 | 0 | 9 | 1 |

Os nove avisos de `marginpar` correspondem a deslocamentos dos marcadores da paginação original. Na última passagem, os avisos referem-se aos fólios 1 e 152–159; esses números de fólio não devem ser confundidos com a numeração física das páginas do arquivo PDF. Nas imagens incluídas na amostra, os marcadores permanecem fora do corpo, sem colisão observada com texto ou fólios.

O único `underfull` restante situa-se no corpo de 5.10.16, na **página física 85**. Há espaçamento interpalavras ampliado, especialmente no item (iii); a inspeção visual considerou o texto e as fórmulas legíveis, dentro da mancha e sem recorte ou sobreposição. A imagem da página 85 é idêntica à anteriormente inspecionada em cada camada, e essa identidade foi validada para a aprovação final. Não há ajuste visual pendente nessa observação.

Os avisos transitórios da primeira passagem sobre atualização de referências e arquivo de marcadores desapareceram nas passagens seguintes. A última passagem não contém avisos de referências indefinidas ou labels duplicados. As contagens do JSON foram conferidas também nos logs; os registros completos estão em `audit/build/final/current/` e `audit/build/final/diplomatic/`, incluindo `pass1.log`, `pass2.log` e `pass3.log`.

## Excedentes da compilação inicial

A compilação inicial estável tinha 162 páginas por camada. `audit/BUILD_BASELINE.json` registra zero caixas `overfull`, e a leitura dos seis logs de `audit/build/baseline/` confirmou a ausência dessas ocorrências em todas as três passagens de ambas as camadas. Portanto, **não existia caixa excedente acima de 10 pt na compilação inicial para recuperação e inspeção específica**; tampouco havia excedente acima de 2 pt. A ausência dessa lista decorre de uma contagem zero confirmada, não da omissão de páginas sinalizadas.

Os logs iniciais tinham três ocorrências de `underfull` por camada. A revisão visual e de paginação prosseguiu mesmo sem excedentes, pois a ausência de `overfull` não detecta títulos isolados no fim de uma página.

## Evolução da paginação e evidência preservada

| Etapa | Páginas por PDF | Resultado e ação |
|---|---:|---|
| Candidato anterior aos ajustes de paginação | 162 | Sem erros ou overfull, mas a inspeção encontrou títulos de enunciados e de demonstrações isolados. Foram examinadas também as linhas sinalizadas por underfull. |
| Primeiro ajuste de paginação | 164 | A reserva de espaço antes de enunciados e provas, o ajuste da base das páginas e o alinhamento à esquerda dos títulos longos corrigiram os casos iniciais. A revisão seguinte ainda encontrou títulos de subseções isolados. |
| Composição final refinada | 164 | A reserva de espaço passou a respeitar o estado de não quebra depois dos títulos do LaTeX. A nova varredura integral não encontrou candidatos, e as páginas alteradas foram revistas visualmente. |

O primeiro ajuste empregou `Needspace`, `raggedbottom` e títulos de seção/subseção com `raggedright`. A aplicação incondicional da reserva de espaço podia provocar uma quebra logo depois de um título de subseção. O ajuste final de `EGAreserveheading` consulta `if@nobreak`: quando o LaTeX já está mantendo o título junto ao texto seguinte, a reserva adicional não é aplicada. Os ajustes de paginação foram feitos no preâmbulo dos leitores, sem alteração da prosa ou das fórmulas para acomodar quebras.

Os candidatos anteriores não foram descartados nem tiveram suas conclusões visuais retroativamente alteradas:

- **Candidato de 162 páginas:** PDFs em `audit/pagination_before/`, imagens em `audit/visual_before_pagination/`, compilação em `audit/BUILD_BEFORE_PAGINATION_FIX.json` e `audit/build/before_pagination_fix/`.
- **Candidato intermediário de 164 páginas:** PDFs em `audit/pagination_intermediate/`, imagens em `audit/visual_intermediate/`, compilação em `audit/BUILD_PAGINATION_INTERMEDIATE.json` e `audit/build/pagination_intermediate/`.
- **Registros visuais anteriores:** `records/visual_current/`, `records/visual_diplomatic/`, `records/visual_current_final/` e `records/visual_diplomatic_final/`. Os diretórios terminados em `_final` registram o candidato intermediário; a aprovação vigente está nos diretórios terminados em `_approved`.

Hashes dos PDFs preservados:

| Etapa | Camada | SHA-256 |
|---|---|---|
| Antes do ajuste | CURRENT | `4e929b3e7551691ed22b80d5a942e90ab24cea675a947f57b983018ddcf1d02c` |
| Antes do ajuste | DIPLOMATIC | `92efb59af6c78995a6659cc0c3f08bba306b6441bfccf095cd791e44ee3e7123` |
| Intermediária | CURRENT | `ddabdb3048fa04d456f4594b809939ad2898762b0bf21a1a98ab818c7a20147c` |
| Intermediária | DIPLOMATIC | `ffd0a9a8f5021f423cbc0b56a76975e5f03c3673449514e85a529b0fd0086312` |

## Varredura de títulos no documento inteiro

`audit/PAGINATION_SCAN_FINAL.json` registra **164 páginas e zero candidatos a títulos isolados em cada camada**. A varredura final inclui títulos de enunciados numerados, demonstrações, seções e subseções. Trata-se de uma verificação automatizada de paginação sobre o documento inteiro; sua cobertura não equivale a inspeção visual integral.

As correções pertinentes foram também confirmadas nas imagens da amostra. Entre elas estão o título 4.4 junto ao texto na página 44; 6.1 junto às linhas iniciais de 6.1.1 na página 94; 7.1 junto à definição na página 128; e a Proposição 4.6.5 junto aos itens na página 50. Na camada diplomática, a página 138 traz 7.4 com o parágrafo 7.4.1, e a página 139 mantém o título da demonstração de 7.4.4 junto aos itens da prova. Na camada corrigida, 7.4 abre a página 139 junto ao texto e ao diagrama. As diferenças de posição entre as camadas foram conservadas e inspecionadas como tais.

## Inspeção visual final: 34 páginas por camada

A amostra comum é formada pelas páginas físicas **1, 2, 3, 4, 5, 6, 9, 11, 17, 21, 26, 28, 39, 43, 44, 50, 52, 62, 66, 71, 80, 85, 94, 114, 126, 127, 128, 138, 139, 157, 158, 159, 162 e 164**. Ela abrange capa, direitos, créditos, sumário inicial, texto matemático distribuído pelas seções, fórmulas, listas, diagramas, bibliografia, índices e sumário histórico.

| Camada | Páginas cobertas | Imagens abertas nesta aprovação | Inspeções anteriores reaproveitadas por imagem idêntica |
|---|---:|---:|---:|
| CURRENT | 34 | 9 | 25 |
| DIPLOMATIC | 34 | 11 | 23 |

**Imagens efetivamente abertas por `view_image` na etapa final:**

- CURRENT: **4, 5, 9, 43, 44, 62, 94, 128 e 138**.
- DIPLOMATIC: **4, 5, 9, 43, 44, 62, 94, 127, 128, 138 e 139**.

As demais páginas da amostra foram examinadas visualmente na etapa anterior. Seu reaproveitamento só foi aceito após coincidência entre o hash recalculado do PNG final, a linha correspondente de `audit/VISUAL_REUSE.tsv`, o hash da imagem no registro anterior de inspeção efetiva e o arquivo de imagem anterior preservado. O registro CURRENT inclui ainda comparação direta dos bytes dos PNGs. **Uma imagem reaproveitada não é apresentada como uma nova abertura ou nova inspeção visual.**

Cada camada tem 33 páginas sem observação de composição e a página 85 com a observação não impeditiva já descrita. Nas páginas novas e nas imagens idênticas anteriormente examinadas não foram observados recortes, glifos ausentes, fórmulas sobrepostas, diagramas truncados ou colisões com os fólios. Os registros individuais qualificam exatamente o que foi visto e o que foi reaproveitado.

Evidências finais:

- `records/visual_current_approved/INSPECTION.tsv` e `records/visual_current_approved/REPORT.md`.
- `records/visual_diplomatic_approved/INSPECTION.tsv` e `records/visual_diplomatic_approved/REPORT.md`.
- `audit/VISUAL_REUSE.tsv` e as renderizações em `audit/visual_final/`.

Os TSVs incluem os hashes dos PDFs e das imagens e a proveniência de cada reaproveitamento. Os registros intermediários de 31 páginas da camada CURRENT e 30 páginas da DIPLOMATIC permanecem preservados.

## Limites da conclusão

A compilação e a varredura de paginação cobrem ambos os documentos inteiros; a inspeção visual final cobre **34 das 164 páginas de cada PDF**. Não se afirma que todas as páginas foram abertas visualmente. A inspeção amostral não é prova de ausência de qualquer defeito fora da amostra e não substitui a revisão de correspondência ao francês, as verificações de fórmulas e referências registradas separadamente, a verificação matemática das demonstrações ou o teste funcional das ligações do PDF.

Os resultados valem para os hashes finais indicados. Uma recompilação ou alteração posterior exige nova identificação dos arquivos e revisão das páginas afetadas; a inspeção anterior só pode ser reaproveitada para imagens cuja identidade tenha sido comprovada.
