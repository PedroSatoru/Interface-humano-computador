# Entrega 10 — MoLIC

**Data:** 25/11/2026  
**Status:** 🟩 concluída  
**Responsabilidade:** 1 solução completa por integrante

## Objetivo da atividade

Modelar a interação como uma **conversa entre usuário e preposto do designer**, oferecendo visão global dos caminhos que permitem ao usuário atingir seus objetivos — incluindo alternativas e rupturas relevantes. MoLIC não deve ser reduzida a um fluxograma de telas.

> Use a **notação MoLIC ensinada na disciplina**. Este template foca critérios de qualidade e não substitui a legenda/notação apresentada em aula.

## Atenção a TCCs sem interface original

O MoLIC não modela o algoritmo por dentro. Ele modela a **conversa de interação necessária para que uma pessoa use a contribuição**.

Exemplos de conversas:

- usuário escolhe dados/parâmetros → sistema valida → usuário inicia análise → sistema comunica processamento → usuário interpreta resultado;
- usuário consulta histórico → refina filtros → abre execução → compara com outra;
- administrador seleciona perfil → altera permissão → sistema comunica consequências → administrador confirma/cancela;
- analista recebe alerta → examina evidências → classifica ocorrência → registra decisão.

Modele também rupturas plausíveis: entrada inválida, falha de processamento, ausência de resultado, permissão insuficiente, filtro sem resultados, conflito de alteração, cancelamento ou necessidade de recuperação.

## M01 — Conferir premissas da dedução

**Autor(a):** Pedro Henrique Correia de Oliveira — 22.222.009-7  
**Cenário de interação de origem:** [CI01 — Conferir a dedução antes de citar](09_modelo_conceitual.md#ci01--conferir-a-dedução-antes-de-citar)  
**Objetivo(s):** O01, O05, O06, O07  
**Tarefa(s) relacionada(s):** T01  
**Signos relevantes:** S01–S08, S11 e S12, conforme o [esquema de signos](09_modelo_conceitual.md#4-esquema-conceitual-de-signos)

### Diagrama

![MoLIC M01](../assets/10_molic/molic_m01.png)

**Fonte editável:** [SVG editável M01](../assets/10_molic/molic_m01.svg). [H] Modelo proposto, alinhado a CI01; P03-R1 da [Entrega 6](06_prototipacao_papel.md#5-alterações-após-a-entrevista) permanece proposta não implementada.

Notação: círculo cheio = abertura; círculo duplo = encerramento; retângulo arredondado dividido = cena com tópico e diálogos; quadrado preto = processamento do sistema; seta contínua = fala de transição; seta tracejada = recuperação de ruptura. `u:` usuário, `d:` preposto, `d+u:` diálogo sobre signos; PA = prevenção ativa. O canal duplo liga o processamento ativo à cena de acompanhamento. Acessos ubíquos não são necessários neste recorte.

### Leitura do diagrama

Explique em texto o caminho principal e pelo menos os caminhos alternativos/rupturas mais importantes.

#### Caminho principal

1. Abertura → informar pergunta e configuração (S01–S03). Com a pergunta preenchida, o cartão Ralph Loop Adaptado já envia; vazio apenas seleciona e mantém a conversa. Conferir modelo/provedor, limite de tokens por sessão e temperatura; corrigir valores inválidos antes de executar. O percurso usa Ralph para consultar as etapas.
2. Processamento do sistema → acompanhar estado e registros disponíveis (S04), alternando Gráfico/Chat no Ralph sem reexecutar. O canal duplo comunica andamento enquanto o processamento permanece ativo; não existe comando do usuário para “aguardar”. É possível cancelar.
3. Resposta disponível → conferir a premissa (S05–S08). Mariana localiza a etapa da constante e confronta `Ki = 0,4 nM`, as unidades e eventual uso de `Ka` com o artigo e o caderno. ✓ registra uma verificação automática, sem certificar a dedução; dado ausente não vira aprovação.
4. Examinar etapa → fechar ou ver o mesmo passo no Chat → voltar à conferência, sem nova execução. Encerrar após a decisão de aproveitamento ou deixar a dedução pendente para discussão com o orientador. A interface não registra essa decisão nem substitui a referência externa.

#### Alternativas e rupturas

| Situação | Onde ocorre | Como o usuário percebe | Caminho de recuperação/saída |
|---|---|---|---|
| Pergunta vazia/configuração inválida | Informar pergunta e configuração | S01–S03: vazio não envia; valores inválidos devem ser corrigidos | Permanecer na conversa, preservar o texto e corrigir; selecionar cartão vazio não inicia execução |
| Falha, inclusive antes do primeiro passo, ou ausência de resposta final | Processamento → recuperar falha | S04/S05/S11: mensagem legível, espera encerrada e parcial distinto de final | S12: Tentar de novo com a mesma pergunta/configuração ou encerrar; P03-R1 leva a recuperação ao Gráfico |
| Cancelamento | Acompanhar → processar cancelamento → retomar | S04: mensagem “Execução cancelada.”, distinta de erro ou conclusão | S12: Executar de novo com a entrada mantida ou encerrar, sem mostrar sucesso |
| Etapa, critério ou contexto indisponível | Conferência / examinar etapa | S06–S08: informar ausência; não preencher ✓ nem inferir raciocínio integral | Consultar o conteúdo disponível, voltar sem reexecutar ou deixar a decisão pendente para conferir com referência externa |
| Divergência de constante/unidade ou dúvida científica | Conferir premissa / examinar etapa | Registro permite localizar o uso de Ki/Ka, sem afirmar sua correção | Voltar à conferência, reconstruir no caderno e discutir com o orientador; encerrar com a dedução pendente é válido |

### Checklist específico de modelagem

- [x] Existe **ponto de abertura** coerente com o início do objetivo.
- [x] As **cenas de conversa** representam tópicos/assuntos, não nomes de páginas apenas.
- [x] As transições/falas deixam claro o que o usuário ou o sistema comunica.
- [x] Há **ponto(s) de encerramento** para objetivos concluídos/abandonados quando aplicável.
- [x] Processamentos do sistema estão representados conforme a notação adotada em aula, sem “inventar” fala do usuário.
- [x] Rupturas (breakdowns) relevantes têm feedback e caminho de recuperação, não becos sem saída.
- [x] Acessos ubíquos/atalhos só aparecem quando semanticamente justificáveis.
- [x] O diagrama cobre caminhos alternativos importantes, e não apenas o “happy path”.
- [x] Nomes de objetivos, tópicos e signos são coerentes com a Entrega 9.
- [x] O diagrama é legível em tamanho normal no GitHub.
- [x] O MoLIC representa a conversa usuário–sistema, não o fluxo interno do algoritmo.
- [x] Processamento, filtros, administração, relatórios e históricos incluem retornos/rupturas quando relevantes.

## M02 — Justificar avaliação técnica

**Autor(a):** Vitor Monteiro Vianna — 22.223.085-6  
**Cenário de interação de origem:** [CI02 — Relacionar verificação e consumo ao parecer](09_modelo_conceitual.md#ci02--relacionar-verificação-e-consumo-ao-parecer)  
**Objetivo(s):** O02, O05, O06, O07, O08  
**Tarefa(s) relacionada(s):** T02  
**Signos relevantes:** S01–S09, S11 e S12, conforme o [esquema de signos](09_modelo_conceitual.md#4-esquema-conceitual-de-signos)

### Diagrama

![MoLIC M02](../assets/10_molic/molic_m02.png)

**Fonte editável:** [SVG editável M02](../assets/10_molic/molic_m02.svg). [H] Modelo proposto, alinhado a CI02; P03-R1 da [Entrega 6](06_prototipacao_papel.md#5-alterações-após-a-entrevista) permanece proposta não implementada.

Notação: círculo cheio = abertura; círculo duplo = encerramento; retângulo arredondado dividido = cena com tópico e diálogos; quadrado preto = processamento do sistema; seta contínua = fala de transição; seta tracejada = recuperação de ruptura. `u:` usuário, `d:` preposto, `d+u:` diálogo sobre signos; PA = prevenção ativa. O canal duplo liga o processamento ativo à cena de acompanhamento. Acessos ubíquos não são necessários neste recorte.

### Leitura do diagrama

Explique em texto o caminho principal e pelo menos os caminhos alternativos/rupturas mais importantes.

#### Caminho principal

1. Abertura → informar pergunta e configuração (S01–S03). Com a pergunta preenchida, o cartão Ralph Loop Adaptado já envia; vazio apenas seleciona e mantém a conversa. Conferir modelo/provedor, limite de tokens por sessão e temperatura; corrigir valores inválidos antes de executar. O percurso usa Ralph para consultar as etapas.
2. Processamento do sistema → acompanhar estado e registros disponíveis (S04), alternando Gráfico/Chat no Ralph sem reexecutar. O canal duplo comunica andamento enquanto o processamento permanece ativo; não existe comando do usuário para “aguardar”. É possível cancelar.
3. Resposta disponível → conferir a regra da certidão negativa válida no caso fictício (S05–S08). Carlos confronta a recomendação com a certidão vencida e a regra, sem tomar ✓ como conformidade. Consulta o contexto da etapa e o total de tokens (S08/S09), distinguindo seus alcances.
4. Examinar etapa → fechar ou ver o mesmo passo no Chat → retornar sem reexecutar. Se faltarem consumo por chamada ou tarifas, manter o custo por caso pendente na planilha externa. Encerrar com os dados justificáveis para o parecer externo, inclusive quando a recomendação permanecer pendente; o sistema não decide crédito nem calcula dinheiro a partir apenas de tokens.

#### Alternativas e rupturas

| Situação | Onde ocorre | Como o usuário percebe | Caminho de recuperação/saída |
|---|---|---|---|
| Pergunta vazia/configuração inválida | Informar pergunta e configuração | S01–S03: vazio não envia; valores inválidos devem ser corrigidos | Permanecer na conversa, preservar o texto e corrigir; selecionar cartão vazio não inicia execução |
| Falha, inclusive antes do primeiro passo, ou ausência de resposta final | Processamento → recuperar falha | S04/S05/S11: mensagem legível, espera encerrada e parcial distinto de final | S12: Tentar de novo com a mesma pergunta/configuração ou encerrar; P03-R1 leva a recuperação ao Gráfico |
| Cancelamento | Acompanhar → processar cancelamento → retomar | S04: mensagem “Execução cancelada.”, distinta de erro ou conclusão | S12: Executar de novo com a entrada mantida ou encerrar, sem mostrar sucesso |
| Etapa, critério ou contexto indisponível | Conferência / examinar etapa | S06–S08: informar ausência; não preencher ✓ nem inferir raciocínio integral | Consultar o conteúdo disponível, voltar sem reexecutar ou deixar a decisão pendente para conferir com referência externa |
| Critério aprovado sem justificativa suficiente | Conferir regra da certidão | S07 indica somente o resultado automático disponível | Confrontar a certidão vencida com a regra fictícia e manter a recomendação pendente, se necessário |
| Contexto/total ausentes ou dados insuficientes para dinheiro | Conferência e detalhe | S08 é da etapa; S09 é o total em tokens; ausência não equivale a zero | Manter custo por caso pendente e buscar consumo por chamada e tarifas externamente, antes de redigir o parecer |

### Checklist específico de modelagem

- [x] Existe **ponto de abertura** coerente com o início do objetivo.
- [x] As **cenas de conversa** representam tópicos/assuntos, não nomes de páginas apenas.
- [x] As transições/falas deixam claro o que o usuário ou o sistema comunica.
- [x] Há **ponto(s) de encerramento** para objetivos concluídos/abandonados quando aplicável.
- [x] Processamentos do sistema estão representados conforme a notação adotada em aula, sem “inventar” fala do usuário.
- [x] Rupturas (breakdowns) relevantes têm feedback e caminho de recuperação, não becos sem saída.
- [x] Acessos ubíquos/atalhos só aparecem quando semanticamente justificáveis.
- [x] O diagrama cobre caminhos alternativos importantes, e não apenas o “happy path”.
- [x] Nomes de objetivos, tópicos e signos são coerentes com a Entrega 9.
- [x] O diagrama é legível em tamanho normal no GitHub.
- [x] O MoLIC representa a conversa usuário–sistema, não o fluxo interno do algoritmo.
- [x] Processamento, filtros, administração, relatórios e históricos incluem retornos/rupturas quando relevantes.

## M03 — Comparar respostas na sessão

**Autor(a):** Pedro Henrique Satoru Lima Takahashi — 22.123.019-6  
**Cenário de interação de origem:** [CI03 — Comparar um par em condições equivalentes](09_modelo_conceitual.md#ci03--comparar-um-par-em-condições-equivalentes)  
**Objetivo(s):** O03, O05, O06, O07, O08  
**Tarefa(s) relacionada(s):** T03  
**Signos relevantes:** S01–S12, conforme o [esquema de signos](09_modelo_conceitual.md#4-esquema-conceitual-de-signos)

### Diagrama

![MoLIC M03](../assets/10_molic/molic_m03.png)

**Fonte editável:** [SVG editável M03](../assets/10_molic/molic_m03.svg). [H] Modelo proposto, alinhado a CI03; P03-R1 e P07 da [Entrega 6](06_prototipacao_papel.md#5-alterações-após-a-entrevista) permanecem propostas não implementadas.

Notação: círculo cheio = abertura; círculo duplo = encerramento; retângulo arredondado dividido = cena com tópico e diálogos; quadrado preto = processamento do sistema; seta contínua = fala de transição; seta tracejada = recuperação de ruptura. `u:` usuário, `d:` preposto, `d+u:` diálogo sobre signos; PA = prevenção ativa. O canal duplo liga o processamento ativo à cena de acompanhamento. Acessos ubíquos não são necessários neste recorte.

### Leitura do diagrama

Explique em texto o caminho principal e pelo menos os caminhos alternativos/rupturas mais importantes.

#### Caminho principal

1. Abertura → informar pergunta/configuração uma única vez (S01–S03). Na proposta P07, Lucas confere as condições e aciona Inferência Simples; o cartão já envia. Vazio apenas seleciona, sem executar.
2. Processamento → acompanhamento do fluxo ativo (S02/S04) → par com a primeira resposta rotulada e o outro fluxo ainda não executado (S05/S10). Acionar Ralph Loop Adaptado inicia a segunda tentativa com a mesma entrada/configuração e mantém a primeira resposta durante a espera; o canal duplo comunica andamento. Cancelar aplica-se ao Ralph ativo; Inferência Simples mantém espera e resposta no chat, sem esse comando na base consultada.
3. Segundo resultado disponível → comparar o par com a referência. Ambas as respostas podem coincidir com ela, como em CI03 e na segunda rodada da Entrega 6; isso não impede a inspeção nem demonstra superioridade geral. Abrir etapa Ralph (S06–S09), ver o mesmo passo no Chat e voltar ao par preservado sem nova execução.
4. Encerrar após decidir o próximo teste e registrar limites fora do sistema, ou com a comparação incompleta. Falha/cancelamento permitem repetir apenas o fluxo indisponível com a entrada mantida (S11/S12). Alterar pergunta ou parâmetros retorna à preparação de outro par, com reinício comunicado e sem misturar resultados. P07 e a recuperação no Gráfico por P03-R1 permanecem propostas.

#### Alternativas e rupturas

| Situação | Onde ocorre | Como o usuário percebe | Caminho de recuperação/saída |
|---|---|---|---|
| Pergunta vazia/configuração inválida | Informar pergunta e configuração | S01–S03: vazio não envia; valores inválidos devem ser corrigidos | Permanecer na conversa, preservar o texto e corrigir; selecionar cartão vazio não inicia execução |
| Falha ou ausência de resposta final em qualquer fluxo | Processamento → recuperar falha do par | S04/S05/S11 identificam o fluxo indisponível e distinguem parcial de final | P07 mantém a resposta já obtida; Tentar de novo (S12) repete somente o fluxo indisponível com a mesma entrada/configuração; P03-R1 mantém a recuperação no Gráfico |
| Cancelar o Ralph ativo | Acompanhamento → retomar após cancelamento | S04 identifica o cancelamento; S10 mantém a resposta Direto já obtida | Executar de novo (S12) repete só o Ralph interrompido ou encerrar com par incompleto |
| Outro fluxo ainda não executado | Comparar o par incompleto | S10 distingue disponível de ainda não executado | Acionar o outro cartão apenas enquanto o par estiver incompleto; preservar a primeira resposta e as condições |
| Alterar pergunta/configuração | Comparar o par → informar pergunta e configuração | Reinício do par comunicado; saídas anteriores não pertencem às novas condições | Preparar outro par, sem associar resultados de condições diferentes |
| Etapa, critério ou contexto indisponível | Conferência / examinar etapa | S06–S08: informar ausência; não preencher ✓ nem inferir raciocínio integral | Consultar o conteúdo disponível, voltar sem reexecutar ou deixar a decisão pendente para conferir com referência externa |
| Respostas iguais ou erro intermediário | Comparar / examinar etapa Ralph | S05/S10 rotulam ambas; conteúdo e verificação disponíveis não explicam automaticamente a causa | Conferir ambas com a referência, investigar a correção posterior e voltar ao mesmo par; não exigir divergência nem atribuir causa ao contexto só pela sequência temporal |
| Contexto/consumo insuficientes | Comparar / examinar etapa | S08/S09 indicam unidade, alcance e dado ausente | Registrar limites externamente; não converter tokens em dinheiro sem dados e tarifas |

### Checklist específico de modelagem

- [x] Existe **ponto de abertura** coerente com o início do objetivo.
- [x] As **cenas de conversa** representam tópicos/assuntos, não nomes de páginas apenas.
- [x] As transições/falas deixam claro o que o usuário ou o sistema comunica.
- [x] Há **ponto(s) de encerramento** para objetivos concluídos/abandonados quando aplicável.
- [x] Processamentos do sistema estão representados conforme a notação adotada em aula, sem “inventar” fala do usuário.
- [x] Rupturas (breakdowns) relevantes têm feedback e caminho de recuperação, não becos sem saída.
- [x] Acessos ubíquos/atalhos só aparecem quando semanticamente justificáveis.
- [x] O diagrama cobre caminhos alternativos importantes, e não apenas o “happy path”.
- [x] Nomes de objetivos, tópicos e signos são coerentes com a Entrega 9.
- [x] O diagrama é legível em tamanho normal no GitHub.
- [x] O MoLIC representa a conversa usuário–sistema, não o fluxo interno do algoritmo.
- [x] Processamento, filtros, administração, relatórios e históricos incluem retornos/rupturas quando relevantes.

## M04 — Reconstruir a resolução

**Autor(a):** Hugo Emílio Nomura — 22.123.051-9  
**Cenário de interação de origem:** [CI04 — Reconstruir a interseção de condições](09_modelo_conceitual.md#ci04--reconstruir-a-interseção-de-condições)  
**Objetivo(s):** O04, O05, O06, O07  
**Tarefa(s) relacionada(s):** T04  
**Signos relevantes:** S01–S08, S11 e S12, conforme o [esquema de signos](09_modelo_conceitual.md#4-esquema-conceitual-de-signos)

### Diagrama

![MoLIC M04](../assets/10_molic/molic_m04.png)

**Fonte editável:** [SVG editável M04](../assets/10_molic/molic_m04.svg). [H] Modelo proposto, alinhado a CI04; P03-R1 da [Entrega 6](06_prototipacao_papel.md#5-alterações-após-a-entrevista) permanece proposta não implementada.

Notação: círculo cheio = abertura; círculo duplo = encerramento; retângulo arredondado dividido = cena com tópico e diálogos; quadrado preto = processamento do sistema; seta contínua = fala de transição; seta tracejada = recuperação de ruptura. `u:` usuário, `d:` preposto, `d+u:` diálogo sobre signos; PA = prevenção ativa. O canal duplo liga o processamento ativo à cena de acompanhamento. Acessos ubíquos não são necessários neste recorte.

### Leitura do diagrama

Explique em texto o caminho principal e pelo menos os caminhos alternativos/rupturas mais importantes.

#### Caminho principal

1. Abertura → informar pergunta e configuração (S01–S03). Com a pergunta preenchida, o cartão Ralph Loop Adaptado já envia; vazio apenas seleciona e mantém a conversa. Conferir modelo/provedor, limite de tokens por sessão e temperatura; corrigir valores inválidos antes de executar. O percurso usa Ralph para consultar as etapas.
2. Processamento do sistema → acompanhar estado e registros disponíveis (S04), alternando Gráfico/Chat no Ralph sem reexecutar. O canal duplo comunica andamento enquanto o processamento permanece ativo; não existe comando do usuário para “aguardar”. É possível cancelar.
3. Resposta disponível → conferir a condição “maior que 2” e a interseção vazia (S05–S08). Beatriz confronta conteúdo da etapa, critério e resposta com caderno/slides; a verificação automática não comprova a explicação nem a aprendizagem.
4. Examinar etapa → fechar ou ver o mesmo passo no Chat → voltar sem reexecutar. Reconstruir a resolução no caderno e encerrar ao conseguir explicá-la ou ao localizar a dúvida que levará ao monitor. Esses desfechos mantêm as alternativas de CI04, sem pressupor compreensão bem-sucedida.

#### Alternativas e rupturas

| Situação | Onde ocorre | Como o usuário percebe | Caminho de recuperação/saída |
|---|---|---|---|
| Pergunta vazia/configuração inválida | Informar pergunta e configuração | S01–S03: vazio não envia; valores inválidos devem ser corrigidos | Permanecer na conversa, preservar o texto e corrigir; selecionar cartão vazio não inicia execução |
| Falha, inclusive antes do primeiro passo, ou ausência de resposta final | Processamento → recuperar falha | S04/S05/S11: mensagem legível, espera encerrada e parcial distinto de final | S12: Tentar de novo com a mesma pergunta/configuração ou encerrar; P03-R1 leva a recuperação ao Gráfico |
| Cancelamento | Acompanhar → processar cancelamento → retomar | S04: mensagem “Execução cancelada.”, distinta de erro ou conclusão | S12: Executar de novo com a entrada mantida ou encerrar, sem mostrar sucesso |
| Etapa, critério ou contexto indisponível | Conferência / examinar etapa | S06–S08: informar ausência; não preencher ✓ nem inferir raciocínio integral | Consultar o conteúdo disponível, voltar sem reexecutar ou deixar a decisão pendente para conferir com referência externa |
| A explicação ainda não permite reconstruir a interseção | Conferência / examinar etapa | Conteúdo e critério disponíveis; ✓ não garante compreensão | Voltar, conferir caderno/slides e encerrar com a dúvida localizada para o monitor, sem confundir conjunto vazio com “nenhuma das anteriores” |

### Checklist específico de modelagem

- [x] Existe **ponto de abertura** coerente com o início do objetivo.
- [x] As **cenas de conversa** representam tópicos/assuntos, não nomes de páginas apenas.
- [x] As transições/falas deixam claro o que o usuário ou o sistema comunica.
- [x] Há **ponto(s) de encerramento** para objetivos concluídos/abandonados quando aplicável.
- [x] Processamentos do sistema estão representados conforme a notação adotada em aula, sem “inventar” fala do usuário.
- [x] Rupturas (breakdowns) relevantes têm feedback e caminho de recuperação, não becos sem saída.
- [x] Acessos ubíquos/atalhos só aparecem quando semanticamente justificáveis.
- [x] O diagrama cobre caminhos alternativos importantes, e não apenas o “happy path”.
- [x] Nomes de objetivos, tópicos e signos são coerentes com a Entrega 9.
- [x] O diagrama é legível em tamanho normal no GitHub.
- [x] O MoLIC representa a conversa usuário–sistema, não o fluxo interno do algoritmo.
- [x] Processamento, filtros, administração, relatórios e históricos incluem retornos/rupturas quando relevantes.

> Repita M02, M03... para todos os integrantes.

## Consolidação da equipe

### Cobertura dos objetivos

| Objetivo | MoLIC que cobre | Lacunas/duplicidades | Decisão |
|---|---|---|---|
| O01 | M01 | Meio compartilhado com O04; finalidade científica própria | Conferir premissas com artigo/caderno, sem certificação; apoiar UT01 e MU01/MU03/MU04 |
| O02 | M02 | P02 é secundária; verificação não certifica conformidade | Manter conferência da regra e parecer externo; apoiar UT04 e MU01/MU03/MU04 |
| O03 | M03 | P07 exige retenção da entrada, configuração e primeira resposta | Preservar par na espera, inspeção e recuperação; apoiar UT02 e MU01/MU02/MU03 |
| O04 | M04 | Meios semelhantes a M01; objetivo de reconstruir ou localizar dúvida | Aceitar explicação própria ou dúvida para o monitor; apoiar UT01 e MU01/MU03/MU04 |
| O05/O06/O07 | M01–M04 | Conversas comuns repetidas nas soluções individuais | Reutilizar preparação, acompanhamento, recuperação e inspeção; UT03 avalia recuperar sem reconstruir a entrada |
| O08 | M02/M03 | Contexto da etapa, total de tokens e dinheiro têm alcances distintos | Explicitar unidade e dado ausente; custo fica pendente sem dados externos; apoiar UT04 e MU04 |

### Preparação para o Figma

Liste os estados/telas que serão necessários **a partir das conversas modeladas**, incluindo feedback, confirmação, erro e recuperação.

[H] Os estados F01–F09 abaixo preparam a Entrega 11; não representam telas já produzidas no Figma. Os IDs são locais ao protótipo, distintos dos padrões F01–F04 da matriz de rastreabilidade. Reutilizam as unidades da Entrega 6: uma cena pode ter mais de um estado, sem exigir uma página nova.

- **F01 — entrada:** vazia/preenchida; cartões Inferência Simples/Ralph Loop Adaptado; vazio apenas seleciona e pergunta válida envia. M01–M04, S01/S02.
- **F02 — configuração:** modelo/provedor, limite de tokens por sessão e temperatura; valores válidos/inválidos e correção. M01–M04, S03.
- **F03 — acompanhamento Ralph:** aguardando/executando, inclusive antes do primeiro passo; Gráfico/Chat, envio ocupado bloqueado e Cancelar execução. M01–M04, S04.
- **F04 — conferência Ralph:** resposta final no Chat e resumo no Gráfico, registro de critério, contexto da etapa e total quando disponíveis; ausência não é aprovação nem zero. M01–M04, S05–S09 conforme o objetivo.
- **F05 — inspeção:** etapa selecionada, detalhe aberto/fechado, conteúdo indisponível e Ver no Modo Chat; retorno à conferência ou ao par sem nova execução. M01–M04, S06–S08; S10 em M03.
- **F06 — falha/recuperação:** mensagem legível e Tentar de novo com a entrada mantida, inclusive sem etapas; diferenciar parcial de final. Base no Chat e proposta P03-R1 no Gráfico. M01–M04, S04/S05/S11/S12; S10 preservado em M03.
- **F07 — par na sessão (P07):** outro fluxo ainda não executado, aguardando, indisponível ou par completo; respostas rotuladas, configuração comum, primeira resposta mantida e retorno da inspeção. Repetir só o indisponível; ao mudar condições, comunicar o início de outro par. M03, S01–S03/S05/S10/S12.
- **F08 — cancelamento Ralph:** Execução cancelada. e Executar de novo; manter entrada e, em M03, resposta Direto já obtida. M01–M04, S04/S12; S10 em M03.
- **F09 — Inferência Simples:** espera e resposta Direto no chat, sem controles exclusivos do Ralph; em M03, integrar a resposta ao par proposto. S02/S04/S05/S10.

[F] A entrevista final de 16/11/2026 com U01, registrada na [Entrega 6, seções 4–5](06_prototipacao_papel.md#4-simulação--walkthrough), fundamenta as propostas: A01/R01 → P07; A02/R02 → P03-R1. A03 mantém o envio por cartão para reavaliação; A04/R03 mantêm a conferência com referência e o alcance limitado dos indicadores. Os diagramas aplicam essas decisões aos cenários CI01–CI04 e aos objetivos/signos da [Entrega 9](09_modelo_conceitual.md), preservando P01/P03/P04 primárias e P02 secundária. Parecer, anotações e referências continuam externos ao sistema.

[H] Os instrumentos I01/I02 da [Entrega 7](07_coleta_dados.md) investigarão vocabulário, expectativa de envio e indicadores; I03, a comparação na rotina; I04, nomes e agrupamentos. A aplicação permanece futura. UT01–UT04 e MU01–MU04 da [Entrega 8](08_engenharia_usabilidade.md#32-metas-quantitativas) orientarão a avaliação dos caminhos acima, sem medidas já obtidas; a espera simulada de 10 s por fluxo é condição futura de teste, não promessa de latência. H01/H02 e L07-01/02 continuam abertas. A conclusão desta entrega corresponde à modelagem e à consolidação documental; a apreciação pelo professor e a avaliação do protótipo são etapas posteriores.

Fontes consultadas: IHC-FEI, Tópico 10, `2534__CC8122-Molic-ParteA.pdf`, pp. 4–15 (cenas, falas, abertura/encerramento, processamentos, acompanhamento e recuperação); `2535__CC8122-Molic-ParteB.pdf`, pp. 2–5; `2536__CC8122-Molic-ParteC.pdf`, pp. 2, 9–10 e 14–20 (conversão das conversas para estados do protótipo). Notação conferida em texto e nas figuras das Partes A/B. Front em `AI-Harness-Beyond-Software-Engineering/apps/frontend/src/`, revisão b1b95cc: HomePage, RalphPage/RalphView, RalphChatMode, SimpleChatPage/SimpleChatView, Composer e messageApi, inspecionados em código, sem executar os serviços. Feedbacks das Entregas 3/4, sem data interna, consultados quanto à prioridade dos perfis, continuidade dos episódios, decisão humana e limites das afirmações. Os dois vídeos do Tópico 10 tiveram acesso indisponível em 25/11/2026; seu conteúdo não é usado como evidência.


## Erros frequentes a evitar

- desenhar apenas caixas com nomes de telas e setas de navegação;
- não modelar falhas, cancelamento, volta ou recuperação;
- usar rótulos genéricos (“Tela 1”, “Processo 2”) sem tópico de conversa;
- criar no Figma fluxos que não existem no MoLIC;
- diagrama sem legenda/fonte editável e com texto ilegível.
