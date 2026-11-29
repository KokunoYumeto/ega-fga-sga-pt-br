# Decisões de execução

## D001 — Ordem e trabalho simultâneo

Os blocos contíguos 0 §§14–18, 0 §§19–20 e 0 §§21–22 são traduzidos em paralelo; o responsável principal trata IV §1 e da montagem. Cada bloco segue a ordem francesa. A montagem final e os registros seguem integralmente a ordem do original. A simultaneidade reduz o tempo sem alterar a sequência de leitura nem a responsabilidade por cada lugar.

## D002 — Chaves dos rótulos

A convenção expressa de `standard/NOTATION_EGA.md`, §6, prevalece sobre as chaves antigas terminadas em `-pt-br`: conservam-se os rótulos franceses, inclusive `-fr`, pois identificam lugares e permitem o transporte de correções. As mudanças dos rótulos anteriores ficam em `CAMBIOS.tsv`.

## D003 — Revisão b e confiança baixa

Aplica-se `suave`, conforme `DECISIONS_20261119b.tsv`, embora a versão anterior de `APPLY_PLAN_20261119.md` indique o inverso. As propostas de confiança baixa para `anneau de valuation` e `schéma en groupes` não desencadeiam normalização: registra-se cada ocorrência e conserva-se a forma da edição quando já existente. Para passagens novas sem testemunho anterior, uma escolha lexical necessária é explícita e reversível.

## D004 — Alcance da árvore e das cópias

A árvore entregue abrange EGA IV.1, nas duas camadas, na disposição de `worktree/pt_BR` e `repo/editions`. Os demais volumes fornecidos são testemunhos e não entram no ZIP. Os textos portugueses necessários à integralidade dos leitores entram como partes da edição resultante. Nenhuma transcrição francesa, papel, scan ou cópia integral de arquivo de entrada é incluída como fonte. Dependências tipográficas indispensáveis, expressamente exigidas para compilar os leitores isoladamente, acompanham a edição.

## D005 — Eventos matemáticos

Traduzir, cotejar redação, comparar tokens TeX e conferir o transporte de uma correção são atos editoriais; não constituem demonstração independente. Os enunciados apenas transportados são registrados como `carried as background without fault found`, com essa limitação explícita. Somente verificações matemáticas efetivamente realizadas podem receber outra classe de evento.

## D006 — Identidade do modelo e esforço

Esta execução é identificada como GPT-6 Astra, OpenAI, ChatGPT Pro mode. A configuração de esforço não é exposta à execução e não se inventa um valor. As atribuições históricas aos modelos e esforços indicados nos documentos fornecidos são preservadas com seu alcance.

## D007 — Referências de arquivo e privacidade

Os registros usam caminhos relativos aos pacotes fornecidos ou à entrega. Não reproduzem os caminhos pessoais registrados nos campos de procedência das listas antigas, nem endereços de correio eletrônico. Identificadores e links públicos de projetos são preservados.

## D008 — Termo provisório nas passagens novas sobre valuation

As passagens existentes conservam `anel de valorização` em 17.1.4 e `anéis de valoração` em 17.3.7: a decisão de baixa confiança não autoriza normalizá-las. Nas passagens sem tradução anterior, adota-se provisoriamente `anel de valoração`, com 17.3.7 como testemunho interno e reversibilidade explícita. Essa regra é comum aos blocos traduzidos em paralelo.

## D009 — Conflitos nas antigas propostas de grafia

As 107 linhas RESPELL foram cotejadas individualmente. Conserva-se o TeX da fonte francesa autorizada por esta tarefa quando uma proposta antiga mudaria K para R, alteraria a pontuação matemática ou fundiria o comando\\noindent com I, II, III, IV ou V. Os 92 casos não aplicáveis têm motivos próprios em HECHO_REVISADO.tsv; 15 grafias já estão presentes. Não se desfaz a notação atual apenas para reproduzir um estado antigo.

## D010 — Leituras matemáticas problemáticas

As afirmações fornecidas em 0.19.10.3(i) e 0.22.2.6 foram mantidas nas duas traduções. As notas externas ao texto apresentam os contraexemplos e os refinamentos identificados nos eventos. Não se atribui o problema ao impresso sem conferir o impresso, que não foi consultado.

## D011 — Ajustes exclusivos dos leitores

As primeiras compilações completas já tinham zero caixas salientes. A inspeção visual motivou uma quebra explícita na matéria de créditos, uma reserva mínima de três linhas antes de cabeçalhos de enunciados e demonstrações e alinhamento à esquerda apenas no ambiente 18.5.3, que contém uma quebra de linha na fonte. Esses ajustes ficam na montagem e no preâmbulo do leitor; os agregados, fórmulas e unidades autorais permanecem byte a byte iguais.

A reserva de linhas respeita também o estado de proibição de quebra após títulos de seção (`if@nobreak`), para que o próprio ajuste não separe uma subseção de seu primeiro parágrafo. A versão final foi reinspecionada nas páginas físicas 162–163 e 175 de ambas as camadas. A compilação isolada e a comparação exata dos corpos com os agregados foram aprovadas.
