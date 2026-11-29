# Decisões da edição

## OD-001 — Contagem das notas francesas
O pedido fala em 49 notas; os arquivos native e o LISEZMOI francês contêm 54 (3+8+7+9+10+4+7+6). Opções: omitir cinco para satisfazer a contagem, ou preservar integralmente a fonte. Decisão: preservar e traduzir as 54, em sua ordem, e numerar as notas adicionais a partir de 55. Motivo: a preservação integral é o objetivo expresso da tarefa.

## OD-002 — Atribuições históricas divergentes
O README da coleção nomeia GPT-5.6 Sol; os registros antigos de EGA I dizem GPT-6 Sol. A página comum cita a atribuição principal e preserva também a formulação histórica como tal, sem corrigir silenciosamente um crédito.

## OD-003 — Comentários internos
Na limpeza dos comentários TeX, o texto compilável fora deles foi preservado; as alterações terminológicas e editoriais posteriores têm registros próprios. Comentários com caminhos internos são substituídos por comentários vazios; a procedência passa aos mapas relativos ao ZIP. Isso não muda o texto composto nem a separação de tokens do TeX.

## OD004 — Forma das notas da edição
Adota-se «N. da E.» em itálico, texto em redondo. As notas breves permanecem em rodapé; trechos dentro de notas autorais mantêm essa posição; notas longas e apêndices conservam o lugar, com a mesma marca. Não se transforma uma nota autoral em nota da edição. As 203 notas herdadas identificadas na primeira passagem estão inventariadas, com o texto conservado. A comparação entre camadas é feita por lugar e conteúdo, porque uma emenda só incorporada na corrente exige explicação correspondente, não a cópia irrefletida de uma afirmação de incorporação para a diplomática.

## OD005 — Correção de digitação nas notas novas
Em iv2_notes.tex, a duplicação criada na tradução «do do anel de base» (entre duas linhas) foi corrigida para «do anel de base». Não pertence ao texto francês nem ao português publicado.

## OD-006 — Alcance do cotejo matemático

Opções consideradas: declarar preservação pela ocorrência global da fórmula,
ou exigir correspondência no lugar e na zona correta. Adotou-se alinhamento
local, distinguindo corpo autoral, notas dos autores e notas editoriais. Uma
fórmula antiga citada apenas numa nota não comprova identidade do corpo. Os
inventários finais registram 271.798 capturas francesas, 914 diferenças estritas
classificadas e nenhuma diferença por rever. As cinco emendas de corpo são
herdadas, documentadas por N055, N059 e N061. Não houve restauração matemática
adicional sem registro. Ver `records/final_corpus/REVIEW_CORPUS_FINAL.md`.

## OD-007 — Contagem e localização das notas próprias

O inventário inicial tinha 203 entradas. A auditoria hierárquica identificou
201 notas externas e duas ocorrências internas ao bloco de I.5.3.9. Conta-se
esse bloco uma vez no inventário final, preservando as duas ocorrências no
registro de cobertura. As 172 notas novas (166 de errata e seis espelhamentos)
levam ao total de 373. Três inserções inicialmente omitidas por uma verificação
global de texto repetido foram aplicadas ao alvo correto; o critério definitivo
é presença no alvo, não presença em algum ponto do arquivo.

## OD-008 — Páginas vazias e marcadores de notas

Os marcadores de páginas originais vazias são preservados junto ao conteúdo
seguinte, com indicação de branco ou faixa de páginas. O fecho “(Continua.)”
fica junto à demonstração anterior. Notas próprias após listas têm o marcador
preso ao último parágrafo do item, ou ao texto que introduz sua equação final.
Linhas em branco antes de chamadas próprias não geram parágrafo de um único
marcador; em séries de fórmulas destacadas, a chamada fica na frase que
introduz toda a série. As fórmulas e o conteúdo da nota permanecem intactos.
São decisões de composição do leitor; as unidades e todas as palavras são
preservadas. A alternativa de reproduzir folhas vazias e marcadores soltos
foi rejeitada em favor da legibilidade exigida. Ver `PROJETO_GRAFICO.md` e
`records/GERACAO_CUMULATIVOS.tsv`.

## OD-009 — Números impressos e destinos

Um número defeituoso da leitura fornecida permanece visível. Quando o contexto determina um alvo,
aplica-se um redirecionamento local documentado; não se cria um alias global
que altere usos corretos do mesmo número. O capítulo do alvo de cada entrada
de errata governa suas remissões sem capítulo explícito. G, T e M designam
obras externas e não recebem destinos homônimos em EGA. Os números antigos que
a própria errata manda substituir ficam como texto quando o alvo antigo não
existe. A tabela abaixo contém as 18 disposições finais dos volumes; três
números errados citados como tais nas notas francesas estão documentados na
seção de decisões das notas, sem destino fictício.

## OD-010 — Empacotamento e privacidade

O empacotador final não altera arquivos. Um filtro genérico havia confundido
identificadores TeX com endereços eletrônicos e caminhos de configuração com
caminhos privados no checkpoint inicial. As versões afetadas foram reparadas
ou regeneradas, e o diagnóstico foi preservado no relatório da execução.
Os controles finais distinguem sintaxe, caminhos genéricos de programas e
dados privados; não apagam nomes de macros ou testemunhos. O checkpoint antigo
permanece inalterado, e o pacote final contém os arquivos corrigidos.

### Disposições finais das remissões dos volumes

| Parte / camada | Lugar no fonte | Texto / chave | Decisão e razão |
|---|---|---|---|
| III2 / current | ega/III2/corrente/unidade_003.tex:1544 | 11.7.4 / 0.11.7.4 | remissão autoral sem alvo seguro no corpus. Conservar texto sem link. A seção 11.7 fornecida termina em 11.7.3; há conteúdo pertinente em 11.7.3(iii) e 11.6.5, mas não há fundamento documental para escolher um como equivalência exata. |
| III2 / current | ega/III2/corrente/unidade_003.tex:2212 | 11.7.5 / 0.11.7.5 | remissão autoral sem alvo seguro no corpus. Conservar texto sem link. A seção 11.7 fornecida termina em 11.7.3; há conteúdo pertinente em 11.7.3(iii) e 11.6.5, mas não há fundamento documental para escolher um como equivalência exata. |
| III2 / current | ega/III2/corrente/unidade_003.tex:2343 | 11.7.5 / 0.11.7.5 | remissão autoral sem alvo seguro no corpus. Conservar texto sem link. A seção 11.7 fornecida termina em 11.7.3; há conteúdo pertinente em 11.7.3(iii) e 11.6.5, mas não há fundamento documental para escolher um como equivalência exata. |
| III2 / diplomatic | ega/III2/diplomatica/unidade_003.tex:1544 | 11.7.4 / 0.11.7.4 | remissão autoral sem alvo seguro no corpus. Conservar texto sem link. A seção 11.7 fornecida termina em 11.7.3; há conteúdo pertinente em 11.7.3(iii) e 11.6.5, mas não há fundamento documental para escolher um como equivalência exata. |
| III2 / diplomatic | ega/III2/diplomatica/unidade_003.tex:2212 | 11.7.5 / 0.11.7.5 | remissão autoral sem alvo seguro no corpus. Conservar texto sem link. A seção 11.7 fornecida termina em 11.7.3; há conteúdo pertinente em 11.7.3(iii) e 11.6.5, mas não há fundamento documental para escolher um como equivalência exata. |
| III2 / diplomatic | ega/III2/diplomatica/unidade_003.tex:2343 | 11.7.5 / 0.11.7.5 | remissão autoral sem alvo seguro no corpus. Conservar texto sem link. A seção 11.7 fornecida termina em 11.7.3; há conteúdo pertinente em 11.7.3(iii) e 11.6.5, mas não há fundamento documental para escolher um como equivalência exata. |
| IV3 / current | ega/IV3/corrente/unidade_002.tex:1290 | T.1.8 /  | obra externa Tôhoku. Conservar referência externa; não fabricar destino EGA. A identificação de T e o §1.8 estão documentados na revisão RF24. |
| IV3 / diplomatic | ega/IV3/diplomatica/unidade_002.tex:1290 | T.1.8 /  | obra externa Tôhoku. Conservar referência externa; não fabricar destino EGA. A identificação de T e o §1.8 estão documentados na revisão RF24. |
| IV4 / current | ega/IV4/corrente/unidade_012.tex:70 | 17.1.10 / 0.17.1.10 | número errado transcrito pela própria errata. A entrada manda substituir este número; o corpus não tem alvo no capítulo declarado. Conservar literalmente o número antigo, sem link; a substituição correta da mesma entrada conserva seu link para 0.17.3.3. |
| IV4 / current | ega/IV4/corrente/unidade_012.tex:77 | 21.5.5 / 0.21.5.5 | número errado transcrito pela própria errata. A entrada manda substituir este número; o corpus não tem alvo no capítulo declarado. Conservar literalmente o número antigo, sem link; a substituição correta da mesma entrada conserva seu link para 0.21.5.3. |
| IV4 / current | ega/IV4/corrente/unidade_012.tex:156 | 5.5.1.2 / IV.5.5.1.2 | número errado transcrito pela própria errata. A entrada manda substituir este número; o corpus não tem alvo no capítulo declarado. Conservar literalmente o número antigo, sem link; a substituição correta da mesma entrada conserva seu link para 0.16.3.9.2. |
| IV4 / current | ega/IV4/corrente/unidade_012.tex:208 | 17.9.7 / IV.17.9.7 | número errado transcrito pela própria errata. A entrada manda substituir este número; o corpus não tem alvo no capítulo declarado. Conservar literalmente o número antigo, sem link; a substituição correta da mesma entrada conserva seu link para IV.17.9.6. |
| IV4 / current | ega/IV4/corrente/unidade_012.tex:222 | 6.5.11 / IV.6.5.11 | número errado transcrito pela própria errata. A entrada manda substituir este número; o corpus não tem alvo no capítulo declarado. Conservar literalmente o número antigo, sem link; a substituição correta da mesma entrada conserva seu link para IV.6.15.11. |
| IV4 / diplomatic | ega/IV4/diplomatica/unidade_012.tex:70 | 17.1.10 / 0.17.1.10 | número errado transcrito pela própria errata. A entrada manda substituir este número; o corpus não tem alvo no capítulo declarado. Conservar literalmente o número antigo, sem link; a substituição correta da mesma entrada conserva seu link para 0.17.3.3. |
| IV4 / diplomatic | ega/IV4/diplomatica/unidade_012.tex:77 | 21.5.5 / 0.21.5.5 | número errado transcrito pela própria errata. A entrada manda substituir este número; o corpus não tem alvo no capítulo declarado. Conservar literalmente o número antigo, sem link; a substituição correta da mesma entrada conserva seu link para 0.21.5.3. |
| IV4 / diplomatic | ega/IV4/diplomatica/unidade_012.tex:156 | 5.5.1.2 / IV.5.5.1.2 | número errado transcrito pela própria errata. A entrada manda substituir este número; o corpus não tem alvo no capítulo declarado. Conservar literalmente o número antigo, sem link; a substituição correta da mesma entrada conserva seu link para 0.16.3.9.2. |
| IV4 / diplomatic | ega/IV4/diplomatica/unidade_012.tex:208 | 17.9.7 / IV.17.9.7 | número errado transcrito pela própria errata. A entrada manda substituir este número; o corpus não tem alvo no capítulo declarado. Conservar literalmente o número antigo, sem link; a substituição correta da mesma entrada conserva seu link para IV.17.9.6. |
| IV4 / diplomatic | ega/IV4/diplomatica/unidade_012.tex:222 | 6.5.11 / IV.6.5.11 | número errado transcrito pela própria errata. A entrada manda substituir este número; o corpus não tem alvo no capítulo declarado. Conservar literalmente o número antigo, sem link; a substituição correta da mesma entrada conserva seu link para IV.6.15.11. |

## Reexame dos achados anteriores

Registro detalhado: `records/findings/OPEN_DECISIONS.md`.

# Decisões do reexame matemático

GPT-6 Astra, OpenAI, ChatGPT Pro mode; configuração de esforço não exposta. Data: 29 de novembro de 2026.

## D-MAT-001 — A remissão IV.2.7.1(xvi) a (xv) é válida

**Registro de origem.** `EGA_PTBR_EDICAO_COMPLETA_4_FEITO/execucoes_20261128/EGA_PTBR_IV2_FINISH/CHECK_EVENTS.tsv`, linha 1287, `IV.2.7.1.proof.xvi-reference-to-xv`, e `records/targeted_review/REVIEW.md`, §8. A própria segunda leitura de 28 de novembro havia retirado a suspeita inicial. O reexame a rejeita novamente, pelos motivos abaixo.

**Opções.** Substituir a remissão por IV.2.6.1(iii), ou conservar (xv) e verificar sua aplicação às fibras. Conserva-se (xv), pois a remissão existente é suficiente.

**Verificação.** O item (v) fornece que f é de tipo finito. Para y em Y, escolha-se y′ acima de y. A fibra X′_y′ é de tipo finito sobre k(y′) e tem finitos pontos. Um esquema de tipo finito sobre corpo com finitos pontos é finito: seus anéis afins são noetherianos e de Jacobson; a finitude do espaço força que todos os pontos sejam fechados, portanto esses anéis têm dimensão zero, são artinianos e de dimensão finita sobre o corpo. O esquema é a reunião disjunta finita dos seus esquemas locais, logo é afim e finito. A extensão k(y)→k(y′) é fielmente plana e o morfismo de espectros é quase-compacto. Aplicar (xv) ao morfismo X_y→Spec(k(y)) mostra que X_y é finito; em particular, tem um número finito de pontos. Juntamente com o tipo finito, isso dá a quase-finitude necessária ao item (xvi).

**Decisão.** Não acrescentar uma nota que apresente a remissão como erro. O argumento por fibras justifica a remissão escrita. A existência de uma alternativa mais curta não refuta esse argumento. Os resultados sobre álgebras de tipo finito sobre corpos e a descida do item (xv) foram usados como fundo; não se apresenta uma demonstração independente de toda a proposição IV.2.7.1.

## D-MAT-002 — IV.4.6.15: a conclusão no contexto não é refutada

O exemplo Spec(k) ⨿ A¹_k→A¹_k refuta somente a inferência geral de que um morfismo fechado e sobrejetivo envia cada aberto que contém um ponto da fibra a uma vizinhança do ponto de base. A projeção por extensão de corpo de IV.4.6.15 é também aberta por IV.2.4.10, e suas imagens consideradas são de fato vizinhanças. A nota N070 registra uma justificação local pelo complementar da imagem do complementar da união das vizinhanças; não registra um contraexemplo à proposição, nem à conclusão intermediária sob suas hipóteses.

## D-MAT-003 — Vários eventos podem corresponder a uma mesma nota

Os 37 eventos selecionados pelo campo `type` incluem repetição de verificações e eventos distintos do enunciado literal e de seu refinamento. Cada linha é conservada como referência no inventário. Agrupam-se na mesma nota as verificações da mesma passagem; as quatro remissões a 2.6.2(v) são tratadas numa nota com os quatro lugares explicitados. A seleção nunca pesquisa a expressão `targeted proof check` no campo `outcome`: muitas linhas de mero transporte dizem expressamente que tal verificação não ocorreu.

## D-MAT-004 — Achados nos reviews sem evento de prova anterior

Os registros de EGA I–II descrevem ainda as emendas herdadas de 0_I.3.2.2 e 0_I.3.2.6 e as leituras duvidosas II.2.4.3 e II.3.8.5. Foram lidas as passagens francesas e portuguesas e realizados os reexames N056, N057, N062 e N063. Não se transforma retrospectivamente a comparação editorial de 28 de novembro em prova matemática.

Durante o reexame de II.3.8.5 foi encontrada também a incompatibilidade da relação rho*m_ijk*n_ij=n com as substituições escritas: o grau resultante é rho*n_ij. N063b é um achado adicional desta edição, distinguido no inventário e nos eventos. O refinamento rho*n_ij=n preserva os quocientes, e sua dedução está na nota. O corpo autoral não é alterado silenciosamente.

## D-MAT-005 — Prova corrigida de I.5.3.9 já coberta pelas notas francesas

O registro `records/ch1_1_5/REVIEW.md` de EGA I–II conserva a prova afim-local corrigida de I.5.3.9, também já discutida na nota francesa `note:base1-diagonal`. Foi reexaminado o argumento: escolher V afim na base e U afim na sua imagem inversa torna U×_S U=U×_V U afim; a diagonal corresponde à sobrejeção de multiplicação A⊗_B A→A, e esses abertos cobrem a imagem diagonal. O critério local de imersão conclui. Conserva-se a nota traduzida, sem criar duplicação apenas para aumentar a contagem. O inventário e `CHECK_EVENTS.tsv` registram esse reexame separado.

## D-MAT-006 — O âmbito do testemunho impresso

Os anexos disponibilizam a transcrição diplomática, não as páginas digitalizadas dos impressos. As notas denominam “leitura impressa” essa transcrição fornecida e explicitam esse âmbito na abertura. Foram lidos também o francês corrente e o português publicado; a proveniência registra o arquivo no ZIP, seu rótulo, a linha e o SHA-256. Nenhuma diferença foi atribuída ao papel impresso por uma inspeção que não ocorreu.

## D-MAT-007 — 54 notas francesas e 19 adicionais

A contagem do corpo francês fornecido é de 54 subseções de notas, em concordância com o LISEZMOI francês, e não 49. A decisão da edição preserva todas as 54, sem excluir conteúdo para atingir a contagem do pedido. As 19 notas adicionais recebem os identificadores N055–N073 e são colocadas depois delas. O agrupamento preserva todos os achados e suas verificações, incluindo os casos limitados a afirmações auxiliares.


## Decisões terminológicas

Registro detalhado: `records/terminology/OPEN_DECISIONS_TERMINOLOGIA.md`.

# Casos terminológicos decididos nesta consolidação

**GPT-6 Astra, OpenAI, ChatGPT Pro mode; esforço não exposto. 29/11/2026.**

1. **Valoração.** O padrão deixara anel de valoração com baixa confiança. O texto brasileiro de Laerte Gomes Prado (UFC, 2013), apêndice A.3–A.4, p.99–100, atesta diretamente anel de valoração e anel de valoração discreta. O §2.3, p.57–58, atesta critério de valoração. Escolhem-se essas formas, com valorado na família. Valorização é também encontrado em textos brasileiros; não se afirma que seja inexistente ou incorreto. A escolha segue o testemunho pertinente e a continuidade majoritária da edição. Referência e URL em BR-01.

2. **Esquema em grupos.** O resumo autoral em português da dissertação de Alberto Tavares Duarte Neto (UnB, 2025) escreve Esquemas em grupos. Seu título alternativo catalográfico escreve Esquemas de grupo. Prefere-se a redação do autor no resumo, testemunho de pesquisa, e conserva-se pré-esquema onde a fonte francesa diz préschéma. Títulos franceses e o título do capítulo planejado na introdução de EGA I não são alterados. BR-02 dá o registro primário aberto e o lugar.

3. **Net, talo, fibra, cobertura, recobrimento.** Nítido continua a tradução reversível de net, marcada derived, not attested; não foi localizada atestação brasileira exata no sentido de IV.17.1.1/17.3.1. A fonte distingue o termo histórico do sinônimo não ramificado. Talo conserva o sentido de germe de feixe F_x, com testemunho direto em Heluani §1.3.7; fibra conserva o sentido geométrico ou de morfismo. Cobertura por abertos e recobrimento étale não foram fundidos. As coincidências lexicais foram examinadas sem troca global de fibra ou recobrimento.

4. **Générisation.** Nos dezesseis textos publicados, em cada camada, há 70 usos topológicos de generalização/generalizações e 68 de generização/generizações. Os 24 usos ordinários de generalização de um resultado ou de uma teoria são excluídos dessa frequência. Nenhuma atestação brasileira pertinente resolveu a competição. Aplica-se a regra expressa de maioria: generalização (de um ponto), derived, not attested. Os 136 usos de generização(s) foram unificados. A citação “levantamento das generizações” em IV.14.1.6 é portuguesa e foi corrigida pontualmente para generalizações. O inventário de sentidos permite refazer a contagem.

5. **Aumentação e completamento.** Aumento e aumentação são ambos atestados em matemática brasileira. A edição usa predominantemente aumentação, escolhida para o homomorfismo, ideal e resolução aumentados; os dois verbetes de índice também foram alinhados. Completamento é o substantivo escolhido por PTBR-TERM-0103 e confirmado diretamente por Costa (UNESP, 2020), capítulo 3. Completado permanece adjetivo. A revisão encontrou 27 substantivos remanescentes nas unidades (14 na corrente e 13 na diplomática, pois uma nota de emenda só existe na corrente) e um nas notas novas. Nenhum produto tensorial completado foi rebatizado.

6. **Títulos protegidos.** O pedido manda unificar termos e também não tocar títulos. As 14 ocorrências restantes de aderência, esquemas de grupos e critério(s) valuativo(s)/valorativos são títulos de seção ou do plano geral. Conservam-se os títulos e registram-se as exceções de escopo; elas não são tratadas como decisões terminológicas ainda abertas. `RESIDUOS_TERMINOLOGICOS.tsv` enumera os lugares. O texto corrido usa a escolha unificada.

7. **Glossários antigos sem francês.** `TERM_CONCORDANCE.tsv` e `PTBR_TERMINOLOGY_DECISIONS.tsv` não têm coluna de lema francês. Das 343 linhas, 37 admitem ligação lexical exata a entradas francesas existentes; 306 permanecem com seu conceito inglês e a forma portuguesa, ambos literalmente provenientes do anexo. A concordância inclui essas 306 linhas sem inventar francês. `ALINHAMENTO_GLOSSARIOS_ANTIGOS.tsv` e `GLOSSARIOS_ANTIGOS_SEM_LEMA_FRANCES.tsv` tornam essa limitação verificável.

8. **Cunhagens sem ocorrência ou sem testemunho.** Todas as propostas em dúvida do glossário de 19/11 receberam decisão explícita em `PESQUISA_TERMINOLOGICA.tsv`. Onde não há uso concorrente na edição nem testemunho pertinente, conserva-se a proposta existente, marcada derived, not attested. Isso abrange, entre outras, localizador fundamental, categoria teste, modelizador, grupo com laços, grupo exterior e topos anelado. Um dicionário geral que só define modelizador ou um texto que usa asférico em outra acepção não é promovido a atestação do sentido de Grothendieck.

9. **Composições técnicas.** As locuções longas dos índices dos cinco runs reutilizam termos decididos, com seus qualificadores e fórmulas. Não se atribui a cada locução uma inexistente atestação integral. A fonte de definição francesa, a decisão herdada e a composição são registradas; as fórmulas e os nomes próprios não passam pelo substituidor.

10. **Hash de três fontes inacessíveis por HTTP direto.** As representações indexadas de BR-01, BR-08 e BR-15 foram consultadas e os loci lexicais registrados. As tentativas de obter seus bytes diretamente, inclusive em variantes do endereço institucional, devolveram 503. Não se inventa SHA-256 do original; o campo declara a indisponibilidade, e o hash do registro de observação é identificado separadamente. Os outros treze testemunhos têm SHA-256 dos bytes recuperados. As fontes não foram copiadas para a entrega.

Nenhum caso acima aguarda resposta do usuário. São decisões aplicadas ou exclusões de escopo impostas pelo pedido, com reversibilidade e evidência documentadas.


## Tradução e referências das notas francesas

Registro detalhado: `records/notes_translation/OPEN_DECISIONS.md`.

# Decisões da tradução das notas matemáticas

## N-001 — 54 notas efetivas, pedido com contagem 49

O pedido descreve 49 notas. A fonte fornecida tem 54 comandos `\subsection`,
distribuídos em 3, 8, 7, 9, 10, 4, 7 e 6 notas nos arquivos `base0_notes.tex`,
`base1_notes.tex`, `base2_notes.tex`, `base3_notes.tex`, `iv1_notes.tex`,
`iv2_notes.tex`, `iv3_notes.tex` e `iv4_notes.tex`. O `LISEZMOI.md` francês
também declara «Cinquante-quatre notes». Opções: eliminar cinco notas para
atingir 49, ou preservar integralmente a fonte. Decisão: traduzir todas as 54,
na mesma ordem, com um mapa da numeração francesa por seção/subseção para a
numeração editorial sequencial 1–54. As notas adicionais começam em 55.
Motivo: a integralidade da edição e a proibição de supressões prevalecem sobre
uma contagem desatualizada do pedido.

## N-002 — Texto de uma caixa matemática

Em `base2_notes.tex`, nota «II, 8.2.10: radicais e graus positivos», a expressão
`\text{et elle entraîne}` na fórmula é traduzida como `\text{e ela implica}`.
Todos os tokens matemáticos, delimitadores e pontuação da fórmula permanecem
iguais. A mudança é registrada separadamente no cotejo de fórmulas como
tradução de palavras dentro de caixa de texto, categoria expressamente prevista
na auditoria do pedido. Não é emenda matemática.

## N-003 — Natureza dos eventos de verificação

A tradução e o cotejo literal de fórmulas não são registrados como prova.
As 54 notas são herdadas como contexto, sem falha encontrada na leitura de
tradução, e seus eventos explicitam que não houve nova prova completa do
conteúdo matemático. O cotejo das fórmulas é uma verificação documental, não
um certificado matemático. Os reexames matemáticos das novas notas pertencem
à tarefa específica sobre os achados das cinco execuções.

## N-004 — Numeração e labels

Conservam-se todos os labels que a fonte contém. Quatro notas sem label na
fonte recebem identificadores editoriais para possibilitar remissões internas.
O mapa registra o label de origem vazio e o label acrescentado; o acréscimo
não modifica texto ou matemática. A numeração sequencial não reinicia nas
seções, enquanto o mapa conserva a numeração francesa por seção/subseção.

## N-005 — Instruções antigas de compilação

As instruções PowerShell da edição francesa referem-se a um script `BUILD.ps1`
que não faz parte da árvore de notas entregue no anexo. No `LEIAME_NOTAS.md`,
o trecho de uso é adaptado ao leitor brasileiro unificado e a seu processo de
compilação; os direitos, os créditos e a descrição do conteúdo são conservados
em tradução integral. Não se entrega um comando que dependa de arquivo ausente.

## N-006 — Remissões erradas citadas como objeto da nota

O inventário localiza 342 de 345 referências numéricas em labels ou alvos
`EGAReaderTarget` da edição francesa corrigida. As três ocorrências sem alvo
são números que a própria nota identifica como remissões impressas erradas:
`18.3.4.2` dos preliminares IV, `8.5.2.6` de IV e `17.9.7` de IV. Conservam-se
como texto, sem link para um destino inexistente; as leituras corrigidas
vizinhas — `18.3.6.4` e `18.3.6.2`, `8.5.2(ii)` e `17.9.6` — têm destinos
identificados. Não se troca silenciosamente o número citado dentro da análise
da própria errata.


## Listas 1 e 2: decisões e limites de testemunho

Registro detalhado: `records/errata12/OPEN_DECISIONS.md`.

# Decisões da auditoria das listas 1 e 2

Data: 29 de novembro de 2026. GPT-6 Astra, OpenAI, ChatGPT Pro mode; esforço não exposto.

## E12-001 — Escopo das entradas — resolvida

São 103 entradas: 24 da lista 1, 49 da lista 2A e 30 da lista 2B. A inserção I.3.2.9 conta como entrada própria. As instruções que alcançam números vizinhos são uma entrada com vários alvos, não várias erratas artificiais.

## E12-002 — Leitura inaplicável de L1-02 — resolvida matematicamente

A instrução fornecida substitui expressamente a fórmula inteira de U_i pela união das demais componentes. A aplicação literal falha para X=Spec(k), n=1. Preservar a lista e a fórmula do corpo, com explicação local e nota N074. Nenhum fac-símile foi cotejado; a atribuição é à leitura dos arquivos recebidos.

## E12-003 — Gerador em L2B-02 — resolvida matematicamente

Trocar a inferência “não nulo implica gerador de módulo livre de posto um” pela escolha de classe residual não nula. O exemplo k[t]_(t), com geradores t e 1, refuta a inferência escrita; Nakayama permite a escolha correta. O enunciado de invertibilidade é demonstrado na nota N075. Preservar o texto da lista, com nota explicativa.

## E12-004 — Índice francês de I ausente — limite documentado

Não se reconstrói o índice francês nem se declara cotejo de suas linhas físicas. As remissões portuguesas relevantes foram examinadas contra os loci do corpo. A ausência do testemunho francês do índice é expressa na linha L2A-28.

## E12-005 — Incorporações parciais — resolvida editorialmente

L1-21 conserva X″ onde a lista pede Y″; L2B-12 conserva finitude global das componentes onde a lista admite finitude local. Não alterar silenciosamente o corpo francês corrente traduzido. As notas locais explicam integralmente as partes não incorporadas.

## E12-006 — Remissão III.2.1.15 em II.4.2.7 — resolvida

A lista pede III.2.1.13. O corrente usa III.2.1.15, resultado relativo que abrange a aplicação considerada e identifica a imagem direta com a álgebra simétrica. Mantém-se a remissão corrente; a nota registra o desvio literal e sua razão matemática.

## E12-007 — Aplicação das notas e vínculos — integração concluída

O registro detalhado conserva o estado histórico anterior à integração. Nesta
entrega, as 90 notas locais e as 206 âncoras das listas foram aplicadas e
conferidas. As notas matemáticas N074 e N075 integram o leitor de 75 notas.
Os inventários finais de notas, erratas e navegação comprovam a aplicação
no lugar correto; não resta a integração anunciada como pendente na etapa
histórica. Ver CAMBIOS_errata12.tsv, NOTAS_DA_EDICAO.tsv, ERRATAS.tsv e
records/link_audit/entrega/RELATORIO_NAVEGACAO_FINAL.md.

## E12-008 — Limite dos eventos de prova — resolvida

Os 103 cotejos de incorporação são eventos editoriais. Somente os argumentos matemáticos efetivamente desenvolvidos recebem eventos `targeted proof check`; as duas inferências refutadas têm formulações reparadas identificadas. A lista 2B-24, relativa a sequências espectrais, foi transmitida e localizada integralmente, mas não recebe uma alegação de nova demonstração completa de seu teorema.


## Lista 3: A53, B53 e demais decisões

Registro detalhado: `records/errata3/OPEN_DECISIONS.md`.

# Decisões da revisão da Lista 3

Responsável: GPT-6 Astra, OpenAI, ChatGPT Pro mode; o modo não exibe uma configuração de esforço.

## E3-01 — Contagem das entradas

A seção A tem 64 cabeçalhos de parágrafo e uma correção bibliográfica independente, sem número, depois da entrada relativa a IV 7.8.4. A seção B tem 53 entradas numeradas. Contam-se, portanto, 118 entradas, mantendo a ordem e a composição da fonte. Os identificadores A01–A64 são editoriais; não se atribui uma numeração inexistente ao impresso.

## E3-02 — Errata ainda não incorporada ao corpo francês corrente

As listas e os corpos foram cotejados separadamente. Muitas prescrições, em especial na seção B, permanecem somente na lista francesa corrente. Para esses casos, propõe-se uma nota local com a leitura corrigida ou com a remissão precisa ao adendo integral, sem fingir que o corpo francês já foi emendado. Os enunciados retirados ou restringidos pelos próprios autores recebem essa informação no lugar principal. A lista integral permanece em ambas as camadas.

Não foi identificado, neste cotejo, um caso em que uma emenda desta lista incorporada ao corpo francês corrente faltasse ao correspondente português corrente. Esse resultado se limita aos lugares e às prescrições das 118 entradas; não certifica a ausência de outros problemas na edição.

## E3-03 — A07: notação e supressão de fator

A lista prescreve a letra ordinária B, mas o corpo francês corrente tem a letra caligráfica, enquanto o diplomático tem B. Também manda suprimir uma ocorrência determinada do fator de norma. Há outras ocorrências da norma em frases matemáticas distintas. A decisão é registrar exatamente os dois lugares impressos na nota, sem executar uma remoção global ou escolher uma ocorrência por mera igualdade de cadeia de caracteres. As duas formas do índice na própria lista são preservadas em suas respectivas camadas.

## E3-04 — A45: emenda tipográfica e reformulação posterior

A substituição impressa por t²(t−v)² não é a forma da equação usada no francês corrente, cujo argumento foi reformulado. O português corrente acompanha esse argumento. A nota distingue a prescrição tipográfica da versão efetivamente adotada; não atribui uma nova prova a esta revisão documental.

## E3-05 — A53: nota herdada contraditória

O corpo português ainda contém A_lambda, enquanto sua nota herdada afirma que se adotou A_mu. O corpo francês corrente também conserva A_lambda. Por exigência de preservação integral do conteúdo das notas herdadas, o patch mantém cada palavra dessa nota e acrescenta imediatamente após ela uma nova explicação: a declaração de adoção diverge do corpo, e a lista prescreve A_mu. O aplicador aceita tanto a macro de rodapé antiga como a macro NotaEdicao introduzida na padronização paralela; confere que a macro herdada permaneceu intacta.

## E3-06 — B12: instruções de sinal opostas nas duas listas

A primeira instrução é invertida entre a lista diplomática e a corrente. A lista corrente prescreve d=p₂−p₁; a diplomática manda a substituição contrária. As listas portuguesas preservam cada versão. A nota da camada corrente segue explicitamente sua lista e remete também à correção coordenada de 20.4.8. Esta revisão não escolhe silenciosamente uma convenção nem modifica as fórmulas do corpo sem registro.

## E3-07 — B48 e B50: incorporação portuguesa já existente

O português corrente já suprimiu «estritamente» nos três lugares de B48 e nos dois de B50, embora o corpo francês corrente ainda conserve o termo. A edição diplomática portuguesa conserva a redação correspondente ao impresso. Mantém-se a emenda portuguesa existente, sustentada pela instrução explícita da lista. B51 e B52 ainda conservam o termo no português corrente; foram preparadas notas locais para essas entradas, sem confundi-las com B48 e B50.

## E3-08 — B53: duplicação do adendo de Raynaud

O francês conserva o adendo 21.4.9–21.4.13 na Lista 3. O português o reproduz no corpo de §21.4 e novamente na lista, em ambas as camadas. Verificou-se identidade byte a byte das duas cópias dentro de cada camada, já após a padronização terminológica, da frase de atribuição a Raynaud até o fim da demonstração de 21.4.13. As contagens e os hashes estão em B53_IDENTIDADE.tsv. As cópias originalmente recebidas diferiam em três ocorrências de “valorização”/“valoração”; o cotejo final conserva os hashes anteriores e as três substituições autorizadas em records/final_published/COMPARACAO_FINAL_RETIRADAS.tsv.

Por decisão da tarefa principal, a camada diplomática deve conservar a disposição impressa: o patch retira somente a cópia duplicada no corpo e a substitui por uma nota remissiva, mantendo o adendo integral na lista. Na corrente, conserva-se a incorporação, acrescenta-se uma nota de origem e diferenciam-se seus cinco rótulos pelo sufixo «-incorporado». Os rótulos franceses permanecem na lista. A tarefa principal pode fazer os aliases canônicos correntes preferirem o corpo. Os destinos estão em B53_LABELS.tsv.

## E3-09 — Alcance dos eventos de verificação

Os eventos são documentais: localização, leitura comparada, preservação dos segmentos matemáticos e prova de identidade das duas cópias de um texto. Não houve nova demonstração ou refutação matemática nesta tarefa. Quando a nota diz que um enunciado é incorreto ou retirado, atribui essa conclusão aos autores da lista. Os eventos de CHECK_EVENTS.tsv registram os itens como material levado de fonte, com o alcance explicado individualmente.

## E3-10 — Estado de integração

Este agente escreveu exclusivamente sua área de trabalho. As 79 operações foram validadas em memória, sobre 32 unidades distintas, sem gravar alterações na edição. As tabelas distinguem «proposto» de «aplicado». A tarefa principal executa a integração, registra o resultado efetivo e faz a compilação. A validação concluída está em PATCH_VALIDATION.tsv.



## Remissões inicialmente sem destino

Registro detalhado: `records/references_final/RELATORIO_REFERENCIAS.md`.

# Exame das 24 remissões remanescentes

## Resultado e alcance

As 24 ocorrências do inventário recebido representam 13 chaves. Há **16 ocorrências internas com destino identificável**, **2 referências à obra externa T** e **6 remissões cuja numeração não existe na seção fornecida**, embora o conteúdo matemático pertinente possa ser indicado. Foram preparados 11 aliases: dez relativos às chaves internas do inventário e um para a variante diplomática adicional de uma delas. Duas inserções de âncora resolvem o item IV.5.1.1.5, presente em ambas as camadas, mas sem rótulo.

Esta auditoria não alterou os corpos da edição. As propostas conservam os números e as palavras visíveis: corrigem a navegação ou acrescentam uma âncora invisível. Os estados da tabela descrevem **propostas de integração**, não a aplicação concluída.

O cotejo foi feito nas transcrições francesas current e diplomatic da edição francesa de 24 de outubro de 2026 e nas unidades portuguesas em composição. Não se cotejaram novas imagens dos impressos de EGA. Por isso, “erro de referência” neste relatório significa erro ou divergência no texto fornecido; não atribui sua origem material aos autores, à impressão original ou à transcrição.

A autoria deste exame é **GPT-6 Astra, OpenAI, ChatGPT Pro mode; esforço não exposto**.

## Decisões por chave

| Grupo | Chave recebida | Ocorrências | Decisão e destino |
|---|---|---:|---|
| RF01 | I.3.6.6 | 2 | Navegar a **I.3.6.5**. O próprio TeX francês conserva 3.6.6 como texto exibido, mas já usa I.3.6.5-fr como destino. A seção I.3.6 termina em 3.6.5. |
| RF02 | II.10.12.3.1 | 2 | Navegar a **I.10.12.3.1**. Trata-se da construção de um pré-esquema formal a partir de um sistema indutivo ádico; o capítulo II não tem §10. A finitude resulta em conjunto com III.4.8.1, já citado no mesmo período. |
| RF03 | I.4.6.11 | 1 | Corrigir a interpretação do detector. A expressão TeX \textbf{I}I exibe **II**, com formatação partida. O destino é **II.4.6.11**, sobre potências muito amplas de um feixe amplo. |
| RF04 | 0.11.7.4 | 2 | Manter a pendência de numeração. O conteúdo apropriado encontra-se em **0.11.7.3(iii)**, com 11.6.4–11.6.5; não existe 11.7.4 nas fontes fornecidas. |
| RF05 | 0.11.7.5 | 4 | Manter a pendência de numeração. Os cálculos com módulos planos relacionam-se a **0.11.6.5** e à redução de bicomplexos a complexos totais em **0.11.7.3(iii)**. Não existe 11.7.5 nas fontes fornecidas. |
| RF06 | I.4.14.5 | 2 | Navegar a **III.1.4.15.5**, o critério afim de planicidade. A leitura diplomática é (1.4.14.5); a corrente, (I, 4.14.5). Ambas são defeituosas. O contexto das duas utilizações determina o lema citado. |
| RF07 | 0.1.3.7.1 | 2 | Alias para **0_I.3.7.1**, rótulo 0.3.7.1-fr da parte I. O numeral extra só está na chave técnica; o texto visível é correto. |
| RF08 | 0.1.4.3.1 | 2 | Alias para **0_I.4.3.1**, rótulo 0.4.3.1-fr da parte I. O numeral extra só está na chave técnica. |
| RF09 | T.1.8 | 2 | Citação externa: **A. Grothendieck, Sur quelques points d’algèbre homologique, §1.8**. Não corresponde a uma lacuna de EGA. |
| RF10 | IV.5.1.1.5 | 2 | Inserir rótulo no item em negrito **(5.1.1.5)** em IV2, nas duas camadas. O enunciado já está integralmente presente. |
| RF11 | IV.8.5.2.6 | 1 | Navegar a **IV.8.5.2(ii)**. A fonte corrente já fornece essa correção; o item afirma a descida de módulos de apresentação finita a um estágio do limite. |
| RF12 | IV.17.9.7 | 1 | Navegar a **IV.17.9.6**, cuja afirmação é exatamente a anunciada em IV.10.4.11. A fonte corrente já corrige a remissão antecipada. O capítulo posterior está presente no corpus completo. |
| RF13 | IV.21.6.4.3 | 1 | Navegar a **IV.21.6.4.2**, o morfismo de feixes de monoides que está sendo construído. A fonte corrente e uma nota diplomática portuguesa já identificam a correção. |

Cada ocorrência tem sua própria linha em REFERENCIAS_24_REEXAMINADAS.tsv, com trecho francês de ambas as camadas, localização portuguesa, motivo específico e limite da decisão. As verificações dos destinos estão registradas separadamente em TESTEMUNHOS_ALVOS.tsv, com hashes dos arquivos e dos trechos.

## As seis remissões de hiper-homologia

O fim de 0.11.7 foi lido em ambas as fontes francesas: após 11.7.1, 11.7.2 e 11.7.3, começa imediatamente a subseção 11.8. Logo, a ausência de 11.7.4 e 11.7.5 não decorre apenas de um rótulo perdido no português. Não se deve inserir um enunciado fictício com esses números.

Em III.6.6.2, o texto aplica a hiper-homologia do bifuntor tensorial a dois bicomplexos limitados inferiormente. A observação 0.11.7.3(iii) faz justamente essa definição: associa a cada bicomplexo seu complexo simples total e define a hiper-homologia do bifuntor por meio dos dois complexos totais, remetendo a 11.6.4 e 11.6.5. A errata III,23 acrescenta a hipótese de exatidão nos argumentos projetivos, já contemplada na auditoria das listas; para o tensor sobre um anel, essa hipótese é satisfeita por projetivos.

Em III.6.7.4, um dos bicomplexos reduz-se a \(A\) no bidegrau \((0,0)\). Em III.6.7.6, os termos de um dos bicomplexos são \(A\)-planos. São precisamente situações em que o tensor derivado pode ser calculado pelo tensor ordinário do complexo plano, utilizando a regra de resoluções acíclicas de 0.11.6.5 e a passagem ao complexo total descrita em 0.11.7.3(iii). Isso permite fornecer ao leitor referências de apoio concretas.

A correspondência de conteúdo, porém, não resolve documentalmente se o número 11.7.5 é uma gralha por 11.6.5, uma referência a outra numeração ou outra divergência da transcrição. A recomendação é conservar a ocorrência com uma explicação e, se desejado, oferecer um vínculo **explicitamente editorial** para os resultados pertinentes. Não incluir esses dois números na tabela de aliases como se fossem denominações comprovadamente equivalentes.

O exame dessas seis remissões identifica a natureza do cálculo e os resultados pertinentes. Não constitui uma nova prova completa da teoria geral de hiper-homologia ou das seis sequências espectrais.

## O critério afim de planicidade

As passagens em III.7.9.7 e III.7.9.14 permitem identificar o alvo com maior precisão que uma simples semelhança de números. O lema III.1.4.15.5 afirma, para um homomorfismo \(A\to B\), \(f:\operatorname{Spec}(B)\to\operatorname{Spec}(A)\) e um \(B\)-módulo \(M\), que \(\widetilde M\) é \(f\)-plano se e somente se \(M\) é um \(A\)-módulo plano.

Em III.7.9.7, essa equivalência permite passar da estabilidade algébrica da planicidade por mudança de base, citada em 0_I.6.2.1, à planicidade dos feixes obtidos por imagem inversa. Em III.7.9.14, o texto acaba de provar que \(M_{(g)}\) é \(A\)-plano e usa a remissão para concluir que o feixe correspondente é plano sobre a base. O lema identificado tem exatamente essas hipóteses e essa conclusão; I.4.14.5 e III.1.4.14.5 não existem.

As duas ocorrências diplomáticas de (1.4.14.5) não entraram nas 24 linhas do detector. Elas estão registradas em OCORRENCIAS_ADICIONAIS.tsv e motivam o décimo primeiro alias proposto, restrito a essas passagens.

## Obra T

A bibliografia francesa de I, item [6], registra o artigo de Grothendieck. A identificação da seção 1.8 foi também conferida no próprio artigo: o sumário e a página 133 dão a seção sobre limites indutivos e projetivos. A página do periódico identifica título, autor e DOI.

- Página do periódico: <https://www.jstage.jst.go.jp/article/tmj1949/9/2/9_2_119/_article>.
- DOI: <https://doi.org/10.2748/tmj/1178244839>.
- Cópia do artigo primário consultada: <https://people.math.osu.edu/anderson.2804/teaching/grothendieck_tohoku.pdf#page=15>.

O PDF direto de J-STAGE não respondeu na consulta; o texto foi conferido na cópia do artigo hospedada pela Ohio State University. Não se incorporou cópia do artigo à edição. O número 1.8 deve continuar visível na citação e pode receber um vínculo externo, sem produzir um destino interno fictício T.1.8.

## Observação colateral: referência existente que aponta ao enunciado errado

Na demonstração de IV.17.12.2, ambas as camadas citam (17.9.6) para concluir que uma imersão é aberta a partir de sua propriedade nas fibras. No arquivo fornecido, esse é o conteúdo do **corolário 17.9.5**; a proposição 17.9.6 trata de endomorfismos monomórficos de apresentação finita. A referência não foi detectada como ausente, porque o número 17.9.6 existe.

Uma eventual correção de navegação deve ser **local a essa ocorrência** de IV.17.12.2. Não se pode criar um alias global IV.17.9.6 → IV.17.9.5, pois isso desviaria as referências corretas à proposição de automorfismos, inclusive RF12. Essa observação não altera a contagem das 24 ocorrências recebidas; suas duas camadas estão registradas à parte.

## Integração e arquivos

- REFERENCIAS_24_ENTRADA.tsv: fotografia do inventário recebido, anterior à integração coordenada.
- REFERENCIAS_24_REEXAMINADAS.tsv: 24 decisões individualizadas.
- TESTEMUNHOS_REMISSOES.tsv: 72 testemunhos das chamadas, francês nas duas camadas e português da ocorrência.
- TESTEMUNHOS_ALVOS.tsv: 50 testemunhos dos destinos ou conteúdos pertinentes, incluindo a bibliografia de T.
- ALIASES_PROPOSTOS.json: 11 propostas de resolução. Não contém aliases automáticos para 0.11.7.4/0.11.7.5.
- ANCORAS_PROPOSTAS.json: duas inserções por âncora textual exata, sem offsets.
- OCORRENCIAS_ADICIONAIS.tsv: duas formas diplomáticas de RF06 e duas remissões locais de IV.17.12.2.
- CHECK_EVENTS.tsv: 24 eventos de cotejo e identificação de referência.
- CHECK_EVENTS_ADICIONAIS.tsv: quatro eventos referentes às ocorrências adicionais.
- CONTAGENS.json: contagens da auditoria principal.
- audit_references.py: gerador dos registros principais; somente lê as fontes e escreve nesta pasta de trabalho.

As linhas e hashes são os observados no momento do cotejo; as âncoras textuais e os rótulos são os mecanismos de integração, pois notas inseridas por outros trabalhos podem deslocar as linhas. Depois de aplicar as propostas, a coordenação deve registrar quais delas foram efetivamente integradas e regenerar o inventário de navegação.


## Navegação final e obras externas

Registro detalhado: `records/link_audit/entrega/RELATORIO_NAVEGACAO_FINAL.md`.

# Revisão final da navegação, das bibliografias e do adendo B53

**Data:** 29 de novembro de 2026. **Responsável:** GPT-6 Astra, OpenAI, ChatGPT Pro mode; esforço não exposto.

## Resultado e alcance

A navegação das unidades foi congelada após a correção dos destinos identificados nesta revisão. O inventário final contém **22.781 usos de `EGALink`: 22.609 remissões numéricas e 172 remissões editoriais**. Todos os destinos desses usos estão registrados. O registro canônico contém **13.511 destinos, contando separadamente as duas camadas**. A última passagem do vinculador não encontrou nova remissão numérica que pudesse acrescentar com suas regras.

As três listas foram examinadas por entrada, respeitando o capítulo do lugar corrigido: **442 ocorrências de entradas nas duas camadas, com 808 remissões vinculadas no estado final**. A reprodução adicional da Lista 1 em EGA I, que não usa os rótulos de entrada `errata:L1`, foi examinada separadamente: **112 remissões**, todas com o capítulo correto. Assim, esta verificação das listas abrange 920 remissões nas ocorrências entregues. As contagens de entradas não incluem essa reprodução adicional. Os registros `CONTEXTO_CAPITULO_ERRATAS.tsv`, `REMISSOES_LISTAS_REEXAMINADAS_FINAL.tsv` e `LISTA1_REPRODUCAO_EM_I.tsv` delimitam precisamente esses universos.

Permanecem **18 registros de referências sem vínculo**, todos classificados: seis remissões autorais a dois números ausentes do corpus, duas citações de obra externa e dez números antigos que a própria Lista 3 manda substituir. A única questão editorial de destino ainda sem solução segura é a identificação exata de **0.11.7.4 e 0.11.7.5**. A ausência de vínculo nesses lugares é deliberada e documentada; nenhuma equivalência foi fabricada.

A revisão utilizou os arquivos franceses e portugueses fornecidos, as unidades integradas, os registros de decisões anteriores e os scripts de geração. **Não houve novo cotejo de imagens do impresso histórico.** A identificação de um erro na leitura fornecida não deve ser convertida em alegação de erro tipográfico do original não examinado. Esta revisão é de navegação e de preservação textual; não constitui uma nova demonstração geral dos resultados matemáticos citados.

## Destinos corrigidos e regras que os justificam

O exame inicial encontrou 178 divergências entre o capítulo explícito e o destino do vínculo. **174 eram destinos incorretos; quatro eram redirecionamentos já deliberados e foram preservados.** Cada divergência tem testemunho francês, lugar português, número visível, decisão e verificação posterior nos registros `DESTINOS_EXPLICITOS_REEXAMINADOS.tsv` e `DESTINOS_EXPLICITOS_POS_INTEGRACAO.tsv`.

Oito ocorrências, correspondentes a quatro lugares nas duas camadas, perdiam o capítulo após o encerramento de um subitem: III 4.4.2 precisava de II 5.4.2; III 7.9.14, de II 5.4.4; a prova de IV 6.3.1, de 0.16.4.8; IV 9.1.5, de II 5.5.3. As outras 166 correções decorriam do reconhecimento incompleto de capítulos em marcação matemática. O número escrito na remissão permaneceu intacto em todos esses casos.

A primeira atualização automática gerou outras 90 mudanças, que foram examinadas integralmente: **oito eram corretas e 82 eram regressões**, posteriormente revertidas. As regressões confundiam o subscrito romano de capítulo 0 com outro capítulo, transportavam um capítulo de um parêntese ancestral para uma referência interna ou tratavam um zero de expressão matemática como indicação de capítulo. As 90 decisões estão em `REEXAME_90_EXTRAS.tsv`.

O comportamento final do analisador é o seguinte:

- Dentro de parênteses, governa o grupo aberto mais interno. Um subitem já encerrado não apaga o capítulo do grupo que o contém; um grupo interno ainda aberto não herda indiscriminadamente o capítulo do ancestral.
- Fora de parênteses, o reconhecimento depende de indicação tipográfica explícita de capítulo, de menção textual de capítulo imediatamente ligada à referência ou do contexto de índice. Um zero comum de uma fórmula não é indicação de capítulo.
- As formas com `\rm`, com ou sem chaves, e `\textsubscript` são normalizadas para reconhecer o capítulo. Em `0_I`, `0_{III}` e formas equivalentes, o capítulo continua sendo 0.
- As abreviaturas de obras externas G, T e M prevalecem sobre numerais romanos posteriores na mesma referência. Esses numerais designam capítulos da obra externa.
- O ponto de fim de frase não impede reconhecer um número de referência, mas o analisador não corta um número seguido de outro algarismo.
- Nas erratas, a referência sem capítulo herda o capítulo do lugar ao qual a entrada se dirige. Não se adota automaticamente o capítulo do volume que hospeda a lista nem se atribui a EGA existente uma menção a capítulo futuro.

Foram reexaminados **todos os 1.564 vínculos acrescentados pela primeira atualização**. Desses, 164 eram vínculos internos indevidos para obras externas. A mesma revisão identificou outros 64 vínculos antigos desse tipo para M. Foram retirados, ao todo, **228 wrappers externos incorretos**, conservando literalmente os números: 134 de G, 28 de T e 66 de M. Duas referências da Lista 2 separadas da indicação de capítulo por uma quebra de linha receberam o destino I.2.1.8. O registro histórico `REEXAME_LINKS_NOVOS.tsv` contém os 1.564 casos novos e os 66 casos adicionais. O inventário final, e não os campos de destino histórico dessa tabela, determina o estado entregue.

## Decisões locais preservadas e novas identificações

Permaneceram os redirecionamentos RF02 e RF06, documentados na revisão anterior: a remissão impressa como II 10.12.3.1 chega a I 10.12.3.1; as variantes da chave defeituosa 4.14.5 chegam ao lugar III 1.4.15.5 identificado pelo conteúdo. Também permaneceu, apenas em IV 17.12.2, o vínculo do número visível 17.9.6 para IV 17.9.5. Não foi criado um alias global que alterasse outras remissões legítimas a IV 17.9.6.

Duas chaves ausentes admitiram identificação substantiva adicional, em seis ocorrências:

| Número conservado no texto | Destino efetivo | Verificação |
|---|---|---|
| 0.11.6.6, nos dois índices de III1 e nas duas camadas | 0.11.6.4 | A subseção fornecida termina em 11.6.5; 11.6.4 introduz exatamente a hiper-homologia de um bifuntor em relação a dois complexos, objeto nomeado e notado pelos índices. |
| 0_I 6.3.5, em 0_IV 19.7.1.6, nas duas camadas | 0.7.3.6 | A subseção 6.3 fornecida termina em 6.3.4. O argumento usa a completude de B/m_AB: esse quociente é um B-módulo finito quando B é local noetheriano completo, e 0.7.3.6 fornece precisamente a completude dos módulos finitos. |

São decisões de destino, não alterações silenciosas do número impresso. `DECISOES_DUAS_CHAVES_ADICIONAIS.tsv` contém os testemunhos e os limites dessa identificação.

O inventário independente final de capítulos explícitos abrange **6.622 remissões**. Não encontrou referência sem vínculo cujo destino literal exista no registro. As dez diferenças entre destino literal e efetivo são exatamente RF02, RF06 e as seis ocorrências das duas chaves da tabela. As seis remissões explícitas sem vínculo são as ocorrências de 0.11.7.4 e 0.11.7.5. Os três inventários finais de capítulos explícitos permitem conferir cada ocorrência.

## Referências nas listas de erratas

A revisão de contexto por entrada corrigiu **44 destinos** e retirou **dois vínculos** indevidos de 0.21.5.5 para IV.21.5.5. Outros **42 números anteriormente sem wrapper** receberam vínculo com o capítulo indicado pela entrada. Essas operações são registradas separadamente das mudanças da primeira atualização; não se devem somar todas as tabelas históricas como se seus universos fossem disjuntos.

Foi acrescentada, nas duas camadas, a âncora `I.5.1.11` na observação já impressa no adendo 2B8. O texto e o número da observação não foram alterados. A âncora resolveu quatro remissões: duas no cabeçalho reproduzido e duas em notas locais do capítulo I. A passagem final pelas 442 entradas não propôs nova correção. A reprodução da Lista 1 em I também não exigiu mudança.

As 18 ocorrências restantes ficam assim dispostas:

| Grupo | Ocorrências nas duas camadas | Decisão |
|---|---:|---|
| 0.11.7.4 e 0.11.7.5 em III2 | 6 | Conservar sem vínculo. A seção 11.7 termina em 11.7.3; 11.7.3(iii) e 11.6.5 têm conteúdo pertinente, mas falta fundamento para escolher uma equivalência exata. |
| T.1.8 em IV3 | 2 | Referência à obra externa Tôhoku, já identificada em RF24. Nenhum destino EGA é criado. |
| Lista 3A18: antigo 0.17.1.10 | 2 | Número antigo sem vínculo; a substituição 0.17.3.3 está vinculada. |
| Lista 3A20: antigo 0.21.5.5 | 2 | Número antigo sem vínculo; a substituição 0.21.5.3 está vinculada. |
| Lista 3A40: antigo IV.5.5.1.2 | 2 | Número antigo sem vínculo; a substituição 0.16.3.9.2 está vinculada. |
| Lista 3A52: antigo IV.17.9.7 | 2 | Número antigo sem vínculo; a substituição IV.17.9.6 está vinculada. |
| Lista 3A56: antigo IV.6.5.11 | 2 | Número antigo sem vínculo; a substituição IV.6.15.11 está vinculada. |

O registro `REFERENCIAS_FINAIS_NAO_LIGADAS.tsv` fornece arquivo, linha, motivo e decisão para cada ocorrência. Os dez números antigos citados pela própria errata não são dez novas referências autorais de conteúdo desconhecido.

## Texto visível, prefixo IV2 e macros de referência

As **222 unidades** foram comparadas com o instantâneo anterior à revisão final. A comparação remove apenas os wrappers numéricos, a âncora nova I.5.1.11 e as notas editoriais, além de normalizar espaços. Os hashes do texto autoral assim delimitado coincidem em todas as unidades. A exclusão das notas editoriais permite a inserção, por outra revisão, de três notas locais ausentes; não afirma identidade de notas que foram deliberadamente acrescentadas. Nenhuma palavra, número ou fórmula do corpo autoral foi alterada pelas operações de navegação aqui realizadas. A evidência está em `TEXTO_VISIVEL_PRESERVADO.tsv`.

Os **1.528 registros de destino de IV2** foram recalculados a partir dos rótulos recebidos. O prefixo de proveniência `IV.2.` nas seções 3, 4 e 5 não foi tratado como seção 2 adicional. Todos coincidem com o registro canônico. Os **12.806 usos efetivos de `sref` e `eref`** foram examinados quanto à regra de texto visível do preâmbulo: 12.804 são remissões EGA com o número canônico correto e dois são T.1.8, que exibem 1.8 e continuam externos. Não foi encontrado efeito adverso de truncamento do prefixo nos usos existentes. Essa conclusão é sobre os argumentos efetivamente usados, não uma garantia para qualquer chave arbitrária que se possa passar às macros no futuro.

Nos leitores por parte, os destinos de outras partes permanecem como texto, conforme a arquitetura adotada. No cumulativo, os aliases e os destinos de todas as partes ficam disponíveis. O inventário registra a parte de origem e a parte de destino, sem confundir ausência deliberada de ligação entre partes no leitor individual com referência inexistente.

## Bibliografias e adendo de Raynaud B53

Os **oito blocos bibliográficos** — quatro partes que contêm bibliografia, em duas camadas — foram comparados integralmente com os cumulativos. Após permitir somente o prefixo da chave interna por parte, texto, ordem e rótulos opcionais visíveis são idênticos. A citação de IV 20.1.13 usava a chave IV-37, cujo item aparece como [Cara] na bibliografia de III1. A substituição automática inicial faria o cumulativo exibir [Cara] em lugar do [37] visível da citação. A correção separa os dois dados: `\EGAForeignCite{III1:IV-37}{37}` exibe **[37]** e chega ao item bibliográfico correto. Há uma ocorrência por camada, ambas confirmadas. Os registros são `BIBLIOGRAFIAS_CUMULATIVAS.tsv` e `CITACOES_ENTRE_PARTES.tsv`.

B53 é o adendo de Raynaud com IV 21.4.9–21.4.13. A retirada da cópia duplicada da camada diplomática não suprimiu conteúdo: a lista final conserva integralmente os cinco itens e as quatro provas. O item 21.4.12 é uma observação, sem prova separada. A camada corrente conserva também a cópia incorporada ao corpo, identificada por rótulos próprios e nota de origem; seu texto autoral coincide com o da lista. A camada diplomática conserva o adendo na lista e tem, no antigo lugar da cópia duplicada, uma nota de localização.

Há uma precisão necessária na história da identidade das cópias. **Nos arquivos portugueses inicialmente recebidos, elas não eram byte a byte idênticas:** o corpo tinha três ocorrências de «valorização» onde a lista já tinha «valoração». Depois dessa padronização terminológica, e antes da retirada da duplicata, eram idênticas, como registrado pela revisão responsável. A presente comparação confirmou que a lista final preserva o texto da lista inicial sem precisar dessa normalização lexical, e que preserva também o texto da cópia inicial do corpo quando se admitem exatamente as três padronizações. As duas camadas foram comparadas separadamente; suas variantes não foram fundidas. `B53_VERIFICACAO_POS_INTEGRACAO.tsv` registra os hashes, as cinco numerações, as quatro provas, as normalizações e a posição final; `B53_DESTINOS_FINAIS.tsv` confirma os destinos dos cinco itens em ambas as camadas.

## Estado de entrega e limites

Não resta bloqueio novo de navegação identificado por esta revisão. As seis remissões autorais sem alvo seguro continuam explicitamente abertas; as demais ocorrências sem vínculo têm disposição conhecida. As unidades foram entregues congeladas ao coordenador, que realiza a geração e a compilação de liberação. Este relatório não afirma que a construção final dos 19 PDFs ou sua revisão visual tenha sido executada por este revisor.

As tabelas históricas documentam decisões no momento de cada exame; as tabelas com sufixo `FINAL`, o inventário `INVENTARIO_EGALINK_FINAL.tsv` e os registros canônicos copiados do estado congelado descrevem o resultado entregue. `CHECK_EVENTS.tsv` usa tipos de verificação de navegação, bibliografia e preservação textual, sem classificar mera tradução ou identidade de texto como prova matemática.


## Aplicação e estado final

As decisões reunidas acima foram integradas nos fontes ou nos leitores conforme sua natureza. As expressões “proposta” em tabelas de planejamento identificam uma etapa histórica; os inventários de aplicação e cobertura final determinam o estado entregue. Não resta questão editorial aguardando resposta do usuário. As remissões mantidas como texto têm uma decisão concluída, não uma tarefa de adivinhar o destino.
