# EGA IV, segunda parte — português brasileiro

## Entrega concluída

Esta entrega contém a tradução integral dos **§§2–7 de EGA IV, segunda parte**, com a bibliografia, os índices de notações e de termos e o sumário, nas camadas **corrente** e **diplomática**. Foram completados os trechos ausentes, revistos os trechos portugueses herdados, reconciliadas as listas anteriores, aplicado o padrão terminológico e montados dois leitores LaTeX autossuficientes. Cada PDF final tem **164 páginas**, compila sem erros e não apresenta nenhuma caixa excedente no log.

O trabalho foi encerrado em **28 de novembro de 2026**, por GPT-6 Astra, OpenAI, ChatGPT Pro mode. O parâmetro de esforço desta execução não foi exposto. O português é **AI-translated**; as correções são **AI-produced corrections**. As atribuições humanas e de IA herdadas, seus âmbitos, versões e links permanecem no front matter dos dois leitores. O parágrafo de direitos prescrito foi preservado literalmente, com 780 caracteres Unicode.

## Abrir os leitores

| Camada | PDF final | LaTeX autossuficiente |
|---|---|---|
| Corrente | [EGA_IV2_PTBR_CURRENT.pdf](readers/current/EGA_IV2_PTBR_CURRENT.pdf) | [EGA_IV2_PTBR_CURRENT.tex](readers/current/EGA_IV2_PTBR_CURRENT.tex) |
| Diplomática | [EGA_IV2_PTBR_DIPLOMATIC.pdf](readers/diplomatic/EGA_IV2_PTBR_DIPLOMATIC.pdf) | [EGA_IV2_PTBR_DIPLOMATIC.tex](readers/diplomatic/EGA_IV2_PTBR_DIPLOMATIC.tex) |

Cada arquivo `.tex` contém o texto inteiro, as definições de base e os ajustes do leitor. Não precisa de um arquivo francês, de outra unidade da árvore ou de um preâmbulo local separado para compilar. Os dois arquivos em `tree/repo/editions/` são cópias idênticas dos respectivos leitores LaTeX.

## Cobertura e contagens

| Item | Corrente | Diplomática | Total ou observação |
|---|---:|---:|---|
| Unidades portuguesas herdadas | 109 | 71 | 180 |
| Unidades finais | 152 | 152 | 304 |
| Unidades de tradução nova | 43 | 43 | 86 |
| Contrapartes diplomáticas antes ausentes | 0 | 38 | 38, derivadas do português herdado e cotejadas com a fonte diplomática |
| Arquivos novos registrados em `TRADUCCION.tsv` | 43 | 81 | 124 |
| Blocos numerados da fonte | 581 | 581 | Mesma sequência da fonte correspondente |
| Palavras nas unidades de tradução nova | 62.683 | 62.620 | Não inclui as contrapartes derivadas |
| Palavras nas 38 contrapartes completadas | 0 | 4.070 | Categoria separada no registro |
| Palavras em todos os arquivos de `TRADUCCION.tsv` | 62.683 | 66.690 | Soma das duas categorias anteriores |
| Palavras no corpo português integral | 83.279 | 83.216 | Sem o front matter editorial |
| Palavras na fonte francesa pelo mesmo algoritmo | 85.178 | 85.116 | Medida lexical comparável à linha anterior |

O algoritmo de palavras retira comentários, matemática e comandos estruturais, conserva as palavras textuais dentro de `text`/`mbox` e conta sequências de letras Unicode com hífen ou apóstrofo internos. Não é uma contagem de tokens TeX nem a estimativa de 92.800 palavras mencionada no pedido. A implementação está em `scripts/consolidate_records.py`; o método está também em `OPEN_DECISIONS.md`, D10.

`MAPA.tsv` contém **650 lugares**: 1 abertura de capítulo, 6 seções, 58 subseções, 581 blocos numerados e 4 partes de matéria final. Seus intervalos cobrem contiguamente as **18.542 linhas** da fonte corrente, sem lacuna nem sobreposição. A fonte diplomática tem **18.536 linhas**. A ordem das 152 unidades está em `audit/ASSEMBLY_ORDER.json`.

## Insumos, alterações e decisões anteriores

Os quatro manifestos fornecidos tiveram seus **821 registros** verificados por tamanho e SHA-256, sem divergência. O conjunto `GLOSSARIO_pt-BR_20261119` não continha manifesto; essa ausência está registrada, sem atribuir-lhe um manifesto inventado. A origem francesa é a versão fornecida `ega-fr-2026-11-15`. Caminhos e hashes das duas fontes constam de `audit/FINAL_VALIDATION.json`; o inventário verificado está em `audit/INPUT_VERIFICATION.tsv`.

| Registro | Resultado final |
|---|---|
| `CAMBIOS.tsv` | 950 ocorrências, em 192 arquivos: 516 `own comparison`, 416 `standard`, 14 `assembly`, 4 `respelling` |
| Unidades portuguesas herdadas | 143 alteradas e 37 conservadas; todas as alteradas têm registro |
| `HECHO_REVISADO.tsv` | 509 itens: 273 HAND correntes, 226 HAND diplomáticos e 10 RESPELL |
| Veredictos anteriores | 499 `already in`, 2 `carried`, 8 `does not apply to a translation`, todos com razão |
| `ESTANDAR_APLICADO.tsv` | 7 linhas do plano, com contagem encontrada, alterada e pendente por linha |
| `GLOSARIO_REGISTRO.tsv` | 156 registros; inclui 72 ocorrências individuais da família de valoração/valuação, 36 por camada |

Os 499 HAND já tinham disposição admitida na execução anterior. Foram reconciliados com a fonte fornecida, inclusive os casos em que a notação da correção antiga foi posteriormente substituída. Das dez propostas RESPELL, duas restauram vírgulas de frase fora das fórmulas e foram aplicadas às duas camadas, produzindo quatro alterações. As outras oito restaurariam pontuação dentro de fórmulas ou diagramas que a fonte mais recente não traz. A nota que acompanha RESPELL manda cotejar novamente cada caso; por isso, preservou-se a notação da fonte fornecida. As razões individuais estão no registro, e a decisão comum está em D06 de `OPEN_DECISIONS.md`.

A revisão b do padrão e suas decisões de dúvidas prevaleceram sobre o plano anterior. Entre as escolhas aplicadas estão **planicidade**, **suave**, **pré-esquema**, **sequência exata**, **imagem inversa**, **cobertura** para *recouvrement*, **recobrimento** para *revêtement*, **quase-**, **íntegro** para *intègre* e **inteiro** para *entier*. As decisões `held` ou de baixa confiança não foram impostas. As 72 ocorrências da família de valoração/valuação foram registradas individualmente, conservando a escolha presente na edição.

No passo formal do plano encontraram-se ainda duas ocorrências de planitude/planura, ambas alteradas; as outras seis linhas já tinham zero formas substituíveis nesse momento. Essas contagens não representam o total de revisões terminológicas da execução: as leituras contextuais anteriores e a harmonização final estão nas 416 alterações de tipo `standard`. As **98 propostas** da revisão terminológica global foram listadas antes da edição e aplicadas por lugar, sem alterar fórmulas. O controle final encontrou **zero ocorrências das formas proibidas procuradas pelo script**. O alcance exato do controle está em `scripts/apply_standard.py` e `scripts/validate_delivery.py`.

## Integridade editorial e alcance matemático

| Controle integral, contra a fonte da própria camada | Corrente | Diplomática |
|---|---:|---:|
| Trechos matemáticos comparados | 18.865 | 18.851 |
| Divergências matemáticas não autorizadas | 0 | 0 |
| Rótulos, páginas antigas, tags e alvos de leitor | 1.086 | 1.086 |
| Comandos de início/fim de ambientes | 2.300 | 2.300 |
| Referências numéricas fora de matemática e chaves de rótulos | 2.973 | 2.972 |
| Comandos de ênfase `emph` | 1.602 | 1.603 |
| Comandos `textbf` | 514 | 516 |
| Comandos `textit` | 13 | 13 |
| Comandos `textup` | 936 | 936 |
| Notas de rodapé | 7 | 6 |

Por camada, todas as diferenças literais em matemática se limitam a **cinco trechos com palavras traduzidas dentro de `text`** e **dois trechos com diferença apenas de espaço/quebra de linha**. Os demais tokens matemáticos coincidem literalmente. A diplomática conserva as leituras próprias de sua fonte, inclusive suas diferenças em relação à corrente. A montagem do corpo dos leitores coincide integralmente com as unidades entregues; o bloco de macros de base foi incorporado sem mudança de conteúdo.

`CHECK_EVENTS.tsv` contém **1.294 eventos**: 1.263 de transporte como contexto sem falha encontrada, 15 de verificação pontual de prova, 10 de uso e nova conferência nesta execução e 6 de refutação. Os dez eventos vinculados a RESPELL descrevem a conferência editorial realmente feita. Dos 581 blocos numerados, **577 têm a chave principal diretamente no registro e quatro são localizados por passos subordinados explícitos**. Não se ampliou o alcance desses eventos para preencher artificialmente uma chave de prova inteira.

As seis linhas de refutação dizem respeito a **três afirmações auxiliares distintas**, examinadas em duas passagens: a alegação de projetividade sobre A em 2.5.8.7, a descrição sem localização do quociente em 5.12.9 e a nilpotência uniforme do ideal em 5.13.2. Os contraexemplos e os enunciados refinados estão em `records/targeted_review/REVIEW.md`, com identificadores próprios. O texto dos autores foi preservado; essas observações não foram inseridas como correções silenciosas. Uma suspeita sobre a remissão 2.7.1(xvi) a (xv) foi retirada depois da conferência do argumento nas fibras.

**Tradução e cotejo editorial não certificam demonstrações.** Não foi feita uma prova independente de todos os resultados do volume. Os eventos matemáticos têm apenas o alcance indicado em suas linhas e pareceres. `records/final_review/REVIEW.md` documenta a conferência independente de cobertura, montagem, créditos e coerência dos registros.

## Compilação e inspeção dos PDFs

| Resultado da terceira passagem final | Corrente | Diplomática |
|---|---:|---:|
| Páginas físicas | 164 | 164 |
| Erros de compilação | 0 | 0 |
| Caixas `overfull` | 0 | 0 |
| Caixas acima de 2 pt ou de 10 pt | 0 | 0 |
| Maior excesso | 0 pt | 0 pt |
| Avisos `Marginpar ... moved` | 9 | 9 |
| Avisos `underfull` | 1 | 1 |
| Páginas na amostra visual final | 34 | 34 |
| Candidatos a título isolado na varredura de todas as páginas | 0 | 0 |

O único `underfull` fica no trecho 5.10.16(iii), página física 85: espaçamento aberto, legível, sem corte nem sobreposição. Os avisos de margem referem-se ao posicionamento dos marcadores de páginas antigas. A passagem estável não apresenta referências indefinidas, rótulos duplicados ou avisos de fontes.

A primeira versão estável tinha 162 páginas e já não tinha caixas excedentes, mas a inspeção visual encontrou títulos e rótulos isolados no pé da página. As correções foram feitas exclusivamente no preâmbulo e nas definições de apresentação do leitor. A solução final reserva espaço para rótulos de enunciados e demonstrações, respeitando a ligação entre títulos e o parágrafo seguinte. A amostra final abrange abertura, fórmulas, diagramas, seções intermediárias e matéria final. Foram abertas nesta última etapa 9 novas imagens correntes e 11 diplomáticas; as outras 25 e 23 têm identidade de bytes comprovada com imagens já examinadas e preservadas. A varredura textual de todas as páginas complementa a inspeção visual por amostragem, sem substituí-la.

Os logs, as imagens e os pareceres das etapas anteriores foram preservados e identificados como históricos. O relatório definitivo é [PDF_CHECK.md](PDF_CHECK.md), com as páginas e os hashes finais. `audit/BUILD_FINAL.json`, `audit/PAGINATION_SCAN_FINAL.json` e `records/visual_*_approved/` identificam a versão aprovada.

## Recompilar e auditar

Para recompilar, basta uma instalação padrão de **TeX Live com pdfLaTeX** e os pacotes declarados no preâmbulo: fontes Latin Modern/T1, Babel português, AMS, mathrsfs, XY-pic, tikz-cd, geometry, hyperref, microtype, xurl, needspace e etoolbox. O idioma usa `brazil.ldf` quando disponível e a importação `portuguese-br` de Babel como alternativa. Nenhuma dependência local da máquina desta execução é exigida pelo leitor.

Dentro da pasta da entrega:

```bash
python scripts/assemble_readers.py
python scripts/build_readers.py
```

O primeiro comando recompõe os leitores a partir das unidades e dos dois modelos entregues. O segundo copia somente cada `.tex` para uma pasta de compilação e executa **três passagens** de pdfLaTeX; usa também `pdfinfo`, do Poppler, para registrar as páginas. Para compilar sem Python ou Poppler, execute três vezes `pdflatex -interaction=nonstopmode -halt-on-error EGA_IV2_PTBR_CURRENT.tex` dentro de `readers/current/`, ou o comando equivalente no diretório diplomático.

Os scripts usados estão em `scripts/`. Seus principais pontos de entrada são:

- `assemble_readers.py`, `reader_preamble.tex` e `frontmatter.tex`: montagem e apresentação dos leitores.
- `build_readers.py`: compilação em três passagens, resumo dos avisos e logs com caminhos privados removidos.
- `scan_pdf_pagination.py`: busca de candidatos a títulos isolados, com PyMuPDF; a renderização das amostras usou `pdftoppm`, do Poppler.
- `tex_audit.py` e `validate_delivery.py`: integridade de matemática, estrutura, referências, registros, direitos e montagem.
- `reconcile_previous.py`: reconciliação de HAND e RESPELL.
- `apply_standard.py`, `global_term_review.py` e `apply_term_review.py`: aplicação e conferência do padrão e das decisões contextuais.
- `consolidate_records.py`: consolidação dos registros e contagens lexicais.
- `package_result.py`: manifestos de entrega, checkpoints temporizados e ZIP final com teste de CRC.

Os demais scripts preservam as etapas de mapeamento, revisão e derivação de cada seção. Os scripts históricos de transformação e de comparação francesa exigem os insumos originais fornecidos, organizados sob uma pasta `input/`; não são necessários para compilar os leitores. A auditoria final aceita essa localização por `python scripts/validate_delivery.py --inputs ../input`. Esses scripts documentam operações já aplicadas; não é necessário repetir a sequência de transformação para usar a edição.

## Organização, histórico e integridade do pacote

- `tree/worktree/pt_BR/CURRENT/EGA_IV2/` e `tree/worktree/pt_BR/DIPLOMATIC/EGA_IV2/`: a árvore integral das unidades desta parte.
- `tree/repo/editions/EGA_IV2_current/` e `tree/repo/editions/EGA_IV2_diplomatic/`: edições LaTeX montadas.
- `readers/`: os dois leitores finais, cada um em `.tex` e PDF.
- Os sete TSV de conteúdo na raiz e `OPEN_DECISIONS.md`: mapa, alterações, tradução, revisões anteriores, glossário, padrão, eventos e decisões de execução. `DELIVERY_MANIFEST.tsv` é o inventário adicional de integridade.
- `records/`: leituras, decisões locais, inspeções e pareceres, incluindo as delimitações das verificações.
- `audit/`: insumos verificados, contagens, comparações, logs, versões históricas de PDFs e imagens examinadas.
- `scripts/`: programas e modelos usados no trabalho.

O checkpoint 01 foi salvo após 45 minutos de trabalho, com nome próprio e sem incorporar outro ZIP. Seu recibo está em `audit/CHECKPOINTS.tsv`. Esta entrega conserva os resultados e a documentação daquele estado, atualizados ou identificados como históricos; não incorpora o próprio checkpoint. Nenhum arquivo francês, scan, pacote recebido ou documento de referência integral foi copiado para o ZIP. As unidades portuguesas herdadas pertencentes à edição estão incluídas porque são parte expressamente solicitada da entrega.

`DELIVERY_MANIFEST.tsv` registra caminho relativo, tamanho e SHA-256 de cada arquivo do pacote, exceto o próprio manifesto. `audit/FINAL_VALIDATION.json` registra o resultado dos controles finais e os hashes dos leitores. Caminhos locais privados e endereços de e-mail foram excluídos dos leitores e registros.
