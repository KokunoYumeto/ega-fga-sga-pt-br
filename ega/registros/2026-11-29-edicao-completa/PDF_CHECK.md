# Verificação dos dezenove leitores PDF

**GPT-6 Astra, OpenAI, modo ChatGPT Pro; o modo não expõe configuração de esforço.**
29 de novembro de 2026.

## Estado aceito

Os **19 PDFs** compilaram em três passagens, **sem erro**, **sem caixa excedente
acima de 2 pt** e **sem destino de navegação inválido**. O conjunto aceito está
documentado em `records/builds/entrega/summary.json`: quinze compilações da fase
`release_final`, cujos fontes ficaram idênticos, e quatro reconstruções finais
de I e dos cumulativos. `COMPOSICAO_FASE.tsv` identifica a origem real de cada
compilação. Os hashes dos fontes e PDFs foram conferidos após essa reunião.

Há 25 avisos de expansão de fontes do pdfTeX,
explicitamente identificados nos logs. Não são erros nem referências ausentes.
Restam quatro caixas verticais excedentes de 0,34708 pt: IV4 nas duas camadas
e os dois cumulativos. Não há excedente horizontal acima do limite.

| Leitor | Páginas | Avisos | Caixas excedentes | Máximo (pt) | Páginas da amostra final |
| --- | --- | --- | --- | --- | --- |
| EGA_I_PTBR_CURRENT | 168 | 0 | 0 | 0 | 49, 88, 100, 149, 152 |
| EGA_I_PTBR_DIPLOMATIC | 169 | 0 | 0 | 0 | 49, 88, 100, 149, 152, 153 |
| EGA_II_PTBR_CURRENT | 155 | 1 | 0 | 0 | 31, 78, 153 |
| EGA_II_PTBR_DIPLOMATIC | 155 | 1 | 0 | 0 | 31, 78, 153 |
| EGA_III1_PTBR_CURRENT | 118 | 0 | 0 | 0 | 24, 55, 116 |
| EGA_III1_PTBR_DIPLOMATIC | 118 | 0 | 0 | 0 | 24, 55, 116 |
| EGA_III2_PTBR_CURRENT | 66 | 1 | 0 | 0 | 13, 34, 62 |
| EGA_III2_PTBR_DIPLOMATIC | 66 | 1 | 0 | 0 | 13, 34, 62 |
| EGA_IV1_PTBR_CURRENT | 188 | 2 | 0 | 0 | 30, 91, 132, 159 |
| EGA_IV1_PTBR_DIPLOMATIC | 187 | 2 | 0 | 0 | 30, 37, 90, 94, 159, 184 |
| EGA_IV2_PTBR_CURRENT | 166 | 2 | 0 | 0 | 30, 74, 143 |
| EGA_IV2_PTBR_DIPLOMATIC | 164 | 2 | 0 | 0 | 30, 33, 74, 82, 142, 161 |
| EGA_IV3_PTBR_CURRENT | 175 | 0 | 0 | 0 | 35, 88, 172 |
| EGA_IV3_PTBR_DIPLOMATIC | 174 | 0 | 0 | 0 | 35, 87, 171 |
| EGA_IV4_PTBR_CURRENT | 251 | 3 | 1 | 0.34708 | 50, 126, 248 |
| EGA_IV4_PTBR_DIPLOMATIC | 249 | 3 | 1 | 0.34708 | 50, 124, 246 |
| EGA_PTBR_COMPLETO_CURRENT | 1270 | 2 | 1 | 0.34708 | 252, 634, 1251 |
| EGA_PTBR_COMPLETO_DIPLOMATIC | 1265 | 2 | 1 | 0.34708 | 253, 634, 1246 |
| EGA_PTBR_NOTAS_MATEMATICAS | 27 | 3 | 0 | 0 | 7, 14, 25, 26, 27 |


As páginas são posições físicas nos novos PDFs, não números do impresso
francês. A tabela reúne somente observações associadas ao **SHA-256 do PDF
entregue**, ou a imagens finais cuja identidade com uma imagem já aberta foi
comprovada. São 71 posições distintas de amostra final. Todas as
aberturas efetivas e as comparações de identidade conservam métodos separados
em `records/PDF_AMOSTRA_FINAL.tsv`; uma identidade não é contada como nova
abertura de imagem.

## Inspeção visual e versões

As páginas foram renderizadas em PNG com PyMuPDF e efetivamente abertas com
`view_image`. Folhas de contato foram usadas para amostras distribuídas;
páginas individuais e detalhes ampliados resolveram dúvidas concretas.
Foram examinados texto, diagramas, fórmulas, índices, notas, cabeçalhos,
rodapés e marcadores marginais. A extração textual serviu para localizar os
alvos e para controles documentais; não substituiu a leitura das imagens.

- `records/visual_qa_base/`: 24 páginas distribuídas dos oito leitores de I a
  III2, três frentes comuns e dois controles de páginas vazias, na versão
  inicial da inspeção. Seus hashes e problemas históricos permanecem claros.
- `records/visual_qa_notes/`: cinco páginas do volume de notas e três páginas
  dos sumários cumulativos com números de quatro dígitos. O PDF final de
  notas conserva exatamente o SHA-256 do volume já inspecionado.
- `records/visual_qa_release/`: reabertura dos marcadores de páginas originais
  vazias e amostras cumulativas; a subpasta `polished/` contém quatro alvos
  de notas depois de listas; `final/` contém a amostragem dos PDFs finais de
  II, III1 e cumulativos e a conferência de identidade dos outros leitores.
- `records/visual_qa_polished/`: 31 imagens efetivamente abertas de I, IV1 e
  IV2 ao longo das fases, mais seis imagens finais comprovadamente idênticas
  a imagens já aprovadas. A cadeia de imagens e hashes distingue cada fase.
- `records/qa_iv/`: 24 páginas de IV nas duas camadas. As quatro diplomáticas
  conservaram o hash do PDF inspecionado. A página 171 de IV3 diplomática foi
  reaberta diretamente para esclarecer a aparência de uma miniatura.
- `records/qa_iv_final/`: seis páginas de IV3 e IV4 correntes reabertas após
  os últimos ajustes, com texto, fórmulas, rodapés, índice e erratas legíveis.

As imagens `focus` produzidas automaticamente, quando não utilizadas, não são
contadas como inspeções adicionais. As conclusões visuais são **amostrais**;
não se afirma que todas as 5131 páginas reunidas
nos dezenove PDFs foram abertas uma a uma.

## Defeitos observados e correções verificadas

1. **Sumário com quatro dígitos.** A coluna de páginas e o recuo direito foram
   ampliados no preâmbulo. As páginas 13–14 dos sumários foram examinadas;
   títulos longos e números permanecem separados.
2. **Páginas originais sem texto.** Quebras que geravam folhas novas vazias
   foram substituídas, no leitor, por marcadores conjuntos ou pela indicação
   “em branco” junto à página seguinte. II, III1, III2, IV3 e IV4 preservam os
   números originais. Os alvos foram conferidos em imagens; a varredura final
   não encontrou página quase vazia pelo critério declarado no script.
3. **Fecho “(Continua.)”.** O fecho de IV3 ficou junto à demonstração anterior,
   sem folha isolada. Nenhuma palavra da demonstração foi alterada.
4. **Chamadas de notas.** Chamadas próprias após listas passaram ao último
   parágrafo do item, ou à frase que introduz sua fórmula final. Linhas em
   branco antes de `NotaEdicao` deixaram de produzir um parágrafo contendo
   somente o marcador. Os seis casos observados em 0.7.2.4, 0.7.2.6 e I.5.1.10
   foram reabertos nas duas camadas. I.3.5.3 foi conferido antes do diagrama.
   Em I.10.11.7, a regra atravessa ambas as fórmulas consecutivas: a chamada
   ficou na introdução, antes da primeira, nas duas camadas; a continuação
   diplomática também foi aberta. Não resta defeito observado nesses alvos.

Todos esses ajustes pertencem ao preâmbulo ou ao gerador dos leitores.
As unidades, as fórmulas e as palavras das notas foram preservadas.
`records/GERACAO_CUMULATIVOS.tsv` registra as transformações.

## Caixas excedentes antes e depois

Os logs de todas as fases preservadas foram varridos. O máximo histórico é
**4.49997 pt**; **nenhuma fase teve caixa acima de 10 pt**.
Portanto, não havia página que acionasse a exigência de renderização específica
por exceder 10 pt. Os ajustes de composição eliminaram todos os excedentes
acima de 2 pt nos PDFs entregues. O máximo final é **0,34708 pt**.

## Navegação e frentes comuns

`records/PDF_NAVEGACAO.tsv` confere os dezenove PDFs, destinos nomeados,
âncoras canônicas, marcadores do documento e anotações. Não há destino ausente,
marcador fora do documento ou ligação interna inválida. O teste usa também
o objeto de ação PDF, distinguindo corretamente `GoToR` de links locais.

As notas têm **377 chamadas de ligação nos fontes**, representadas por
**417 anotações remotas no PDF** porque algumas áreas de ligação se dividem
em linhas. Todas apontam para destinos existentes de
`EGA_PTBR_COMPLETO_CURRENT.pdf`. Os dois arquivos devem permanecer na mesma
pasta. Os dezoito números mantidos deliberadamente sem ligação estão
documentados em `OPEN_DECISIONS.md`; não são destinos PDF quebrados.

As três frentes comuns foram abertas visualmente. O controle final encontrou
um único hash de texto para as dezenove páginas de créditos e outro para as
dezenove páginas de direitos. A identidade documental está em
`records/PDF_FRENTES_IDENTIDADE.tsv`. A história de créditos e fontes tem
auditoria própria em `ega/comum/PROVENIENCIA.md`.

## Comparação textual e alcance

O cotejo com os leitores portugueses publicados abrange as 222 unidades,
reconstituídas por intervalos e hashes. Os 697 ajustes terminológicos das
unidades, as 201 notas herdadas, as 172 notas novas e a única retirada de uma
cópia duplicada de B53 estão individualmente rastreados. Não ficou diferença
de corpo sem registro. O inventário francês confere separadamente os rótulos
e as fórmulas, sem usar uma fórmula citada somente em nota como prova de
identidade do corpo. Ver `records/final_published/` e `records/final_corpus/`.

A compilação, a colação textual, os hashes e a inspeção visual são controles
distintos. Nenhum deles é apresentado como demonstração de todos os resultados
matemáticos. Os reexames matemáticos efetivos conservam seus argumentos,
contraexemplos e tipos próprios em `CHECK_EVENTS.tsv` e nas notas.
