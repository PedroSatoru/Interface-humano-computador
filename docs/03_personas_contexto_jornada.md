# Entrega 3 — Personas, mapa de empatia, contexto de uso e jornada

**Data:** 16/09/2026  
**Status:** 🟦 revisada após feedback — revisão documental; proto-personas sem validação com usuários  
**Responsabilidade:** 1 persona por integrante; 1 mapa de empatia, 1 contexto de uso consolidado e 1 jornada por equipe (salvo orientação diferente do docente).

## Objetivo da atividade

Representar grupos de usuários de forma útil para decisões de design. Persona não é personagem decorativo: suas características devem alterar requisitos, prioridades, linguagem, fluxos ou critérios de avaliação.

## Atenção a projetos técnicos

Em TCCs sem interface original, a persona pode representar um **profissional que se apropria da contribuição técnica**: DBA, analista, cientista de dados, administrador, pesquisador, técnico, operador, gestor ou especialista de domínio.

Não escolha um perfil apenas porque “parece combinar” com a tecnologia. Explique **qual objetivo esse perfil teria e qual parte da contribuição do TCC produziria valor para ele**. Se ainda for hipótese, mantenha como hipótese/proto-persona a validar.

Também considere papéis diferentes quando houver tarefas distintas, por exemplo:

- operador que executa análises;
- administrador que configura e gerencia permissões;
- especialista que interpreta resultados;
- gestor que consulta relatórios e decide;
- auditor que revisa histórico.

**Aplicação ao projeto:** conforme a [Entrega 1](01_conhecendo_o_problema.md), o recorte de IHC do harness propõe apoiar envio de perguntas, identificação da configuração, acompanhamento das etapas disponibilizadas e conferência da síntese. P01 busca uma análise científica defensável; P03 investiga divergências; P04 aprende uma resolução; P02 justifica uma avaliação técnica. A utilidade desse apoio para os quatro perfis é hipótese `[H]`.

Etapas expostas e checagens automáticas não garantem acesso ao raciocínio interno nem validade científica da resposta. Configuração efetiva e comparação de fluxos são intenções do recorte, com limitações na versão demonstrativa registradas na [Entrega 6](06_prototipacao_papel.md); não são capacidades confirmadas por esta atividade. As decisões abaixo são propostas de design e não ampliam automaticamente o escopo formal do TCC.

## Entradas da Entrega 1

Antes de criar personas, retome os tipos de usuários, características relevantes, objetivos e hipóteses registradas na Entrega 1. A persona **não deve transformar uma hipótese inicial em fato por meio de uma história fictícia**.

**Convenção:** `[F]` identifica fato com fonte; `[H]`, hipótese ou situação fictícia; `[?]`, informação desconhecida. Todas as características pessoais, rotinas, falas e emoções das fichas, do mapa e da jornada são `[H]`. As falas são ilustrativas. Não há registro de entrevista ou observação que sustente os perfis; a concorrência inspira alternativas de apresentação, sem demonstrar demanda, satisfação ou preferência desses públicos.

| Item da Entrega 1 | Status inicial | Evidência disponível agora | Como será tratado nesta entrega |
|---|---|---|---|
| Pesquisadores e pós-graduandos; conferir premissas | H | Público candidato na Entrega 1, seções 2 e 7; sem coleta específica sobre sua rotina. | Incorporar como P01, proto-persona a validar. |
| Consultores de P&D; avaliar alternativas técnicas | H | Público candidato na Entrega 1; sem pesquisa documentada sobre rotina corporativa. | Incorporar como P02; limitar à avaliação de variantes Llama/fluxos do projeto. |
| Engenheiros e entusiastas de IA; investigar divergências | H | Público candidato na Entrega 1; sem coleta específica. | Incorporar como P03, proto-persona a validar. |
| Estudantes de graduação; compreender uma resolução | H | Público candidato na Entrega 1; sem observação documentada de estudantes. | Incorporar como P04, proto-persona a validar. |
| H01 — preferência por timeline vertical | H | [Entrega 2, RC01](02_analise_concorrencia.md#5-recomendações-derivadas): acompanhamento por etapas inspira a proposta, sem comprovar preferência ou redução de esforço. | Manter aberta; investigar com representantes dos públicos. |
| H02 — suficiência de ✓/✗ para comunicar refinamento | H | Entrega 2, RC02: autorização humana em checkpoints difere de checagem automática; nenhuma comprova correção científica. | Manter aberta; investigar compreensão e limites dos indicadores. |

## 1. Personas

### Persona P01 — Dra. Mariana Siqueira

**Autor(a):** Pedro Henrique Correia de Oliveira — 22.222.009-7  
**Tipo:** Primária — proto-persona `[H]`  
**Base de evidências:** proto-persona a validar `[H]`; público pesquisador da Entrega 1; padrões de acompanhamento e leitura da Entrega 2 como inspiração. Sem evidência específica da rotina.  
**Hipóteses da Entrega 1 relacionadas:** H01, H02.

![Ficha P01: avatar fictício de Mariana, pesquisadora; objetivos, dores e propostas de interação](../assets/03_personas/persona_p01.png)

**Biografia `[H]`:** Mariana, 29 anos, doutoranda em Bioinformática e Neurociência Computacional, desenvolve análises matemáticas de processos biológicos. Alterna artigos, cálculos e anotações no laboratório compartilhado e em casa. Usa Python e cadernos computacionais, mas precisa discutir premissas e resultados com o orientador antes de incorporá-los à pesquisa. Quando colegas a interrompem para discutir um experimento, perde o ponto da conferência e precisa localizar novamente a etapa examinada.

| Campo | Descrição |
|---|---|
| Faixa etária / contexto relevante | 29 anos; doutoranda que alterna pesquisa, cálculos e discussão com o orientador. |
| Ocupação/papel | Pesquisadora em Bioinformática e Neurociência Computacional. |
| Conhecimento do domínio | Domínio avançado de bioestatística e modelagem de processos biológicos. |
| Experiência tecnológica | Usa Python, cadernos computacionais e LLMs, sem tratar respostas como fontes científicas. |
| Objetivos | Produzir análise científica defensável, decidindo quais argumentos aproveitar e quais revisar. |
| Necessidades | Relacionar conclusão, premissas e justificativas; reconhecer informação ausente e retomar a leitura após interrupções. |
| Dores/frustrações | Retrabalho ao encontrar uma premissa indevida, perda do ponto de leitura e pressão de submissão. |
| Motivadores | Rigor científico e credibilidade perante orientador e pares. |
| Restrições/acessibilidade | Leitura prolongada e iluminação variável: texto legível, foco de teclado visível e status compreensíveis além da cor. |
| Ambiente típico de uso | Laboratório compartilhado ou casa; notebook de 15 polegadas, às vezes com monitor externo; interrupções de colegas. |
| Comportamentos relevantes | Em sessões de pesquisa, explicita condições, confronta fontes, refaz cálculos críticos e discute dúvidas com o orientador. Rejeita ou deixa pendente a conclusão sem fundamento, mesmo com checagens aprovadas. Frequência e duração típicas não medidas `[?]`. |

**Decisões de design influenciadas por P01:**

- `[H]` organizar etapas e justificativas para apoiar a retomada (F04/H01); explicar o alcance de cada checagem e sua possível falha (F04/H02); permitir ler a síntese junto das etapas (F04). O registro do material conferido permanece nas anotações externas; não se exige exportação ou histórico novo.

### Persona P02 — Carlos Eduardo Prado

**Autor(a):** Vitor Monteiro Vianna — 22.223.085-6  
**Tipo:** Secundária — proto-persona `[H]`  
**Base de evidências:** proto-persona a validar `[H]`; público consultor da Entrega 1 e referências de supervisão da Entrega 2; sem pesquisa documentada sobre rotina corporativa.  
**Hipóteses da Entrega 1 relacionadas:** H02; H01 somente se o acompanhamento por etapas lhe for útil.

![Ficha P02: avatar fictício de Carlos, consultor; avaliação técnica e limites do recorte](../assets/03_personas/persona_p02.png)

**Biografia `[H]`:** Carlos, 38 anos, passou da engenharia de software à consultoria técnica em IA. Prepara demonstrações para colegas e clientes e precisa explicar por que uma configuração merece avaliação adicional. Trabalha em notebook de 14 polegadas e compartilha a tela em reuniões híbridas. Antes da apresentação, substitui informações de clientes por questões públicas ou fictícias; não espera que a interface resolva obrigações de sigilo ou conformidade. Busca uma síntese legível, mas precisa voltar aos detalhes quando alguém questiona a recomendação.

| Campo | Descrição |
|---|---|
| Faixa etária / contexto relevante | 38 anos; passou da engenharia de software à consultoria técnica em IA. |
| Ocupação/papel | Consultor que avalia variantes Llama e fluxos do projeto, sem abranger seleção corporativa de fornecedores. |
| Conhecimento do domínio | APIs, infraestrutura e avaliação técnica; distingue consumo computacional de retorno financeiro. |
| Experiência tecnológica | Experiência em software e ferramentas de IA; prepara demonstrações e apresentações técnicas. |
| Objetivos | Justificar se uma configuração merece continuar em avaliação, considerando resposta, limitações e consumo disponível. |
| Necessidades | Identificar a configuração realmente executada, interpretar unidades e limites das métricas e voltar aos detalhes quando questionado. |
| Dores/frustrações | Consumo sem contexto, conclusões difíceis de explicar e pressão para recomendar antes de verificar. |
| Motivadores | Uma recomendação técnica justificável perante colegas e clientes. |
| Restrições/acessibilidade | Tela pequena e projeção exigem rótulos legíveis e acesso por teclado; demonstrações devem evitar dados de clientes. |
| Ambiente típico de uso | Notebook de 14 polegadas em escritório e reuniões híbridas, com tela compartilhada e interrupções por perguntas. |
| Comportamentos relevantes | A cada avaliação, mantém a questão entre configurações efetivamente aplicadas, confere resposta e consumo e prepara justificativa. Usa questões públicas/fictícias. Tokens não equivalem a preço; indicadores não certificam governança ou conformidade. Frequência e duração típicas não medidas `[?]`. |

**Decisões de design influenciadas por P02:**

- `[H]` tornar modelo/fluxo efetivamente usados identificáveis (F02/F03); apresentar métricas com significado e limites junto à síntese (F04); possibilitar leitura inicial concisa e inspeção posterior das etapas (F04). Sem módulo financeiro, relatório executivo automático ou gestão de fornecedores.

### Persona P03 — Lucas Zanin

**Autor(a):** Pedro Henrique Satoru Lima Takahashi — 22.123.019-6  
**Tipo:** Primária — proto-persona `[H]`  
**Base de evidências:** proto-persona a validar `[H]`; público técnico da Entrega 1 e alternativas de acompanhamento da Entrega 2; familiaridade e comportamentos ainda não investigados.  
**Hipóteses da Entrega 1 relacionadas:** H01, H02.

![Ficha P03: avatar fictício de Lucas, engenheiro; comparação e investigação de divergências](../assets/03_personas/persona_p03.png)

**Biografia `[H]`:** Lucas, 25 anos, desenvolve serviços de backend em uma startup e experimenta ferramentas abertas de IA fora do expediente. Quando obtém respostas diferentes para uma mesma questão, quer distinguir mudança de configuração, informação carregada e inconsistência da explicação. Usa terminal e navegador com desenvoltura, mas precisa de uma visão organizada para comparar tentativas sem reconstruir tudo a partir de logs. Compartilha achados com colegas e evita concluir que um fluxo é superior a partir de um único exemplo.

| Campo | Descrição |
|---|---|
| Faixa etária / contexto relevante | 25 anos; desenvolve backend e experimenta ferramentas abertas de IA fora do expediente. |
| Ocupação/papel | Engenheiro de software e experimentador de IA. |
| Conhecimento do domínio | Engenharia de software, APIs e noções de limites de contexto. |
| Experiência tecnológica | Autonomia em terminal, navegador e ferramentas técnicas. |
| Objetivos | Compreender por que duas execuções divergem e decidir que hipótese investigar em seguida. |
| Necessidades | Distinguir configuração de execução e modo de visualização; identificar tentativas, falhas e informações disponíveis, sem presumir explicação causal garantida. |
| Dores/frustrações | Comparações sem condições equivalentes, detalhes dispersos e informação insuficiente para explicar divergências. |
| Motivadores | Experimentação reproduzível e discussão dos achados com colegas. |
| Restrições/acessibilidade | Alta densidade de informação exige hierarquia legível e navegação por teclado. |
| Ambiente típico de uso | Escritório doméstico, monitor externo e várias janelas abertas. |
| Comportamentos relevantes | A cada experimento, preserva pergunta e configurações, obtém respostas direta/orquestrada quando disponíveis e examina etapas e contexto exibido. Registra diferenças e repete a investigação; um exemplo não mede acurácia geral, e contexto parcial limita conclusões. Frequência e duração típicas não medidas `[?]`. |

**Decisões de design influenciadas por P03:**

- `[H]` distinguir seleção de fluxo de apresentação dos resultados (F03/F04); associar etapas, tentativas e metadados disponíveis (F04/H01); explicitar limites das checagens (H02). Não se pressupõe que arquivos internos, eventos de transporte ou dois modos de visualização sejam necessidades comprovadas ou recursos disponíveis.

### Persona P04 — Beatriz Fagundes

**Autor(a):** Hugo Emílio Nomura — 22.123.051-9  
**Tipo:** Primária — proto-persona `[H]`  
**Base de evidências:** proto-persona a validar `[H]`; público estudante da Entrega 1 e entrada conversacional da Entrega 2 como inspiração. Sem observação documentada de estudantes.  
**Hipóteses da Entrega 1 relacionadas:** H01, H02, a investigar também com pessoas menos familiarizadas com orquestração.

![Ficha P04: avatar fictício de Beatriz, estudante; compreensão e conferência de exercícios](../assets/03_personas/persona_p04.png)

**Biografia `[H]`:** Beatriz, 22 anos, cursa o 8º semestre de Engenharia da Computação na FEI e concilia aulas, estágio de desenvolvimento e projetos acadêmicos. Estuda à noite no notebook de 14 polegadas, alternando enunciado, material da disciplina e tentativa de resolução. Com cansaço, pode perder uma condição do problema ao trocar de janela. Procura explicar cada passagem com suas próprias palavras e leva dúvidas específicas ao professor ou aos colegas, em vez de apenas copiar uma alternativa.

| Campo | Descrição |
|---|---|
| Faixa etária / contexto relevante | 22 anos; concilia o 8º semestre de Engenharia da Computação, estágio e projetos acadêmicos. |
| Ocupação/papel | Estudante da FEI e estagiária em desenvolvimento. |
| Conhecimento do domínio | Base de lógica e matemática em consolidação. |
| Experiência tecnológica | Familiaridade com navegador, Git e IDEs, sem domínio de orquestração de LLMs. |
| Objetivos | Aprender a resolver um problema e reconhecer em qual passagem ainda não compreende a explicação. |
| Necessidades | Preservar condições do enunciado, relacionar etapas e conceitos e distinguir espera, falha e conclusão, sem configuração técnica desnecessária. |
| Dores/frustrações | Passagens omitidas, fórmulas sem justificativa, perda de condições ao alternar janelas e receio de aprender um conceito incorreto. |
| Motivadores | Autonomia no estudo e capacidade de reconstruir a resolução com suas próprias palavras. |
| Restrições/acessibilidade | Tela pequena e cansaço: ampliação de texto, navegação por teclado e rótulos claros. Fonte e grade específicas são decisões a avaliar, sem preferência demonstrada. |
| Ambiente típico de uso | Biblioteca ou quarto à noite; notebook de 14 polegadas, alternando enunciado, material e tentativa de resolução. |
| Comportamentos relevantes | Em sessões de estudo, tenta resolver, formula a dúvida, compara explicação e material e escreve uma resolução própria. Se não consegue reconstruí-la, registra a dúvida para professor/colegas. Uma alternativa correta não comprova aprendizagem. Frequência e duração típicas não medidas `[?]`. |

**Decisões de design influenciadas por P04:**

- `[H]` entrada simples para pergunta e condições (F01); linguagem acessível nas etapas e estados (F04); síntese relacionada à explicação para conferência (F04). A interface não substitui o professor nem comprova aprendizagem por uma resposta correta.



### Síntese das personas

Explique diferenças entre os perfis e qual persona é prioritária. Evite personas duplicadas que só mudam nome/foto.

| Persona | Tipo | Objetivo diretamente considerado | Ênfase de interação proposta |
|---|---|---|---|
| P01 — Mariana | Primária | Produzir análise científica defensável | Conferir premissas e justificativas; retomar leitura. |
| P02 — Carlos | Secundária | Justificar continuidade de avaliação técnica | Ler síntese e consumo, com limites explícitos. |
| P03 — Lucas | Primária | Investigar divergências entre execuções | Identificar condições, tentativas e dados disponíveis. |
| P04 — Beatriz | Primária | Compreender e reconstruir uma resolução | Relacionar enunciado, etapas e explicação acessível. |

São **três primárias e uma secundária**, atendendo à exigência específica do feedback do professor (correção prioritária 1; fonte registrada nas justificativas), sem tratá-la como regra universal. P01, P03 e P04 são centrais porque representam três objetivos diretamente estudados no recorte: conferência científica, comparação experimental e aprendizagem. Nenhum é atendido automaticamente pelo outro: texto técnico útil a Lucas pode dificultar o estudo de Beatriz; síntese suficiente para localizar um resultado não basta para Mariana conferir uma premissa.

Propõe-se uma apresentação comum de pergunta, estado e síntese, com etapas e metadados organizados para inspeção conforme a necessidade. Vocabulário compreensível e detalhes técnicos identificados devem acomodar essas diferenças sem exigir interfaces separadas. A utilidade dessa organização depende da investigação de H01/H02. Mariana permanece como foco do mapa e da jornada, sem ser a única prioridade do projeto.

Carlos é secundário porque sua avaliação pode aproveitar configuração, resposta e consumo do mesmo fluxo, mas suas necessidades corporativas mais amplas excedem o recorte. Sua tarefa técnica permanece rastreada; não se presume que as três primárias resolvam governança ou cálculo financeiro. A classificação é uma decisão de escopo baseada nos objetivos hipotéticos, não resultado de pesquisa.

## 2. Mapa de empatia — equipe

**Persona escolhida:** Mariana (P01)  
**Justificativa:** aprofundar a conferência de premissas científicas antes de aproveitar uma resposta, sem estabelecer superioridade sobre os demais públicos primários. Mapa hipotético `[H]`, organizado nas seis dimensões dos slides, pp. 11–13.

![Mapa de empatia hipotético de Mariana: vê, ouve, diz/faz, pensa/sente, dores e ganhos](../assets/03_personas/mapa_empatia.png)

Documente também em texto: o que vê; ouve; diz/faz; pensa/sente; dores; ganhos. Diferencie **evidência** de **hipótese**.

| Dimensão | Conteúdo hipotético `[H]` |
|---|---|
| O que vê | Artigos, cálculos e respostas de IA abertos lado a lado; conclusões que ainda precisam ser confrontadas com as condições da questão. |
| O que ouve | Orientador pede justificativa das premissas; colegas apresentam interpretações diferentes para o mesmo problema; prazos exigem priorizar o que conferir. |
| O que diz e faz | **Fala ilustrativa:** “Preciso conferir esta premissa antes de aproveitar a conclusão.” Ações propostas para futura observação: compara fontes, refaz um cálculo e anota a dúvida para o orientador. Não são comportamentos já observados. |
| O que pensa e sente | Supõe-se preocupação com erros sutis e cansaço após releituras; pode sentir alívio ao localizar uma divergência, sem que isso elimine o ceticismo. Esses estados internos não são deduzidos como fatos a partir de cliques. |
| Dores | Perder o ponto da leitura após interrupção; não saber qual condição sustenta uma conclusão; repetir conferências por falta de registro próprio. |
| Ganhos desejados | Reconhecer inconsistências, reduzir retrabalho e justificar por que aproveitou, rejeitou ou deixou pendente uma resposta. Não se afirma ganho de tempo medido ou segurança metodológica comprovada. |

**Implicações de design propostas, fora das falas da persona:** organização de etapas para retomada (F04/H01), justificativa e limites dos indicadores (F04/H02) e síntese legível para confronto com fontes (F04). Timeline e painel são alternativas da equipe; não desejos comprovados de Mariana.

## 3. Contexto de uso — consolidação

Todas as situações são hipóteses `[H]`. A tabela relaciona condição, comportamento e consequência possível para a interação, mantendo as sete dimensões do projeto. Não constitui levantamento de equipamentos ou ambientes reais.

| Dimensão | Descrição | Implicação de design |
|---|---|---|
| Usuários | P01 precisa defender premissas; P03 investiga divergências; P04 aprende conceitos. P02 prepara uma avaliação técnica. Experiência com software não equivale a experiência com o domínio da questão. | Linguagem compreensível, distinção entre resposta e checagem e detalhes técnicos organizados para inspeção. |
| Tarefas | Mariana alterna questão, referência e cálculo; Lucas precisa preservar condições entre execuções; Beatriz volta ao enunciado para reconstruir um passo; Carlos confere consumo antes de recomendar avaliação adicional. | Associar pergunta, configuração efetiva, etapas e síntese (F01–F04). Comparação depende de execuções efetivamente distintas; não exige painel comparativo novo. |
| Equipamentos | Notebooks de 14–15 polegadas e, em algumas sessões, monitor externo. Beatriz alterna materiais em uma tela pequena; Carlos pode projetar sua tela. Não há distribuição de resoluções medida `[?]`. | Leitura com ampliação, organização que permita localizar pergunta e resultado e controles utilizáveis por teclado. Evitar detalhes minúsculos e dependência de hover. |
| Ambiente físico | No laboratório, Mariana é interrompida por colegas ao discutir um experimento; à noite, Beatriz estuda cansada, sob iluminação variável. Biblioteca e laboratório compartilhados podem exigir silêncio. | Facilitar retomada da etapa e oferecer estados em texto. Evitar dependência de áudio; manter alternativas de acesso, contraste, foco de teclado e informação além da cor. Não pressupor interação estritamente visual. |
| Ambiente social/organizacional | Orientador revisa a análise de Mariana; Lucas discute diferenças com colegas; Beatriz leva dúvidas ao professor. Em reunião híbrida, Carlos é interrompido por perguntas e precisa evitar exposição de informações de clientes. | Identificar limites das conclusões e permitir leitura de síntese e fundamentos. Usar questões públicas/fictícias na demonstração; a interface não certifica privacidade nem substitui procedimentos institucionais. |
| Papéis/permissões/governança | O recorte considera uma pessoa operando a execução e outras discutindo o resultado externamente. Orientador e cliente não são automaticamente operadores nem aprovadores dentro do produto. | Manter o foco em submissão/conferência; não criar login, RBAC ou fluxo de aprovação organizacional sem tarefa que os justifique. |
| Volume de dados/histórico | Uma execução pode produzir várias etapas e tentativas; volume e duração habituais não foram medidos `[?]`. Comparar execuções ou fechar a página exige preservar externamente o que foi conferido. | Hierarquia de etapas para localizar informação na execução atual (H01). Não presumir histórico persistente, exportação ou acesso ao contexto integral. |

## 4. Jornada do usuário — equipe

**Persona:** Mariana (P01)  
**Objetivo da jornada:** decidir se uma explicação sobre um mecanismo biológico pode contribuir para sua análise, verificando premissas, cálculos e referências.  
**Início e fim da jornada:** começa com uma resposta anterior cuja premissa não consegue justificar; termina com o registro do que foi conferido e a discussão com o orientador dos trechos aproveitáveis e pendências, inclusive se nenhum trecho puder ser usado.

Experiência futura proposta `[H]`, com questão científica fictícia, sem atribuí-la ao benchmark GPQA. Falas e emoções são ilustrativas; não é relato observado do produto em uso.

**Narrativa da experiência proposta:**

Mariana prepara uma análise no laboratório quando percebe que uma resposta recebida em um chatbot adota uma premissa que não consta da questão. Fica frustrada e, antes de tentar outra ferramenta, relê o enunciado e separa as condições e referências que usará na conferência. Não sabe se o erro decorre do contexto, do modelo ou da formulação da pergunta. Decide experimentar o Open Thinking para examinar melhor as etapas apresentadas, sem pressupor que o fluxo produzirá uma resposta correta.

Ela insere a pergunta e revê as condições. Na experiência proposta, identifica modelo e fluxo efetivamente utilizados; se a configuração não puder ser confirmada, registra essa limitação e evita comparações entre variantes. Durante a espera, procura distinguir execução ativa, falha e conclusão. Ao encontrar uma etapa com critério reprovado e uma tentativa posterior aprovada, sente curiosidade, mas lê a justificativa: a mudança de status descreve uma checagem do sistema, não uma validação científica. Uma colega a interrompe para discutir um experimento; ao voltar, Mariana tenta retomar a etapa que estava conferindo.

Quando a síntese fica disponível, compara a conclusão com as condições iniciais e examina as justificativas das etapas decisivas. Refaz o cálculo crítico e consulta suas referências. Se a explicação for consistente e houver suporte nas fontes, registra os trechos aproveitáveis e as verificações realizadas em suas anotações externas. Se persistirem premissas indevidas, contradições ou falta de fundamento, rejeita esses trechos ou marca a questão como pendente. Se houver falha ou ausência de resposta, registra a tentativa inconclusiva e retoma a investigação por outros meios. Mesmo após um resultado plausível, pode continuar insegura sobre uma passagem.

Depois, discute com o orientador a análise, as fontes consultadas e as dúvidas remanescentes. A decisão de incorporar um argumento à pesquisa depende dessa conferência, não dos indicadores da interface. Localizar uma inconsistência mais cedo ou reduzir releituras seria um benefício possível a investigar; não há economia de horas medida nem aprovação acadêmica observada nesta jornada.

| Etapa | Situação/ação | Objetivo | Pensamento/emoção | Dor | Oportunidade de design | Evidência |
|---|---|---|---|---|---|---|
| 1 — antes | Relê a questão e separa premissas e fontes. | Investigar uma divergência na resposta anterior. | “De onde veio esta condição?” / frustração e cautela. | Repetir uma premissa errada ou atribuir a causa sem investigar. | Acolher pergunta e condições sem exigir comandos técnicos (F01). | `[H]` Problema e público da Entrega 1; sem observação. |
| 2 — durante: preparação | Revisa a entrada e procura identificar a configuração efetiva. | Assegurar condições conhecidas antes de interpretar a execução. | “Estou comparando as mesmas condições?” / expectativa cautelosa. | Confundir seleção visual e configuração aplicada. | Clareza de entrada, modelo e fluxo (F01/F02/F03); limite operacional declarado. | `[H]` Proposta; limitação de configuração registrada na Entrega 6. |
| 3 — durante: acompanhamento | Localiza etapas, lê checagens e retoma após interrupção. | Compreender o que foi verificado em cada tentativa. | “O que foi verificado aqui?” / curiosidade e ceticismo. | Tratar ✓ como prova ou perder o ponto da leitura. | Etapas localizáveis e indicadores explicados além da cor (F04). | `[H]` H01/H02 abertas; sem preferência comprovada. |
| 4 — durante: conferência | Confronta síntese, condições, cálculo crítico e fontes; aproveita parcialmente, rejeita ou deixa pendente. | Decidir quais argumentos consegue justificar. | “Consigo justificar esta passagem?” / alívio possível ou dúvida. | Aproveitar conclusão sem fundamento ou não receber resposta. | Síntese e etapas legíveis; distinção entre falha, término e resultado (F04). | `[H]` Critério proposto de P01; sem resultado observado. |
| 5 — depois | Registra externamente verificações e pendências; discute com o orientador. | Defender a análise e localizar dúvidas remanescentes. | “O que posso defender e o que falta conferir?” / confiança condicionada à revisão. | Perder o registro ou apresentar conteúdo não conferido. | Pergunta, resposta e limites compreensíveis para registro externo (F04). | `[H]` Benefício esperado, sem tempo ou resultado medido. |

> A jornada pode incluir etapas **antes, durante e depois** do uso do produto. Não transforme a jornada em lista de telas.

## Síntese

Quais necessidades e objetivos devem obrigatoriamente aparecer nos cenários e nas tarefas seguintes?

| Necessidade humana preservada | Vínculo com requisitos e artefatos |
|---|---|
| Conferir premissas antes de aproveitar uma análise | P01 → C01 → T01; R01/R04; F01/F02/F04; mapa e jornada desta entrega. |
| Interpretar consumo e justificar avaliação adicional | P02 → C02 → T02; R02/R04; F01/F02/F04. Custo monetário exige dados externos. |
| Comparar condições e investigar divergências | P03 → C03 → T03; R02/R03; F01–F04. Sem inferir acurácia geral de um caso. |
| Compreender e reconstruir uma resolução | P04 → C04 → T04; R01/R04; F01/F04. Aprendizagem depende de verificação posterior. |

Os cenários C01–C04 e tarefas T01–T04 são vínculos de continuidade nas [Entregas 4](04_cenarios_problema.md) e [5](05_analise_tarefas.md), não evidência de validação dos perfis. A [matriz](../RASTREABILIDADE.md) mantém **F01 = entrada de pergunta; F02 = seleção de modelo; F03 = seleção de fluxo; F04 = acompanhamento de etapas/métricas e conferência da síntese**, conforme a Entrega 1. H01/H02 permanecem abertas. A distinção entre personas P01–P04 e estados de protótipo com numeração semelhante depende do artefato citado.

## Checklist

- [x] Existe pelo menos uma persona por integrante.
- [x] As personas não são apenas diferenças demográficas superficiais.
- [x] Está claro o que é dado real e o que é hipótese/proto-persona.
- [x] A persona não “validou por ficção” uma hipótese da Entrega 1; afirmações continuam marcadas como hipótese quando não há evidência.
- [x] Objetivos e dores têm consequência para o design.
- [x] Contexto de uso está coerente com a Entrega 1.
- [x] Em TCC sem interface original, a persona possui relação explícita com a contribuição técnica.
- [x] Papéis administrativos, técnicos e decisórios só foram criados quando possuem objetivos/tarefas diferentes.
- [x] Jornada possui etapas, dores e oportunidades e não é apenas wireflow.
- [x] IDs das personas foram adicionados à rastreabilidade.
