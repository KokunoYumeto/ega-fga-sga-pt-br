# Decisões de execução — EGA III, 28 de novembro de 2026

## D01. Alcance da árvore e proibição de cópias inalteradas

O pedido exige a árvore portuguesa inteira **desta tarefa** e proíbe cópias
inalteradas dos anexos. A árvore entregue abrange EGA III, nas duas camadas,
com as unidades revistas, as novas traduções e os arquivos de montagem.
EGA I, II, IV, FGA e SGA não são republicados neste pacote. Sua história de
atribuição é preservada no registro de créditos, com o alcance original.
Os arquivos franceses e os padrões recebidos não integram as entregas.
Os leitores incorporam literalmente o bloco de macros francês requerido;
ele integra uma composição nova, autossuficiente, e não é devolvido como
uma cópia isolada de um anexo.

## D02. Camada diplomática

A regra geral da notação toma o francês corrigido como referência; a
instrução específica da camada diplomática exige as leituras impressas.
Nesta camada, as variantes matemáticas do francês diplomático são
reproduzidas, sem correção silenciosa. A comparação automática usa a
respectiva camada francesa. Um eventual ajuste necessário para TeX pertence
à montagem e deve preservar a leitura visível, com registro próprio.

## D03. Sequência espectral

O padrão decide “sequência exata”, mas não nomeia “suite spectrale”. A
tradução herdada contém 71 ocorrências de “sequência(s) espectral/is”, no
capítulo 0, §11, onde a noção é definida, e 52 de “sucessão/ões espectral/is”
nos demais arquivos. Escolhe-se “sequência espectral”, pela definição
principal e pela predominância, aplicando-se a regra de um termo por
conceito. A escolha permanece reversível. Uma orientação interna inicial
baseada apenas no índice foi substituída após a contagem completa; a
orientação final é a única aplicada às entregas.

## D04. Natureza dos eventos de verificação

Traduzir ou confrontar o texto com a fonte não é demonstrar seus teoremas.
Os eventos distinguem verificações computacionais de integridade e
equivalência textual de enunciados matemáticos apenas transportados como
contexto. Não se atribui a esta execução uma prova independente sem que
ela tenha de fato sido realizada e registrada.

## D05. Títulos bibliográficos e expressões citadas

Os títulos originais das obras citadas, as abreviações bibliográficas
prescritas e expressões inglesas citadas pelo autor, como “main theorem”,
permanecem em sua língua, com a ênfase da fonte. Não são lacunas de tradução
do discurso matemático. A prosa bibliográfica comum é traduzida.

## D06. Revisão a partir do esqueleto francês

A parte 1 herdada por vezes agrupa fórmulas, muda a ordem das cláusulas ou
usa macros com significado tipográfico diferente. A simples substituição
posicional de fórmulas não é segura. Os trechos afetados são revistos ou
retraduzidos lendo ambas as línguas, conservando o esqueleto francês e as
notas editoriais herdadas. Todas as diferenças em relação ao português
recebido são registradas; a revisão não é contada como tradução de conteúdo
anteriormente ausente.

## D07. Precedência efetiva do glossário e harmonizações

A linha decidida `intègre → íntegro` do glossário de 19 de novembro prevalece
sobre “integral” ou “domínio integral” no glossário anterior. A regra foi
aplicada às ocorrências desse adjetivo, preservando “integral” quando o francês
tem `intégral`, por exemplo no fecho integral. As duas decisões expressamente
marcadas como low/held, relativas a anéis de valoração e esquemas em grupos,
não foram impostas. Cada ocorrência pertinente está no registro de termos
mantidos. Nenhum esquema em grupos ocorre nestas partes.

“Termo limite”, “homomorfismo de borda”, “invertível”, “homotetia”,
“unirramificado” e “di-homomorfismo” seguem os testemunhos locais indicados
em GLOSARIO_REGISTRO.tsv. “Bordo/cobordo” designam os operadores e seus
elementos, mantendo-se “homomorfismo de borda” para edge-homomorphisme.
Escolhas não decididas pelo padrão têm registro reversível; não se inventa
uma atestação bibliográfica externa. Alguns termos marcados doubt no glossário
amplo não aparecem entre as 19 linhas portuguesas do arquivo de decisões
de dúvidas recebido; nos casos usados aqui, a terminologia herdada compatível
é conservada, sem declarar que uma decisão ausente teria sido fornecida.

## D08. Composição, TeX Live e referências

Os quatro leitores incorporam o preâmbulo, as unidades e a bibliografia que
utilizam. Compilam isoladamente, sem os anexos franceses ou o repositório
original. O ambiente desta execução possuía os programas e pacotes TeX Live,
mas não as bases de nomes, formatos e mapas de fontes gerados. O script de
build recompôs o formato padrão e o mapa a partir dos pacotes instalados.
Isto não introduz uma dependência privada nos leitores. A seleção de babel
usa brazil quando disponível; a alternativa de locale português desativa
hifenização automática quando o módulo brasileiro está ausente.

As 52 remissões da primeira parte cujos destinos pertencem a EGA I/II e aos
§§1–7 do capítulo 0 ficam impressas, sem criar destinos fictícios. Os 39
identificadores externos foram identificados; nenhuma remissão a um destino
interno desta parte fica sem destino. A segunda parte conserva as remissões
impressas da fonte, que não usa hiperreferências nessas unidades.

O arquivo bibliográfico comum recebido foi usado para reconstruir o aparato
“Referências consolidadas da edição” que o mestre português herdado já
incluía. O resultado composto é incorporado; o build dos leitores não exige
BibTeX nem o arquivo bibliográfico original. A bibliografia histórica de cada
parte permanece no seu lugar, sem substituição pelo aparato consolidado.

## D09. Correções exclusivamente de apresentação

A inspeção visual detectou uma continuação de apenas três linhas dos créditos.
Reduziram-se somente os espaços entre títulos e itens desse paratexto; os
créditos completos continuam com fonte de 9 pt e cabem em uma página. Uma
nota editorial de leitura, separada do texto dos autores, esclarece que os
índices e números marginais conservam a paginação histórica da fonte e que
o rodapé numera as páginas do PDF. A inspeção posterior confirmou ambas as
correções. Nenhuma fórmula ou frase dos autores foi alterada para corrigir
a composição. As páginas brancas expressas na fonte são preservadas.

## D10. Contagens, logs e alcance dos registros

As contagens centrais usam `tex_audit.prose_words`: excluem comentários,
fórmulas, comandos e identificadores; palavras com hífen ou apóstrofo contam
como uma palavra. Isso produz 25.353 palavras francesas na parte 2 corrigida,
em lugar da estimativa aproximada de 26.400 do pedido. A diferença é de
método de tokenização; os arquivos franceses completos foram mapeados,
traduzidos e auditados. Registros locais conservam suas contagens originais;
MAPA.tsv e TRADUCCION.tsv são a consolidação de referência.

CAMBIOS.tsv conta blocos de diff e decisões localizadas, não erros matemáticos.
Os registros exploratórios rejeitados são marcados explicitamente e não
entram na consolidação. Os logs publicados retiram caminhos locais e contatos
emitidos pelos pacotes; nenhum endereço de e-mail é copiado. Os diagnósticos
underfull são contabilizados separadamente dos avisos LaTeX/pacotes e dos
overfull, para não apresentar justificação frouxa como excesso de margem.
