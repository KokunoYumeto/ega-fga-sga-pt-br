# EGA III em português brasileiro — entrega concluída

28 de novembro de 2026 · GPT-6 Astra, OpenAI, modo ChatGPT Pro.

## Resultado e alcance

As duas partes de EGA III estão completas nas camadas **CURRENT** (corrigida)
e **DIPLOMATIC** (diplomática). A parte 1 contém o capítulo 0, §§8–13, e o
capítulo III, §§1–5, com aberturas, notas editoriais, bibliografia e índices.
A parte 2 contém os §§6–7 e toda a matéria final: índices, sumário histórico,
data de recebimento, página branca e erratas. Não há unidade francesa deste
escopo aguardando tradução.

A parte 2 foi traduzida integralmente. A parte 1 foi lida contra o francês,
seção por seção, e revista ou retraduzida quando a redação herdada alterava
hipóteses, ordem, notação ou extensão dos períodos. As variantes entre o
francês corrigido e o diplomático foram transferidas separadamente.

Os quatro leitores são arquivos LaTeX autossuficientes acompanhados dos PDFs.
Cada arquivo foi compilado isoladamente, com duas passagens de pdfLaTeX.
São **358 páginas digitais** ao todo. Os números marginais e dos índices são
históricos; o rodapé numera este PDF. A nota de leitura explica a distinção.

## Compilação e verificação gráfica

| Leitor | Páginas | Erros | Avisos LaTeX/pacotes | Overfull | Underfull |
| --- | ---: | ---: | ---: | ---: | ---: |
| EGA_III1_PTBR_CURRENT | 114 | 0 | 0 | 0 | 2 |
| EGA_III1_PTBR_DIPLOMATIC | 114 | 0 | 0 | 0 | 2 |
| EGA_III2_PTBR_CURRENT | 65 | 0 | 0 | 0 | 3 |
| EGA_III2_PTBR_DIPLOMATIC | 65 | 0 | 0 | 0 | 3 |

Não houve overfull nas compilações iniciais nem nas finais: zero ocorrências
acima de 2 pt e zero acima de 10 pt. Não há glifos ausentes. Os underfull são
diagnósticos de justificação de linhas, não excesso de largura: badness
1102/1325 na parte 1 e 1102/2707/1831 na parte 2. Estão separados dos avisos
LaTeX/pacotes, para não declarar ausência de todo diagnóstico tipográfico.

Foram renderizadas e efetivamente vistas **48 páginas dos PDFs finais**:
15 de cada edição da parte 1 e nove de cada edição da parte 2. A amostra
cobre capa, direitos, créditos, notas, diagramas, fórmulas densas, sumários,
índices e bibliografia. Não se observaram cortes ou sobreposições.
A inspeção inicial detectou três linhas isoladas dos créditos; somente os
espaços entre títulos e itens desse paratexto foram compactados. A fonte
permanece em 9 pt. A inspeção posterior confirmou a correção. **PDF_CHECK.md**
descreve as páginas, observações, limites e registros de imagem.

## Contagens de conteúdo e integridade

| Parte/camada | Prosa francesa¹ | Prosa portuguesa¹ | Trechos matemáticos | Rótulos | Etiquetas | Marcas de página |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 / CURRENT | 47,465 | 46,239 | 10,335 | 667 | 227 | 163 |
| 1 / DIPLOMATIC | 47,233 | 46,011 | 10,289 | 667 | 227 | 163 |
| 2 / CURRENT | 25,353 | 24,712 | 5,211 | 173 | 142 | 87 |
| 2 / DIPLOMATIC | 25,351 | 24,710 | 5,211 | 173 | 142 | 87 |

¹ Palavras conforme scripts/tex_audit.py: fora de fórmulas e comentários,
sem comandos ou identificadores; formas com hífen ou apóstrofo contam como
uma palavra. A parte 2 corrigida soma **25.353 palavras francesas** por esse
critério. A estimativa de aproximadamente 26.400 no pedido usa outro
critério; não foi usada como limite de tradução. Os arquivos franceses
inteiros estão cobertos por intervalos disjuntos em MAPA.tsv e
TRADUCCION.tsv. As contagens locais dos revisores foram mantidas como
histórico; as tabelas centrais são a consolidação de referência.

Todos os trechos matemáticos seguem exatamente o TeX da respectiva camada
francesa, exceto palavras traduzidas dentro de caixas de texto matemático:
21 trechos na parte 1 e dez na parte 2, por camada. Rótulos, etiquetas,
marcas de página, todos os ambientes e chaves de hiperreferência também
concordam integralmente. Resultados completos: records/final_audit/.

Títulos bibliográficos originais e as duas grafias francesas que são o
objeto literal de uma errata permanecem como tais; não são prosa matemática
omitida. Os operadores matemáticos conservam a forma da fonte. A nota
herdada “[Trad.] Estes quatro últimos capítulos nunca foram publicados.”
permanece nas duas edições da parte 1.

## Registros e decisões

| Registro | Linhas de dados |
| --- | ---: |
| CAMBIOS.tsv | 3,526 |
| HECHO_REVISADO.tsv | 110 |
| GLOSARIO_REGISTRO.tsv | 113 |
| ESTANDAR_APLICADO.tsv | 30 |
| CHECK_EVENTS.tsv | 1,320 |
| MAPA.tsv | 200 |
| TRADUCCION.tsv | 200 |

CAMBIOS.tsv contém 3,526 registros: 3,419
de cotejo próprio, 100 de padrão e 7 de montagem.
São blocos antes/depois ou decisões localizadas, e não uma contagem de erros
matemáticos independentes. Os registros de montagem incluem os mestres
expandidos e o preâmbulo; alguns campos TSV são longos. Leitores CSV devem
permitir campos maiores que 128 KiB.

HECHO_REVISADO.tsv contém 108 vereditos de cotejo e dois registros de escopo.
As listas anteriores têm 6.586 e 3.506 entradas; nenhuma se refere às
unidades francesas deste trabalho. Elas permanecem inalteradas.
records/root/HAND_LIST_SCOPE.tsv documenta a triagem pelos arquivos-fonte.

O padrão foi verificado nos 32 arquivos canônicos: **161 ocorrências herdadas
por edição resolvidas**, zero resíduos e zero pendências contextuais. As
sete linhas portuguesas do APPLY_PLAN foram auditadas nas duas camadas,
além de oito regras adicionais. A reversão da revisão b foi respeitada:
“suave”, nunca a instrução superada de passar suave para liso. O inventário
do dry-run e os contextos lidos estão em records/standard/.

As quatro exceções, duas por camada, são legítimas: a expressão latina
ipso facto e recobrimento étale, cujo francês é revêtement. Intègre usa
“íntegro”, conforme o glossário mais recente; intégral, como em fecho
integral, conserva sua distinção. As propostas low/held não foram impostas;
os lugares pertinentes de anneau de valuation estão listados individualmente.
Não ocorre schéma en groupes.

Entre os casos substantivos do cotejo estão a dependência “somente do ideal”
em III.1.1.6; as camadas distintas de III.2.2.4, III.2.2.5(iii) e III.3.4.4;
as hipóteses de III.4.4.9; o talo em III.4.3.5; e a restauração de passagens
comprimidas ou acrescidas na redação herdada. Os registros distinguem uma
correção de tradução de uma diferença legítima entre as fontes francesas.

## Natureza das verificações

CHECK_EVENTS.tsv registra 1,116
eventos de transporte como contexto, 151
de uso e reconferência e 53 de
computação/certificação de integridade textual ou composição. Não há alegação
de prova independente nem de verificação dirigida das demonstrações
matemáticas. Cada evento identifica o que foi efetivamente verificado.

## Organização do pacote

- **tree/worktree/pt_BR/CURRENT/** e **DIPLOMATIC/**: as 32 unidades canônicas.
- **tree/repo/editions/**: os quatro mestres completos no layout de edições.
- **tree/repo/sources/**: fontes correntes das duas partes e seus mestres.
- **readers/**: os quatro TeX independentes e os quatro PDFs finais.
- **assembly/**: preâmbulo, direitos, créditos, nota e bibliografia composta.
- **records/**: cotejos, variantes, auditorias, revisões visuais e checkpoint.
- **logs/initial/** e **logs/final/**: logs sanitizados e relatórios de build.
  **logs/setup/** documenta diagnósticos de preparação resolvidos.
- **pdf_check/**: as 48 imagens efetivamente vistas dos PDFs finais.
- **scripts/**: ferramentas de tradução protegida, cotejo e montagem.

Os anexos franceses, os padrões e as obras fora de EGA III não são
reproduzidos como arquivos-fonte. CREDITOS.md preserva os créditos herdados
com seus alcances e versões. Os direitos solicitados aparecem literalmente
em cada leitor. A tradução e as correções são identificadas como
**AI-translated** e **AI-produced corrections**. Os links relativos históricos
aos arquivos ATTRIBUTION são preservados como registro do repositório; os
respectivos textos estão incorporados e os URLs públicos das fontes foram
mantidos, sem que a compilação dependa daqueles links.

## Como recompilar

Em um TeX Live padrão, dentro da pasta do leitor escolhido:

    pdflatex -interaction=nonstopmode -halt-on-error EGA_III1_PTBR_CURRENT.tex
    pdflatex -interaction=nonstopmode -halt-on-error EGA_III1_PTBR_CURRENT.tex

Troque o nome pelo leitor desejado. Nenhum anexo, imagem externa, arquivo
bibliográfico ou fonte tipográfica privada é necessário. Os pacotes incluem
Latin Modern, babel, amsmath/amssymb, mathrsfs, XY-pic, tikz-cd, geometry,
marginnote, microtype, hyperref/bookmark, xurl e adjustbox.

Para remontar e compilar todos os leitores a partir da raiz deste pacote:

    python scripts/assemble_readers.py --export-tree
    python scripts/build_readers.py

O segundo script usa Python 3 e PyMuPDF para contar páginas; o build LaTeX
direto não depende de Python. render_pdf_check.py produz as imagens.
final_audit.py, standard_audit.py --final, final_records.py e
consolidate_records.py regeneram registros quando os anexos descompactados
estão disponíveis como pasta input/ ao lado deste pacote. Scripts por seção
conservam os segmentos portugueses e a proteção da notação. Os antigos pontos
de entrada de alinhamento automático rejeitado estão desativados; seu
histórico é explicitamente exploratório.

O ambiente desta execução exigiu reconstruir bases TeX e mapas a partir dos
pacotes já instalados. A reparação está no script e em OPEN_DECISIONS.md;
os leitores não dependem desses temporários. A reconstrução da bibliografia
herdada conservou um aviso BibTeX de páginas ausentes na entrada IV32;
o leitor incorpora o resultado composto e não executa BibTeX.

## Checkpoint e conclusão

O checkpoint 01 foi salvo ao completar aproximadamente 45 minutos de trabalho,
com as traduções, quatro PDFs e registros então escritos. Seu nome, hash e
identificador persistente constam de records/root/CHECKPOINTS.tsv.
Não foi sobrescrito, renomeado nem incluído como ZIP dentro desta entrega.
Todos os seus arquivos documentais e de entrega estão presentes nesta versão,
com as consolidações finais. Não há unidade de tradução ou cotejo pendente.
