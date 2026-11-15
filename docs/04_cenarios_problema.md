# Entrega 4 — Cenários de análise/problema

**Data:** 16/09/2026  
**Status:** 🟦 revisada após feedback  
**Responsabilidade:** 1 solução completa por integrante

## Objetivo da atividade

Descrever situações atuais em que o usuário tenta alcançar um objetivo e encontra dificuldades. O cenário de análise/problema deve tornar visível **o contexto, os atores, as ações e as rupturas**, sem antecipar a interface que será projetada.

> **Regra central:** cenário de problema é a “história do problema”. Se o texto já diz “o sistema mostra”, “o aplicativo resolve” ou descreve botões/telas futuras, provavelmente está misturando problema com solução.

Sempre que possível, o cenário deve aprofundar uma **situação concreta já registrada na Entrega 1**.

### Quando o TCC não possuía interface

O cenário continua sendo uma história de **problema/atividade humana**, não uma história do futuro sistema. Descreva como o profissional realiza hoje uma atividade semelhante ou como lida atualmente com dados, resultados, configurações, logs, decisões e limitações que o tema do TCC pretende apoiar.

Exemplo: em vez de “o DBA abre o novo dashboard e executa o algoritmo”, descreva “o DBA precisa investigar uma consulta lenta, reúne informações em ferramentas distintas, compara planos manualmente e tem dificuldade para estimar o impacto de uma mudança”.

A interface da disciplina aparecerá somente depois, nos cenários de interação.

Se o integrante escolher um novo problema/situação, explique por que ele passou a ser relevante e indique a evidência que motivou sua inclusão.

**Nota da equipe:** `[H]` Os cenários e as respostas de refinamento são construções hipotéticas relacionadas às Entregas 1 e 3, sem entrevistas ou medições que comprovem os episódios. `[?]` As formas de coleta das tabelas são propostas. Os sete elementos estão identificados nas perguntas e as respostas, marcadas com `[Q1]`–`[Q7]`.

## Cenário C01 — Investigação e validação de premissas bioquímicas em questão de alta complexidade do benchmark GPQA

**Autor(a):** Pedro Henrique Correia de Oliveira — 22.222.009-7  
**Persona(s) relacionada(s):** P01 — Dra. Mariana Siqueira (Pesquisadora e Doutoranda em Bioinformática)  
**Necessidade relacionada:** `[H]` R01 — Conferir premissas de uma análise antes de aproveitar a resposta; R04 — Conferir critérios e justificativas  
**Situação concreta da Entrega 1 relacionada:** Seção 4.5 — episódio hipotético da pesquisadora de biologia molecular; seções 1.2 e 4.1 — motivação e prática atual. C01 desenvolve o problema, sem presumir o sucesso da solução ali descrita  
**Hipóteses ainda presentes:** `H01`, `H02` — abertas; os episódios não validam preferência por timeline nem suficiência de indicadores

### 1. Cenário inicial

Mariana precisa validar uma questão avançada de pós-graduação sobre cinética enzimática e transdução de sinal em receptores GPCR com mutação alostérica, com o objetivo de incorporar a dedução formal em um capítulo de sua tese de doutorado. Ela abre o ChatGPT Plus no navegador de seu notebook, formula um enunciado longo contendo cinco restrições biológicas e físico-químicas específicas e envia a mensagem. O assistente gera uma resposta longa e detalhada. Conforme Mariana lê o texto corrido, percebe que a explicação parece coesa e convincente, mas desconfia do valor numérico final do equilíbrio de dissociação. Para tirar a dúvida, ela envia mensagens de acompanhamento pedindo para o modelo detalhar a terceira etapa. Após três trocas de mensagens na mesma conversa, o modelo apresenta uma nova equação que contradiz uma das premissas inibitórias estabelecidas no primeiro prompt. Mariana interpreta a contradição como possível esquecimento da restrição inicial, mas não dispõe de evidência para atribuí-la ao volume de texto acumulado no chat. Sentindo-se insegura, Mariana fecha a aba do navegador, abre seus livros de referência e cadernos de cálculo e passa a tarde inteira recalculando manualmente as constantes termodinâmicas no papel para ter certeza de não publicar um erro em sua qualificação.

### 2. Questões de refinamento

Use os tipos de questões/taxonomia definidos na aula. As perguntas devem revelar informações **ainda ausentes** do cenário, não repetir o que já foi respondido.

| # | Questão | Por que precisa ser respondida | Fonte/forma de obter resposta |
|---|---|---|---|
| Q1 | **Ambiente/contexto:** Qual prazo e quais materiais precisam ser conciliados enquanto Mariana confere o cálculo? | O cenário inicial não especifica o prazo nem a organização dos materiais. | Proposta `[?]`: Entrevista sobre uma sessão de pesquisa e observação consentida dos materiais. |
| Q2 | **Atores:** Que limite do conhecimento de Mariana exige discutir a dedução com outra pessoa, e com quem? | Ser pesquisadora não esclarece sua autonomia sobre essa modelagem específica. | Proposta `[?]`: Entrevista com pesquisador e, se disponível, orientador. |
| Q3 | **Objetivos:** Que justificativa Mariana precisa produzir para poder incorporar a dedução ao capítulo? | O uso na tese está definido, mas falta o produto de conferência necessário. | Proposta `[?]`: Examinar, com autorização, anotações de uma dedução e seus critérios de revisão. |
| Q4 | **Planejamento:** Como Mariana decide a ordem das verificações antes de aprofundar as contas? | Falta conhecer a estratégia para priorizar uma premissa que pode invalidar as demais. | Proposta `[?]`: Pedir que um pesquisador explique o plano antes de resolver um caso. |
| Q5 | **Ações:** Como Mariana registra a correspondência entre a equação gerada e o material de referência? | Pedir detalhamento e recalcular já constam; falta saber como ela localiza e anota a divergência. | Proposta `[?]`: Observar uma conferência consentida com anotações ou verbalização. |
| Q6 | **Eventos:** Que alteração concreta aparece na equação e em qual resposta ela se torna perceptível? | Uma contradição genérica não permite distinguir acontecimento de explicação causal. | Proposta `[?]`: Comparar enunciado e respostas preservados de uma sessão autorizada. |
| Q7 | **Avaliação:** Que evidência faria Mariana aproveitar, deixar pendente ou rejeitar a dedução? | O abandono está narrado; falta o critério humano que orienta esse julgamento. | Proposta `[?]`: Entrevista apoiada em exemplos aceitos e rejeitados pelo pesquisador. |

### 3. Cenário refinado

Reescreva o cenário incorporando as respostas. Marque o conteúdo novo de forma consistente (por exemplo, `**[NOVO: ...]**`).

Mariana precisa validar a mesma dedução de cinética enzimática e transdução de sinal em GPCR para o capítulo da tese. Está no laboratório compartilhado com seu notebook. **[NOVO: A reunião de acompanhamento é no dia seguinte e a revisão do manuscrito para submissão precisa avançar naquela semana. No monitor externo, alterna Overleaf, dois artigos de referência em PDF e seu caderno de cálculo [Q1]]**. **[NOVO: Embora domine a análise bioinformática, não tem segurança sobre a aproximação termodinâmica deste caso e pretende discutir essa escolha com o orientador [Q2]]**. **[NOVO: Para incluir o resultado no capítulo, precisa produzir uma dedução anotada que relacione cada equação às restrições e às fontes utilizadas [Q3]]**.

**[NOVO: Antes de consultar o assistente, decide conferir primeiro a condição inibitória e a unidade da constante; só seguirá para o cálculo completo se essa base permanecer consistente [Q4]]**. Ela envia ao ChatGPT Plus o enunciado com cinco restrições. Recebe uma resposta extensa, desconfia do resultado e pede detalhamento da terceira etapa. **[NOVO: Mantém a condição `Ki = 0,4 nM` nas anotações e copia a equação correspondente para o caderno, indicando de qual mensagem ela veio e qual trecho do artigo deve conferir [Q5]]**.

Depois de três trocas na conversa, **[NOVO: uma equação passa a usar uma constante `Ka` no lugar do termo inibitório `Ki`, sem apresentar conversão ou justificativa; Mariana percebe isso ao confrontar a terceira explicação com a condição copiada no caderno [Q6]]**. Ela suspeita que a extensão da conversa contribuiu para a inconsistência, mas a troca de símbolo não demonstra o mecanismo interno da falha.

**[NOVO: Mariana só aproveitará a dedução se conseguir reconstruir os passos com as unidades e restrições preservadas e discutir a aproximação com o orientador. Como a nova mensagem não justifica a substituição, considera o resultado inadequado para citação e deixa a dedução pendente [Q7]]**. Fecha a aba, abre os livros e passa a tarde recalculando no papel e em planilha, frustrada por adiar outros trechos do manuscrito. O episódio ilustra retrabalho possível; não mede sua duração típica nem a acurácia da ferramenta.

### 4. Elementos extraídos

| Elemento | Evidência no cenário |
|---|---|
| Ator(es) | Mariana, pesquisadora; limite sobre a aproximação e interlocução com orientador [Q2]. |
| Objetivo(s) | Produzir dedução anotada defensável para o capítulo [Q3]. |
| Contexto | Laboratório, notebook/monitor, artigos e prazo de reunião/submissão [Q1]. |
| Recursos/informações | ChatGPT Plus na situação ilustrada, artigos, Overleaf, livros, caderno e planilha [Q1, Q5]. |
| Ações | Enviar pergunta, pedir detalhamento, copiar equação e confrontar fontes [Q5]. |
| Problemas/rupturas | Substituição sem justificativa de Ki por Ka; causa interna não determinada [Q6]. |
| Consequências | Recálculo e adiamento da revisão, sem mensuração de prejuízo. |

### 5. Implicações para as próximas entregas

Quais tarefas merecem análise? Quais informações precisam ser coletadas? **Não desenhe a solução ainda.**

- **Análise de Tarefas (Entrega 5 / T01):** Conferir premissas e unidades, localizar uma divergência e decidir se a resposta pode ser aproveitada (R01/R04).
- **Coleta de dados:** Investigar como pesquisadores priorizam verificações, registram evidências e decidem pedir revisão a outra pessoa.
- **Questão de projeto:** Como apoiar a retomada da conferência? Timeline e indicadores são alternativas a avaliar em H01/H02, sem garantia de validade científica.

> Repita para C02, C03... com autoria individual.

---

## Cenário C02 — Auditoria de custos, consumo opaco de tokens e rastreabilidade de decisões em parecer técnico corporativo

**Autor(a):** Vitor Monteiro Vianna — 22.223.085-6  
**Persona(s) relacionada(s):** P02 — Carlos Eduardo Prado (Consultor Técnico e Arquiteto de Soluções de IA)  
**Necessidade relacionada:** `[H]` R02 — Interpretar consumo e dados de contexto disponíveis; custo monetário exige dados externos; R04 — Conferir critérios e justificativas  
**Situação concreta da Entrega 1 relacionada:** Seções 2.2, 4.4 e 5.5 — públicos, consequências e rastreabilidade. O caso de crédito é um desdobramento hipotético dessas atividades e de P02, sem evidência empírica específica; sua relevância é examinar a justificativa e o consumo em uma avaliação técnica  
**Hipóteses ainda presentes:** `H01`, `H02` — abertas; os episódios não validam preferência por timeline nem suficiência de indicadores

### 1. Cenário inicial

Carlos precisa redigir um parecer técnico recomendando uma arquitetura de LLM para um grande cliente do setor financeiro que automatizará a análise preliminar de risco em operações de crédito para médias empresas. Para embasar sua recomendação entre modelos de diferentes portes, Carlos utiliza ferramentas comerciais e playgrounds de IA disponíveis no mercado. Ele submete um caso de teste fictício com demonstrativos financeiros complexos e regras internas de crédito definidas para a simulação. O modelo retorna uma análise recomendando a aprovação do crédito com ressalvas. No entanto, quando o comitê de governança e auditoria do cliente questiona por que uma certidão negativa vencida não impediu a aprovação, Carlos não consegue demonstrar em qual etapa do processamento aquela regra foi checada. Além disso, ao consultar o painel de faturamento da API, Carlos se depara com um custo agregado de tokens muito superior ao estimado na proposta comercial, sem discriminação de quantos tokens foram gastos em planejamento, em raciocínio intermediário ou na saída final. Sem evidências auditáveis de conformidade e sem clareza de custos, Carlos precisa suspender a apresentação do parecer e refazer as simulações em planilhas manuais.

### 2. Questões de refinamento

Use os tipos de questões/taxonomia definidos na aula. As perguntas devem revelar informações **ainda ausentes** do cenário, não repetir o que já foi respondido.

| # | Questão | Por que precisa ser respondida | Fonte/forma de obter resposta |
|---|---|---|---|
| Q1 | **Ambiente/contexto:** Que prazo e quais registros de execução Carlos tem disponíveis antes da reunião? | O cenário inicial não delimita o período de conferência nem os registros recuperáveis. | Proposta `[?]`: Entrevista e inspeção consentida de registros sem dados de clientes. |
| Q2 | **Atores:** Quem avalia a justificativa técnica e quem precisa da estimativa financeira de Carlos? | O comitê aparece sem explicitar responsabilidades distintas na decisão. | Proposta `[?]`: Entrevista com consultor sobre os papéis de uma avaliação técnica. |
| Q3 | **Objetivos:** Qual decisão sobre a continuidade da avaliação depende do custo por caso e de quais informações? | O custo elevado já existe; falta esclarecer a decisão impedida e seus insumos. | Proposta `[?]`: Examinar planilha de estimativa com tarifas e dados fictícios. |
| Q4 | **Planejamento:** Como Carlos organiza a checagem da regra e do consumo antes de recomendar o modelo? | Não está definida a ordem nem a estratégia para separar conformidade da estimativa financeira. | Proposta `[?]`: Solicitar ao consultor que planeje a revisão de um caso fictício. |
| Q5 | **Ações:** Como Carlos associa cada tentativa ao caso de teste e ao período da cobrança? | Refazer em planilhas já está descrito; falta a sequência de correlação dos registros. | Proposta `[?]`: Observar reconstrução com registros autorizados ou um exercício simulado. |
| Q6 | **Eventos:** O que a resposta informa sobre a certidão vencida, e que novas chamadas e retornos ocorrem depois? | Faltam a manifestação concreta da omissão e a sequência que pode ampliar o consumo. | Proposta `[?]`: Conferir o enunciado, a sequência de requisições e seus retornos. |
| Q7 | **Avaliação:** Como Carlos distingue falta de explicação de descumprimento da regra e decide apresentar ou suspender o parecer? | A suspensão está narrada; falta explicitar o julgamento e os limites da evidência disponível. | Proposta `[?]`: Entrevista com análise de respostas contraditórias em um caso fictício. |

### 3. Cenário refinado

Reescreva o cenário incorporando as respostas. Marque o conteúdo novo de forma consistente (por exemplo, `**[NOVO: ...]**`).

Carlos prepara o parecer técnico sobre modelos de LLM para um cliente financeiro, usando um playground de API e uma planilha de estimativa. O caso é uma simulação de análise preliminar de crédito. **[NOVO: Os demonstrativos e a certidão são fictícios, sem dados de clientes; a reunião é no dia seguinte, e Carlos dispõe do histórico manual das tentativas e de um resumo de cobrança do período, sem associação automática ao caso [Q1]]**. **[NOVO: O comitê de risco examinará a justificativa da recomendação; a pessoa responsável pelo orçamento decidirá se autoriza mais testes com base na estimativa por caso [Q2]]**. **[NOVO: Carlos quer recomendar se a configuração merece avaliação adicional; para estimar o custo por caso, precisa relacionar entrada e saída de cada chamada às tarifas aplicáveis, em vez de tratar tokens como valor monetário ou retorno financeiro [Q3]]**.

**[NOVO: Antes de testar, decide conferir a regra impeditiva do caso separadamente do custo, preservando a mesma documentação para as tentativas. Depois pretende comparar os consumos com a estimativa e só então redigir o parecer [Q4]]**. Envia o dossiê e as regras em uma primeira chamada. **[NOVO: No enunciado fictício, a política interna exige certidão negativa válida; a certidão apresentada está vencida. A resposta recomenda aprovação com ressalvas e não menciona a validade. Carlos faz uma segunda chamada perguntando por essa condição e uma terceira reenviando o caso completo para conferir a resposta; os retornos continuam sem relacionar a recomendação à regra impeditiva [Q6]]**. São três chamadas explícitas, não uma chamada única seguida de encadeamento suposto.

Quando o comitê pede a justificativa durante a preparação do parecer, Carlos não consegue demonstrar a verificação. **[NOVO: Ele registra em planilha a ordem e o horário de cada tentativa, copia as respostas e procura correspondências no resumo de cobrança. O total do período supera a estimativa, mas inclui outras atividades; os registros disponíveis não permitem atribuir a diferença a este caso ou separar processamento interno por fase [Q5]]**.

**[NOVO: Carlos distingue duas questões: a omissão textual não prova que o modelo deixou de processar o documento; contudo, recomendar aprovação sem enfrentar a condição de validade não atende à regra declarada do teste. Ele suspende a apresentação até revisar a justificativa e obter consumo por chamada e tarifas para estimar o custo [Q7]]**. Refaz a conferência documental e financeira manualmente. A regra pertence ao caso fictício, não é uma afirmação sobre legislação bancária, e uma explicação produzida por IA não certifica conformidade.

### 4. Elementos extraídos

| Elemento | Evidência no cenário |
|---|---|
| Ator(es) | Carlos, comitê de risco e responsável pelo orçamento, com decisões distintas [Q2]. |
| Objetivo(s) | Justificar continuidade da avaliação e estimar custo por caso [Q3]. |
| Contexto | Preparação de reunião no dia seguinte; documentos fictícios e registros parciais [Q1]. |
| Recursos/informações | Playground de API, dossiê fictício, histórico, resumo de cobrança, tarifas necessárias e planilha [Q1, Q3]. |
| Ações | Submeter caso, solicitar esclarecimento, repetir teste e correlacionar tentativas [Q5, Q6]. |
| Problemas/rupturas | Recomendação sem enfrentar certidão vencida; cobrança sem vínculo suficiente às chamadas [Q5, Q6]. |
| Consequências | Parecer suspenso e reconstrução manual, sem prejuízo financeiro medido. |

### 5. Implicações para as próximas entregas

Quais tarefas merecem análise? Quais informações precisam ser coletadas? **Não desenhe a solução ainda.**

- **Análise de Tarefas (Entrega 5 / T02):** Conferir uma condição declarada, associar consumo a tentativas e justificar avaliação adicional (R02/R04).
- **Coleta de dados:** Investigar registros realmente disponíveis, unidades de consumo, tarifas e critérios para suspender uma recomendação.
- **Limite do recorte:** O contexto de consultoria motiva a tarefa; não exige sistema de crédito, certificação regulatória, módulo financeiro ou relatório executivo automático. Estimar custo requer dados externos.

---

## Cenário C03 — Comparação empírica de desempenho e depuração de vazamento de contexto entre frameworks de agentes

**Autor(a):** Pedro Henrique Satoru Lima Takahashi — 22.123.019-6  
**Persona(s) relacionada(s):** P03 — Lucas Zanin (Engenheiro de Software Backend e Entusiasta de IA de Código Aberto)  
**Necessidade relacionada:** `[H]` R03 — Comparar respostas dos fluxos para a mesma questão; R02 — Interpretar consumo e dados de contexto disponíveis  
**Situação concreta da Entrega 1 relacionada:** Seções 6.1 e 9.2/F03 — prática com scripts e comparação de fluxos; seção 1.3 — contribuição técnica. O episódio com logs é hipotético, coerente com P03  
**Hipóteses ainda presentes:** `H01`, `H02` — abertas; os episódios não validam preferência por timeline nem suficiência de indicadores

### 1. Cenário inicial

Lucas deseja avaliar se a aplicação de um ciclo de decomposição de tarefas e autocrítica realmente supera uma inferência simples e direta para um conjunto de perguntas lógicas desafiadoras do benchmark MMLU utilizando o modelo Llama 3.1 8B rodando localmente. Para realizar essa comparação, ele abre o VS Code em seu computador com Linux e escreve scripts em Python utilizando uma biblioteca popular de agentes de IA (LangChain). Ele dispara a execução de um script no terminal integrado. O terminal começa a rolar centenas de linhas de log ininterruptas, exibindo mensagens intermediárias de pensamento, chamadas de funções e respostas do modelo. Ao final de dez minutos, o script conclui a tarefa e exibe uma resposta correta, mas Lucas nota que o modelo demorou muito mais do que o esperado nas últimas perguntas. Ao tentar depurar o log para entender se a resposta foi obtida por raciocínio dedutivo limpo ou se houve contaminação da memória entre as etapas, Lucas se depara com um arquivo de log monolítico de milhares de linhas, onde identifica reenvio repetido do histórico de prompts anteriores, sem conseguir determinar seu efeito na resposta ou na demora. Sem conseguir isolar visualmente o estado da janela de contexto de cada tarefa nem comparar lado a lado com a inferência direta, Lucas desiste de analisar a execução e sente que perdeu horas depurando código em vez de avaliar a técnica.

### 2. Questões de refinamento

Use os tipos de questões/taxonomia definidos na aula. As perguntas devem revelar informações **ainda ausentes** do cenário, não repetir o que já foi respondido.

| # | Questão | Por que precisa ser respondida | Fonte/forma de obter resposta |
|---|---|---|---|
| Q1 | **Ambiente/contexto:** Que recursos de leitura e preservação de registros Lucas tem na estação de desenvolvimento? | Linux e VS Code já aparecem; falta como ele distribui janelas e preserva o material. | Proposta `[?]`: Observação consentida de uma sessão de experimentação. |
| Q2 | **Atores:** Que familiaridade de Lucas com a biblioteca facilita ou limita interpretar os registros? | Saber programar não implica conhecer a montagem de contexto da biblioteca. | Proposta `[?]`: Entrevista técnica e explicação de um trecho de registro. |
| Q3 | **Objetivos:** Que resultado Lucas quer levar aos colegas ao terminar a comparação? | O teste de superioridade está definido, mas falta o produto útil quando o resultado é inconclusivo. | Proposta `[?]`: Entrevista sobre decisões tomadas a partir de comparações anteriores. |
| Q4 | **Planejamento:** Como Lucas pretende manter condições equivalentes e escolher quais casos inspecionar primeiro? | Falta explicitar o plano anterior à execução e a regra de seleção para depuração. | Proposta `[?]`: Solicitar o planejamento de um pequeno experimento, sem executá-lo como evidência desta entrega. |
| Q5 | **Ações:** Como Lucas alinha pergunta, respostas e etapas dos dois fluxos para compará-los? | O obstáculo de comparação já aparece; falta operacionalizar a tentativa de contorná-lo. | Proposta `[?]`: Observar comparação de arquivos preservados de um experimento autorizado. |
| Q6 | **Eventos:** Que sinais aparecem na tentativa problemática e como ela chega à resposta final correta? | É preciso preservar o desfecho e investigar o erro intermediário sem presumir sua causa. | Proposta `[?]`: Examinar a sequência completa de entradas e saídas e o registro de duração. |
| Q7 | **Avaliação:** Como Lucas julga o alcance do resultado e decide o próximo teste? | O cansaço e a desistência não esclarecem que conclusões ainda seriam justificáveis. | Proposta `[?]`: Entrevista após leitura de casos divergentes ou inconclusivos. |

### 3. Cenário refinado

Reescreva o cenário incorporando as respostas. Marque o conteúdo novo de forma consistente (por exemplo, `**[NOVO: ...]**`).

Lucas deseja avaliar a decomposição e autocrítica frente à inferência direta em um conjunto de questões lógicas de estilo MMLU, com Llama 3.1 8B local. Trabalha no VS Code e no terminal Linux. **[NOVO: Usa um monitor externo para os registros e outro para os scripts e salva entradas e saídas em arquivos antes que o terminal perca o conteúdo da rolagem [Q1]]**. **[NOVO: Tem experiência em backend, mas ainda aprende como a biblioteca de agentes monta o histórico; por isso, não toma sua primeira interpretação dos registros como explicação definitiva [Q2]]**. **[NOVO: Quer levar aos colegas uma comparação comentada, com diferenças e limitações, que permita decidir o próximo experimento mesmo sem vantagem clara de um fluxo [Q3]]**.

**[NOVO: Antes de executar, planeja usar as mesmas questões, modelo, parâmetros de geração e referência de resposta nas duas abordagens; inspecionará primeiro casos com maior demora ou divergência, registrando as condições que não conseguir controlar [Q4]]**. Escreve um script Python com LangChain para o agente e outro para a chamada direta. Executa o conjunto, preservando ambas as saídas. **[NOVO: Cria identificadores por questão e tentativa, abre os arquivos lado a lado e usa `diff -u` como auxílio; separa manualmente pergunta, respostas finais e mensagens intermediárias, pois diferenças de texto não equivalem a erros lógicos [Q5]]**.

A execução do agente termina em dez minutos, duração apenas ilustrativa do episódio, com a resposta final correta no caso que Lucas escolhe para inspeção, apesar da demora nas últimas questões. **[NOVO: Nesse caso, uma tarefa intermediária classifica 6 como primo; uma mensagem posterior corrige a classificação antes da síntese. O registro da entrada da terceira tarefa inclui mensagens das duas anteriores. A saída direta também coincide com a referência nesse caso, sem que tenha sido medida aqui uma diferença de duração entre os fluxos [Q6]]**. O conjunto continua sendo o contexto do teste; esse é um exemplo selecionado dentro dele. A presença de histórico é observável na história, mas não demonstra que causou o erro ou a latência: montagem do prompt, geração variável e dificuldade do item permanecem explicações possíveis.

**[NOVO: Lucas considera inconclusiva a relação entre histórico, correção e demora. Decide que precisa repetir casos com condições registradas e comparar configurações de contexto antes de atribuir causas; respostas finais corretas em um caso não estabelecem superioridade geral [Q7]]**. O esforço de localizar e alinhar registros o cansa, e ele interrompe a análise detalhada do restante do conjunto para retomá-la depois. Não se atribuem percentuais medidos de tempo à depuração nem se apresenta esse episódio como benchmark executado pela equipe.

### 4. Elementos extraídos

| Elemento | Evidência no cenário |
|---|---|
| Ator(es) | Lucas, experiente em backend e ainda aprendendo a biblioteca [Q2]. |
| Objetivo(s) | Levar comparação comentada aos colegas e decidir o próximo experimento [Q3]. |
| Contexto | Estação Linux, VS Code, terminais, monitores e registros em arquivos [Q1]. |
| Recursos/informações | Scripts Python/LangChain, Llama 3.1 8B local, enunciados de estilo MMLU, referência e arquivos [Q4, Q5]. |
| Ações | Executar ambos os fluxos, identificar tentativas e alinhar saídas e etapas [Q5]. |
| Problemas/rupturas | Registros difíceis de localizar; histórico repetido e demora com causa não estabelecida [Q6]. |
| Consequências | Interrupção da inspeção do restante do conjunto por cansaço e esforço de correlação. |

### 5. Implicações para as próximas entregas

Quais tarefas merecem análise? Quais informações precisam ser coletadas? **Não desenhe a solução ainda.**

- **Análise de Tarefas (Entrega 5 / T03):** Preservar condições, comparar respostas de dois fluxos e examinar informações de contexto disponíveis (R02/R03).
- **Coleta de dados:** Investigar quais registros permitem alinhar tentativas e quais evidências justificam repetir, alterar ou interromper um experimento.
- **Questão de projeto:** Como apoiar a comparação sem confundir configuração, apresentação e explicação causal? Nem um caso correto nem contexto organizado provam ganho de acurácia.

---

## Cenário C04 — Dificuldade na compreensão e validação passo a passo de exercícios complexos de lógica e matemática discreta

**Autor(a):** Hugo Emílio Nomura — 22.123.051-9  
**Persona(s) relacionada(s):** P04 — Beatriz Fagundes (Estudante de Graduação em Engenharia da Computação e Estagiária de Desenvolvimento)  
**Necessidade relacionada:** `[H]` R01 — Compreender uma resolução antes de aproveitar a resposta; R04 — Conferir critérios e justificativas  
**Situação concreta da Entrega 1 relacionada:** Seções 2.2, 3.1 e 4.1 — estudo autônomo, objetivo de compreensão e prática com chatbots. O episódio do exercício é hipotético, coerente com P04  
**Hipóteses ainda presentes:** `H01`, `H02` — abertas; os episódios não validam preferência por timeline nem suficiência de indicadores

### 1. Cenário inicial

Beatriz está estudando à noite para uma prova decisiva de Matemática Discreta e Teoria dos Grafos em seu quarto universitário. Ela tenta resolver uma questão de exame anterior envolvendo congruência modular, números primos e restrições de conjuntos, mas suas anotações de aula estão incompletas. Sem a presença de professores ou monitores naquele horário, Beatriz abre o aplicativo de chat do Copilot no Windows em seu notebook de 14 polegadas e digita o enunciado completo da questão, solicitando ajuda para entender como chegar à resposta final. O assistente responde em poucos segundos com um parágrafo conciso e a indicação de que a alternativa correta é a letra "B". Ao tentar acompanhar a resolução proposta pela IA, Beatriz não consegue entender como o modelo pulou da análise de números pares para a conclusão final, omitindo a verificação dos números primos maiores que dois. Em dúvida se ela própria não entendeu a teoria ou se a IA cometeu um erro, Beatriz tenta formular novas perguntas no chat pedindo explicações adicionais, mas o modelo gera apenas respostas repetitivas com o mesmo raciocínio circular. Sem saber em qual passo a explicação se perdeu e com medo de memorizar uma fórmula incorreta na véspera da prova, Beatriz encerra os estudos desmotivada e com alta ansiedade.

### 2. Questões de refinamento

Use os tipos de questões/taxonomia definidos na aula. As perguntas devem revelar informações **ainda ausentes** do cenário, não repetir o que já foi respondido.

| # | Questão | Por que precisa ser respondida | Fonte/forma de obter resposta |
|---|---|---|---|
| Q1 | **Ambiente/contexto:** Que cansaço e quais materiais disponíveis condicionam o estudo de Beatriz naquela noite? | O horário e as anotações incompletas já aparecem; faltam as condições da sessão. | Proposta `[?]`: Entrevista sobre rotina de estudo e observação consentida de materiais. |
| Q2 | **Atores:** Que dificuldade conceitual específica de Beatriz torna problemática a passagem do exercício? | O cenário inicial não distingue desconhecer primalidade de confundir condições simultâneas. | Proposta `[?]`: Pedir que uma estudante explique o enunciado com suas palavras. |
| Q3 | **Objetivos:** O que Beatriz precisa conseguir fazer sozinha para considerar o estudo útil? | A intenção de entender está dada; falta o resultado de aprendizagem pretendido. | Proposta `[?]`: Entrevista e solicitação de resolução própria, sem presumir desempenho. |
| Q4 | **Planejamento:** Em que ordem Beatriz pretende conferir as condições antes de voltar à explicação do assistente? | O pedido de ajuda está descrito; falta a estratégia de estudo anterior à nova consulta. | Proposta `[?]`: Solicitar o plano de resolução antes de apresentar uma explicação. |
| Q5 | **Ações:** Como Beatriz confronta cada condição com os elementos e com as alternativas da questão? | Perguntas adicionais já aparecem; falta detalhar a conferência fora do chat. | Proposta `[?]`: Observar uma tentativa consentida, registrando anotações e alternativas. |
| Q6 | **Eventos:** Qual é o enunciado do trecho que causa dúvida e o que o assistente responde ao contraexemplo? | É preciso explicitar opções e reação sem equiparar conjunto vazio a nenhuma das anteriores. | Proposta `[?]`: Preservar o enunciado e a sequência de mensagens de um exercício autorizado. |
| Q7 | **Avaliação:** Que critério levaria Beatriz a aceitar uma explicação ou mudar a estratégia de estudo? | Insegurança já consta; falta o critério para reconhecer compreensão ou buscar outra ajuda. | Proposta `[?]`: Entrevista após uma tentativa, pedindo justificativa da decisão de continuar ou parar. |

### 3. Cenário refinado

Reescreva o cenário incorporando as respostas. Marque o conteúdo novo de forma consistente (por exemplo, `**[NOVO: ...]**`).

Beatriz estuda à noite para a mesma prova de Matemática Discreta e Teoria dos Grafos no quarto, usando o notebook de 14 polegadas. **[NOVO: São 23h30 após estágio e aulas; ela alterna uma lista de revisão, o caderno incompleto e os slides da disciplina, com cansaço ao trocar de janela [Q1]]**. **[NOVO: Reconhece os primos pequenos, mas confunde testar cada propriedade separadamente com exigir que todas valham para o mesmo elemento; a dúvida conceitual é a interseção de condições [Q2]]**. **[NOVO: Quer conseguir justificar uma alternativa com suas palavras e resolver uma variação sem copiar a resposta do chat [Q3]]**.

O exercício inicial envolve congruência modular, primalidade e conjuntos. **[NOVO: Para localizar a passagem problemática, ela isola o subitem sobre `A = {2, 4, 6}` e pede os elementos primos, congruentes a zero módulo 2 (pares) e estritamente maiores que 2, simultaneamente. As alternativas deste exemplo construído são A: `{2, 4, 6}`; B: `{2}`; C: `{4, 6}`; D: `∅`. O assistente Copilot indica B, listando primos e pares sem aplicar a interseção com a desigualdade. Quando ela pergunta “2 é maior que 2?”, a resposta reafirma B por ser 2 o único primo de A, sem enfrentar o contraexemplo [Q6]]**. O subitem elementar isola a lacuna dentro da revisão mais ampla; não representa uma questão identificada de exame ou benchmark.

**[NOVO: Antes de tentar uma nova explicação, Beatriz decide conferir uma condição por vez no papel e depois cruzar os resultados, para identificar onde sua leitura difere da resposta [Q4]]**. **[NOVO: Escreve três subconjuntos: primos `{2}`, pares `{2, 4, 6}` e maiores que 2 `{4, 6}`. Risca os elementos que não pertencem aos três e anota interseção vazia, correspondente a D. Aqui D significa explicitamente conjunto vazio; não significa “nenhuma das anteriores” [Q5]]**.

**[NOVO: Para aceitar uma explicação, precisaria reconstruir a interseção e explicar por que cada elemento foi excluído, inclusive 2. Apesar de conferir este conjunto, ainda não consegue reconstruir sem consultar as anotações a justificativa de uma variação; decide parar de repetir o pedido, registra a dúvida e a levará ao professor ou monitor no próximo atendimento [Q7]]**. A conferência pontual não elimina a insegurança sobre a matéria; cansada e desmotivada, encerra os estudos sem considerar o exercício aprendido. Não há resultado observado de aprendizagem, ansiedade clínica ou desempenho na prova.

### 4. Elementos extraídos

| Elemento | Evidência no cenário |
|---|---|
| Ator(es) | Beatriz, estudante com dúvida sobre interseção de condições [Q2]. |
| Objetivo(s) | Justificar a alternativa e resolver variação sem copiar o chat [Q3]. |
| Contexto | Estudo às 23h30 após estágio e aulas, com cansaço e materiais incompletos [Q1]. |
| Recursos/informações | Notebook, Copilot na situação ilustrada, lista, slides, caderno e alternativas explícitas [Q1, Q6]. |
| Ações | Perguntar, testar contraexemplo, escrever subconjuntos e comparar alternativas [Q5, Q6]. |
| Problemas/rupturas | Assistente mantém B sem enfrentar n > 2; dificuldade de reconciliar explicações [Q6]. |
| Consequências | Estudo interrompido com dúvida registrada, sem resultado de aprendizagem medido. |

### 5. Implicações para as próximas entregas

Quais tarefas merecem análise? Quais informações precisam ser coletadas? **Não desenhe a solução ainda.**

- **Análise de Tarefas (Entrega 5 / T04):** Conferir condições do enunciado, reconstruir a resolução e registrar uma dúvida específica (R01/R04).
- **Coleta de dados:** Investigar critérios de compreensão, uso de contraexemplos e condições para buscar outra fonte ou ajuda humana.
- **Questão de projeto:** Como relacionar conclusão e justificativa em linguagem compreensível? Uma alternativa correta ou um sinal de aprovação não comprova aprendizagem.

---

## Síntese comparativa da equipe — Cenários de análise/problema

A tabela consolida as quatro situações hipotéticas `[H]`. A complementaridade das histórias não valida perfis, frequência, prejuízo ou superioridade de uma arquitetura. Mantém-se a prioridade da Entrega 3: P01, P03 e P04 primárias; P02 secundária.

| Dimensão | C01 (Pedro Correia) | C02 (Vitor Vianna) | C03 (Pedro Satoru) | C04 (Hugo Nomura) |
|---|---|---|---|---|
| **Ator / Persona** | Mariana (P01 — Pesquisadora) | Carlos (P02 — Consultor) | Lucas (P03 — Desenvolvedor) | Beatriz (P04 — Estudante) |
| **Ambiente de Uso Atual** | Laboratório, artigos e caderno | Preparação de reunião corporativa | Estação Linux e arquivos de execução | Quarto, lista e anotações |
| **Ferramenta Atual Utilizada** | ChatGPT Plus na situação ilustrada | Playground de API e planilha | LangChain, scripts Python e terminal | Copilot no Windows na situação ilustrada |
| **Objetivo Humano Real** | Sustentar uma dedução para a tese | Justificar continuidade da avaliação | Comparar resultados e decidir próximo teste | Reconstruir uma resolução |
| **Ruptura Central Identificada** | Premissa alterada sem justificativa | Regra não enfrentada e consumo sem vínculo ao caso | Registros dispersos e causa da demora incerta | Conclusão sem aplicação de todas as condições |
| **Impacto no Mundo Real** | Retrabalho e revisão adiada, ilustrativos | Parecer suspenso, ilustrativo | Análise interrompida, ilustrativa | Estudo encerrado com dúvida, ilustrativo |
| **Necessidade Rastreável** | R01 e R04 | R02 e R04 | R02 e R03 | R01 e R04 |
| **Tarefa Derivada para Entrega 5** | T01 — Conferir uma resposta científica | T02 — Avaliar consumo e critérios | T03 — Comparar fluxos e inspecionar contexto | T04 — Compreender um exercício |

As tarefas da [Entrega 5](05_analise_tarefas.md) são continuidade de modelagem, sem funcionar como validação dos episódios. Os vínculos permanecem na [matriz de rastreabilidade](../RASTREABILIDADE.md). Não se acrescentam funcionalidades ao escopo formal do TCC.

## Checklist

- [x] Há um cenário completo por integrante.
- [x] Cada cenário tem título, ator, objetivo, contexto e problema.
- [x] O cenário possui origem rastreável na Entrega 1 ou justifica claramente a inclusão de uma nova situação.
- [x] O texto descreve a situação atual, sem antecipar a solução.
- [x] Para TCC sem interface original, o cenário descreve uma prática humana plausível relacionada à contribuição técnica, e não “a falta de uma tela”.
- [x] Questões de refinamento acrescentam informação nova.
- [x] O refinamento mostra claramente o que foi adicionado/alterado.
- [x] Cenários são diferentes o suficiente para cobrir objetivos/problemas relevantes.
- [x] Cada cenário está ligado a persona/necessidade na matriz de rastreabilidade.

## Histórico de revisões

| Data | Fonte/alcance | Alterações e verificação | Pendências |
|---|---|---|---|
| 16/09/2026 | Versão inicial da equipe, data preservada | Quatro pares de cenários com autoria individual. A declaração anterior de conclusão não comprova atendimento metodológico. | Revisão posteriormente solicitada pelo professor. |
| 15/11/2026 | `FeedBacks/Feedback_Professor_Entrega04_Equipe18.md`, sem data interna; consultado nesta data, itens 1–7. Template original e slides do Tópico 3. | Revisão documental: 28 perguntas nos sete elementos, respostas marcadas e pertinentes; continuidade C01–C04; natureza hipotética; implicações centradas em tarefas; vínculos R01–R04/P01–P04/T01–T04 conferidos. Autoria preservada. | Coleta humana e nova avaliação docente não realizadas. Vídeos do Tópico 3 inacessíveis na tentativa de consulta; conteúdo audiovisual não utilizado. |
| 15/11/2026 | Orientação do usuário para preservar o template original | Restaurados literalmente objetivo, regra central, orientações, cabeçalhos das tabelas e checklist; retiradas ampliações estruturais desnecessárias. Mantidas as correções do professor e a autoria. | Coleta humana e acesso aos vídeos permanecem pendentes. |
