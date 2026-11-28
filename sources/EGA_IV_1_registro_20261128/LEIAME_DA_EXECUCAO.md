# EGA IV, primeira parte — tradução brasileira completa

**Concluído em 28 de novembro de 2026:** capítulo 0, §§14–23, e capítulo IV, §1, nas camadas corrente e diplomática, incluindo preliminares, introduções, notas, bibliografia, índices e sumário. Os dois leitores compilam isoladamente e passam a conferência do PDF documentada em `PDF_CHECK.md`.

A edição corrente acompanha o francês corrigido fornecido. A diplomática conserva as leituras de sua própria fonte, inclusive as diferenças com efeito em português. Os títulos bibliográficos permanecem na língua de publicação, como referências bibliográficas; isso não representa prosa autoral deixada por traduzir.

## Texto e cobertura

| Medida | Corrente | Diplomática | Total |
|---|---:|---:|---:|
| Agregados correspondentes aos arquivos franceses | 12 | 12 | 24 |
| Unidades herdadas cotejadas | 151 | 151 | 302 |
| Unidades novas | 496 | 496 | 992 |
| Unidades entregues na árvore | 647 | 647 | 1.294 |
| Palavras de prosa da edição | 80.635 | 80.585 | 161.220 |
| Palavras de prosa em unidades novas | 63.071 | 63.022 | 126.093 |
| Regiões matemáticas preservadas e comparadas | 18.769 | 18.755 | 37.524 |
| Ambientes numerados de enunciado | 631 | 631 | 1.262 |
| Comandos label | 1.023 | 1.023 | 2.046 |
| Alvos adicionais EGAReaderTarget | 4 | 4 | 8 |
| Marcadores oldpage | 255 | 255 | 510 |
| Páginas físicas do PDF | 185 | 185 | 370 |

Os 12 arquivos por camada cobrem 11 seções principais: dez seções do capítulo 0 e uma do capítulo IV; o §19 é dividido em dois arquivos franceses. As contagens de palavras usam o contador de prosa de `scripts/project.py`, que exclui as regiões matemáticas e remove comandos e comentários específicos. Não são diretamente comparáveis a uma estimativa que conte TeX ou matemática como palavras. A discriminação por arquivo está em `records/SECTION_COUNTS.tsv`.

Todas as 302 unidades herdadas foram cotejadas com a fonte apropriada. Seus nomes foram conservados; diferenças de texto, notação e montagem ficam em `CAMBIOS.tsv`. A comparação ordenada das 24 traduções com o francês conferiu regiões matemáticas, rótulos, marcadores de página, ambientes, números de enunciados e alvos de referência. Palavras de prosa dentro de comandos textuais em matemática são traduzidas; a notação é preservada. Os comandos de ênfase e notas também conservam sua sequência. Evidências: `records/NOTATION_CHECK.tsv` e `records/EMPHASIS_NOTES_CHECK.tsv`.

A leitura editorial foi complementada por uma busca de sequências literais de sete palavras comuns ao francês e ao português. As coincidências remanescentes são referências bibliográficas e abreviações examinadas em contexto. Esse teste não é apresentado como prova automática da qualidade da tradução. Registro: `records/PROSE_LITERAL_SCAN.json`.

## Registros de alterações, correções e padrão

| Registro | Contagem e resultado |
|---|---|
| MAPA.tsv | 1.416 lugares, todos traduzidos e comparados |
| TRADUCCION.tsv | 992 unidades novas, com fonte, intervalo e palavras |
| CAMBIOS.tsv | 1.205 blocos de diferenças nos 302 arquivos herdados |
| HECHO_REVISADO.tsv | 759 entradas únicas: 652 HAND e 107 RESPELL, todas com veredito |
| ESTANDAR_APLICADO.tsv | 46 linhas com achados, mudanças e pendências motivadas |
| GLOSARIO_REGISTRO.tsv | 160 linhas de decisões, testemunhos e lugares |
| STANDARD_DRY_RUN.tsv | 1.656 ocorrências examinadas antes ou no cotejo da normalização |
| STANDARD_TERM_ALIGNMENT.tsv | 408 verificações de alinhamento terminológico |
| CHECK_EVENTS.tsv | 2.027 eventos com seu tipo efetivo |

Os 1.205 blocos de `CAMBIOS.tsv` têm classificação principal: 697 de montagem, 302 de cotejo próprio, 130 de padrão e 76 de correção transportada. Um bloco pode reunir mais de uma alteração; a classificação não é uma contagem de novas correções matemáticas. Não houve mudança adicional classificada como respelling, pois as propostas válidas aplicáveis já estavam presentes no resultado cotejado.

Das 652 entradas HAND, o estado anterior registrava 468 como aplicadas e 184 como já presentes. Nesta execução todas foram verificadas: 227 por contexto português literal, 414 por contexto traduzido, seis por realocação de cabeçalho e cinco por leitura antiga superada. As 414 verificações por contexto correspondem a 210 mudanças francesas distintas, presentes nas camadas pertinentes. Não restou HAND sem resolução.

Os vereditos finais das 759 entradas são **667 “already in” e 92 “does not apply to a translation”**, cada qual com motivo. “Already in” descreve a presença verificada no resultado final; não afirma que toda ocorrência já estivesse correta na entrada original. As mudanças efetivas estão em `CAMBIOS.tsv`. Entre as 107 entradas RESPELL, 15 grafias já estavam presentes e 92 não se aplicam à fonte autorizada ou à tradução: incluem alterações antigas entre K e R, pontuação matemática e 14 fusões indevidas de comando com algarismos romanos. Não se alterou a fonte atual para reproduzir um estado ultrapassado.

O padrão revisado prevalece sobre a versão antiga do plano. Em particular, usa-se “suave”, inclusive “formalmente suave”. A auditoria não deixou formas substituíveis nem lugares de registro impessoal pendentes. Os sete primeiros itens lexicais automáticos do APPLY_PLAN encontraram zero ocorrências substituíveis no texto herdado; seus registros não inventam mudanças. Entre os ajustes documentados por camada estão 57 ocorrências de “finitamente gerado” para “de tipo finito”, 14 de “domínio de integridade” para “íntegro”, três de “grupo comutativo” para “grupo abeliano” e 59 correções de registro impessoal.

As decisões held/low não foram transformadas em uma normalização geral. Há 40 ocorrências registradas sobre valuation: 36 novas com “valoração” provisório e reversível, duas herdadas com “valoração” e duas herdadas com “valorização”. “Schéma en groupes” não ocorre neste texto; seus dois registros de camada indicam não aplicabilidade. Os testemunhos e a regra comum estão em `GLOSARIO_REGISTRO.tsv` e `OPEN_DECISIONS.md`. As decisões terminológicas finais estão discriminadas em `records/STANDARD_AUDIT.md` e `records/STANDARD_AUDIT_SUMMARY.json`.

## Leitores, erros e avisos

| Resultado final, por leitor | Corrente | Diplomática |
|---|---:|---:|
| Passos de pdfLaTeX | 3 | 3 |
| Erros / referências indefinidas | 0 / 0 | 0 / 0 |
| Overfull hbox / vbox | 0 / 0 | 0 / 0 |
| Caixas acima de 2 pt / 10 pt | 0 / 0 | 0 / 0 |
| Underfull hbox / vbox | 2 / 0 | 2 / 0 |
| Avisos LaTeX/package | 14 | 14 |
| Páginas finais vistas na amostra visual | 41 | 38 |
| Compilação isolada e identidade de texto/paginação | aprovada | aprovada |

Os 14 avisos são 12 reposicionamentos de marginais e dois avisos de hyperref sobre delimitadores matemáticos no marcador do título de 18.3. Não há aviso de caractere ausente nem de referência por resolver. A primeira composição completa também tinha zero caixas salientes; não havia página acima de 10 pt. A revisão visual de **79 páginas finais** levou ao fechamento dos ajustes de créditos, cabeçalhos e espaçamento de 18.5.3, todos restritos aos leitores. O corpo autoral não foi modificado por esses ajustes. As imagens, observações, hashes e logs constam de `PDF_CHECK.md` e dos registros por ele indicados.

## Como compilar

Cada diretório de `readers/` é autossuficiente quanto às fontes entregues: o arquivo principal incorpora todo o texto e depende apenas de `preamble-base.tex` e `reader-layout.tex`, que o acompanham. Em uma instalação de TeX Live com os pacotes usuais e suporte a português, entrar no diretório do leitor e executar três vezes:

```sh
pdflatex -interaction=nonstopmode -halt-on-error EGA_IV1_PTBR_current.tex
```

Para a edição diplomática, usar `EGA_IV1_PTBR_diplomatic.tex`. Os diretórios correspondentes em `tree/repo/editions/` contêm as mesmas três fontes e também podem ser compilados isoladamente. Não é preciso o pacote francês, o repositório português antigo ou os registros de trabalho para compilar os leitores.

Para recompilar ambos por script a partir da raiz desta entrega:

```sh
python3 scripts/build_readers.py --stage rebuilt --passes 3
```

`scripts/assemble_readers.py` recompõe as fontes únicas a partir de `sections/` e dos componentes editoriais. `scripts/verify_standalone.py` verifica a compilação a partir de três fontes por leitor. O pequeno reparo privado exigido pela instalação incompleta do ambiente está documentado em `records/agent_21_22/TEXLIVE_ENVIRONMENT.md`; não é requisito de uma instalação normal de TeX Live e seus pacotes baixados não acompanham esta entrega.

## Organização e scripts

- `tree/worktree/pt_BR/{CURRENT,DIPLOMATIC}/EGA_IV1/`: todas as 1.294 unidades e seus arquivos de montagem.
- `tree/repo/editions/`: as duas edições com fontes únicas compiláveis; `tree/repo/CREDITS_IV1.md` conserva o catálogo de procedência e escopos.
- `readers/`: PDFs finais, fontes únicas e as duas dependências de cada leitor.
- `sections/`: 24 agregados portugueses na ordem dos arquivos franceses.
- `editorial/`: créditos e material de abertura; `records/`: evidências de cotejo, rascunhos portugueses recuperáveis, logs públicos e imagens inspecionadas.
- `DELIVERABLE_MANIFEST.tsv`: inventário dos arquivos entregues com bytes e SHA-256, exceto o próprio manifesto, para evitar autorreferência.

Scripts principais: `initialize.py` (manifestos e mapa inicial), `split_tree.py` (unidades e mapa), `audit_changes.py` (diferenças herdadas), `verify_notation.py` (notação e estrutura), `prose_audit.py` (triagem literal e sequência de ênfases/notas), `audit_standard.py` (padrão e glossário), `normalize_union.py` (normalização lexical registrada), `collect_check_events.py` (eventos), `assemble_readers.py` (montagem), `build_readers.py` (compilação e logs), `render_pdf_review.py` (amostra renderizada), `pdf_heading_screen.py` (triagem de cabeçalhos), `verify_standalone.py` (compilação isolada), `finalize_reports.py` (consolidação de observações já realizadas) e `package_result.py` (empacotamento). Os roteiros de reconstrução da tradução principal e os roteiros históricos específicos estão preservados com seus registros.

Os scripts de cotejo com a entrada original esperam os pacotes fornecidos descompactados em um diretório `inputs/` irmão da raiz desta entrega. Isso se aplica à reprodução das auditorias comparativas, não à compilação dos leitores. Os quatro manifestos fornecidos foram conferidos: 843 entradas, sem divergência. Uma comparação adicional com 850 arquivos de entrada encontrou somente as quatro cópias necessárias do preâmbulo tipográfico, autorizadas pela exigência de compilação autossuficiente; não foram incluídas cópias das fontes francesas ou dos demais volumes.

## Eventos matemáticos e duas dificuldades da transcrição

Os 2.027 eventos distinguem rigorosamente tradução e prova: 1.258 enunciados transportados como contexto sem falha encontrada; 762 usos reconferidos nesta execução, dos quais 759 são verificações textuais dos registros históricos; três verificações direcionadas de prova; duas refutações com identificador de refinamento; duas demonstrações independentes. Traduzir ou comparar tokens TeX não é contado como verificar uma demonstração.

Foram documentadas duas dificuldades nos enunciados da **transcrição fornecida**, cujas leituras foram conservadas nas duas traduções:

- **0.19.10.3(i):** a projeção de um produto de dois corpos iguais sobre um fator fornece um homomorfismo sobrejetivo formalmente suave que não é bijetivo. O refinamento registrado acrescenta a hipótese de núcleo nilpotente. Argumento e alcance: `records/agent_19_20/NOTA_19_10_3.md`.
- **0.22.2.6:** a classificação literal por dimensão requer a hipótese de completude. A localização do anel de polinômios racionais em (t) e o anel de séries formais racionais dão o contraexemplo registrado; o refinamento restringe a classificação às álgebras completas. Argumento e alcance: `records/agent_21_22/SOURCE_ISSUE_22_2_6.md`.

O impresso original não foi consultado; não se lhe atribuem esses problemas sem essa conferência. As notas são externas ao texto dos autores. A entrega não afirma que todas as demonstrações do volume tenham sido verificadas.

## Créditos, direitos e privacidade

A tradução portuguesa, as correções e a composição são produzidas por IA: GPT-6 Astra, OpenAI, ChatGPT Pro mode. O ajuste de esforço desta execução não é exposto e não foi inventado. Foram conservados os créditos históricos aos modelos anteriores, à conferência francesa, ao padrão e aos glossários, além de todos os nomes, versões, links e escopos humanos herdados: tradução inglesa de ryankeleti/ega e seus colaboradores, FGA de Tim Hosgood e as contribuições editoriais dos demais volumes catalogados. O texto português não é atribuído aos tradutores humanos das fontes inglesas. O catálogo e a auditoria estão em `tree/repo/CREDITS_IV1.md` e `records/agent_21_22/CREDITS_AUDIT.json`.

A declaração de direitos exigida está integralmente na abertura de cada leitor. Os registros públicos usam caminhos relativos e não reproduzem endereços de correio eletrônico ou caminhos pessoais. Os achados concretos da auditoria de entrega foram resolvidos e reconferidos; o relatório mantém o histórico sem ocultar os achados. Evidências: `records/agent_19_20/DELIVERY_AUDIT.md` e `records/FINAL_VALIDATION.json`.

Um checkpoint integral foi preservado no intervalo de 45 minutos exigido. O ZIP final contém os entregáveis atualizados e toda a documentação de trabalho retida, sem incorporar o ZIP anterior nem os arquivos de entrada. `records/RUN.json` conserva os horários e a identificação da execução.
