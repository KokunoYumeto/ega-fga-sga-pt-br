# Decisões desta execução

## D001 — Árvore completa e exclusão das fontes
A instrução de entregar a árvore portuguesa completa é atendida para EGA I e II, incluindo unidades portuguesas herdadas necessárias aos leitores. Fontes francesas, glossários de entrada, digitalizações e arquivos brutos anexados não serão incluídos. Componentes portugueses herdados são partes expressamente solicitadas da edição; não se incluem os arquivos de EGA III e IV, fora do escopo.

## D002 — Camada diplomática
As fórmulas da nova tradução seguem o francês corrente; na camada diplomática, variantes do francês diplomático que afetam o texto português ou sua notação serão restituídas e registradas. Essa leitura resolve a regra geral da fonte corrigida juntamente com a instrução específica de conservar a leitura impressa na camada diplomática.

## D003 — Créditos e verificações
Modelo desta execução: GPT-6 Astra, OpenAI, ChatGPT Pro mode. O nível de esforço não é exposto nesta execução e não será inventado. Tradução e cotejo textual não serão registrados como demonstrações matemáticas; os enunciados transportados terão eventos de conteúdo de fundo, sem declaração de nova prova.

## D004 — Índices de EGA I
O pacote francês contém bibliografia, mas nenhum arquivo do índice de EGA I (a própria montagem EGA_FR.tex passa da bibliografia a EGA II). Conservam-se integralmente os índices portugueses herdados, com seus registros de procedência e correções; não se inventa testemunho francês ausente. O mapa distingue esses componentes da cobertura do francês fornecido.

## D005 — Emendas portuguesas posteriores ao testemunho francês
Conservam-se as emendas matemáticas já admitidas da edição portuguesa, quando sua justificação é verificável e a nota editorial é preservada. A regra de copiar a notação francesa não é usada para desfazer uma correção matemática posterior válida. Toda divergência é identificada no registro de cotejo como emenda editorial, não como equivalência notacional. A camada diplomática segue a leitura impressa. Casos iniciais: 0.1.2.4 (restrição de escalares: A-módulo, não a estrutura de B-módulo alegadamente definida por u); 0.3.2.2 (componentes canônicas do morfismo da nota); 0.3.2.6 (subsistema projetivo). As notas R588 e R590 são mantidas integralmente.


### Complemento de D005 — Capítulo I
Preservam-se também as emendas justificadas em I.2.4.5 (morfismos que enviam um ponto ao ponto fechado), I.5.5.11 (o plano duplicado satisfaz a segunda condição, e o ideal na origem duplicada é (s)) e I.8.2.2, com as notas herdadas e os eventos de verificação específicos. Na edição diplomática de I.5.3.9, a demonstração impressa foi traduzida e a demonstração corrigida herdada foi conservada em bloco editorial explicitamente identificado. As divergências são localizadas nos registros de cotejo; não se afirmam identidades literais nesses trechos.

## D006 — Registros finais e intermediários
As filas temporárias de comparação com parágrafos franceses completos não integram a entrega, pois a instrução exclui cópias e extrações das fontes. Seus resultados permanecem nos registros de mudanças, veredictos, verificações e decisões. Conservam-se scripts de montagem, construção e verificação, além dos dados portugueses e das referências aos loci franceses, suficientes para retomar o trabalho com os anexos originais. Logs de compilação entregues usam apenas caminhos relativos ou o marcador [TeX Live] para caminhos do sistema.

## D007 — Unidades diplomáticas 0.1 e 0.2
A árvore diplomática herdada começava em 0.3.1. Para que o leitor diplomático contenha o capítulo 0 inteiro, criam-se também suas unidades 0.1 e 0.2, a partir da tradução corrente, cotejadas com o francês diplomático. Essa adaptação é registrada separadamente da continuação nova a partir de 0.4.4.3.


## D008 — Variante gráfica sem mudança de leitura portuguesa
Em 0.2.1.3, o francês diplomático escreve «inter-section» e o corrente «intersection». O hífen não altera o termo nem seu sentido em português. Mantém-se «interseção» nas duas traduções, conforme a instrução de transportar variantes que mudam o português e de usar a ortografia brasileira. A variante gráfica francesa permanece registrada. As variantes matemáticas de 0.1.6.1 e 0.2.1.8 são, em contraste, restituídas na tradução diplomática.

## D009 — Pontuação e marcadores PDF na montagem
Pontos, vírgulas e pontos e vírgulas restituídos após fórmulas em destaque permanecem fora dos delimitadores matemáticos nas unidades portuguesas. O leitor os compõe na linha final da fórmula, sem mudar os sinais ou palavras, para evitar pontuação isolada na linha seguinte. Títulos com fórmulas recebem uma representação textual própria apenas nos marcadores de navegação do PDF; o título visível e seu TeX matemático permanecem inalterados.


## D010 — Entradas monolíticas e unidades canônicas
Os leitores e as antigas entradas monolíticas são derivados das unidades cotejadas, para que não permaneçam versões antigas divergentes dentro da árvore. As mudanças editoriais são registradas nos loci das unidades; a sincronização das cópias derivadas registra os hashes integrais anteriores e posteriores e os componentes usados. As variantes antigas da introdução são sincronizadas por seus intervalos franceses, sem serem incluídas várias vezes no mesmo leitor.


### Complemento de D004 — Remissões e notações do índice herdado
As 348 entradas (94 de notação e 254 terminológicas) foram conservadas na mesma ordem. Foram cotejados 190 loci do corpo francês, incluindo 32 com variantes de camada, e corrigidas 71 entradas. Os 101 destinos distintos dos hyperlinks existem nas duas camadas portuguesas. Uma notação herdada, $\mathcal{J}^{c}_{X}$, não foi localizada no corpo fornecido: ela permanece explicitamente identificada como herdada e não localizada, ao lado das notações efetivamente definidas, sem alegar equivalência. A limitação de testemunho do índice continua explícita, não sendo apresentada como tradução nova de um índice francês ausente.

### Complemento de D009 — Balanceamento do índice
Depois de aplicar a tipografia da fonte e rever os índices, o balanceamento de duas colunas produziu uma caixa vertical excedente de 7,39592 pt nos dois leitores de EGA I, na página física 167 (impressa 160). A página foi renderizada e inspecionada. O preâmbulo do leitor fixa o excesso máximo admitido pelo balanceamento em zero. Como esse ajuste isolado ainda deixou o excesso na página cheia, mantém-se o corpo de 8 pt do índice terminológico e ajusta-se sua entrelinha para 9,2 pt na montagem. A compilação seguinte eliminou o excesso do índice. Nenhuma palavra, fórmula ou ordem de entrada é alterada.


### Complemento de D009 — Tabela, rubricas e pontuação na QA visual
A tabela do sumário histórico na abertura do capítulo I passa a encerrar explicitamente seu parágrafo antes da prosa seguinte, somente na montagem. Quatro comandos QED herdados, em I.3.2.6 nas duas camadas, não têm testemunho na fonte e foram retirados. A inspeção também levou à retirada de duas vírgulas duplicadas após a nota de I.3.2.2 e a uma varredura sistemática dos junctores de fórmulas: 18 sinais repetidos externos foram removidos, nove por camada, após pareamento com o francês. As fórmulas canônicas, rótulos, marcadores de página e tags não mudaram.

## D011 — Uniformidade de invertível
A escolha de invertível para o francês inversible, já dominante na edição e registrada em II.8.9.3, é aplicada consistentemente aos usos residuais de inversível/inversíveis, inclusive na continuação nova do capítulo 0. Foram lidos os loci franceses de 0.7.6.6, 0.7.6.17, I.6.5.4, I.7.4.3 e II.3.1.8; 20 ocorrências adicionais foram normalizadas, totalizando 22 com a correção anterior nas duas camadas. É uma decisão terminológica da edição, não uma nova tradução do conceito nem alteração de fórmula.
