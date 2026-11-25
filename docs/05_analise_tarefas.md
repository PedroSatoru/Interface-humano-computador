# Entrega 5 — Análise de tarefas: HTA, GOMS e CTT

**Data:** 25/11/2026  
**Status:** 🟦 revisada após feedback
**Responsabilidade:** cada integrante modela pelo menos 1 HTA, 1 GOMS e 1 CTT. As três técnicas podem abordar a mesma funcionalidade ou funcionalidades distintas, conforme a orientação da disciplina.

## Objetivo da atividade

Modelar tarefas importantes sob perspectivas complementares: decomposição hierárquica (HTA), estrutura de metas/métodos/operações (GOMS) e relações temporais entre tarefas (CTT). O diagrama deve ser acompanhado de interpretação textual.

## Para projetos cujo TCC não previa interface

Modele **tarefas humanas relacionadas ao uso da contribuição técnica**, e não a implementação interna do algoritmo. Exemplos de boas tarefas para análise:

- investigar uma consulta de baixo desempenho;
- configurar uma análise e selecionar parâmetros;
- submeter um dataset e verificar sua validade;
- acompanhar uma execução demorada;
- comparar dois resultados/modelos;
- interpretar uma recomendação e decidir se a aceita;
- localizar uma execução anterior usando busca/filtros;
- gerar e compartilhar um relatório;
- administrar papéis/permissões quando isso for parte do trabalho real;
- revisar um alerta e registrar uma decisão.

Um CRUD pode gerar tarefas relevantes, mas “cadastrar usuário” só merece modelagem se tiver significado no domínio (papéis, validações, riscos, permissões, dependências).

## Seleção das tarefas

`[H]` Os 12 modelos são propostas de interação baseadas nas [Entregas 1](01_conhecendo_o_problema.md), [2](02_analise_concorrencia.md), [3](03_personas_contexto_jornada.md) e [4](04_cenarios_problema.md), revisadas. O tema do TCC fundamenta o recorte de perguntas, configuração, acompanhamento e conferência das respostas. H01 (preferência por timeline) e H02 (compreensão dos indicadores) permanecem abertas; checagens automáticas não comprovam correção científica, viabilidade ou aprendizagem.

Cada tarefa distingue **preparar os materiais de origem** de **inserir a pergunta na interface**. A entrada ocorre uma única vez. Em T03, a pergunta e o modelo permanecem associados à comparação, e muda-se apenas o fluxo no segundo envio. As duas respostas devem continuar disponíveis e identificadas na mesma sessão para consulta, sem copiar resultados para outro aplicativo. Essa retenção durante a tarefa é uma decisão de design derivada de F03, sem pressupor histórico persistente.

As fontes de conferência têm uso definido: artigos/livros e caderno de cálculo em T01; regras do caso em T02; referência de resposta da questão selecionada em T03 (gabarito, com justificativa quando disponível); lista, slides e caderno de aula em T04. São materiais das atividades descritas em C01–C04, consultados pela pessoa; não se exige enviá-los ao sistema. Os registros mantidos são produtos dessas atividades: dedução ou dúvida no caderno de cálculo (T01), estimativa na planilha e conclusão no parecer técnico em elaboração (T02), resolução própria ou dúvida no caderno de estudo (T04). Não se exige arquivar ou transcrever todas as saídas para conseguir usar a interface.

`[?]` Estratégias de conferência, necessidade de registro posterior e compreensão dos dados ainda dependem de investigação com usuários. Os modelos não são relatos de uso ou comprovação de implementação; não houve teste com participantes nesta revisão.

| ID | Tarefa | Persona/cenário de origem | Frequência/criticidade | Autor responsável |
|---|---|---|---|---|
| T01 | Conferir uma resposta científica | P01 — Dra. Mariana Siqueira / C01; R01, R04; F01, F02, F04 | Frequente na pesquisa / alta | Pedro Henrique Correia de Oliveira — 22.222.009-7 |
| T02 | Avaliar consumo e critérios | P02 — Carlos Eduardo Prado / C02; R02, R04; F01, F02, F04 | A cada avaliação técnica / alta | Vitor Monteiro Vianna — 22.223.085-6 |
| T03 | Comparar fluxos e inspecionar contexto | P03 — Lucas Zanin / C03; R02, R03; F01–F04 | A cada experimento / alta | Pedro Henrique Satoru Lima Takahashi — 22.123.019-6 |
| T04 | Compreender um exercício | P04 — Beatriz Fagundes / C04; R01, R04; F01, F04 | A cada sessão de estudo / alta | Hugo Emílio Nomura — 22.123.051-9 |

`[H]` Frequências e criticidades são estimativas, sem medição. P01–P04 são proto-personas da Entrega 3; C01–C04, cenários da Entrega 4; F01–F04, requisitos da Entrega 1; R01–R04, relações na [rastreabilidade](../RASTREABILIDADE.md). A numeração dos nós é local a cada modelo.

**Como ler os modelos:**

- **HTA:** as ligações mostram a hierarquia; `>` indica sequência e `/` indica alternativa. As relações entre subtarefas aparecem abaixo do texto de cada objetivo decomposto. A linha inferior nas caixas das folhas identifica operações. Condições e repetições são detalhadas nos planos.
- **GOMS:** `GOAL` identifica uma meta, `METHOD` uma sequência alternativa e `SEL. RULE` a condição de seleção. Cada operador recebe um código hierárquico `OP.`, como `OP. 2.2.B.1`, e descreve uma ação ou comparação elementar no nível de interação adotado. Os códigos são locais a cada GOMS e preservam o prefixo da meta ou método ao qual pertencem. As metas seguem a ordem apresentada; métodos irmãos são alternativas. Cada método termina com percepção ou conferência do resultado em relação à sua meta; uma divergência exige correção ou reconhecimento da lacuna antes de prosseguir. A análise é qualitativa, sem estimativas KLM.
- **CTT:** `U` = tarefa do usuário fora do harness; `I` = interação com o harness; `S` = processamento do sistema; `A` = composição abstrata de tarefas. As relações temporais estão no nó abstrato e na legenda; as arestas mostram a decomposição. Os tipos são identificados por letras em lugar dos ícones tradicionais.

Os oito diagramas Mermaid ficam no próprio Markdown, que também é sua fonte editável.

**Limite comum:** se houver falha técnica ou interrupção, reconhecer que a tarefa não terminou, sem tratar saída parcial como resposta conferida. Os modelos detalham o percurso principal e as decisões sobre o resultado, sem decompor mecanismos internos de recuperação do serviço.

> Priorize tarefas necessárias para que o usuário alcance objetivos centrais. Não desperdice a modelagem em ações triviais isoladas, como “clicar em login”, se o objetivo relevante é maior. Da mesma forma, não modele o funcionamento interno do algoritmo como se fosse uma tarefa humana.

---

<a id="hta01"></a>

## HTA — T01 Conferir uma resposta científica

**Autor(a):** Pedro Henrique Correia de Oliveira — 22.222.009-7

### Descrição da tarefa

Mariana precisa conferir se a resposta a uma questão científica respeita suas premissas. A tarefa começa com o enunciado, os artigos/livros de referência e o caderno de cálculo disponíveis no laboratório; termina com a dedução conferida ou uma dúvida localizada nesse caderno, para decidir seu aproveitamento e discussão com o orientador. A origem é P01/C01 e a jornada da Entrega 3.

### Diagrama

```mermaid
flowchart LR
    h0["0. Conferir uma resposta<br/>científica<br/>1 &gt; 2 &gt; 3 &gt; 4"]
    h1["1. Preparar questão<br/>1.1 &gt; 1.2"]
    h1_1["1.1. Inserir enunciado e<br/>premissas<hr/>"]
    h1_2["1.2. Revisar texto inserido<hr/>"]
    h2["2. Executar e acompanhar<br/>2.1 &gt; 2.2 &gt; 2.3"]
    h2_1["2.1. Conferir modelo e fluxo<br/>Ralph<hr/>"]
    h2_2["2.2. Enviar questão<hr/>"]
    h2_3["2.3. Consultar progresso<hr/>"]
    h3["3. Conferir resposta<br/>3.1 &gt; 3.2"]
    h3_1["3.1. Ler etapas, critérios e<br/>síntese<hr/>"]
    h3_2["3.2. Confrontar com<br/>premissas e fontes<hr/>"]
    h4["4. Consolidar conferência<br/>no caderno<br/>4.1 / 4.2"]
    h4_1["4.1. Reconstruir dedução<br/>conferida no caderno<hr/>"]
    h4_2["4.2. Localizar dúvida no<br/>caderno de cálculo<hr/>"]
    h0 --- h1
    h1 --- h1_1
    h1 --- h1_2
    h0 --- h2
    h2 --- h2_1
    h2 --- h2_2
    h2 --- h2_3
    h0 --- h3
    h3 --- h3_1
    h3 --- h3_2
    h0 --- h4
    h4 --- h4_1
    h4 --- h4_2
```

*Figura 1 — HTA01. Fonte: elaboração da equipe, com base em P01/C01.*

### Decomposição e planos

| ID | Objetivo/operação | Plano/ordem | Problema ou decisão de design observada |
|---|---|---|---|
| 0 | Conferir uma resposta científica | **Plano:** 1 > 2 > 3 > 4. | **Input:** Enunciado, premissas, artigos/livros de referência e caderno de cálculo.<br/>**Feedback:** Dedução conferida e reconstruída no caderno, ou dúvida específica localizada e registrada para revisão.<br/>**Recomendação:** Receber uma resposta não encerra a conferência. |
| 1 | Preparar questão | **Plano:** 1.1 > 1.2; corrigir 1.1 se houver omissão. | **Recomendação:** Preservar as premissas originais. |
| 1.1 | Inserir enunciado e premissas | — | **Ação:** Digitar ou colar no campo de pergunta.<br/>**Recomendação:** Usar entrada em linguagem natural. |
| 1.2 | Revisar texto inserido | — | **Ação:** Comparar com o enunciado original.<br/>**Recomendação:** Manter símbolos, unidades e restrições. |
| 2 | Executar e acompanhar | **Plano:** 2.1 > 2.2 > 2.3. | **Recomendação:** Distinguir configuração, envio e processamento. |
| 2.1 | Conferir modelo e fluxo Ralph | — | **Ação:** Ajustar a seleção, se necessário.<br/>**Recomendação:** Identificar a configuração usada. |
| 2.2 | Enviar questão | — | **Ação:** Acionar envio e conferir recebimento.<br/>**Recomendação:** Apresentar confirmação de início. |
| 2.3 | Consultar progresso | — | **Ação:** Repetir a consulta nas atualizações até o estado final.<br/>**Recomendação:** Distinguir conclusão e falha. |
| 3 | Conferir resposta | **Plano:** 3.1 > 3.2; repetir por premissa relevante. | **Recomendação:** O indicador automático não substitui a conferência. |
| 3.1 | Ler etapas, critérios e síntese | — | **Ação:** Abrir os detalhes necessários.<br/>**Recomendação:** Disponibilizar justificativas dos critérios. |
| 3.2 | Confrontar com premissas e fontes | — | **Ação:** Conferir equações, unidades e restrições nos artigos/livros separados para a análise.<br/>**Recomendação:** Apoiar a identificação de contradições, sem tratar a justificativa gerada como fonte independente. |
| 4 | Consolidar conferência no caderno | **Plano:** 4.1 / 4.2: reconstruir a dedução se a conferência permitir; caso contrário, localizar a dúvida. | **Recomendação:** A decisão pertence à pesquisadora. |
| 4.1 | Reconstruir dedução conferida no caderno | — | **Ação:** Relacionar no caderno de cálculo as equações verificadas às premissas e às fontes, para discussão com o orientador.<br/>**Recomendação:** Produzir a dedução anotada de C01, sem copiar integralmente a resposta. |
| 4.2 | Localizar dúvida no caderno de cálculo | — | **Ação:** Anotar a equação, a restrição e o trecho do artigo que precisam de revisão.<br/>**Recomendação:** Não apresentar uma dúvida como validação. |

**Interpretação:** Preparar, executar e conferir são etapas diferentes. O aproveitamento depende da comparação com fontes, inclusive quando todos os critérios automáticos aparecem aprovados.

**Verificação do HTA:**

- O objetivo 0 representa uma meta do usuário?
- As subtarefas são necessárias e suficientes?
- Os **planos** indicam ordem, alternativa, repetição ou condição?
- A decomposição parou em nível útil para projeto de interação?

---

<a id="goms01"></a>

## GOMS — T01 Conferir uma resposta científica

**Autor(a):** Pedro Henrique Correia de Oliveira — 22.222.009-7

### Goal

`G0: Obter e conferir uma resposta científica para decidir seu aproveitamento.`

### Métodos, operadores e regras de seleção

```text
GOAL 0: conferir a resposta científica para decidir seu aproveitamento
  GOAL 1: preparar a pergunta
    GOAL 1.1: inserir a pergunta uma única vez
      METHOD 1.1.A: digitar a entrada
        (SEL. RULE: o texto de origem não está disponível em formato digital)
        OP. 1.1.A.1: apontar para o campo de pergunta.
        OP. 1.1.A.2: clicar no campo de pergunta.
        OP. 1.1.A.3: digitar o texto de origem.
        OP. 1.1.A.4: ler o conteúdo inserido.
        OP. 1.1.A.5: comparar o conteúdo inserido com o texto de origem.
      METHOD 1.1.B: colar a entrada preparada
        (SEL. RULE: o texto de origem está disponível em documento digital)
        OP. 1.1.B.1: ativar o documento de origem.
        OP. 1.1.B.2: selecionar o trecho do enunciado.
        OP. 1.1.B.3: acionar Ctrl+C.
        OP. 1.1.B.4: ativar a janela do harness.
        OP. 1.1.B.5: apontar para o campo de pergunta.
        OP. 1.1.B.6: clicar no campo de pergunta.
        OP. 1.1.B.7: acionar Ctrl+V.
        OP. 1.1.B.8: ler o conteúdo colado.
        OP. 1.1.B.9: comparar o conteúdo colado com o trecho selecionado na origem.
    GOAL 1.2: conferir um trecho do enunciado [por trecho]
      OP. 1.2.1: ler o trecho do enunciado de origem.
      OP. 1.2.2: ler o trecho do enunciado inserido.
      OP. 1.2.3: comparar o trecho inserido com o trecho de origem.
      METHOD 1.2.A: manter o trecho
        (SEL. RULE: o trecho inserido corresponde ao original)
        OP. 1.2.A.1: reconhecer a correspondência do trecho.
      METHOD 1.2.B: corrigir o trecho
        (SEL. RULE: há diferença entre o trecho inserido e o original)
        OP. 1.2.B.1: selecionar o trecho divergente no campo de pergunta.
        OP. 1.2.B.2: digitar o conteúdo correto nesse trecho.
        OP. 1.2.B.3: ler o trecho corrigido.
        OP. 1.2.B.4: comparar o trecho corrigido com o original.
  GOAL 2: iniciar a execução
    GOAL 2.1: confirmar o modelo pretendido
      OP. 2.1.1: ler o rótulo do modelo selecionado.
      OP. 2.1.2: comparar o modelo selecionado com o pretendido.
      METHOD 2.1.A: manter a seleção
        (SEL. RULE: o modelo selecionado é o pretendido)
        OP. 2.1.A.1: reconhecer a seleção correspondente.
      METHOD 2.1.B: alterar a seleção
        (SEL. RULE: o modelo selecionado difere do pretendido)
        OP. 2.1.B.1: apontar para a opção do modelo pretendido.
        OP. 2.1.B.2: clicar nessa opção.
        OP. 2.1.B.3: ler o novo rótulo selecionado.
        OP. 2.1.B.4: comparar o novo rótulo com o modelo pretendido.
    GOAL 2.2: confirmar o fluxo Ralph
      OP. 2.2.1: ler o rótulo do fluxo selecionado.
      OP. 2.2.2: comparar o fluxo selecionado com Ralph.
      METHOD 2.2.A: manter o fluxo
        (SEL. RULE: o fluxo selecionado é o pretendido)
        OP. 2.2.A.1: reconhecer o fluxo correspondente.
      METHOD 2.2.B: alterar o fluxo
        (SEL. RULE: o fluxo selecionado difere do pretendido)
        OP. 2.2.B.1: apontar para a opção Ralph.
        OP. 2.2.B.2: clicar nessa opção.
        OP. 2.2.B.3: ler o novo rótulo de fluxo.
        OP. 2.2.B.4: comparar o novo rótulo com Ralph.
    GOAL 2.3: enviar a entrada preparada
      OP. 2.3.1: apontar para Enviar.
      OP. 2.3.2: clicar em Enviar.
      OP. 2.3.3: perceber a confirmação de início.
  GOAL 3: reconhecer o término da execução
    OP. 3.1: ler o estado da execução.
    METHOD 3.A: acompanhar a execução em andamento
      (SEL. RULE: o estado indica processamento em andamento)
      OP. 3.A.1: ler o rótulo da etapa atual.
      OP. 3.A.2: aguardar a indicação de término.
      OP. 3.A.3: ler o estado final.
    METHOD 3.B: reconhecer a execução concluída
      (SEL. RULE: o estado já indica conclusão com resposta disponível)
      OP. 3.B.1: ler a indicação de conclusão.
  GOAL 4: conferir uma premissa científica [por premissa relevante]
    GOAL 4.1: consultar o argumento da etapa
      OP. 4.1.1: ler o rótulo da etapa.
      OP. 4.1.2: ler o indicador do critério.
      METHOD 4.1.A: ler o argumento visível
        (SEL. RULE: a explicação da etapa está visível)
        OP. 4.1.A.1: ler a justificativa da etapa.
        OP. 4.1.A.2: comparar o argumento localizado com a premissa a conferir.
      METHOD 4.1.B: revelar o argumento recolhido
        (SEL. RULE: a explicação da etapa está recolhida)
        OP. 4.1.B.1: apontar para o controle de detalhes da etapa.
        OP. 4.1.B.2: clicar nesse controle.
        OP. 4.1.B.3: ler a justificativa da etapa.
        OP. 4.1.B.4: comparar o argumento localizado com a premissa a conferir.
    GOAL 4.2: conferir a premissa empregada
      OP. 4.2.1: ler a premissa no enunciado.
      OP. 4.2.2: ler a premissa empregada no argumento.
      OP. 4.2.3: comparar a premissa empregada com a original.
    GOAL 4.3: conferir a equação com a fonte
      OP. 4.3.1: ler a equação do argumento.
      OP. 4.3.2: ler a equação correspondente no artigo ou livro.
      OP. 4.3.3: comparar as duas equações.
    GOAL 4.4: conferir a unidade da grandeza
      OP. 4.4.1: ler a unidade empregada no argumento.
      OP. 4.4.2: ler a unidade exigida pela referência.
      OP. 4.4.3: comparar as duas unidades.
    GOAL 4.5: conferir a conclusão da síntese
      OP. 4.5.1: ler a conclusão da síntese.
      OP. 4.5.2: comparar a conclusão com a premissa conferida.
  GOAL 5: consolidar a conferência do trecho
    OP. 5.1: reconhecer a presença ou ausência de dúvida remanescente.
    METHOD 5.A: reconstruir a dedução conferida
      (SEL. RULE: as premissas, equações e unidades do trecho foram justificadas sem dúvida remanescente)
      GOAL 5.A.1: elaborar uma equação no caderno de cálculo [por equação conferida]
        OP. 5.A.1.1: escrever a equação conferida no caderno.
        OP. 5.A.1.2: escrever a premissa correspondente.
        OP. 5.A.1.3: anotar a página da fonte utilizada.
        OP. 5.A.1.4: ler a equação, a premissa e a página anotadas.
        OP. 5.A.1.5: comparar o registro com a dedução e a fonte conferidas.
    METHOD 5.B: localizar a dúvida para revisão
      (SEL. RULE: ao menos uma premissa, equação ou unidade do trecho permanece sem justificativa)
      OP. 5.B.1: identificar a equação ou passagem em dúvida.
      OP. 5.B.2: anotar essa passagem no caderno de cálculo.
      OP. 5.B.3: anotar a restrição que precisa de revisão.
      OP. 5.B.4: anotar a página da fonte a discutir com o orientador.
      OP. 5.B.5: ler o registro da dúvida no caderno.
      OP. 5.B.6: comparar o registro com a passagem e a restrição que precisam de revisão.
```

**Interpretação:** As metas 1–5 seguem a ordem da tarefa. Em 1.1 seleciona-se apenas um método de entrada; 1.2 confere um trecho por vez. As metas de 4 são instanciadas para cada premissa relevante; equação e unidade são comparações distintas. A seleção em 5 leva à dedução anotada ou à dúvida localizada no caderno de cálculo de C01. A aprovação automática do critério não é a regra para aproveitar a resposta.

> Não chame qualquer passo de “método”. Em GOMS, métodos são sequências alternativas capazes de atingir uma meta; regras de seleção explicam quando escolher entre eles.

---

<a id="ctt01"></a>

## CTT — T01 Conferir uma resposta científica

**Autor(a):** Pedro Henrique Correia de Oliveira — 22.222.009-7

### Descrição

O modelo distingue reunir enunciado e artigos/livros, inserir a pergunta uma vez, acompanhar a execução e julgar a resposta com essas fontes. A elaboração no caderno de cálculo é trabalho da pesquisadora, fora da interação com o harness.

### Diagrama

```mermaid
flowchart LR
    c0["0 [A] Conferir resposta<br/>científica<br/>1 &gt;&gt; 2 []&gt;&gt; 3 []&gt;&gt; 4 []&gt;&gt; 5"]
    c1["1 [U] Reunir enunciado,<br/>artigos e livros"]
    c2["2 [I] Preparar entrada,<br/>conferir configuração e<br/>enviar"]
    c3["3 [A] Executar e acompanhar<br/>3.1 |[]| 3.2"]
    c3_1["3.1 [S] Processar e publicar<br/>estados e resposta"]
    c3_2["3.2 [I] Consultar progresso<br/>até o término"]
    c4["4 [I] Consultar etapas,<br/>critérios e síntese"]
    c5["5 [A] Concluir conferência<br/>5.1 &gt;&gt; 5.2"]
    c5_1["5.1 [U] Conferir premissas<br/>nos artigos/livros e decidir"]
    c5_2["5.2 [A] Elaborar no caderno<br/>5.2.1 [] 5.2.2"]
    c5_2_1["5.2.1 [U] Reconstruir dedução<br/>conferida no caderno"]
    c5_2_2["5.2.2 [U] Localizar dúvida no<br/>caderno de cálculo"]
    c0 --- c1
    c0 --- c2
    c0 --- c3
    c3 --- c3_1
    c3 --- c3_2
    c0 --- c4
    c0 --- c5
    c5 --- c5_1
    c5 --- c5_2
    c5_2 --- c5_2_1
    c5_2 --- c5_2_2
```

*Figura 2 — CTT01. Fonte: elaboração da equipe, com base em P01/C01.*

### Legenda e relações temporais usadas

| Operador/relação | Significado no diagrama | Exemplo no modelo |
|---|---|---|
| `>>` | Sequência: a segunda tarefa começa após a primeira. | Reunir referências antes de preparar a entrada. |
| `[]>>` | Sequência com passagem de informação. | A execução fornece a resposta para consulta e julgamento. |
| `\|[]\|` | Concorrência com comunicação. | Publicação de estados e consulta do progresso. |
| `[]` | Escolha de uma alternativa naquela ocorrência. | Reconstruir a dedução conferida ou localizar a dúvida no caderno. |

**Interpretação:** 3.2 admite consultas repetidas até o estado final. O julgamento em 5.1 orienta a escolha de 5.2. As duas folhas de 5.2 são tarefas U: produzem uma dedução ou uma dúvida no caderno, usando o julgamento anterior, sem exigir um arquivo de exportação. A escolha vale por trecho conferido; a análise pode ser repetida para outro trecho. Se a execução falhar, não seguir para aproveitamento.

Identifique, quando aplicável, tarefas de usuário, sistema, interação e tarefas abstratas. Verifique se concorrência, escolha, habilitação, desabilitação e repetição estão representadas corretamente segundo a notação adotada em aula.

---

<a id="hta02"></a>

## HTA — T02 Avaliar consumo e critérios

**Autor(a):** Vitor Monteiro Vianna — 22.223.085-6

### Descrição da tarefa

Carlos precisa selecionar o modelo de uma execução e avaliar seu consumo e o atendimento às regras do caso. Começa com o caso fictício e suas regras disponíveis e termina com uma conclusão sobre continuar ou suspender a avaliação, justificada no parecer técnico que Carlos já está redigindo. A planilha de estimativa de C02 recebe somente o cálculo de custo e suas lacunas. O contexto é a preparação de uma análise corporativa em notebook, conforme P02/C02.

### Diagrama

```mermaid
flowchart LR
    h0["0. Avaliar consumo e<br/>critérios<br/>1 &gt; 2 &gt; 3 &gt; 4"]
    h1["1. Preparar execução<br/>1.1 &gt; 1.2"]
    h1_1["1.1. Reunir pergunta e<br/>critérios<hr/>"]
    h1_2["1.2. Selecionar e conferir<br/>modelo<hr/>"]
    h2["2. Executar e acompanhar<br/>2.1 &gt; 2.2"]
    h2_1["2.1. Inserir texto e enviar<br/>no Ralph<hr/>"]
    h2_2["2.2. Consultar progresso e<br/>consumo<hr/>"]
    h3["3. Conferir resultados<br/>3.1 &gt; 3.2 &gt; 3.3"]
    h3_1["3.1. Conferir tokens<br/>disponíveis e total<hr/>"]
    h3_2["3.2. Comparar critérios e<br/>justificativas<hr/>"]
    h3_3["3.3. Avaliar custo<br/>disponível<hr/>"]
    h4["4. Justificar continuidade<br/>no parecer técnico<hr/>"]
    h0 --- h1
    h1 --- h1_1
    h1 --- h1_2
    h0 --- h2
    h2 --- h2_1
    h2 --- h2_2
    h0 --- h3
    h3 --- h3_1
    h3 --- h3_2
    h3 --- h3_3
    h0 --- h4
```

*Figura 3 — HTA02. Fonte: elaboração da equipe, com base em P02/C02.*

### Decomposição e planos

| ID | Objetivo/operação | Plano/ordem | Problema ou decisão de design observada |
|---|---|---|---|
| 0 | Avaliar consumo e critérios | **Plano:** 1 > 2 > 3 > 4. | **Input:** Caso fictício, regras, configuração da execução, métricas disponíveis e tarifas conhecidas, quando houver.<br/>**Feedback:** Conclusão fundamentada no parecer sobre continuar, suspender ou manter a avaliação inconclusiva; custo e regras indeterminados explicitados.<br/>**Recomendação:** Escolher o modelo é apenas parte da tarefa. |
| 1 | Preparar execução | **Plano:** 1.1 > 1.2. | **Recomendação:** Relacionar a escolha ao caso avaliado. |
| 1.1 | Reunir pergunta e critérios | — | **Ação:** Identificar no dossiê fictício o enunciado e as regras; ainda não inserir texto na interface.<br/>**Recomendação:** Separar preparação do material e entrada da pergunta. |
| 1.2 | Selecionar e conferir modelo | — | **Ação:** Manter a seleção se for a desejada; senão, alterar e conferir.<br/>**Recomendação:** Exibir claramente o modelo escolhido. |
| 2 | Executar e acompanhar | **Plano:** 2.1 > 2.2. | **Recomendação:** Dar feedback de recebimento e execução. |
| 2.1 | Inserir texto e enviar no Ralph | — | **Ação:** Revisar pergunta, critérios e fluxo antes de enviar.<br/>**Recomendação:** A tarefa usa texto, sem depender de upload. |
| 2.2 | Consultar progresso e consumo | — | **Ação:** Repetir nas atualizações até o estado final.<br/>**Recomendação:** Distinguir consumo parcial e final. |
| 3 | Conferir resultados | **Plano:** 3.1 > 3.2 > 3.3. | **Recomendação:** Consumo e atendimento às regras são verificações diferentes. |
| 3.1 | Conferir tokens disponíveis e total | — | **Ação:** Identificar unidades e se as contagens são parcelas ou acumulados; não somar acumulados entre si.<br/>**Recomendação:** Informar o significado de cada métrica e reconhecer dados insuficientes. |
| 3.2 | Comparar critérios e justificativas | — | **Ação:** Confrontar cada justificativa com a regra do caso.<br/>**Recomendação:** Aprovação automática não equivale a parecer humano. |
| 3.3 | Avaliar custo disponível | — | **Ação:** Usar contagens e tarifas conhecidas na planilha de estimativa de C02; se faltarem, indicar nela custo indeterminado e os dados ausentes.<br/>**Recomendação:** Tokens não são um valor monetário; a tarefa não pressupõe cálculo financeiro automático. |
| 4 | Justificar continuidade no parecer técnico | — | **Ação:** Sintetizar no parecer em elaboração se a configuração merece mais testes, relacionando a regra conferida e a estimativa ou lacuna da planilha.<br/>**Recomendação:** Uma conclusão desfavorável ou inconclusiva também é válida; não arquivar toda a saída. |

**Interpretação:** Preparar o dossiê em 1.1 não significa inseri-lo na interface: a entrada textual ocorre somente em 2.1. As regras são usadas novamente em 3.2 para julgar a resposta. A interface apoia a consulta de consumo e justificativas; a estimativa na planilha e a conclusão no parecer são produtos profissionais já presentes em C02, com destino definido. Dados ausentes sustentam uma conclusão inconclusiva, sem afirmar viabilidade.

**Verificação do HTA:**

- O objetivo 0 representa uma meta do usuário?
- As subtarefas são necessárias e suficientes?
- Os **planos** indicam ordem, alternativa, repetição ou condição?
- A decomposição parou em nível útil para projeto de interação?

---

<a id="goms02"></a>

## GOMS — T02 Avaliar consumo e critérios

**Autor(a):** Vitor Monteiro Vianna — 22.223.085-6

### Goal

`G0: Avaliar uma execução com modelo, consumo e atendimento aos critérios identificados.`

### Métodos, operadores e regras de seleção

```text
GOAL 0: avaliar consumo e critérios para justificar a continuidade da avaliação
  GOAL 1: preparar o caso fictício
    GOAL 1.1: inserir uma única vez o texto do caso com suas regras
      METHOD 1.1.A: digitar a entrada
        (SEL. RULE: o texto de origem não está disponível em formato digital)
        OP. 1.1.A.1: apontar para o campo de pergunta.
        OP. 1.1.A.2: clicar no campo de pergunta.
        OP. 1.1.A.3: digitar o texto de origem.
        OP. 1.1.A.4: ler o conteúdo inserido.
        OP. 1.1.A.5: comparar o conteúdo inserido com o texto de origem.
      METHOD 1.1.B: colar a entrada preparada
        (SEL. RULE: o texto de origem está disponível em documento digital)
        OP. 1.1.B.1: ativar o documento de origem.
        OP. 1.1.B.2: selecionar o trecho do enunciado.
        OP. 1.1.B.3: acionar Ctrl+C.
        OP. 1.1.B.4: ativar a janela do harness.
        OP. 1.1.B.5: apontar para o campo de pergunta.
        OP. 1.1.B.6: clicar no campo de pergunta.
        OP. 1.1.B.7: acionar Ctrl+V.
        OP. 1.1.B.8: ler o conteúdo colado.
        OP. 1.1.B.9: comparar o conteúdo colado com o trecho selecionado na origem.
    GOAL 1.2: conferir um trecho do caso com suas regras [por trecho]
      OP. 1.2.1: ler o trecho do caso com suas regras de origem.
      OP. 1.2.2: ler o trecho do caso com suas regras inserido.
      OP. 1.2.3: comparar o trecho inserido com o trecho de origem.
      METHOD 1.2.A: manter o trecho
        (SEL. RULE: o trecho inserido corresponde ao original)
        OP. 1.2.A.1: reconhecer a correspondência do trecho.
      METHOD 1.2.B: corrigir o trecho
        (SEL. RULE: há diferença entre o trecho inserido e o original)
        OP. 1.2.B.1: selecionar o trecho divergente no campo de pergunta.
        OP. 1.2.B.2: digitar o conteúdo correto nesse trecho.
        OP. 1.2.B.3: ler o trecho corrigido.
        OP. 1.2.B.4: comparar o trecho corrigido com o original.
    GOAL 1.3: confirmar o modelo pretendido
      OP. 1.3.1: ler o rótulo do modelo selecionado.
      OP. 1.3.2: comparar o modelo selecionado com o pretendido.
      METHOD 1.3.A: manter a seleção
        (SEL. RULE: o modelo selecionado é o pretendido)
        OP. 1.3.A.1: reconhecer a seleção correspondente.
      METHOD 1.3.B: alterar a seleção
        (SEL. RULE: o modelo selecionado difere do pretendido)
        OP. 1.3.B.1: apontar para a opção do modelo pretendido.
        OP. 1.3.B.2: clicar nessa opção.
        OP. 1.3.B.3: ler o novo rótulo selecionado.
        OP. 1.3.B.4: comparar o novo rótulo com o modelo pretendido.
  GOAL 2: iniciar a execução
    GOAL 2.1: confirmar o fluxo Ralph
      OP. 2.1.1: ler o rótulo do fluxo selecionado.
      OP. 2.1.2: comparar o fluxo selecionado com Ralph.
      METHOD 2.1.A: manter o fluxo
        (SEL. RULE: o fluxo selecionado é o pretendido)
        OP. 2.1.A.1: reconhecer o fluxo correspondente.
      METHOD 2.1.B: alterar o fluxo
        (SEL. RULE: o fluxo selecionado difere do pretendido)
        OP. 2.1.B.1: apontar para a opção Ralph.
        OP. 2.1.B.2: clicar nessa opção.
        OP. 2.1.B.3: ler o novo rótulo de fluxo.
        OP. 2.1.B.4: comparar o novo rótulo com Ralph.
    GOAL 2.2: enviar a entrada preparada
      OP. 2.2.1: apontar para Enviar.
      OP. 2.2.2: clicar em Enviar.
      OP. 2.2.3: perceber a confirmação de início.
  GOAL 3: reconhecer o término da execução
    OP. 3.1: ler o estado da execução.
    METHOD 3.A: acompanhar a execução em andamento
      (SEL. RULE: o estado indica processamento em andamento)
      OP. 3.A.1: ler o rótulo da etapa atual.
      OP. 3.A.2: aguardar a indicação de término.
      OP. 3.A.3: ler o estado final.
    METHOD 3.B: reconhecer a execução concluída
      (SEL. RULE: o estado já indica conclusão com resposta disponível)
      OP. 3.B.1: ler a indicação de conclusão.
  GOAL 4: conferir consumo e regras
    GOAL 4.1: interpretar o consumo informado
      OP. 4.1.1: ler a unidade da contagem.
      OP. 4.1.2: ler o rótulo que identifica parcela ou acumulado.
      GOAL 4.1.3: estabelecer o consumo total disponível
        METHOD 4.1.3.A: consultar o total identificado
          (SEL. RULE: há um total identificado para a execução)
          OP. 4.1.3.A.1: ler o total da execução.
          OP. 4.1.3.A.2: ler a identificação da execução associada ao total.
          OP. 4.1.3.A.3: comparar essa identificação com a execução avaliada.
        METHOD 4.1.3.B: somar parcelas independentes
          (SEL. RULE: não há total identificado, mas há parcelas completas sem sobreposição)
          OP. 4.1.3.B.1: ativar a planilha de estimativa de C02.
          GOAL 4.1.3.B.2: lançar uma parcela [por parcela independente]
            OP. 4.1.3.B.2.1: apontar para a célula destinada à parcela.
            OP. 4.1.3.B.2.2: clicar nessa célula.
            OP. 4.1.3.B.2.3: digitar a contagem da parcela.
            OP. 4.1.3.B.2.4: comparar o valor da célula com a parcela de origem.
          OP. 4.1.3.B.3: apontar para a célula do total.
          OP. 4.1.3.B.4: clicar nessa célula.
          OP. 4.1.3.B.5: digitar a fórmula de soma das parcelas.
          OP. 4.1.3.B.6: ler o total calculado.
          OP. 4.1.3.B.7: conferir que a fórmula inclui todas as parcelas independentes uma única vez.
        METHOD 4.1.3.C: identificar o total indeterminado
          (SEL. RULE: não há total identificado nem parcelas completas sem sobreposição)
          OP. 4.1.3.C.1: identificar a contagem ausente ou ambígua.
          OP. 4.1.3.C.2: anotar essa lacuna na planilha de estimativa.
          OP. 4.1.3.C.3: ler a lacuna registrada.
          OP. 4.1.3.C.4: comparar o registro com a contagem ausente ou ambígua.
    GOAL 4.2: conferir uma regra do caso [por regra]
      OP. 4.2.1: ler a regra no dossiê fictício.
      OP. 4.2.2: ler o critério correspondente na execução.
      OP. 4.2.3: ler a justificativa apresentada.
      OP. 4.2.4: comparar a recomendação com a regra do dossiê.
      OP. 4.2.5: classificar o atendimento dessa regra como atendido, contrariado ou indeterminado.
    GOAL 4.3: estabelecer a estimativa monetária possível
      METHOD 4.3.A: estimar o custo com dados suficientes
        (SEL. RULE: há contagens de entrada/saída por chamada e respectivas tarifas com unidade de cobrança
            conhecida)
        OP. 4.3.A.1: ativar a planilha de estimativa de C02.
        GOAL 4.3.A.2: estimar o custo de uma chamada [por chamada da execução]
          OP. 4.3.A.2.1: ler a contagem de tokens de entrada.
          OP. 4.3.A.2.2: ler a contagem de tokens de saída.
          OP. 4.3.A.2.3: ler a tarifa de entrada por unidade de cobrança.
          OP. 4.3.A.2.4: ler a tarifa de saída por unidade de cobrança.
          OP. 4.3.A.2.5: selecionar a célula de contagem de entrada.
          OP. 4.3.A.2.6: digitar a contagem de entrada.
          OP. 4.3.A.2.7: selecionar a célula de contagem de saída.
          OP. 4.3.A.2.8: digitar a contagem de saída.
          OP. 4.3.A.2.9: selecionar a célula de tarifa de entrada.
          OP. 4.3.A.2.10: digitar a tarifa de entrada.
          OP. 4.3.A.2.11: selecionar a célula de tarifa de saída.
          OP. 4.3.A.2.12: digitar a tarifa de saída.
          OP. 4.3.A.2.13: selecionar a célula de custo da chamada.
          OP. 4.3.A.2.14: digitar a fórmula do custo da chamada, normalizada pela unidade das tarifas.
          OP. 4.3.A.2.15: ler o custo da chamada calculado.
          OP. 4.3.A.2.16: conferir a fórmula com as contagens, tarifas e unidades dessa chamada.
        OP. 4.3.A.3: selecionar a célula do custo total.
        OP. 4.3.A.4: digitar a fórmula de soma dos custos das chamadas.
        OP. 4.3.A.5: ler a estimativa total.
        OP. 4.3.A.6: conferir que a soma contempla os custos de todas as chamadas avaliadas.
      METHOD 4.3.B: delimitar o custo indeterminado
        (SEL. RULE: falta alguma contagem, tarifa ou unidade necessária à estimativa)
        OP. 4.3.B.1: identificar o insumo ausente.
        OP. 4.3.B.2: ativar a planilha de estimativa de C02.
        OP. 4.3.B.3: anotar o insumo ausente na planilha.
        OP. 4.3.B.4: anotar a classificação de custo indeterminado.
        OP. 4.3.B.5: ler a classificação e o insumo ausente registrados.
        OP. 4.3.B.6: comparar esse registro com a lacuna que impede a estimativa.
  GOAL 5: justificar a continuidade no parecer técnico
    OP. 5.1: ativar o documento do parecer em elaboração.
    OP. 5.2: escrever o modelo avaliado no parecer.
    OP. 5.3: escrever o fluxo avaliado no parecer.
    OP. 5.4: escrever a regra determinante da avaliação.
    OP. 5.5: escrever a estimativa ou lacuna de custo.
    METHOD 5.A: recomendar avaliação adicional
      (SEL. RULE: nenhuma regra foi contrariada e há informação suficiente para justificar mais testes)
      OP. 5.A.1: escrever a recomendação de novos testes.
      OP. 5.A.2: escrever o fundamento da recomendação.
      OP. 5.A.3: ler a recomendação e o fundamento registrados no parecer.
      OP. 5.A.4: comparar o fundamento com as regras e os dados de consumo conferidos.
    METHOD 5.B: suspender a recomendação
      (SEL. RULE: ao menos uma regra declarada foi contrariada)
      OP. 5.B.1: escrever a recomendação de suspensão.
      OP. 5.B.2: escrever a condição contrariada.
      OP. 5.B.3: ler a recomendação de suspensão e a condição registradas.
      OP. 5.B.4: comparar a condição registrada com a regra contrariada na avaliação.
    METHOD 5.C: manter o parecer inconclusivo
      (SEL. RULE: nenhuma regra foi identificada como contrariada, mas faltam informações para uma recomendação)
      OP. 5.C.1: escrever a conclusão inconclusiva.
      OP. 5.C.2: escrever a informação que falta obter.
      OP. 5.C.3: ler a conclusão inconclusiva e a informação ausente registradas.
      OP. 5.C.4: comparar o registro com a lacuna que impede a recomendação.
```

**Interpretação:** O texto do caso entra uma vez em 1.1. Em 4.1.3, consultar um total, somar parcelas independentes e identificar a lacuna são alternativas para estabelecer o consumo disponível; acumulados não são somados entre si. O custo em 4.3 exige dados por chamada e tarifas com unidade conhecida, sem valores presumidos. A seleção em 5 distingue continuar, suspender e manter o parecer inconclusivo; a regra contrariada tem prioridade sobre as demais lacunas. Planilha e parecer são os produtos de C02.

> Não chame qualquer passo de “método”. Em GOMS, métodos são sequências alternativas capazes de atingir uma meta; regras de seleção explicam quando escolher entre eles.

---

<a id="ctt02"></a>

## CTT — T02 Avaliar consumo e critérios

**Autor(a):** Vitor Monteiro Vianna — 22.223.085-6

### Descrição

O sistema processa o caso enquanto Carlos acompanha os estados e métricas. A consulta de consumo e a consulta de critérios precedem o julgamento humano. A planilha de estimativa e o parecer técnico de C02 têm finalidades distintas: calcular o que os dados permitem e justificar a continuidade da avaliação.

### Diagrama

```mermaid
flowchart LR
    c0["0 [A] Avaliar execução<br/>1 &gt;&gt; 2 []&gt;&gt; 3 []&gt;&gt; 4 []&gt;&gt; 5"]
    c1["1 [U] Reunir caso e regras"]
    c2["2 [I] Selecionar modelo,<br/>preparar entrada e enviar"]
    c3["3 [A] Executar e acompanhar<br/>3.1 |[]| 3.2"]
    c3_1["3.1 [S] Processar e publicar<br/>métricas e resposta"]
    c3_2["3.2 [I] Consultar progresso<br/>e consumo parcial"]
    c4["4 [A] Consultar dados finais<br/>4.1 |=| 4.2"]
    c4_1["4.1 [I] Consultar consumo<br/>por etapa e total"]
    c4_2["4.2 [I] Consultar critérios<br/>e justificativas"]
    c5["5 [A] Justificar avaliação<br/>5.1 []&gt;&gt; 5.2"]
    c5_1["5.1 [A] Avaliar regras e custo<br/>5.1.1 |=| 5.1.2"]
    c5_1_1["5.1.1 [U] Conferir atendimento<br/>às regras do caso"]
    c5_1_2["5.1.2 [A] Avaliar custo na planilha<br/>5.1.2.1 [] 5.1.2.2"]
    c5_1_2_1["5.1.2.1 [U] Estimar custo com<br/>contagens e tarifas suficientes"]
    c5_1_2_2["5.1.2.2 [U] Registrar custo<br/>indeterminado e insumo ausente"]
    c5_2["5.2 [U] Justificar continuidade<br/>no parecer técnico"]
    c0 --- c1
    c0 --- c2
    c0 --- c3
    c3 --- c3_1
    c3 --- c3_2
    c0 --- c4
    c4 --- c4_1
    c4 --- c4_2
    c0 --- c5
    c5 --- c5_1
    c5_1 --- c5_1_1
    c5_1 --- c5_1_2
    c5_1_2 --- c5_1_2_1
    c5_1_2 --- c5_1_2_2
    c5 --- c5_2
```

*Figura 4 — CTT02. Fonte: elaboração da equipe, com base em P02/C02.*

### Legenda e relações temporais usadas

| Operador/relação | Significado no diagrama | Exemplo no modelo |
|---|---|---|
| `>>` | Sequência entre tarefas. | Reunir o caso antes de configurar e enviar. |
| `[]>>` | Sequência com passagem de informação. | A execução fornece métricas; as consultas fornecem dados à avaliação. |
| `\|[]\|` | Concorrência com comunicação. | Publicar consumo enquanto Carlos o consulta. |
| `\|=\|` | Ambas são necessárias, em qualquer ordem, sem sobreposição. | Consultar consumo e critérios em 4; conferir regras e avaliar custo em 5.1. |
| `[]` | Escolha de uma alternativa naquela ocorrência. | Estimar o custo com dados suficientes ou registrar a lacuna que impede o cálculo em 5.1.2. |

**Interpretação:** O acompanhamento se repete até o estado final. As duas consultas de 4 podem ocorrer em qualquer ordem, mas ambas terminam antes de 5. Em 5.1, conferir regras e avaliar custo são tarefas distintas, ambas necessárias, em qualquer ordem sem sobreposição; seus resultados passam à justificativa no parecer em 5.2. As ordens fixas de consulta e avaliação do HTA/GOMS são percursos possíveis. Em 5.1.2, dados suficientes habilitam a estimativa; a falta de contagens, tarifas ou unidades habilita o registro do custo indeterminado e do insumo ausente. A estimativa ou lacuna fica na planilha e a decisão, no parecer de C02.

Identifique, quando aplicável, tarefas de usuário, sistema, interação e tarefas abstratas. Verifique se concorrência, escolha, habilitação, desabilitação e repetição estão representadas corretamente segundo a notação adotada em aula.

---

<a id="hta03"></a>

## HTA — T03 Comparar fluxos e inspecionar contexto

**Autor(a):** Pedro Henrique Satoru Lima Takahashi — 22.123.019-6

### Descrição da tarefa

Lucas quer comparar a inferência direta com o Ralph Loop para a mesma questão e examinar as informações de contexto de uma etapa. Começa com uma questão selecionada do experimento de C03 e sua referência de resposta (gabarito, acompanhado de justificativa quando disponível). Prepara uma única entrada e escolhe um modelo comum; os dois fluxos reutilizam essa entrada. Termina com uma comparação fundamentada e uma decisão sobre o que investigar em seguida, inclusive quando a causa permanece desconhecida. Ambas as respostas são consultadas na própria sessão, sem salvamento externo obrigatório. A referência é uma entrada prevista no cenário; não se afirma que um gabarito específico tenha sido coletado nesta atividade. Sem justificativa, a coincidência com o gabarito não valida os passos intermediários.

### Diagrama

```mermaid
flowchart LR
    h0["0. Comparar fluxos e<br/>inspecionar contexto<br/>1 &gt; 2 &gt; 3 &gt; 4 &gt; 5"]
    h1["1. Preparar comparação<br/>1.1 &gt; 1.2 &gt; 1.3"]
    h1_1["1.1. Inserir e revisar<br/>pergunta uma vez<hr/>"]
    h1_2["1.2. Selecionar modelo<br/>comum aos dois fluxos<hr/>"]
    h1_3["1.3. Separar gabarito e<br/>justificativa do caso<hr/>"]
    h2["2. Obter resposta direta<br/>2.1 &gt; 2.2 &gt; 2.3"]
    h2_1["2.1. Selecionar Direto<hr/>"]
    h2_2["2.2. Enviar pergunta<br/>preparada e acompanhar<hr/>"]
    h2_3["2.3. Consultar resposta<br/>direta na sessão<hr/>"]
    h3["3. Obter resposta Ralph<br/>3.1 &gt; 3.2 &gt; 3.3"]
    h3_1["3.1. Alterar apenas o<br/>fluxo para Ralph<hr/>"]
    h3_2["3.2. Reenviar pergunta<br/>mantida e acompanhar<hr/>"]
    h3_3["3.3. Consultar resposta Ralph<br/>junto da resposta direta<hr/>"]
    h4["4. Comparar respostas<br/>4.1 &gt; 4.2"]
    h4_1["4.1. Confrontar ambas com<br/>gabarito e justificativa<hr/>"]
    h4_2["4.2. Identificar divergência<br/>ou equivalência<hr/>"]
    h5["5. Inspecionar e decidir<br/>5.1 &gt; 5.2 &gt; 5.3"]
    h5_1["5.1. Localizar etapa<br/>relevante<hr/>"]
    h5_2["5.2. Examinar informações<br/>de contexto disponíveis<hr/>"]
    h5_3["5.3. Delimitar conclusão e<br/>decidir próximo teste<hr/>"]
    h0 --- h1
    h1 --- h1_1
    h1 --- h1_2
    h1 --- h1_3
    h0 --- h2
    h2 --- h2_1
    h2 --- h2_2
    h2 --- h2_3
    h0 --- h3
    h3 --- h3_1
    h3 --- h3_2
    h3 --- h3_3
    h0 --- h4
    h4 --- h4_1
    h4 --- h4_2
    h0 --- h5
    h5 --- h5_1
    h5 --- h5_2
    h5 --- h5_3
```

*Figura 5 — HTA03. Fonte: elaboração da equipe, com base em P03/C03.*

### Decomposição e planos

| ID | Objetivo/operação | Plano/ordem | Problema ou decisão de design observada |
|---|---|---|---|
| 0 | Comparar fluxos e inspecionar contexto | **Plano:** 1 > 2 > 3 > 4 > 5. | **Input:** Pergunta do caso, modelo comum, fluxos Direto e Ralph e referência de comparação (gabarito e justificativa, quando disponível).<br/>**Feedback:** Comparação das duas respostas com limitações reconhecidas e decisão sobre o próximo teste ou encerramento do caso.<br/>**Recomendação:** São necessárias duas execuções e uma comparação; trocar o fluxo não é trocar a visualização. |
| 1 | Preparar comparação | **Plano:** 1.1 > 1.2 > 1.3, uma vez para o par de execuções. | **Recomendação:** Distinguir entrada na interface e material externo de conferência. |
| 1.1 | Inserir e revisar pergunta uma vez | — | **Ação:** Digitar ou colar o enunciado no campo e conferir suas condições.<br/>**Recomendação:** Manter a pergunta disponível para os dois envios, sem redigitação. |
| 1.2 | Selecionar modelo comum aos dois fluxos | — | **Ação:** Escolher e conferir o modelo antes do primeiro envio.<br/>**Recomendação:** Manter o modelo na segunda execução e identificar a configuração de cada resposta. |
| 1.3 | Separar gabarito e justificativa do caso | — | **Ação:** Localizar no material do experimento a resposta de referência e sua justificativa, se houver.<br/>**Recomendação:** A fonte orienta a comparação em 4.1; não é um campo adicional da interface. |
| 2 | Obter resposta direta | **Plano:** 2.1 > 2.2 > 2.3. | **Recomendação:** A primeira resposta deve continuar disponível durante a comparação. |
| 2.1 | Selecionar Direto | — | **Ação:** Selecionar Inferência Simples, mantendo pergunta e modelo.<br/>**Recomendação:** Mudar somente a condição comparada. |
| 2.2 | Enviar pergunta preparada e acompanhar | — | **Ação:** Acionar envio e consultar o estado até o término.<br/>**Recomendação:** Não inserir novamente a pergunta. |
| 2.3 | Consultar resposta direta na sessão | — | **Ação:** Ler a saída identificada como Direto.<br/>**Recomendação:** Retenção na sessão dispensa copiar a saída para um editor externo. |
| 3 | Obter resposta Ralph | **Plano:** 3.1 > 3.2 > 3.3. | **Recomendação:** A segunda resposta não substitui a primeira durante a tarefa. |
| 3.1 | Alterar apenas o fluxo para Ralph | — | **Ação:** Manter a entrada e o modelo preparados em 1.<br/>**Recomendação:** Evitar mudança de condições por nova digitação ou seleção desnecessária. |
| 3.2 | Reenviar pergunta mantida e acompanhar | — | **Ação:** Acionar novo envio da mesma entrada e consultar o estado até o término.<br/>**Recomendação:** Reutilizar a pergunta é diferente de executar apenas uma vez. |
| 3.3 | Consultar resposta Ralph junto da resposta direta | — | **Ação:** Acessar as duas saídas identificadas na mesma sessão.<br/>**Recomendação:** Distinguir retenção temporária para comparar de histórico persistente. |
| 4 | Comparar respostas | **Plano:** 4.1 > 4.2. | **Recomendação:** Diferença textual não equivale a erro lógico. |
| 4.1 | Confrontar ambas com gabarito e justificativa | — | **Ação:** Verificar cada conclusão e argumento contra a mesma referência de 1.3.<br/>**Recomendação:** Equivalência correta também é resultado da comparação. |
| 4.2 | Identificar divergência ou equivalência | — | **Ação:** Identificar o trecho a investigar; se não houver divergência, escolher uma etapa relevante ou demorada do caso.<br/>**Recomendação:** Não exigir um erro para poder inspecionar. |
| 5 | Inspecionar e decidir | **Plano:** 5.1 > 5.2 > 5.3; repetir 5.1–5.2 para outra etapa se necessário. | **Recomendação:** A inspeção apoia uma hipótese, sem demonstrar causa por si só. |
| 5.1 | Localizar etapa relevante | — | **Ação:** Percorrer as etapas pelo rótulo conhecido ou pelos critérios que tratam a condição investigada.<br/>**Recomendação:** Duas estratégias de localização na mesma apresentação. |
| 5.2 | Examinar informações de contexto disponíveis | — | **Ação:** Conferir entradas, aprendizados e metadados apresentados; identificar o que falta para explicar a diferença.<br/>**Recomendação:** Dado parcial não demonstra isolamento de contexto ou causa de erro. |
| 5.3 | Delimitar conclusão e decidir próximo teste | — | **Ação:** Decidir repetir o caso, investigar outra condição ou manter a causa inconclusiva.<br/>**Recomendação:** Não exigir salvar dados fora da interface para comparar; um caso não mede acurácia geral. |

**Interpretação:** A preparação termina com a pergunta já inserida, o modelo escolhido e o material de referência separado. Os envios de 2 e 3 reutilizam essa entrada; a interface deve conservar ambas as saídas pelo tempo da comparação. O gabarito/justificativa é usado em 4.1, e os dados da etapa são usados em 5.2. Sem duas respostas ou sem informação suficiente, Lucas delimita a comparação ou a explicação como incompleta, sem inventar um resultado.

**Verificação do HTA:**

- O objetivo 0 representa uma meta do usuário?
- As subtarefas são necessárias e suficientes?
- Os **planos** indicam ordem, alternativa, repetição ou condição?
- A decomposição parou em nível útil para projeto de interação?

---

<a id="goms03"></a>

## GOMS — T03 Comparar fluxos e inspecionar contexto

**Autor(a):** Pedro Henrique Satoru Lima Takahashi — 22.123.019-6

### Goal

`G0: Comparar as duas respostas à mesma questão e decidir que hipótese investigar com os dados de contexto disponíveis.`

### Métodos, operadores e regras de seleção

```text
GOAL 0: comparar os dois fluxos e delimitar a investigação de contexto
  GOAL 1: preparar a comparação uma única vez
    GOAL 1.1: inserir a pergunta uma única vez
      METHOD 1.1.A: digitar a entrada
        (SEL. RULE: o texto de origem não está disponível em formato digital)
        OP. 1.1.A.1: apontar para o campo de pergunta.
        OP. 1.1.A.2: clicar no campo de pergunta.
        OP. 1.1.A.3: digitar o texto de origem.
        OP. 1.1.A.4: ler o conteúdo inserido.
        OP. 1.1.A.5: comparar o conteúdo inserido com o texto de origem.
      METHOD 1.1.B: colar a entrada preparada
        (SEL. RULE: o texto de origem está disponível em documento digital)
        OP. 1.1.B.1: ativar o documento de origem.
        OP. 1.1.B.2: selecionar o trecho do enunciado.
        OP. 1.1.B.3: acionar Ctrl+C.
        OP. 1.1.B.4: ativar a janela do harness.
        OP. 1.1.B.5: apontar para o campo de pergunta.
        OP. 1.1.B.6: clicar no campo de pergunta.
        OP. 1.1.B.7: acionar Ctrl+V.
        OP. 1.1.B.8: ler o conteúdo colado.
        OP. 1.1.B.9: comparar o conteúdo colado com o trecho selecionado na origem.
    GOAL 1.2: conferir um trecho do enunciado [por trecho]
      OP. 1.2.1: ler o trecho do enunciado de origem.
      OP. 1.2.2: ler o trecho do enunciado inserido.
      OP. 1.2.3: comparar o trecho inserido com o trecho de origem.
      METHOD 1.2.A: manter o trecho
        (SEL. RULE: o trecho inserido corresponde ao original)
        OP. 1.2.A.1: reconhecer a correspondência do trecho.
      METHOD 1.2.B: corrigir o trecho
        (SEL. RULE: há diferença entre o trecho inserido e o original)
        OP. 1.2.B.1: selecionar o trecho divergente no campo de pergunta.
        OP. 1.2.B.2: digitar o conteúdo correto nesse trecho.
        OP. 1.2.B.3: ler o trecho corrigido.
        OP. 1.2.B.4: comparar o trecho corrigido com o original.
    GOAL 1.3: confirmar o modelo pretendido
      OP. 1.3.1: ler o rótulo do modelo selecionado.
      OP. 1.3.2: comparar o modelo selecionado com o pretendido.
      METHOD 1.3.A: manter a seleção
        (SEL. RULE: o modelo selecionado é o pretendido)
        OP. 1.3.A.1: reconhecer a seleção correspondente.
      METHOD 1.3.B: alterar a seleção
        (SEL. RULE: o modelo selecionado difere do pretendido)
        OP. 1.3.B.1: apontar para a opção do modelo pretendido.
        OP. 1.3.B.2: clicar nessa opção.
        OP. 1.3.B.3: ler o novo rótulo selecionado.
        OP. 1.3.B.4: comparar o novo rótulo com o modelo pretendido.
    GOAL 1.4: consultar a referência de resposta do experimento
      OP. 1.4.1: ler a identificação da questão no material do experimento.
      OP. 1.4.2: ler o gabarito dessa questão.
      METHOD 1.4.A: usar o gabarito acompanhado de justificativa
        (SEL. RULE: o material fornece justificativa para o gabarito)
        OP. 1.4.A.1: ler a justificativa de referência.
        OP. 1.4.A.2: comparar a identificação do caso da justificativa com a questão selecionada.
      METHOD 1.4.B: delimitar a conferência pelo gabarito
        (SEL. RULE: o material fornece somente a alternativa ou conclusão esperada)
        OP. 1.4.B.1: reconhecer a ausência de justificativa de referência.
  GOAL 2: obter a resposta direta
    GOAL 2.1: confirmar o fluxo Direto
      OP. 2.1.1: ler o rótulo do fluxo selecionado.
      OP. 2.1.2: comparar o fluxo selecionado com Direto.
      METHOD 2.1.A: manter o fluxo
        (SEL. RULE: o fluxo selecionado é o pretendido)
        OP. 2.1.A.1: reconhecer o fluxo correspondente.
      METHOD 2.1.B: alterar o fluxo
        (SEL. RULE: o fluxo selecionado difere do pretendido)
        OP. 2.1.B.1: apontar para a opção Direto.
        OP. 2.1.B.2: clicar nessa opção.
        OP. 2.1.B.3: ler o novo rótulo de fluxo.
        OP. 2.1.B.4: comparar o novo rótulo com Direto.
    GOAL 2.2: enviar a entrada preparada
      OP. 2.2.1: apontar para Enviar.
      OP. 2.2.2: clicar em Enviar.
      OP. 2.2.3: perceber a confirmação de início.
    GOAL 2.3: reconhecer o término da execução
      OP. 2.3.1: ler o estado da execução.
      METHOD 2.3.A: acompanhar a execução em andamento
        (SEL. RULE: o estado indica processamento em andamento)
        OP. 2.3.A.1: ler o rótulo da etapa atual.
        OP. 2.3.A.2: aguardar a indicação de término.
        OP. 2.3.A.3: ler o estado final.
      METHOD 2.3.B: reconhecer a execução concluída
        (SEL. RULE: o estado já indica conclusão com resposta disponível)
        OP. 2.3.B.1: ler a indicação de conclusão.
    GOAL 2.4: consultar a resposta direta na sessão
      OP. 2.4.1: ler o rótulo Direto associado à resposta.
      OP. 2.4.2: ler o modelo associado à resposta.
      OP. 2.4.3: ler a conclusão da resposta direta.
  GOAL 3: obter a resposta Ralph com a entrada mantida
    GOAL 3.1: confirmar o fluxo Ralph
      OP. 3.1.1: ler o rótulo do fluxo selecionado.
      OP. 3.1.2: comparar o fluxo selecionado com Ralph.
      METHOD 3.1.A: manter o fluxo
        (SEL. RULE: o fluxo selecionado é o pretendido)
        OP. 3.1.A.1: reconhecer o fluxo correspondente.
      METHOD 3.1.B: alterar o fluxo
        (SEL. RULE: o fluxo selecionado difere do pretendido)
        OP. 3.1.B.1: apontar para a opção Ralph.
        OP. 3.1.B.2: clicar nessa opção.
        OP. 3.1.B.3: ler o novo rótulo de fluxo.
        OP. 3.1.B.4: comparar o novo rótulo com Ralph.
    GOAL 3.2: conferir as condições mantidas
      OP. 3.2.1: ler a pergunta mantida no campo.
      OP. 3.2.2: comparar a pergunta mantida com a preparada em 1.
      OP. 3.2.3: ler o modelo selecionado.
      OP. 3.2.4: comparar o modelo selecionado com o escolhido em 1.
    GOAL 3.3: reenviar a entrada mantida
      OP. 3.3.1: apontar para Enviar.
      OP. 3.3.2: clicar em Enviar.
      OP. 3.3.3: perceber a confirmação de início.
    GOAL 3.4: reconhecer o término da execução
      OP. 3.4.1: ler o estado da execução.
      METHOD 3.4.A: acompanhar a execução em andamento
        (SEL. RULE: o estado indica processamento em andamento)
        OP. 3.4.A.1: ler o rótulo da etapa atual.
        OP. 3.4.A.2: aguardar a indicação de término.
        OP. 3.4.A.3: ler o estado final.
      METHOD 3.4.B: reconhecer a execução concluída
        (SEL. RULE: o estado já indica conclusão com resposta disponível)
        OP. 3.4.B.1: ler a indicação de conclusão.
    GOAL 3.5: consultar a resposta Ralph na sessão
      OP. 3.5.1: ler o rótulo Ralph associado à resposta.
      OP. 3.5.2: ler o modelo associado à resposta.
      OP. 3.5.3: ler a conclusão da resposta Ralph.
      OP. 3.5.4: reconhecer a disponibilidade da resposta Direto na sessão.
  GOAL 4: comparar as duas respostas
    GOAL 4.1: confrontar a resposta direta com a referência
      OP. 4.1.1: ler a conclusão Direto.
      OP. 4.1.2: ler a conclusão do gabarito.
      OP. 4.1.3: comparar a conclusão Direto com a referência.
      METHOD 4.1.A: conferir um argumento [por argumento relevante]
        (SEL. RULE: há justificativa no material de referência)
        OP. 4.1.A.1: ler um argumento da resposta Direto.
        OP. 4.1.A.2: ler o passo correspondente na justificativa de referência.
        OP. 4.1.A.3: comparar o argumento com o passo de referência.
      METHOD 4.1.B: delimitar a comparação da conclusão
        (SEL. RULE: o material fornece somente o gabarito)
        OP. 4.1.B.1: reconhecer que a coincidência da alternativa não verifica os passos intermediários.
    GOAL 4.2: confrontar a resposta Ralph com a referência
      OP. 4.2.1: ler a conclusão Ralph.
      OP. 4.2.2: ler a conclusão do gabarito.
      OP. 4.2.3: comparar a conclusão Ralph com a referência.
      METHOD 4.2.A: conferir um argumento [por argumento relevante]
        (SEL. RULE: há justificativa no material de referência)
        OP. 4.2.A.1: ler um argumento da resposta Ralph.
        OP. 4.2.A.2: ler o passo correspondente na justificativa de referência.
        OP. 4.2.A.3: comparar o argumento com o passo de referência.
      METHOD 4.2.B: delimitar a comparação da conclusão
        (SEL. RULE: o material fornece somente o gabarito)
        OP. 4.2.B.1: reconhecer que a coincidência da alternativa não verifica os passos intermediários.
    GOAL 4.3: escolher o foco da inspeção
      OP. 4.3.1: comparar as conclusões dos dois fluxos.
      METHOD 4.3.A: investigar uma divergência
        (SEL. RULE: há divergência entre os fluxos ou em relação à referência)
        OP. 4.3.A.1: identificar a condição implicada na divergência.
        OP. 4.3.A.2: conferir a correspondência da condição com os trechos divergentes comparados.
      METHOD 4.3.B: inspecionar um caso de equivalência
        (SEL. RULE: não há divergência identificada na comparação)
        OP. 4.3.B.1: identificar uma etapa relevante à premissa central da questão.
        OP. 4.3.B.2: conferir a relação da etapa com a premissa comparada no caso equivalente.
  GOAL 5: localizar a etapa relevante
    METHOD 5.A: localizar pelo rótulo
      (SEL. RULE: o rótulo da etapa relevante é conhecido)
      GOAL 5.A.1: tornar a etapa identificável na sequência
        METHOD 5.A.1.A: reconhecer a etapa já visível
          (SEL. RULE: o rótulo procurado está visível)
          OP. 5.A.1.A.1: examinar o rótulo procurado.
          OP. 5.A.1.A.2: comparar o rótulo visível com o rótulo procurado.
        METHOD 5.A.1.B: percorrer a sequência até o rótulo
          (SEL. RULE: o rótulo procurado está fora da área visível)
          OP. 5.A.1.B.1: apontar para a área de etapas.
          OP. 5.A.1.B.2: girar a roda do mouse na direção da etapa.
          OP. 5.A.1.B.3: examinar o rótulo procurado.
          OP. 5.A.1.B.4: comparar o rótulo encontrado com o rótulo procurado.
      OP. 5.A.2: ler o conteúdo associado ao rótulo.
      OP. 5.A.3: comparar esse conteúdo com o foco definido na comparação.
    METHOD 5.B: localizar pela condição verificada
      (SEL. RULE: a condição investigada é conhecida, mas o rótulo da etapa ainda não)
      GOAL 5.B.1: examinar um critério [por critério consultado]
        OP. 5.B.1.1: ler o texto do critério.
        OP. 5.B.1.2: comparar o critério com a condição investigada.
      OP. 5.B.2: identificar a etapa associada ao critério correspondente.
      OP. 5.B.3: conferir a relação da etapa localizada com a condição investigada.
  GOAL 6: examinar o contexto e delimitar a conclusão
    GOAL 6.1: consultar um campo de contexto [por campo: entrada, aprendizado, identificador e contagem]
      METHOD 6.1.A: consultar o valor apresentado
        (SEL. RULE: o campo em análise está disponível)
        OP. 6.1.A.1: ler o valor ou conteúdo desse campo.
        OP. 6.1.A.2: conferir que o campo pertence à etapa selecionada.
      METHOD 6.1.B: reconhecer o campo indisponível
        (SEL. RULE: o campo em análise não está disponível)
        OP. 6.1.B.1: identificar a ausência desse campo.
        OP. 6.1.B.2: confirmar que o campo procurado está indisponível na etapa selecionada.
    GOAL 6.2: julgar o alcance das informações
      METHOD 6.2.A: interpretar o dado observável
        (SEL. RULE: a informação necessária à verificação da premissa está disponível)
        OP. 6.2.A.1: comparar a entrada da etapa com a premissa original.
        OP. 6.2.A.2: identificar a correspondência ou diferença observável.
      METHOD 6.2.B: reconhecer uma lacuna
        (SEL. RULE: falta informação necessária à verificação da premissa)
        OP. 6.2.B.1: identificar o campo ou conteúdo ausente.
        OP. 6.2.B.2: conferir que essa lacuna impede verificar a premissa investigada.
    GOAL 6.3: decidir a próxima análise
      METHOD 6.3.A: buscar informação complementar
        (SEL. RULE: a interpretação depende de dado ausente)
        OP. 6.3.A.1: identificar o dado que precisa ser obtido.
        OP. 6.3.A.2: escolher a obtenção desse dado como próximo passo.
        OP. 6.3.A.3: conferir a relação do próximo passo com a informação ausente.
      METHOD 6.3.B: planejar repetição do caso
        (SEL. RULE: os dados estão disponíveis, mas permanece uma hipótese causal a investigar)
        OP. 6.3.B.1: identificar a condição a controlar no próximo teste.
        OP. 6.3.B.2: escolher a repetição do caso como próximo passo.
        OP. 6.3.B.3: conferir a relação do teste escolhido com a hipótese ainda aberta.
      METHOD 6.3.C: encerrar a comparação do caso
        (SEL. RULE: os dados estão disponíveis e não há hipótese adicional a investigar nesta análise)
        OP. 6.3.C.1: reconhecer a equivalência ou divergência delimitada ao caso.
```

**Interpretação:** As metas 2 e 3 são ambas obrigatórias; não são métodos alternativos. A pergunta inserida em 1.1 e o modelo de 1.3 são mantidos no reenvio de 3.3; a primeira resposta permanece consultável na sessão. A referência de 1.4 é usada nas comparações de 4; sua justificativa só é considerada quando disponível. A seleção em 5 localiza a mesma etapa por caminhos distintos. As seleções de 6 separam dado observável, lacuna e próxima análise; não demonstram causa nem superioridade geral de um fluxo.

> Não chame qualquer passo de “método”. Em GOMS, métodos são sequências alternativas capazes de atingir uma meta; regras de seleção explicam quando escolher entre eles.

---

<a id="ctt03"></a>

## CTT — T03 Comparar fluxos e inspecionar contexto

**Autor(a):** Pedro Henrique Satoru Lima Takahashi — 22.123.019-6

### Descrição

Lucas primeiro seleciona a questão, define o motivo da comparação e reúne sua referência fora do sistema. Depois insere a pergunta uma vez e seleciona o modelo comum; essa preparação alimenta os dois envios. O sistema mantém as duas respostas identificadas na sessão; Lucas as confronta com o gabarito/justificativa antes de examinar uma etapa relevante. A escolha temporal representa duas estratégias de localizar essa etapa, sem substituir uma das execuções.

### Diagrama

```mermaid
flowchart LR
    c0["0 [A] Comparar fluxos e<br/>inspecionar contexto<br/>1 []&gt;&gt; 2 &gt;&gt; 3 []&gt;&gt; 4 []&gt;&gt; 5"]
    c1["1 [A] Preparar comparação<br/>1.1 &gt;&gt; 1.2 &gt;&gt; 1.3 &gt;&gt; 1.4"]
    c1_1["1.1 [U] Selecionar questão e<br/>definir motivo da comparação"]
    c1_2["1.2 [U] Reunir gabarito e<br/>justificativa do caso"]
    c1_3["1.3 [I] Inserir e revisar<br/>pergunta uma vez"]
    c1_4["1.4 [I] Selecionar e conferir<br/>modelo comum"]
    c2["2 [A] Obter resposta Direto<br/>2.1 []&gt;&gt; 2.2 []&gt;&gt; 2.3"]
    c2_1["2.1 [I] Selecionar Direto e<br/>enviar pergunta preparada"]
    c2_2["2.2 [S] Processar e manter<br/>resposta Direto na sessão"]
    c2_3["2.3 [I] Consultar resposta<br/>Direto identificada"]
    c3["3 [A] Obter resposta Ralph<br/>3.1 []&gt;&gt; 3.2 []&gt;&gt; 3.3"]
    c3_1["3.1 [I] Selecionar Ralph e<br/>reenviar pergunta mantida"]
    c3_2["3.2 [S] Processar Ralph e manter<br/>ambas as respostas na sessão"]
    c3_3["3.3 [I] Consultar resposta<br/>Ralph identificada"]
    c4["4 [U] Comparar ambas com<br/>gabarito e justificativa"]
    c5["5 [A] Inspecionar e decidir<br/>5.1 &gt;&gt; 5.2 []&gt;&gt; 5.3"]
    c5_1["5.1 [A] Localizar etapa<br/>5.1.1 [] 5.1.2"]
    c5_1_1["5.1.1 [I] Localizar etapa<br/>pelo rótulo"]
    c5_1_2["5.1.2 [I] Localizar etapa<br/>pela condição verificada"]
    c5_2["5.2 [I] Consultar informações<br/>de contexto disponíveis"]
    c5_3["5.3 [U] Delimitar conclusão e<br/>decidir próximo teste"]
    c0 --- c1
    c1 --- c1_1
    c1 --- c1_2
    c1 --- c1_3
    c1 --- c1_4
    c0 --- c2
    c2 --- c2_1
    c2 --- c2_2
    c2 --- c2_3
    c0 --- c3
    c3 --- c3_1
    c3 --- c3_2
    c3 --- c3_3
    c0 --- c4
    c0 --- c5
    c5 --- c5_1
    c5_1 --- c5_1_1
    c5_1 --- c5_1_2
    c5 --- c5_2
    c5 --- c5_3
```

*Figura 6 — CTT03. Fonte: elaboração da equipe, com base em P03/C03.*

### Legenda e relações temporais usadas

| Operador/relação | Significado no diagrama | Exemplo no modelo |
|---|---|---|
| `>>` | A próxima tarefa começa após o término da anterior. | Preparar a comparação em 1; concluir Direto antes de executar Ralph, sem passar sua resposta como entrada. |
| `[]>>` | Habilitação com passagem de informação. | A preparação fornece pergunta/modelo; as respostas alimentam a comparação, que fornece o foco da inspeção. |
| `[]` | Escolha de uma estratégia naquela localização. | Localizar pelo rótulo ou pela condição verificada. |

**Interpretação:** A primeira tarefa concreta é 1.1 [U]; a referência de 1.2 está reunida antes da entrada em 1.3 e da configuração em 1.4. As execuções 2 e 3 são obrigatórias e sequenciais (`>>`): a resposta Direto não alimenta o processamento Ralph. A pergunta de 1.3 é reutilizada em 3.1, e a resposta Direto permanece disponível quando a resposta Ralph chega. O nó 4 usa essas duas saídas e o material separado em 1.2. O resultado da comparação de 4 fornece o foco da inspeção em 5 (`[]>>`). Em 5.1 escolhe-se uma estratégia; a consulta pode ser repetida para outras etapas. Os nós U representam a conferência com material externo e o julgamento; os nós I, a consulta na interface; os nós S, o processamento e a retenção na sessão. Sem duas respostas, a comparação fica incompleta; sem contexto suficiente, a causa permanece inconclusiva.

Identifique, quando aplicável, tarefas de usuário, sistema, interação e tarefas abstratas. Verifique se concorrência, escolha, habilitação, desabilitação e repetição estão representadas corretamente segundo a notação adotada em aula.

---

<a id="hta04"></a>

## HTA — T04 Compreender um exercício

**Autor(a):** Hugo Emílio Nomura — 22.123.051-9

### Descrição da tarefa

Beatriz precisa entender a resolução de um exercício e conferir se todas as condições foram consideradas. Começa com o enunciado e o material de aula e termina com uma resolução própria ou uma dúvida específica no caderno de estudo que ela já utiliza. O contexto é o estudo noturno em notebook, conforme P04/C04.

### Diagrama

```mermaid
flowchart LR
    h0["0. Compreender um exercício<br/>1 &gt; 2 &gt; 3 &gt; 4"]
    h1["1. Preparar exercício<br/>1.1 &gt; 1.2"]
    h1_1["1.1. Inserir enunciado e<br/>pedido de explicação<hr/>"]
    h1_2["1.2. Revisar números e<br/>restrições<hr/>"]
    h2["2. Enviar e acompanhar<br/>resolução<hr/>"]
    h3["3. Conferir cada condição<br/>3.1 &gt; 3.2 &gt; 3.3<br/>(3.2 se necessário)"]
    h3_1["3.1. Ler etapa e critério<hr/>"]
    h3_2["3.2. Abrir explicação<br/>detalhada<hr/>"]
    h3_3["3.3. Comparar com material<br/>de aula<hr/>"]
    h4["4. Registrar conclusão do<br/>estudo<br/>4.1 &gt; 4.2"]
    h4_1["4.1. Conferir síntese com<br/>todas as condições<hr/>"]
    h4_2["4.2. Elaborar no caderno<br/>4.2.1 / 4.2.2"]
    h4_2_1["4.2.1. Reconstruir resolução<br/>própria no caderno<hr/>"]
    h4_2_2["4.2.2. Registrar dúvida<br/>específica no caderno<hr/>"]
    h0 --- h1
    h1 --- h1_1
    h1 --- h1_2
    h0 --- h2
    h0 --- h3
    h3 --- h3_1
    h3 --- h3_2
    h3 --- h3_3
    h0 --- h4
    h4 --- h4_1
    h4 --- h4_2
    h4_2 --- h4_2_1
    h4_2 --- h4_2_2
```

*Figura 7 — HTA04. Fonte: elaboração da equipe, com base em P04/C04.*

### Decomposição e planos

| ID | Objetivo/operação | Plano/ordem | Problema ou decisão de design observada |
|---|---|---|---|
| 0 | Compreender um exercício | **Plano:** 1 > 2 > 3 > 4. | **Input:** Exercício, suas condições, material de aula e caderno de estudo.<br/>**Feedback:** Resolução própria reconstruída no caderno, ou dúvida específica registrada para atendimento; uma dúvida não comprova compreensão.<br/>**Recomendação:** Receber uma alternativa não comprova compreensão. |
| 1 | Preparar exercício | **Plano:** 1.1 > 1.2; corrigir o texto se faltar alguma condição. | **Recomendação:** Não exigir configuração avançada para estudar. |
| 1.1 | Inserir enunciado e pedido de explicação | — | **Ação:** Digitar ou colar em linguagem natural.<br/>**Recomendação:** Usar um campo simples e legível. |
| 1.2 | Revisar números e restrições | — | **Ação:** Conferir o texto com a lista original.<br/>**Recomendação:** Preservar condições como “maior que 2”. |
| 2 | Enviar e acompanhar resolução | — | **Ação:** Conferir fluxo Ralph, enviar e consultar progresso até o término.<br/>**Recomendação:** Deixar claro quando está processando ou terminou. |
| 3 | Conferir cada condição | **Plano:** Por condição: 3.1 > 3.3; inserir 3.2 entre elas se houver dúvida ou resumo insuficiente. | **Recomendação:** O detalhe pode ser necessário mesmo com critério aprovado. |
| 3.1 | Ler etapa e critério | — | **Ação:** Identificar a condição tratada e sua justificativa.<br/>**Recomendação:** Usar texto compreensível junto ao indicador. |
| 3.2 | Abrir explicação detalhada | — | **Ação:** Expandir a etapa que precisa de esclarecimento.<br/>**Recomendação:** Não obrigar a leitura de todos os detalhes. |
| 3.3 | Comparar com material de aula | — | **Ação:** Conferir a regra e o cálculo nas anotações.<br/>**Recomendação:** Permitir identificar contradições. |
| 4 | Registrar conclusão do estudo | **Plano:** 4.1 > 4.2. | **Recomendação:** Finalizar com o que foi compreendido e o que falta. |
| 4.1 | Conferir síntese com todas as condições | — | **Ação:** Comparar conclusão e verificações anteriores.<br/>**Recomendação:** Evitar aceitar uma alternativa que ignore uma condição. |
| 4.2 | Elaborar no caderno de estudo | **Plano:** 4.2.1 / 4.2.2: tentar reconstruir a resolução; registrar a dúvida se algum passo ou condição não puder ser justificado. | **Recomendação:** O caderno é material de estudo de C04, não um arquivo para salvar a saída; dúvida localizada não comprova aprendizagem. |
| 4.2.1 | Reconstruir resolução própria no caderno | — | **Ação:** Elaborar a resolução sem copiar a síntese e conferir cada passo com as condições e o material de aula.<br/>**Recomendação:** Distinguir elaboração própria de transcrição da resposta. |
| 4.2.2 | Registrar dúvida específica no caderno | — | **Ação:** Anotar a condição e a passagem não justificadas para levar ao professor/monitor.<br/>**Recomendação:** Relacionar a pergunta registrada ao ponto não compreendido. |

**Interpretação:** O detalhe é acionado pela necessidade de compreensão, e não apenas por falha automática. Em C04, Beatriz confere separadamente primalidade, paridade e a condição de ser maior que 2 antes de aceitar a interseção.

**Verificação do HTA:**

- O objetivo 0 representa uma meta do usuário?
- As subtarefas são necessárias e suficientes?
- Os **planos** indicam ordem, alternativa, repetição ou condição?
- A decomposição parou em nível útil para projeto de interação?

---

<a id="goms04"></a>

## GOMS — T04 Compreender um exercício

**Autor(a):** Hugo Emílio Nomura — 22.123.051-9

### Goal

`G0: Conferir a resolução de um exercício e explicar a conclusão ou identificar a dúvida restante.`

### Métodos, operadores e regras de seleção

```text
GOAL 0: conferir a resolução para tentar reconstruí-la e localizar dúvidas
  GOAL 1: preparar o exercício
    GOAL 1.1: inserir uma vez o enunciado com o pedido de explicação
      METHOD 1.1.A: digitar a entrada
        (SEL. RULE: o texto de origem não está disponível em formato digital)
        OP. 1.1.A.1: apontar para o campo de pergunta.
        OP. 1.1.A.2: clicar no campo de pergunta.
        OP. 1.1.A.3: digitar o texto de origem.
        OP. 1.1.A.4: ler o conteúdo inserido.
        OP. 1.1.A.5: comparar o conteúdo inserido com o texto de origem.
      METHOD 1.1.B: colar a entrada preparada
        (SEL. RULE: o texto de origem está disponível em documento digital)
        OP. 1.1.B.1: ativar o documento de origem.
        OP. 1.1.B.2: selecionar o trecho do enunciado.
        OP. 1.1.B.3: acionar Ctrl+C.
        OP. 1.1.B.4: ativar a janela do harness.
        OP. 1.1.B.5: apontar para o campo de pergunta.
        OP. 1.1.B.6: clicar no campo de pergunta.
        OP. 1.1.B.7: acionar Ctrl+V.
        OP. 1.1.B.8: ler o conteúdo colado.
        OP. 1.1.B.9: comparar o conteúdo colado com o trecho selecionado na origem.
    GOAL 1.2: conferir um trecho de uma condição [por trecho]
      OP. 1.2.1: ler o trecho de uma condição de origem.
      OP. 1.2.2: ler o trecho de uma condição inserido.
      OP. 1.2.3: comparar o trecho inserido com o trecho de origem.
      METHOD 1.2.A: manter o trecho
        (SEL. RULE: o trecho inserido corresponde ao original)
        OP. 1.2.A.1: reconhecer a correspondência do trecho.
      METHOD 1.2.B: corrigir o trecho
        (SEL. RULE: há diferença entre o trecho inserido e o original)
        OP. 1.2.B.1: selecionar o trecho divergente no campo de pergunta.
        OP. 1.2.B.2: digitar o conteúdo correto nesse trecho.
        OP. 1.2.B.3: ler o trecho corrigido.
        OP. 1.2.B.4: comparar o trecho corrigido com o original.
  GOAL 2: obter a resolução
    GOAL 2.1: confirmar o fluxo Ralph
      OP. 2.1.1: ler o rótulo do fluxo selecionado.
      OP. 2.1.2: comparar o fluxo selecionado com Ralph.
      METHOD 2.1.A: manter o fluxo
        (SEL. RULE: o fluxo selecionado é o pretendido)
        OP. 2.1.A.1: reconhecer o fluxo correspondente.
      METHOD 2.1.B: alterar o fluxo
        (SEL. RULE: o fluxo selecionado difere do pretendido)
        OP. 2.1.B.1: apontar para a opção Ralph.
        OP. 2.1.B.2: clicar nessa opção.
        OP. 2.1.B.3: ler o novo rótulo de fluxo.
        OP. 2.1.B.4: comparar o novo rótulo com Ralph.
    GOAL 2.2: enviar a entrada preparada
      OP. 2.2.1: apontar para Enviar.
      OP. 2.2.2: clicar em Enviar.
      OP. 2.2.3: perceber a confirmação de início.
    GOAL 2.3: reconhecer o término da execução
      OP. 2.3.1: ler o estado da execução.
      METHOD 2.3.A: acompanhar a execução em andamento
        (SEL. RULE: o estado indica processamento em andamento)
        OP. 2.3.A.1: ler o rótulo da etapa atual.
        OP. 2.3.A.2: aguardar a indicação de término.
        OP. 2.3.A.3: ler o estado final.
      METHOD 2.3.B: reconhecer a execução concluída
        (SEL. RULE: o estado já indica conclusão com resposta disponível)
        OP. 2.3.B.1: ler a indicação de conclusão.
  GOAL 3: conferir uma condição [por condição do enunciado]
    GOAL 3.1: ler a explicação resumida
      OP. 3.1.1: ler a condição tratada na etapa.
      OP. 3.1.2: ler o indicador da checagem.
      OP. 3.1.3: ler a justificativa resumida.
    GOAL 3.2: obter o nível de explicação necessário
      METHOD 3.2.A: utilizar a explicação resumida
        (SEL. RULE: o resumo permite identificar a regra aplicada sem dúvida ou contradição)
        OP. 3.2.A.1: identificar a regra no resumo.
        OP. 3.2.A.2: conferir que a regra identificada trata a condição em análise.
      METHOD 3.2.B: consultar a explicação detalhada
        (SEL. RULE: há dúvida, contradição ou informação insuficiente no resumo)
        OP. 3.2.B.1: apontar para o controle de detalhe da etapa.
        OP. 3.2.B.2: clicar nesse controle.
        OP. 3.2.B.3: ler a explicação detalhada.
        OP. 3.2.B.4: identificar a regra no detalhe.
        OP. 3.2.B.5: conferir que a explicação localizada trata a dúvida sobre a condição.
    GOAL 3.3: conferir a regra com o material de aula
      OP. 3.3.1: ler a definição correspondente nos slides ou no caderno.
      OP. 3.3.2: comparar a regra da explicação com a definição da aula.
    GOAL 3.4: verificar um elemento [por elemento analisado]
      OP. 3.4.1: ler o valor do elemento.
      OP. 3.4.2: recuperar a restrição do enunciado.
      OP. 3.4.3: comparar o elemento com essa restrição.
      METHOD 3.4.A: incluir o elemento
        (SEL. RULE: o elemento satisfaz a restrição em análise)
        OP. 3.4.A.1: reconhecer o pertencimento ao subconjunto dessa condição.
      METHOD 3.4.B: excluir o elemento
        (SEL. RULE: o elemento não satisfaz a restrição em análise)
        OP. 3.4.B.1: reconhecer a exclusão do subconjunto dessa condição.
  GOAL 4: consolidar o estudo
    GOAL 4.1: conferir a conclusão da síntese
      OP. 4.1.1: ler a conclusão apresentada.
      OP. 4.1.2: comparar a conclusão com as condições verificadas.
    GOAL 4.2: reconstruir um passo sem copiar a síntese [por passo da resolução]
      OP. 4.2.1: dirigir o olhar ao caderno de estudo.
      OP. 4.2.2: escrever um passo da resolução no caderno.
      OP. 4.2.3: ler o passo escrito.
      OP. 4.2.4: comparar o passo com a regra correspondente.
    GOAL 4.3: estabelecer o encerramento do estudo
      METHOD 4.3.A: concluir a resolução própria
        (SEL. RULE: os passos foram reconstruídos e todas as condições foram justificadas)
        OP. 4.3.A.1: escrever a conclusão própria no caderno.
        OP. 4.3.A.2: associar a conclusão à alternativa do exercício.
        OP. 4.3.A.3: ler a conclusão própria registrada.
        OP. 4.3.A.4: comparar o registro com os passos reconstruídos e as condições verificadas.
      METHOD 4.3.B: localizar a dúvida para atendimento
        (SEL. RULE: ao menos um passo ou condição não pôde ser justificado na reconstrução)
        OP. 4.3.B.1: identificar a condição não compreendida.
        OP. 4.3.B.2: escrever essa condição no caderno.
        OP. 4.3.B.3: escrever a passagem que precisa de explicação.
        OP. 4.3.B.4: escrever no caderno a pergunta sobre a condição identificada.
        OP. 4.3.B.5: ler a condição, a passagem e a pergunta registradas.
        OP. 4.3.B.6: comparar o registro com a dúvida que impediu justificar a reconstrução.
```

**Interpretação:** A entrada ocorre uma única vez em 1.1; 1.2 confere cada trecho da condição. A meta 3 é instanciada por condição e 3.4 por elemento. As alternativas de 3.2 dependem da necessidade de explicação, não apenas do indicador automático. A reconstrução de 4.2 é feita por passo no caderno de estudo; a seleção de 4.3 distingue a conclusão própria da dúvida específica de C04. O modelo descreve a estratégia de conferência, sem medir aprendizagem.

> Não chame qualquer passo de “método”. Em GOMS, métodos são sequências alternativas capazes de atingir uma meta; regras de seleção explicam quando escolher entre eles.

---

<a id="ctt04"></a>

## CTT — T04 Compreender um exercício

**Autor(a):** Hugo Emílio Nomura — 22.123.051-9

### Descrição

O modelo começa na leitura do exercício e termina no registro pessoal do estudo. A execução do sistema é distinta da conferência e da explicação produzida pela estudante.

### Diagrama

```mermaid
flowchart LR
    c0["0 [A] Estudar exercício<br/>1 &gt;&gt; 2 []&gt;&gt; 3 []&gt;&gt; 4 &gt;&gt; 5"]
    c1["1 [U] Ler exercício e reunir<br/>material de aula"]
    c2["2 [I] Inserir, revisar e<br/>enviar exercício no Ralph"]
    c3["3 [A] Obter resolução<br/>3.1 |[]| 3.2"]
    c3_1["3.1 [S] Processar e publicar<br/>etapas e síntese"]
    c3_2["3.2 [I] Consultar progresso<br/>até o término"]
    c4["4 [A] Conferir condição<br/>4.1 []&gt;&gt; 4.2"]
    c4_1["4.1 [I] Consultar<br/>explicação; expandir se<br/>necessário"]
    c4_2["4.2 [U] Conferir regra com<br/>material de aula"]
    c5["5 [A] Consolidar estudo<br/>5.1 []&gt;&gt; 5.2"]
    c5_1["5.1 [I] Consultar síntese<br/>final"]
    c5_2["5.2 [A] Elaborar no caderno<br/>5.2.1 [] 5.2.2"]
    c5_2_1["5.2.1 [U] Reconstruir resolução<br/>própria no caderno"]
    c5_2_2["5.2.2 [U] Registrar dúvida<br/>específica no caderno"]
    c0 --- c1
    c0 --- c2
    c0 --- c3
    c3 --- c3_1
    c3 --- c3_2
    c0 --- c4
    c4 --- c4_1
    c4 --- c4_2
    c0 --- c5
    c5 --- c5_1
    c5 --- c5_2
    c5_2 --- c5_2_1
    c5_2 --- c5_2_2
```

*Figura 8 — CTT04. Fonte: elaboração da equipe, com base em P04/C04.*

### Legenda e relações temporais usadas

| Operador/relação | Significado no diagrama | Exemplo no modelo |
|---|---|---|
| `>>` | A próxima tarefa depende do término da anterior. | Conferir as condições antes de consolidar o estudo. |
| `[]>>` | A tarefa seguinte recebe informação da anterior. | Usar a explicação consultada na conferência com o material de aula. |
| `\|[]\|` | Execução e acompanhamento comunicam-se no mesmo intervalo. | Publicar estados enquanto Beatriz consulta o progresso. |
| `[]` | Escolha de uma alternativa naquela ocorrência. | Reconstruir a resolução própria ou registrar a dúvida específica em 5.2. |

**Interpretação:** 3.2 se repete até o estado final. O conjunto 4 é repetido por condição; depois, 5 relaciona a síntese às verificações. Expandir a explicação em 4.1 é condicional. Em 5.2 escolhe-se 5.2.1 quando a reconstrução permite justificar os passos e as condições; se algum ponto não puder ser justificado, escolhe-se 5.2.2 para registrar a dúvida. São duas tarefas U, sem copiar a saída integral. A escolha vale por trecho estudado e pode ser retomada para outro trecho. O registro de uma dúvida não significa que a meta de compreensão foi atingida.

Identifique, quando aplicável, tarefas de usuário, sistema, interação e tarefas abstratas. Verifique se concorrência, escolha, habilitação, desabilitação e repetição estão representadas corretamente segundo a notação adotada em aula.

---

## Síntese da equipe

Quais problemas de interação, oportunidades e requisitos apareceram a partir das modelagens? Quais tarefas irão para o protótipo e para o teste de usabilidade?

| Problema identificado | Decisão de interação proposta | Origem | O que observar no protótipo e no teste |
|---|---|---|---|
| Uma resposta convincente pode omitir premissas. | Expor critérios e justificativas junto às etapas. | T01, T02, T04; H02 | A pessoa identifica uma condição não atendida e explica o motivo? |
| Espera sem estado claro gera incerteza. | Mostrar recebimento, progresso e estado final. | T01–T04; F04 | A pessoa distingue execução ativa, conclusão e falha? |
| Tokens agregados não explicam o consumo de uma execução. | Mostrar consumo por etapa e total, separando valores parciais. | T02; R02 | A pessoa localiza o consumo e reconhece dados insuficientes para estimar custo? |
| Redigitar a pergunta e perder a primeira resposta prejudicam a comparação. | Reutilizar a entrada, manter o modelo e conservar as duas respostas identificadas na sessão. | T03; F01–F04; C03 | A pessoa executa ambos os fluxos sem redigitar e confronta as duas respostas com o mesmo gabarito/justificativa? |
| Ler a resposta não basta para compreender um exercício. | Permitir consultar detalhes e conferir cada condição. | T04; R01, R04 | A pessoa explica a conclusão ou aponta a condição que ainda não entendeu? |

As quatro tarefas devem orientar o protótipo e o teste de usabilidade. Conforme a [Entrega 3 revisada](03_personas_contexto_jornada.md#síntese-das-personas), T01, T03 e T04 correspondem às personas primárias P01, P03 e P04: conferência científica, comparação/inspeção e compreensão de explicações. T02 mantém a avaliação de configuração e consumo da persona secundária P02. A prioridade preserva os objetivos humanos das Entregas 3 e 4; não acrescenta resultados medidos. O teste deverá distinguir localização de informações, conferência humana e reconhecimento de lacunas, sem usar indicadores automáticos como critério de sucesso.

## Checklist

- [x] Cada integrante produziu ao menos 1 HTA, 1 GOMS e 1 CTT.
- [x] Cada artefato identifica autor e tarefa.
- [x] Diagramas são legíveis e possuem fonte editável quando possível.
- [x] HTA contém planos, não apenas árvore de tópicos.
- [x] GOMS distingue Goals, Operators, Methods e Selection Rules.
- [x] CTT usa operadores temporais e tipos de tarefa coerentes.
- [x] Há texto explicando cada diagrama.
- [x] Tarefas estão ligadas a cenários/personas na rastreabilidade.
- [x] Em TCC técnico, as tarefas descrevem o que a pessoa faz com a contribuição/resultados, não passos internos do código.
- [x] CRUDs, relatórios, filtros e atividades administrativas foram escolhidos por relevância ao objetivo do usuário.

## Histórico de revisões

| Data | Fonte/alcance | Alterações e verificação | Pendências |
|---|---|---|---|
| 25/11/2026 | `FeedBacks/Feedback_Professor_Entrega05_Equipe18.md`, sem data interna; consultado nesta data, correções prioritárias 1–8. Slides do Tópico 5: `2506__CC8122-HTA.pdf`, pp. 4–8 e 10; `2507__CC8122-GOMS-CTT.pdf`, pp. 3–14 e 19–24. | Tabelas HTA com Input/Feedback na tarefa zero e planos apenas nos nós decompostos; ações das folhas identificadas. Métodos GOMS com conferência final e códigos hierárquicos verificados. CTT03 iniciado por tarefa externa; alternativas finais de HTA04/CTT04 decompostas; regras e custo separados em CTT02; relações temporais e passagem de informação conferidas. Oito Mermaid renderizados, doze modelos/autorias e textos fixos do template conferidos. Guia e matriz apontam para os modelos reais no Markdown; placeholder removido. | Nova avaliação docente não realizada. H01/H02 permanecem abertas; esta revisão formal não acrescenta resultados de testes. Vídeos não assistidos nesta revisão; usados os slides e os resumos locais `resumo_videos/HTA.txt` e `resumo_videos/goms_e_ctt.txt`, sem marcação temporal verificável. |
