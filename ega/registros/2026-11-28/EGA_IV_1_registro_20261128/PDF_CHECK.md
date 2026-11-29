# Conferência dos leitores — resultado final

Data: 28 de novembro de 2026. As duas edições finais têm **185 páginas físicas cada**: quatro páginas de abertura, incluindo a folha de rosto, e 181 páginas de corpo. Os números marginais e o sumário original preservam a paginação francesa; não são os números físicos dos PDFs.

## Compilação e caixas

| Medida, por leitor | Corrente | Diplomática |
|---|---:|---:|
| Passos finais de pdfLaTeX | 3 | 3 |
| Código de saída | 0 | 0 |
| Erros | 0 | 0 |
| Referências indefinidas ao final | 0 | 0 |
| Mensagens de caracteres ausentes | 0 | 0 |
| Overfull hbox | 0 | 0 |
| Overfull vbox | 0 | 0 |
| Maior saliência medida | 0 pt | 0 pt |
| Caixas acima de 2 pt / 10 pt | 0 / 0 | 0 / 0 |
| Underfull hbox / vbox | 2 / 0 | 2 / 0 |
| Avisos LaTeX/package | 14 | 14 |

Os 14 avisos de cada leitor se dividem em 12 reposicionamentos de marcadores marginais e dois avisos de `hyperref` sobre a retirada dos delimitadores de modo matemático do título de 18.3, que contém uma letra A em modo matemático. A letra permanece no marcador do PDF. Os reposicionamentos são nas páginas lógicas 1, 153, 154 e 173–181. São ajustes de marginais, sem desaparecimento do texto. Os dois avisos underfull dizem respeito à justificação de linhas; não indicam texto que ultrapasse a mancha. Não há aviso final de referências indefinidas ou de nova compilação necessária.

Evidências: `records/build/final/SUMMARY.json`, os logs públicos em `records/build/final/` e `records/STANDALONE_BUILD.json`. Os logs públicos conservam mensagens e contagens, removendo caminhos locais de instalação.

## Situação inicial e ajustes

A primeira compilação integral tinha 183 páginas por leitor, zero erros, zero overfull hbox/vbox e quatro underfull hboxes. **Nenhuma página inicial tinha saliência superior a 10 pt**; o conjunto de páginas obrigatório por esse critério é vazio. Os logs iniciais estão em `records/build/initial/`.

A inspeção inicial e a revisão da composição intermediária motivaram quatro ajustes restritos à montagem e ao preâmbulo dos leitores:

1. Quebra explícita antes das contribuições humanas nos créditos, distribuindo o conteúdo entre as páginas 3 e 4 e eliminando a continuação de apenas três linhas.
2. Reserva de três linhas antes de cabeçalhos de enunciados e demonstrações, evitando rótulos isolados no fim de uma página.
3. Respeito ao estado de proibição de quebra após títulos de seção, por meio de `EGAReaderReserve` e `if@nobreak`. Isso corrige a separação intermediária dos títulos IV.1.3 e IV.1.10 de seu primeiro texto.
4. Alinhamento à esquerda dentro de 18.5.3, cuja fonte contém uma quebra de linha explícita, eliminando o espaçamento excessivo sem modificar a frase ou a fórmula.

O leitor usa papel A4, classe book de 10 pt, margens de 22 mm, Latin Modern, português brasileiro de babel, microtype e composição com emergência de 8 em. A reserva antes dos ambientes é implementada com needspace. Não houve conversão de matemática inline em display nem alteração das fórmulas para caber na página. O corpo autoral é a concatenação exata dos agregados traduzidos; a verificação de identidade está no registro final.

## Inspeção visual efetivamente realizada

Foram vistas **79 páginas físicas dos PDFs finais: 41 da edição corrente e 38 da diplomática**. A amostra cobre a abertura, todos os grandes blocos do texto, fórmulas longas, diagramas, notas, bibliografia, índices e sumário. As páginas foram renderizadas; a inspeção utilizou folhas de contato e imagens individuais nos pontos indicados. Não se declara inspeção visual de todas as 370 páginas.

- **Corrente:** 1, 2, 3, 4, 5, 6, 12, 20, 31, 40, 44, 48, 49, 52, 53, 64, 75, 90, 105, 120, 135, 148, 153, 154, 155, 156, 160, 162, 163, 171, 175, 176, 177, 178, 179, 180, 181, 182, 183, 184, 185.
- **Diplomática:** 1, 2, 3, 4, 5, 6, 12, 20, 31, 40, 44, 48, 49, 64, 75, 90, 105, 120, 135, 148, 153, 155, 156, 160, 162, 163, 171, 175, 176, 177, 178, 179, 180, 181, 182, 183, 184, 185.

Os registros identificam o revisor, a página física, a imagem efetivamente vista, seu SHA-256, o SHA-256 do PDF e a observação. Estão consolidados em `records/PDF_VISUAL_PAGES.tsv`; os registros individuais ficam em `records/root_translation/PDF_VISUAL_REVIEW_FINAL.tsv`, `records/agent_14_18/PDF_VISUAL_REVIEW_FINAL.tsv` e `records/agent_21_22/PDF_VISUAL_REVIEW_FINAL.tsv`. As imagens ficam nos diretórios indicados por cada registro. As revisões iniciais e intermediárias foram preservadas e identificadas como tais.

Na amostra final não foram observados cortes, sobreposições, diagramas quebrados, glifos ausentes ou fórmulas ilegíveis. Os pontos anteriormente assinalados foram reinspecionados: créditos nas páginas 3–4; 14.1.4 na página 6; 18.5.3 na página 49; IV.1.3 nas páginas 162–163; IV.1.10 na página 175. A revisão corrente incluiu ainda a página 53, cujo rótulo de demonstração acompanha o primeiro diagrama.

Uma triagem adicional dos finais das páginas, feita por `scripts/pdf_heading_screen.py`, não deixou candidatos a título órfão (`records/PDF_HEADING_SCREEN.tsv`). Essa triagem textual complementa a amostra visual e não a substitui.

## Compilação isolada

Cada leitor foi copiado para um diretório vazio com exatamente três fontes: o arquivo principal `.tex`, `preamble-base.tex` e `reader-layout.tex`. Três passos de pdfLaTeX produziram novamente 185 páginas, sem erros, caixas salientes, caracteres ausentes ou referências indefinidas. O texto extraído e a paginação coincidem com os PDFs entregues. Evidências: `records/STANDALONE_BUILD.json` e `records/build/standalone/`.

Foi usado pdfLaTeX de TeX Live 2025. A instalação do ambiente de execução exigiu recompor privadamente suas bases e seu formato; essa reparação é documentada em `records/agent_21_22/TEXLIVE_ENVIRONMENT.md`. Uma instalação normal de TeX Live com os pacotes usuais e o suporte ao português não depende desses arquivos privados. Os pacotes de TeX baixados não integram o ZIP. As quatro cópias do preâmbulo necessárias à compilação autossuficiente estão discriminadas no README.

## Identidade dos PDFs finais

| Leitor | SHA-256 |
|---|---|
| Corrente | `c1986c01d74b1c76ff8d0ddebb8cab4a768071fa46fc2be54f846521266922df` |
| Diplomático | `3b6a49230fb49475555c73cb32a5f5aab2bfca506e9806f6792cd9c1a78e1339` |

**Resultado:** os dois leitores passam o limite de aproximadamente 2 pt, a compilação isolada e a inspeção visual amostral registrada.
