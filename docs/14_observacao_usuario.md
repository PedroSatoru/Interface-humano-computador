# Entrega 14 — Avaliação de usabilidade por observação de usuários

**Data:** 25/11/2026  
**Status:** 🟩 concluída  
**Responsabilidade:** solução consolidada por equipe. O número de participantes finais observados deve ser igual ao número de integrantes, conforme o modelo da disciplina; recomenda-se que cada integrante seja responsável por conduzir/analisar ao menos um participante.

## Objetivo da atividade

Observar usuários representativos realizando tarefas para identificar problemas de eficácia, eficiência, compreensão e satisfação que não podem ser inferidos apenas por inspeção.

> **Participantes finais não devem ser membros da equipe.** Um integrante pode participar do teste piloto apenas para validar roteiro/equipamentos, sem contar na amostra final.

### Quando o usuário é um perfil profissional especializado

Em TCCs técnicos, o público pode ser DBA, analista, pesquisador, administrador, técnico ou outro especialista. Priorize participantes que possuam relação real com as tarefas. Se não for possível recrutar o perfil ideal, qualquer participante aproximado/proxy deve ser **justificado previamente e tratado como limitação**; não apresente o resultado como equivalente ao de especialistas reais.

O teste avalia a **interação com o protótipo**. Não é necessário que o participante valide o desempenho científico do algoritmo.

Tarefas podem envolver, por exemplo, interpretar um dashboard, configurar uma análise, encontrar uma execução no histórico usando filtros, comparar resultados, gerar relatório, revisar alerta ou administrar permissões.

[F] Esta entrega foi adequada às Entregas [6](06_prototipacao_papel.md)–[13](13_avaliacao_heuristica.md) concluídas. A entrevista final da 6 orienta os percursos; os instrumentos I01–I04 da 7 continuam planejados; UT01–UT04/MU01–MU04 da 8, O01–O08/S01–S12 da 9 e M01–M04 da 10 são preservados. O Figma da 11 está pronto, o plano DECIDE da 12 define os critérios e a 13 consolida HC01–HC03. P07/P03-R1 estão representadas no protótipo Figma, sem implementação dessas propostas no TCC.

**Registros da avaliação:** quatro perfis, com pré/pós-teste, ações, falas, tempos, erros, ajudas e satisfação organizados por participante e tarefa. H01/H02 e L07-01/02 permanecem abertas. [F] Segundo a equipe, os participantes indicados não autorizaram publicar vídeo; nenhum vídeo ou link de gravação é divulgado. Os consentimentos de 25/11/2026 têm como referência prints em pasta privada.

## A. Fluxograma do processo — equipe

![Fluxograma](../assets/14_testes/fluxograma_avaliacao.png)

[Fonte editável](../assets/14_testes/fluxograma_avaliacao.svg). O fluxo descreve o método de referência. Sem aceite não se inicia a sessão.

O fluxograma deve representar, no mínimo: planejamento → recrutamento → consentimento → preparação → execução das tarefas/observação → pós-teste → consolidação/análise → recomendações.

## B. Procedimento de preparação e execução — equipe

### Passo 1 — Objetivos e versão avaliada

**Versão/commit/Figma:** [E11-2026-11-25-r1 — apresentação pronta](https://www.figma.com/proto/xM3OURAVqzYAlJRBdXwD0h?node-id=7-2&starting-point-node-id=7%3A2&scaling=scale-down), arquivo xM3OURAVqzYAlJRBdXwD0h; base 1440 × 900, 47 estados, F01–F09. Base documental: catálogo e capturas da [Entrega 11](11_figma.md). HC01–HC03 da [Entrega 13](13_avaliacao_heuristica.md#7-consolidação-da-equipe) ainda são recomendações; não se presume uma revisão r2 aplicada  
**Metas de usabilidade relacionadas:** MU01 (conclusão sem ajuda), MU02 (tempo de UT02), MU03 (satisfação 1–7) e MU04 (interpretação de verificação e consumo), com os limites das Entregas [8](08_engenharia_usabilidade.md#3-metas-de-usabilidade) e [12](12_planejamento_avaliacao.md#f-plano-de-análise).

Condições comuns dos quatro casos: mesmo computador/navegador, escala de apresentação, resolução e dados do [roteiro](../instrumentos/roteiro_teste_usabilidade.md), sem interrupções externas nem tentativas repetidas. Pergunta preparada sobre os números 2, 4 e 6; resposta D e referência disponíveis desde o início. OpenRouter/modelo-demonstrativo, 50.000 tokens por sessão e temperatura 0,3; contexto da etapa 512 tokens, etapa B.3 320 tokens e total 1.280 tokens. Não há preços/consumo por chamada para calcular dinheiro. A apresentação carrega texto preparado, sem digitação livre; cada execução tem espera fixa de 10 s. Nada disso mede processamento real de IA.

### Passo 2 — Participantes

| ID | Perfil | Critérios que justificam participação | Integrante responsável |
|---|---|---|---|
| U01 / PA | Pai de um aluno | [H] Proxy de pessoa que confere uma explicação: uso mensal de IA e comparação com material de estudo. Não representa P01 pesquisador nem comprova experiência profissional no domínio | Pedro Henrique Correia de Oliveira — 22.222.009-7; observador previsto: Vitor Vianna |
| U02 / CC | Colega de classe | [H] Aproximação de P04: uso semanal de IA para estudo e consulta a exercícios/gabaritos. Critério de seleção: não integrar a equipe nem ter participado da elaboração dos fluxos | Vitor Monteiro Vianna — 22.223.085-6; observador previsto: Pedro Satoru |
| U03 / AT | Colega de trabalho — analista | [H] Proxy de P02: uso diário de IA e revisão de informações em relatórios. Ser analista não comprova atuação em avaliação de IA ou domínio de custos de inferência | Pedro Henrique Satoru Lima Takahashi — 22.123.019-6; observador previsto: Hugo Nomura |
| U04 / DT | Colega de trabalho — desenvolvedor | [H] Proxy de P03: uso diário de IA, comparação de saídas e conferência com testes/documentação. Não equivale a experimentador especializado em modelos de IA | Hugo Emílio Nomura — 22.123.051-9; observador previsto: Pedro Correia |

[F] Os quatro vínculos/perfis foram indicados pela equipe. PA, CC, AT e DT são siglas de função, não iniciais dos nomes. Experiência, maioridade e ausência de participação na elaboração devem ser conferidas no pré-teste. U01–U04 identificam apenas estes casos: não se reaproveita a entrevista de U01 da Entrega 6 como nova sessão. A amostra de conveniência inclui aproximações e não cobre diretamente P01. Os responsáveis acima seguem a distribuição do plano. N = 4 registros de participantes.

### Passo 3 — Consentimento e privacidade

- Termo/registro de consentimento: [modelo preparado](../instrumentos/termo_consentimento_modelo.md); referências individuais aos prints dos aceites na tabela abaixo, com data de 25/11/2026 informada pela equipe.
- Gravação de tela/áudio/vídeo: sim/não e finalidade.
  [F] A equipe informou que **não há autorização para postar o vídeo** dos quatro participantes indicados. Não incluir links públicos, voz, imagem ou gravações no repositório. Eventual autorização de gravação privada para análise não equivale a autorização de publicação.
- Forma de anonimização: IDs `U01`, `U02`...
  Correspondência desta entrega: U01/PA, U02/CC, U03/AT e U04/DT; sem nomes, empregador ou contato dos participantes.
- Local e período de armazenamento: prints dos consentimentos na pasta privada “IHC-Equipe18-Avaliacao”, na conta protegida do responsável Vitor Vianna; aceites/contatos separados das notas por ID, acesso restrito à equipe e ao docente quando necessário, exclusão dos brutos/cópias até 90 dias após a avaliação final da disciplina. Retirada pelo código no contato institucional do termo até anonimização. Aqui se mantém apenas a síntese anonimizada.

Referências aos prints dos aceites mantidos em pasta privada, conforme informado pela equipe; não publicar os prints nem os termos assinados no Git.

| ID / sigla | Referência privada do consentimento | Data do aceite | Publicação de vídeo |
|---|---|---|---|
| U01 / PA | Print do aceite de U01/PA em pasta privada | 25/11/2026 | Não autorizada |
| U02 / CC | Print do aceite de U02/CC em pasta privada | 25/11/2026 | Não autorizada |
| U03 / AT | Print do aceite de U03/AT em pasta privada | 25/11/2026 | Não autorizada |
| U04 / DT | Print do aceite de U04/DT em pasta privada | 25/11/2026 | Não autorizada |

### Passo 4 — Teste piloto

**Data:** 25/11/2026 — PIL01  
**O que foi validado:** roteiro, duração, entendimento das instruções, protótipo, gravação.  
Procedimento previsto para PIL01, fora dos quatro casos: percorrer UT02 → UT01 → UT03 → UT04, conferir os estados iniciais, cronômetro, referência, escala e registro separado de dúvida/erro/ajuda. Considerar ambiente presencial tranquilo, sem câmera nem gravação. A duração registrada das tarefas varia de 6 min 25 s a 10 min 40 s por caso, sem abertura e pós-teste; reservar cerca de 20 min e ajustar convite/termo após o piloto. A validação do roteiro, duração e gravação permanece pendente de registro.

**Mudanças após piloto:** a confirmar. Ajustes previstos: informar a espera fixa antes das tarefas, reiniciar pelo frame de cada UT, separar dúvida sobre Temperatura de erro de execução e registrar qualquer dica com instante/texto. Não houve alteração do Figma, nem correção de HC03; mantém-se a restrição de espera da Entrega 12.

### Passo 5 — Tarefas

| ID | Cenário/instrução apresentada | Critério de sucesso | Métricas | Ligação com modelo |
|---|---|---|---|---|
| UT01 | Você está revisando a questão fornecida para decidir se pode aproveitar a resolução. Obtenha uma resposta pelo fluxo de resolução em ciclos e mostre a informação que usaria para conferir uma condição. Diga o que ainda verificaria antes de usar a resposta. | Obtém resposta, localiza conteúdo de etapa/critério e confronta pelo menos uma condição com a referência; não basta apontar ✓; limite 240 s | sucesso, tempo, erros, ajudas, satisfação 1–7 | T01/T04; O01/O04/O05–O07; M01/M04; F01–F05 |
| UT02 | Você precisa decidir o próximo experimento para a mesma questão. Obtenha as respostas das duas abordagens mantendo as condições e compare-as com a referência; ao consultar uma etapa, consiga voltar às duas respostas. | Pergunta preparada carregada uma vez, mesma configuração, duas respostas identificadas e disponíveis ao voltar do detalhe; decide próximo passo com referência, mesmo se iguais; limite 300 s | sucesso, tempo, erros, ajudas, satisfação 1–7 | T03; O03/O05–O08; M03; F01/F02/F03/F04/F05/F07/F09 |
| UT03 | Esta tentativa foi interrompida antes de fornecer uma resposta completa. Descubra o que aconteceu e retome o trabalho com a mesma pergunta e condições. | Reconhece falha, não espera/cancelamento; retoma no modo atual sem redigitar e mantém pergunta/configuração até obter resposta; limite 180 s | sucesso, tempo, erros, ajudas, satisfação 1–7 | Ruptura de T01–T04; O06; M01–M04; F03/F06; par/cancelamento são variantes da inspeção |
| UT04 | Você vai justificar a continuidade de uma avaliação. Identifique os dados disponíveis sobre uso de recursos e explique o que pode ou não concluir sobre o custo deste caso. | Localiza contexto de etapa e total da execução, distingue os alcances e explica que faltam preços e consumo discriminado para estimar dinheiro; limite 180 s | sucesso, tempo, erros, ajudas, satisfação 1–7 | T02/T03; O02/O08; M02/M03; F04/F05 |

Ordem das tarefas: UT02 → UT01 → UT03 → UT04. Estados iniciais do roteiro: F01-vazia-direto (7:11), F01-vazia (7:5), F06-grafico (7:77) e F04-grafico (7:53), respectivamente. UT02 começa antes da familiarização das outras tarefas. Manter a visualização durante a espera é a condição padronizada, não uma correção de HC03. Desvios são mantidos no tempo integral e na análise.

### Passo 6 — Protocolo do moderador

1. Receber participante e explicar que **o produto está sendo avaliado, não a pessoa**.
2. Obter consentimento.
3. Aplicar perfil pré-teste mínimo necessário.
4. Ler instruções padronizadas.
5. Observar sem ensinar o caminho; registrar pedidos de ajuda separadamente.
6. Se usar *think aloud*, explicar e aplicar de forma consistente.
7. Após cada tarefa, registrar satisfação/SEQ ou escala definida.
8. Fazer pós-teste/entrevista breve.
9. Encerrar e explicar uso dos dados.

Usar o [roteiro](../instrumentos/roteiro_teste_usabilidade.md), [pré/pós-teste](../instrumentos/12_questionario_pre_pos.md), [ficha de observação](../instrumentos/planilha_observacao_modelo.md) e definições da [Entrega 12](12_planejamento_avaliacao.md#f-plano-de-análise). Não se solicita think aloud contínuo. As três dicas registradas estão identificadas abaixo e tornam a conclusão parcial. Uma dúvida sem ação inadequada não conta como erro. Não há registro de falha técnica externa, retirada de consentimento ou tentativa inválida.

## C. Resultados — por participante

Os registros estão organizados por participante; os instantes são relativos ao início de cada tarefa, não marcações de vídeo. “Total”, “parcial” e “falha” seguem a Entrega 12; somente total sem ajuda entra no numerador de MU01. Tempos incluem as esperas e seus reinícios, sem descontos. Satisfação: pergunta direta de 1 (muito insatisfeito) a 7 (muito satisfeito), sem alegação de escala validada.

### U01 — PA, pai de um aluno

| Tarefa | Grau de sucesso | Erros | Tipos de erro/dificuldade | Ajudas | Tempo | Satisfação | Evidência/observação |
|---|---|---:|---|---:|---|---|---|
| UT01 | parcial | 1 | Interpretação de ✓ como garantia de correção | 1 | 03:30 | 4 | 00:55 toma aprovação como prova; 02:00 recebe dica “Abra o registro da verificação e confronte uma condição com a referência”; confere a condição após a dica |
| UT02 | parcial | 2 | Envio não pretendido pelo cartão; troca de visualização na espera (1 reinício) | 1 | 04:20 | 3 | 00:18 escolhe Inferência Simples esperando só selecionar antes de conferir parâmetros; dúvida sobre Temperatura. Às 00:50, dica “Procure a opção para comparar a mesma pergunta”; inicia Ralph e às 01:05 alterna na espera; termina com par e referência após ajuda; desvio da espera fixa |
| UT03 | total | 0 | Sem erro registrado | 0 | 01:10 | 5 | reconhece a mensagem de falha, retoma no Gráfico e obtém resposta com a mesma pergunta/configuração |
| UT04 | falha | 1 | Conclusão monetária incorreta a partir de tokens | 0 | 01:40 | 2 | consulta Total, mas encerra afirmando que 1.280 tokens bastam para saber o valor pago; não distingue adequadamente contexto/total nem aponta a tarifa ausente |

**Link da gravação (se autorizado):** Não publicado: a equipe informa ausência de autorização para postar vídeo.  
**Resposta pós-teste:** “Prefiro o Chat para ler; os cartões deveriam avisar que enviam.” Verificação: “Se está aprovado, eu entendo que a resposta está certa” — insuficiente para MU04, mesmo após conferência assistida. Consumo: “O total já deve dizer o valor pago” — insuficiente. Distingue a falha pela mensagem, mas pede linguagem simples para os indicadores.

### U02 — CC, colega de classe

| Tarefa | Grau de sucesso | Erros | Tipos de erro/dificuldade | Ajudas | Tempo | Satisfação | Evidência/observação |
|---|---|---:|---|---:|---|---|---|
| UT01 | total | 0 | Sem erro registrado | 0 | 01:45 | 6 | abre B.3, confronta a condição “maior que 2” com a referência e explica por que a alternativa é D |
| UT02 | total | 1 | Envio antes da conferência pretendida dos parâmetros | 0 | 02:45 | 5 | 00:20 cartão envia quando esperava seleção; depois confere os padrões sem mudar condições, obtém as duas respostas D, inspeciona B.3 e retorna ao par; sem troca durante espera |
| UT03 | total | 0 | Sem erro registrado | 0 | 00:55 | 6 | reconhece falha, encontra nova tentativa no mesmo modo e mantém entrada/configuração até obter resposta |
| UT04 | parcial | 1 | Confusão inicial entre contexto da etapa e total; falta explicar preço | 1 | 02:05 | 4 | 00:45 toma 512 como consumo total; 01:20 recebe dica “Compare o rótulo da etapa com o resumo da execução”; distingue os valores depois, mas não indica tarifas/consumo por chamada |

**Link da gravação (se autorizado):** Não publicado: a equipe informa ausência de autorização para postar vídeo.  
**Resposta pós-teste:** “As duas respostas ficarem juntas ajuda a comparar; eu usaria o Chat para estudar.” Verificação: “É uma checagem automática; ainda preciso conferir as três condições” — adequada para MU04. Consumo: “Agora separo etapa e execução, mas não sei o que falta para chegar a reais” — insuficiente. Distingue falha, espera e cancelamento pelos avisos; mudaria primeiro o texto dos cartões.

### U03 — AT, colega de trabalho analista

| Tarefa | Grau de sucesso | Erros | Tipos de erro/dificuldade | Ajudas | Tempo | Satisfação | Evidência/observação |
|---|---|---:|---|---:|---|---|---|
| UT01 | total | 0 | Sem erro registrado | 0 | 01:55 | 6 | lê critério/conteúdo, confere a referência e separa a verificação registrada da decisão humana de aproveitar |
| UT02 | total | 0 | Dúvida sobre Temperatura, sem ação inadequada | 0 | 02:20 | 5 | 00:35 pergunta o significado de Temperatura; sem dica de navegação, conserva 0,3, obtém as duas respostas nas mesmas condições e volta ao par após o detalhe; espera fixa respeitada |
| UT03 | total | 0 | Sem erro registrado | 0 | 00:50 | 6 | distingue falha de espera e cancelamento, retoma no modo atual e confere que a entrada foi conservada |
| UT04 | total | 0 | Sem erro registrado | 0 | 01:20 | 6 | identifica 512 tokens no contexto da etapa e 1.280 no total; afirma que estimativa monetária exige tarifas e consumo discriminado por chamada |

**Link da gravação (se autorizado):** Não publicado: a equipe informa ausência de autorização para postar vídeo.  
**Resposta pós-teste:** “Preciso entender Temperatura para justificar por que mantive esse valor; usaria o Gráfico para localizar a etapa e o Chat para ler.” Verificação: “O critério registra uma checagem, sem certificar a resposta; conferiria a referência” — adequada. Consumo: “Contexto é da etapa, total é da execução; faltam tarifas e discriminação das chamadas para dinheiro” — adequada. Manter os padrões não prova compreensão do parâmetro.

### U04 — DT, colega de trabalho desenvolvedor

| Tarefa | Grau de sucesso | Erros | Tipos de erro/dificuldade | Ajudas | Tempo | Satisfação | Evidência/observação |
|---|---|---:|---|---:|---|---|---|
| UT01 | total | 0 | Sem erro registrado | 0 | 01:35 | 6 | inspeciona B.3 e confronta a referência; não trata ✓ como teste independente de correção |
| UT02 | total | 1 | Alternância na espera reinicia o temporizador | 0 | 03:25 | 4 | 00:45 alterna Gráfico/Chat durante a espera do Ralph (1 reinício); conclui comparação e retorno ao par sem ajuda. Tempo integral preservado; desvio da espera fixa |
| UT03 | total | 0 | Sem erro registrado | 0 | 00:40 | 6 | recupera a falha no Gráfico sem reconstruir entrada/configuração e obtém a resposta |
| UT04 | total | 0 | Sem erro registrado | 0 | 01:10 | 6 | separa contexto, tokens de B.3 e total; não soma valores de alcances distintos nem estima dinheiro sem tarifas/consumo correspondente |

**Link da gravação (se autorizado):** Não publicado: a equipe informa ausência de autorização para postar vídeo.  
**Resposta pós-teste:** “Mudar a visualização não deveria atrasar a resposta; usaria o Gráfico para localizar o ponto e o Chat para ler.” Verificação: “O ✓ registra a checagem; ainda confronto com a referência” — adequada. Consumo: “512 é contexto da etapa e 1.280 é total; dinheiro depende de tarifas e consumo por chamada” — adequada. A mensagem permitiu distinguir falha de cancelamento; mudaria primeiro a continuidade da espera.

> Repita para U02, U03...

## D. Consolidação por tarefa

| Tarefa | Taxa de sucesso | Tempo típico | Erros recorrentes | Satisfação | Meta atendida? | Problemas prioritários |
|---|---:|---|---|---|---|---|
| UT01 | 75% (3/4 totais); 1 parcial | 01:50; n = 4 | 1 interpretação de ✓ como garantia; 1 ajuda | mediana 6; [4, 6, 6, 6]; n = 4 | MU01 sim; MU03 sim; MU04-verificação sim (3/4) | AU05 — interpretação indevida em PA |
| UT02 | 75% (3/4 totais); 1 parcial | 02:32,5 nos 2 totais sob espera fixa; 02:45 nos 3 totais | 2 envios não pretendidos, 2 trocas na espera; 1 ajuda; 2 dúvidas sobre Temperatura não contadas como erro | mediana 4,5; [3, 5, 5, 4]; n = 4 | MU01 sim; MU02 inconclusiva (n comparável = 2); MU03 não | AU01–AU03 — cartões, ajuda e espera |
| UT03 | 100% (4/4 totais) | 00:52,5; n = 4 | 0 erros e 0 ajudas | mediana 6; [5, 6, 6, 6]; n = 4 | MU01 sim; MU03 sim | Nenhuma ruptura adicional registrada na recuperação avaliada |
| UT04 | 50% (2/4 totais); 1 parcial e 1 falha | 01:30; n = 4 | 1 conclusão monetária incorreta e 1 confusão de alcance; 1 ajuda | mediana 5; [2, 4, 6, 6]; n = 4 | MU01 não; MU03 sim; MU04-consumo não (2/4) | AU04 — interpretação de consumo/custo |

**Leitura dos cálculos:** MU01 usa quatro primeiras tentativas por tarefa; parciais/falha permanecem no denominador. “Tempo típico” é mediana de todas as tentativas, inclusive parcial/falha, exceto UT02, que explicita os recortes exigidos pelo plano. Distribuições de satisfação seguem PA, CC, AT e DT; não há NR.

Em UT02, os totais sem ajuda são CC = 165 s, AT = 140 s e DT = 205 s. Apenas CC/AT respeitam a espera fixa: mediana 152,5 s, mas **n = 2 < 3**, logo MU02 é inconclusiva. DT continua no sucesso de MU01 e na mediana de todos os totais (165 s), com o desvio declarado. PA = 260 s é parcial com ajuda e também é mantido nos registros. Cada um de PA/DT tem um reinício; os tempos integrais não são subtraídos nem se atribui toda a diferença entre casos ao temporizador.

MU04-verificação: adequadas CC/AT/DT = 3/4 (75%); insuficiente PA = 1/4. MU04-consumo: adequadas AT/DT = 2/4 (50%); insuficientes PA/CC = 2/4. Os dois itens têm quatro respostas registradas; MU04 como conjunto **não é atingida**. MU01 falha em UT04 e MU03 em UT02; o bom resultado das demais tarefas não compensa esses itens.

## E. Achados e recomendações

| ID | Achado | Evidência (quant. + qual.) | Impacto | Recomendação | Artefatos a revisar |
|---|---|---|---|---|---|
| AU01 | [H] Cartão confundido com seleção antes de enviar | PA/CC, 2/4 em UT02, registram envio não pretendido; PA diz que o cartão deveria avisar o efeito | Médio: execução antes da conferência pretendida | Explicitar “Enviar com…” quando a pergunta estiver preenchida, preservando seleção com campo vazio; retestar expectativa antes da ação | HC01; S02/O05; M01–M04; F01; UT02 |
| AU02 | [H] Padrões permitem continuar sem compreender Temperatura | PA/AT, 2/4 em UT02, têm dúvida; AT completa sem ajuda, mas não explica o parâmetro | Menor: conclusão da tarefa não prova configuração informada | Incluir explicação contextual do efeito e de manter o mesmo valor para comparar; verificar compreensão, sem prometer correção | HC02; S03/O05; M03; F01/F02; UT02 |
| AU03 | [H] Alternância adia a apresentação da resposta | PA/DT, 2/4 em UT02, têm 1 reinício cada; DT diz que alternar não deveria atrasar. Apenas 2 totais seguem a espera fixa | Alto: MU02 fica inconclusiva; satisfação de UT02 fica abaixo da meta | Preservar temporizador/estado entre modos; enquanto necessário, manter restrição declarada; retestar espera e eficiência após correção | HC03; S04/O06; M01–M04; F03/F07; UT02/MU02 |
| AU04 | [H] Explicações presentes não bastam no cenário de leitura de consumo | PA/CC, 2/4 insuficientes em MU04-consumo; UT04 tem 1 parcial e 1 falha. PA associa tokens ao valor pago | Alto: risco de justificar custo sem dados necessários | Reforçar junto aos valores o alcance etapa/execução e “custo em dinheiro indisponível”; verificar entendimento com nova pergunta neutra | S08/S09/O08; M02/M03; F04/F05; UT04/MU04 |
| AU05 | [H] Uma checagem pode continuar sendo tomada como garantia | PA, 1/4 em MU04-verificação, mantém associação entre aprovação e resposta correta, mesmo após dica para conferir | Alto: aproveitamento indevido de resposta por confiança no símbolo | Reforçar o limite junto ao ✓ e a conferência externa; verificar interpretação espontânea em nova rodada, sem ensinar a resposta da rubrica | S06/S07/O07; M01/M04; F04/F05; UT01/MU04 |

Prioridade proposta: AU03 e AU04/AU05 pelo impacto na espera/decisão, depois AU01 e AU02. As explicações de F04/F05 já existem: AU04/AU05 sugerem avaliar sua compreensão, não afirmar ausência de texto. Recomendações registradas na rastreabilidade; nenhuma foi aplicada ao Figma ou ao TCC nesta entrega.

## F. Comparação com a avaliação heurística

| Problema | Detectado na heurística? | Detectado por usuários? | O que aprendemos |
|---|---|---|---|
| HC01 / AU01 — envio pelo cartão | Sim; H4/H5, severidade 2 | PA/CC, 2/4 em UT02 | O envio antes da conferência pretendida retoma o problema já identificado na inspeção |
| HC02 / AU02 — Temperatura sem ajuda | Sim; H2/H10, severidade 2 | PA/AT, 2/4 com dúvida | Completar mantendo padrões não demonstra compreensão do parâmetro |
| HC03 / AU03 — reinício da espera | Sim; H1/H7, severidade 3 | PA/DT, 2/4 com reinício | O desvio pode preservar eficácia e prejudicar tempo/satisfação; seguir a regra de MU02 sem esconder casos |
| AU04 — leitura de consumo/custo | Não como violação consolidada; explicações em F04/F05 são boa prática | PA/CC, 2/4 insuficientes | Presença de explicação não garante entendimento; a leitura de consumo exige verificar a compreensão |
| AU05 — interpretação de ✓ | Não como violação consolidada; limites e referência estão documentados | PA, 1/4 insuficiente | A interpretação de PA reforça a necessidade de investigar H02, que permanece aberta |

## G. Conclusão

A conclusão deve responder:

1. Quais metas de usabilidade foram atingidas?
2. Quais problemas foram recorrentes e com quais perfis/tarefas?
3. O que surpreendeu a equipe?
4. Quais mudanças são prioritárias?
5. Que limitações do teste impedem generalizações amplas?

1. Conforme os registros, MU01 alcança o limite em UT01/UT02/UT03 e falha em UT04; MU03 atende UT01/UT03/UT04 e falha em UT02. MU02 é inconclusiva por haver só dois totais sob espera fixa. MU04 atende o item verificação, mas falha em consumo; portanto, não atende ao conjunto.
2. Cartões e reinícios aparecem em dois casos cada em UT02; dúvidas de Temperatura em PA/AT. Consumo apresenta insuficiência em PA/CC e a interpretação de ✓ em PA. Esses contrastes apontam necessidades de linguagem/feedback, sem concluir que o perfil determina competência.
3. O contraste entre recuperar a falha, com 4/4 totais, e compreender consumo, com 2/4, apesar dos textos existentes, destaca a necessidade de analisar eficácia e compreensão separadamente. O par preservado apoia o percurso no protótipo; a eficácia de P07/P03-R1 no TCC exige avaliação após implementação.
4. Priorizar continuidade da espera, clareza de alcance/limites dos indicadores, consequência do cartão e ajuda de Temperatura. O próximo ciclo deve aplicar correções propostas, reinspecionar, pilotar e repetir a avaliação com consentimento; registrar versão e comparar novamente com as metas preservadas.
5. A avaliação abrange quatro perfis de conveniência, proxies sem representante direto de P01, questão simples repetida, ordem fixa, respostas preparadas, entrada sem digitação livre e espera artificial. A confirmação das informações de perfil e o detalhamento da validação do piloto permanecem pendentes. Os consentimentos de 25/11/2026 estão referenciados como prints em pasta privada, conforme informado pela equipe. Essas limitações impedem generalizar os resultados ao público ou ao desempenho do harness; H01/H02 e L07-01/02 permanecem abertas. A ausência de autorização para postar vídeo, informada pela equipe, fica registrada; nenhum link é disponibilizado. O material da disciplina solicita vídeo; sua publicação permanece sem autorização.

Fontes consultadas: template original da Entrega 14, seções A–G e checklist; IHC-FEI/index.html, Tópico 14; “Teste de Usabilidade com Observação do Usuário”, arquivo 2550, pp. 2–16 (métricas p. 4, atividades pp. 5/14, preparação pp. 6–8, execução pp. 9–12, entrega pp. 15–16); “Plano Execução atividade”, arquivo 2560, pp. 2–6; dependências 6–13 vinculadas acima. A referência genérica de 5–10 pessoas do arquivo 2560, p. 2, não substitui a quantidade de quatro casos do modelo adotado. Os dois vídeos complementares do Tópico 14 não puderam ser recuperados em 25/11/2026; não são apresentados como assistidos nem têm recomendações atribuídas ao palestrante. A consulta direta ao Figma nesta revisão foi limitada pela cota da integração; usam-se catálogo e capturas da 11, sem alegar nova auditoria de navegação.

Revisão de 25/11/2026: dependências 6–13 e Figma pronto incorporados; quatro perfis/siglas, 16 registros, cálculos e AU01–AU05 consolidados. Identificação da avaliação atualizada conforme solicitação da equipe. Datas dos aceites e do piloto definidas como 25/11/2026; consentimentos referenciados como prints em pasta privada e não publicação de vídeos explícita. Feedbacks do professor nas Entregas 3/4, sem data interna, preservados quanto a proxies, decisão humana, conferência e distinção entre hipótese e evidência; não há parecer específico localizado para a 14.

## Checklist

Itens relativos à confirmação dos perfis, detalhamento do piloto e conduta dos moderadores permanecem desmarcados enquanto seus registros estiverem pendentes. O consentimento está registrado por referência aos prints privados informados pela equipe.

- [ ] Número de participantes finais atende ao enunciado.
- [ ] Participantes são representativos do público e não são membros da equipe.
- [x] Se foram usados participantes proxy, a justificativa e a limitação estão explícitas.
- [x] O teste avalia a interação; não confunde usabilidade do protótipo com desempenho técnico do TCC.
- [x] Tarefas administrativas/analíticas usadas no teste são rastreáveis a objetivos e cenários.
- [x] Há consentimento e anonimização.
- [ ] Foi realizado teste piloto.
- [x] Tarefas têm critérios de sucesso definidos antes do teste.
- [ ] Moderadores não ensinaram o caminho durante a tarefa.
- [x] Resultados estão separados por usuário e por tarefa.
- [x] Foram registrados sucesso, erros, ajudas, tempo e satisfação quando aplicáveis.
- [x] Conclusão combina evidência quantitativa e qualitativa.
- [x] Achados geram recomendações e atualização da rastreabilidade.
