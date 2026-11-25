# Entrega 9 — Modelo conceitual e design centrado na comunicação

**Data:** 25/11/2026  
**Status:** 🟩 concluída  
**Responsabilidade:** soluções individuais, com consolidação da equipe para mapa de objetivos e esquema de signos.

## Objetivo da atividade

Passar do cenário de problema para uma concepção da interação, explicitando objetivos, tópicos de conversa, falas e signos que a interface deverá comunicar/manipular.

## Transformando resultados técnicos em conceitos compreensíveis

Em TCCs algorítmicos ou orientados a dados, esta entrega deve evitar que a interface exponha apenas estruturas internas do código. Identifique os **conceitos e signos que fazem sentido para o usuário**.

Exemplos:

- `query plan`, custo estimado, recomendação e impacto para um DBA;
- modelo, dataset, versão, execução e métrica para engenheiro de IA;
- período, indicador, grupo, tendência e filtro para gestor/analista;
- alerta, severidade, evidência, responsável e status para analista de segurança.

Se um termo técnico for necessário, modele como será comunicado, explicado e relacionado à tarefa.

Dashboards, relatórios, filtros e CRUDs devem aparecer no modelo conceitual por meio dos **objetivos, signos e conversas** que justificam sua existência.

## 1. Cenários de interação

Para cada cenário de problema, produza uma versão em que a solução já pode ser descrita. **Destaque claramente o texto alterado** em relação ao cenário original.

[F] A [Entrega 6, seções 4–5](06_prototipacao_papel.md) registra a entrevista final de 16/11/2026 com U01 e duas rodadas em papel. A01/R01 sustentam a proposta P07, de preservação do par; A02/R02, a proposta P03-R1, de falha e recuperação no modo atual. A03/A04 orientam manter o envio por cartão e a apresentação dos indicadores, com reavaliação da expectativa de envio e da compreensão. P07/P03-R1 continuam não implementadas.

[H] Os cenários abaixo aplicam essas decisões a C01–C04. A [Entrega 7](07_coleta_dados.md) conclui os instrumentos I01–I04, cuja aplicação ainda é futura; seus cartões orientam a investigação do vocabulário, sem validar os agrupamentos aqui propostos. A [Entrega 8](08_engenharia_usabilidade.md) define UT01–UT04 e MU01–MU04 para avaliar a interação posteriormente. H01/H02 e L07-01/02 permanecem abertas.

### CI01 — Conferir a dedução antes de citar

**Autor(a):** Pedro Henrique Correia de Oliveira — 22.222.009-7  
**Origem:** cenário problema [C01](04_cenarios_problema.md)

[H] Cenário de design, sem observação humana. Contexto e critérios herdados do cenário refinado; intervenções da solução destacadas em negrito.

Mariana precisa validar a mesma dedução de cinética enzimática e transdução de sinal em GPCR para o capítulo da tese. Está no laboratório compartilhado com seu notebook. A reunião de acompanhamento é no dia seguinte; mantém os dois artigos e o caderno de cálculo como referências.

**[INTERVENÇÃO: Ela informa a questão e suas cinco restrições ao harness, confere a configuração e solicita uma resolução. O sistema comunica o andamento e disponibiliza etapas, verificações e síntese. Mariana pode interromper a execução se necessário. Ao receber a resposta, consulta o conteúdo da etapa que usa a constante e o compara com `Ki = 0,4 nM`, as unidades e o artigo. O sistema apresenta o registro disponível, sem afirmar que ele prova o raciocínio interno ou a correção científica.]**

**[INTERVENÇÃO: Se a etapa usar `Ka` sem justificar a mudança, Mariana identifica a divergência e deixa a dedução pendente; se não houver dados suficientes, o sistema não transforma ausência em aprovação. Em falha, ela pode repetir a mesma pergunta ou encerrar. A interface facilita localizar o trecho, mas a reconstrução no caderno e a discussão da aproximação com o orientador continuam necessárias.]** Não se pressupõe que a dedução será aceita para citação.

### Diferenças relevantes

| Alteração | Por que foi necessária | Evidência/artefato que justifica |
|---|---|---|
| Solicitar e inspecionar uma resolução | Tornar localizável a premissa sem substituir a conferência externa | C01/T01; R01/R04; Entrega 6: P01–P06, A04/Q6 e R03; Entrega 8: UT01, MU01/MU03/MU04 |

### CI02 — Relacionar verificação e consumo ao parecer

**Autor(a):** Vitor Monteiro Vianna — 22.223.085-6  
**Origem:** cenário problema [C02](04_cenarios_problema.md)

[H] Cenário de design, sem observação humana. Contexto e critérios herdados do cenário refinado; intervenções da solução destacadas em negrito.

Carlos prepara o parecer técnico sobre modelos de LLM para um cliente financeiro, usando um caso fictício de análise preliminar de crédito. A certidão está vencida, e a regra fictícia exige certidão negativa válida. A reunião é no dia seguinte; consumo e tarifas precisam ser relacionados ao caso, sem dados de clientes.

**[INTERVENÇÃO: Carlos submete ao harness o enunciado e as regras fictícias após conferir a configuração. O sistema comunica a execução e permite consultar as verificações, o conteúdo de cada etapa e o total de tokens disponível. Ele procura se a recomendação enfrentou a validade da certidão e confronta a resposta com a regra do caso. O indicador aprovado expressa somente o registro da verificação, sem certificar conformidade.]**

**[INTERVENÇÃO: Carlos distingue o contexto de uma etapa do consumo total da execução. Se faltarem entrada/saída por chamada ou tarifas, registra na planilha que o custo por caso permanece indisponível; o sistema não preenche dinheiro com base apenas em tokens. Pode recuperar uma falha ou interromper. Redige o parecer técnico externo apenas com o que consegue justificar, mantendo pendente a recomendação quando faltar dado.]** O sistema não decide crédito nem produz o parecer por ele.

### Diferenças relevantes

| Alteração | Por que foi necessária | Evidência/artefato que justifica |
|---|---|---|
| Consultar etapa e metadados com alcance explícito | Separar conferência da regra e estimativa monetária | C02/T02; R02/R04; Entrega 6: P04/P05 e A04/Q7; Entrega 7: L07-02; Entrega 8: UT04, MU01/MU03/MU04 |

### CI03 — Comparar um par em condições equivalentes

**Autor(a):** Pedro Henrique Satoru Lima Takahashi — 22.123.019-6  
**Origem:** cenário problema [C03](04_cenarios_problema.md)

[H] Cenário de design, sem observação humana. Contexto e critérios herdados do cenário refinado; intervenções da solução destacadas em negrito.

Lucas deseja avaliar a decomposição e autocrítica frente à inferência direta em um conjunto de questões lógicas de estilo MMLU, com Llama 3.1 8B local. Seleciona um caso do conjunto e mantém a referência comentada para decidir o próximo experimento, mesmo sem vantagem de um fluxo.

**[INTERVENÇÃO: Na proposta de IHC P07, informa a pergunta uma única vez e confere modelo e parâmetros. Solicita os dois fluxos em sequência com a configuração mantida. O sistema identifica qual resposta é Direto e qual é Ralph, preserva a primeira enquanto aguarda a segunda e informa se um dos resultados estiver indisponível. Lucas confronta ambas com a referência; no caso selecionado, ambas coincidem com ela, preservando o desfecho de C03. Respostas iguais também são resultado útil.]**

**[INTERVENÇÃO: Lucas pode inspecionar uma etapa Ralph, consultar o contexto disponível e voltar ao mesmo par sem nova execução. Se a segunda chamada falhar, a primeira permanece disponível e a tentativa reutiliza a entrada/configuração. Se alterar pergunta ou parâmetros, deve iniciar outro par, sem misturar condições. Diante de uma etapa que classifique 6 como primo, investiga a correção posterior sem atribuir causa ao histórico apenas pela proximidade temporal.]** Decide o próximo teste e registra limitações; não conclui superioridade geral a partir deste caso.

### Diferenças relevantes

| Alteração | Por que foi necessária | Evidência/artefato que justifica |
|---|---|---|
| Preservar e identificar o par na sessão | Remover reconstrução manual da entrada e associação de respostas | C03/T03; R02/R03; Entrega 6: A01/Q3–Q4, R01/R03 e P07, proposta não implementada; Entrega 8: UT02, MU01/MU02/MU03 |

### CI04 — Reconstruir a interseção de condições

**Autor(a):** Hugo Emílio Nomura — 22.123.051-9  
**Origem:** cenário problema [C04](04_cenarios_problema.md)

[H] Cenário de design, sem observação humana. Contexto e critérios herdados do cenário refinado; intervenções da solução destacadas em negrito.

Beatriz estuda à noite para a mesma prova de Matemática Discreta e Teoria dos Grafos no quarto, usando o notebook de 14 polegadas. Está cansada após estágio e aulas. Sua dúvida é exigir que todas as propriedades valham para o mesmo elemento; precisa explicar a solução sem copiar o chat.

**[INTERVENÇÃO: Ela submete ao harness o subitem com `A = {2, 4, 6}`: elementos primos, pares e estritamente maiores que 2 ao mesmo tempo. Mantém as alternativas originais A: `{2,4,6}`; B: `{2}`; C: `{4,6}`; D: `∅`. O sistema comunica o andamento, a síntese e as etapas disponíveis. Beatriz solicita o trecho sobre o número 2 e confere cada condição com o caderno e os slides.]**

**[INTERVENÇÃO: Mesmo que uma verificação apareça aprovada, Beatriz reconstrói os três subconjuntos e a interseção vazia, identificando D. Se a explicação não enfrentar a desigualdade ou não houver conteúdo suficiente, mantém a dúvida e a leva ao monitor. Se houver falha, retoma a mesma entrada ou encerra. A interface ajuda a localizar a explicação, mas não demonstra que ela aprendeu a resolver uma variação.]** A decisão de aproveitar a resposta permanece dela.

### Diferenças relevantes

| Alteração | Por que foi necessária | Evidência/artefato que justifica |
|---|---|---|
| Localizar a condição e confrontar com referência | Apoiar explicação própria sem prometer aprendizagem | C04/T04; R01/R04; Entrega 6: P04/P05, A04/Q6 e R03; Entrega 8: UT01, MU01/MU03/MU04; alternativas preservadas de C04 |

## 2. Design centrado na comunicação

**Nome do cenário:** CI01

| Tópico > subtópico | Falas e signos envolvidos | Intenção/efeito esperado |
|---|---|---|
| Conferir dedução | `U: Quero conferir esta premissa antes de citar.` / `D: Informe pergunta e condições.` S01 | O01: preservar o objetivo científico |
| > executar e acompanhar | `U: Resolva com esta configuração.` / `D: Execução em andamento; pode interromper.` S01–S04 | O05/O06: comunicar estado e controle |
| > conferir a premissa | `U: Quero examinar a etapa que usa a constante.` / `D: Eis conteúdo, critério e resposta disponíveis.` S05–S08 | O07: localizar a possível divergência |
| > decidir o aproveitamento | `U: Vou confrontar com meu artigo e deixar pendente o que não justificar.` / `D: O indicador registra uma verificação automática do critério.` S05/S07 | O01: decisão humana com referência externa |

**Nome do cenário:** CI02

| Tópico > subtópico | Falas e signos envolvidos | Intenção/efeito esperado |
|---|---|---|
| Justificar avaliação técnica | `U: Preciso conferir a regra e os dados de consumo.` / `D: Informe o caso fictício e a configuração.` S01–S03 | O02: produzir parecer fora do sistema |
| > executar e acompanhar | `U: Execute o caso; quero acompanhar e poder interromper.` / `D: A execução está em andamento; você pode cancelá-la.` S04 | O05/O06: preparar e controlar a execução |
| > conferir regra | `U: Onde a validade foi considerada?` / `D: Eis as etapas, verificações e síntese disponíveis.` S05–S08 | O07: não certificar conformidade |
| > interpretar consumo | `U: A que se refere cada valor?` / `D: Contexto é da etapa; Total refere-se ao consumo informado da execução.` S08/S09 | O08: separar escopos |
| > decidir continuidade | `U: Faltam tarifas/dados por chamada, então o custo fica pendente.` / `D: O total está em tokens; a estimativa monetária requer dados externos.` S09 | O02: reconhecer a lacuna antes do parecer |

**Nome do cenário:** CI03

| Tópico > subtópico | Falas e signos envolvidos | Intenção/efeito esperado |
|---|---|---|
| Comparar um par | `U: Quero comparar esta pergunta nas mesmas condições.` / `D: Manterei a entrada e configuração para os dois fluxos nesta proposta.` S01–S03/S10 | O03: par comparável na sessão |
| > obter as respostas | `U: Execute o primeiro e depois o outro fluxo.` / `D: Primeiro resultado preservado; segundo aguardando ou disponível.` S04/S05/S10 | O05/O06: não exigir redigitação |
| > inspecionar e retornar | `U: Quero ver esta etapa Ralph e voltar ao par.` / `D: Eis o detalhe; as duas respostas continuam associadas.` S06–S10 | O07/O08: investigar sem destruir o par |
| > decidir o próximo teste | `U: As duas respostas coincidem com a referência; vou registrar limites e decidir o que repetir.` / `D: O par e os registros disponíveis continuam associados.` S05/S10 | O03: comparação útil mesmo sem divergência |
| > recuperar falha | `D: Este fluxo falhou; a primeira resposta está mantida e você pode tentar de novo.` / `U: Repita o fluxo indisponível com a mesma entrada.` S04/S11/S12 | O06: ruptura recuperável, conforme P07/P03-R1 |

**Nome do cenário:** CI04

| Tópico > subtópico | Falas e signos envolvidos | Intenção/efeito esperado |
|---|---|---|
| Compreender resolução | `U: Preciso entender por que nenhum elemento satisfaz as três condições.` / `D: Informe questão e condições.` S01 | O04: compreender para explicar |
| > acompanhar | `U: Resolva com esta configuração.` / `D: Execução em andamento; etapas disponíveis.` S01–S04 | O05/O06: estado explícito |
| > conferir explicação | `U: Quero examinar a condição maior que 2.` / `D: Eis conteúdo da etapa e a verificação registrada.` S05–S08 | O07: localizar condição sem garantir aprendizagem |
| > decidir o próximo passo | `U: Vou reconstruir no caderno; se não conseguir, levarei a dúvida ao monitor.` / `D: A resposta e o registro da verificação estão disponíveis para consulta.` S05/S07 | O04: aceitar dúvida como desfecho válido |

Nos quatro cenários, O06 inclui a conversa transversal de recuperação: `D: A execução falhou; você pode tentar de novo com a mesma entrada.` / `U: Quero repetir ou encerrar.` (S04/S11/S12). Na base, a falha e a tentativa estão no Chat (P06); P03-R1 propõe oferecê-las também no Gráfico, sem troca de modo. Cancelamento é uma decisão distinta: `U: Quero interromper.` / `D: Execução cancelada; você pode executar de novo.` Não apresentar espera ou saída parcial como conclusão.

**Convenção:** `U` = usuário; `D` = preposto do designer/sistema, conforme a abordagem de Engenharia Semiótica adotada na disciplina.

## 3. Mapa de objetivos

Cada integrante apresenta seu mapa e a equipe cria um **mapa consolidado**, eliminando duplicidades e resolvendo conflitos de nomenclatura.

![Mapa consolidado](../assets/09_modelo_conceitual/mapa_objetivos.png)

[Fonte editável consolidada](../assets/09_modelo_conceitual/mapa_objetivos.svg). Mapas individuais: [A01 — Pedro Correia](../assets/09_modelo_conceitual/mapa_a01.png) ([SVG](../assets/09_modelo_conceitual/mapa_a01.svg)); [A02 — Vitor Vianna](../assets/09_modelo_conceitual/mapa_a02.png) ([SVG](../assets/09_modelo_conceitual/mapa_a02.svg)); [A03 — Pedro Satoru](../assets/09_modelo_conceitual/mapa_a03.png) ([SVG](../assets/09_modelo_conceitual/mapa_a03.svg)); [A04 — Hugo Nomura](../assets/09_modelo_conceitual/mapa_a04.png) ([SVG](../assets/09_modelo_conceitual/mapa_a04.svg)). Nomes completos e matrículas constam nos mapas e em CI01–CI04.

O consolidado mantém O01–O04 como objetivos distintos das personas; unifica O05–O07, presentes nos quatro mapas, e O08, compartilhado por A02/A03. As setas indicam quais meios apoiam cada objetivo, sem impor ordem de execução. A distinção entre contexto da etapa e consumo total é mantida em um único O08; a preservação do par pertence a O03/S10. [H] Os objetivos e agrupamentos são decisões de design: a consolidação documental está concluída, sem representar validação dos perfis ou dos nomes pelos participantes de I01–I04.

### Dicionário de objetivos

| ID | Objetivo | Persona(s) | Cenário(s) | Prioridade |
|---|---|---|---|---|
| O01 | Conferir premissas antes de citar | P01 | CI01 | alta |
| O02 | Justificar continuidade da avaliação técnica | P02 | CI02 | média; público secundário |
| O03 | Comparar respostas e decidir o próximo teste | P03 | CI03 | alta |
| O04 | Reconstruir uma resolução ou localizar a dúvida | P04 | CI04 | alta |
| O05 | Formular pergunta e conferir configuração | P01–P04 | CI01–CI04 | alta |
| O06 | Acompanhar, interromper e recuperar execução | P01–P04 | CI01–CI04 | alta |
| O07 | Conferir etapa, critério e resposta com referência | P01–P04 | CI01–CI04 | alta |
| O08 | Interpretar contexto e consumo disponíveis | P02/P03 | CI02/CI03 | média |

## 4. Esquema conceitual de signos

Consolide as informações em **uma tabela única**.

| Grupo | Signo | Origem | Observações/semântica | Tipo de conteúdo | Restrição | Valor padrão | Prevenção | Recuperação |
|---|---|---|---|---|---|---|---|---|
| Entrada | S01 — pergunta e condições | usuário | Enunciado a resolver; não confundir com nova execução | texto | não vazio; sem dados privados | vazio | PP: orientar conteúdo; PA: bloquear envio vazio | RA: manter texto e solicitar correção |
| Execução | S02 — fluxo | domínio / usuário | Inferência Simples (Direto) ou Ralph Loop Adaptado; com pergunta válida, escolher o fluxo já envia; com campo vazio, apenas seleciona | enumeração | um fluxo por tentativa; no par, manter pergunta/configuração | último fluxo salvo; sem preferência, padrão da aplicação | PP: descrições dos fluxos; expectativa de envio será reavaliada (A03) | RA: corrigir escolha antes de executar; mudança de condições inicia outro par |
| Execução | S03 — configuração | usuário / catálogo do sistema | Modelo/provedor, máximo de tokens por sessão e temperatura | seleções e números | modelo disponível; tokens inteiros ≥ 1, até o limite informado pelo serviço; temperatura 0–1, passo 0,1 | configuração salva; na ausência, padrões configurados da aplicação | PP: alcance por sessão; PA: limitar valores | RA: restaurar padrões ou corrigir campo |
| Andamento | S04 — estado da execução | sistema | Sem execução, aguardando, executando, concluída, falhou ou cancelada | estado e texto | cancelada não é falha nem resposta conferida | sem execução | PP: texto além de cor; PA: impedir reenvio ocupado, permitindo preparar texto | RA: S12 após falha/cancelamento; no Gráfico, falha recuperável é proposta P03-R1 |
| Resultado | S05 — resposta final | sistema | Saída gerada para pergunta/configuração; conferir fora do sistema | texto formatado | ausência ≠ sucesso; não certifica correção | indisponível | PP: distinguir parcial de final | RA: nova tentativa ou deixar pendente |
| Inspeção | S06 — etapa | sistema | Registro de uma fase/tarefa/tentativa; conteúdo disponível, não raciocínio integral | texto e identificador | vinculada à execução Ralph; consultar e retornar não reexecuta nem desfaz o par proposto | nenhuma selecionada | PP: rótulo/identificação da etapa | RA: se o conteúdo faltar, informar indisponibilidade e permitir retorno à execução |
| Inspeção | S07 — verificação do critério | sistema | Critério e resultado registrados automaticamente; não garantia de verdade | texto, ✓/✗ e estado | sem critério/dado não preencher aprovação | não informado | PP: expor critério e limite do indicador; texto além de cor | RA: consultar conteúdo disponível; CE: sem registro suficiente, conferir com referência externa |
| Metadados | S08 — contexto da etapa | sistema | Identificação/tamanho disponibilizado para a etapa, sem acesso integral garantido | ID e contagem quando informados | não confundir contexto da etapa com total de consumo | não informado | PP: unidade e alcance | CE: informar dado ausente; não inferir conteúdo ou causa de erro a partir da contagem |
| Metadados | S09 — total de tokens | sistema | Consumo informado da execução; não dinheiro | contagem | sem tarifa ou consumo detalhado não calcular custo do caso; ausente não equivale a zero | não informado | PP: unidade tokens e alcance | CE: se faltarem dados para dinheiro, manter estimativa pendente e indicar necessidade de consumo por chamada e tarifas externas |
| Comparação | S10 — par de respostas | sistema / proposta de IHC | Duas respostas rotuladas para mesma pergunta/configuração na sessão | par associado | não misturar execuções se mudar condições | primeiro/segundo ainda não executados | PP: rótulos e configuração comum | RA: preservar disponível e repetir só indisponível |
| Ruptura | S11 — falha | sistema | Execução interrompida por erro, com descrição legível | mensagem | não usar dado parcial como final | sem falha | PP: distinguir espera e cancelamento | RA: mensagem e S12 no Chat da base; também no Gráfico pela proposta P03-R1 |
| Ruptura | S12 — nova tentativa | usuário / sistema | Reutiliza a última pergunta/configuração; não promete correção | ação | após falha, Tentar de novo; após cancelamento, Executar de novo; no par proposto, repetir só o fluxo indisponível | não aplicável | PA: bloquear duplicação enquanto ocupado | RA: repetir ou encerrar; P07 preserva a resposta já disponível |

### Regras para os signos

- Use o vocabulário do domínio do usuário.
- Evite duplicar o mesmo conceito com nomes diferentes.
- Diferencie informação fornecida pelo usuário, produzida pelo sistema e derivada do domínio.
- Registre prevenção e recuperação apenas quando fizer sentido; explique as siglas usadas.

PP = prevenção passiva; PA = prevenção ativa; AL = prevenção apoiada (alerta com decisão informada); RA = recuperação apoiada; CE = captura de erro sem recuperação pela própria interface. AL não é usado sem uma situação que exija decisão informada. CE identifica lacunas que os dados disponíveis não resolvem; não promete um cálculo ou conteúdo ausente. A tabela especifica o design a avaliar, preservando a base e identificando as propostas P07/P03-R1.

## Síntese

Quais objetivos/tópicos/signos deverão necessariamente aparecer nos diagramas MoLIC?

O01/O04 exigem conversa de conferência (S01/S03–S08); O02 acrescenta alcance de consumo (S09); O03 exige identificação e preservação do par (S02/S10), conferência com a referência e retorno após inspecionar uma etapa. Todos compartilham entrada, andamento e recuperação (S01–S04/S11/S12), com falha, cancelamento, informação ausente e encerramento como alternativas. A conferência com artigo, planilha, gabarito ou caderno continua atividade humana externa, sem criar upload, histórico novo ou relatório no sistema.

[H] Para a avaliação prevista na [Entrega 8](08_engenharia_usabilidade.md), O01/O04/O07 alimentam UT01; O03, UT02; O06, UT03; O08, UT04. MU01 avaliará a conclusão dos percursos; MU02, a eficiência da comparação com par preservado; MU03, a satisfação pós-tarefa; MU04, a interpretação de S07–S09. A espera simulada de 10 s por fluxo é condição proposta na 8, sem ser duração real comunicada como garantia pelo modelo conceitual. As metas ainda não foram medidas.

[H] I01/I02 da [Entrega 7](07_coleta_dados.md) investigarão termos, expectativa de envio, critérios e consumo; I03, a comparação na rotina; I04, os agrupamentos e nomes. K01–K09 correspondem a S01/S03–S09 (modelo e parâmetros reunidos em S03), K11 ao outro resultado de S10 e K12 a S11/S12. K10 é a referência externa de conferência, sem armazenamento proposto. Resultados futuros poderão rever nomes e agrupamentos antes de propagá-los aos diagramas MoLIC e ao protótipo; H01/H02 não são encerradas por esta modelagem.

## Checklist

- [x] Cenários de interação mostram alterações em relação aos cenários de problema.
- [x] Cada solução individual identifica autor e cenário de origem.
- [x] Tópicos/falas/signos são coerentes com objetivos do usuário.
- [x] Mapas individuais foram consolidados.
- [x] O esquema de signos está em uma tabela única e sem duplicações conceituais.
- [x] Nomes de objetivos/signos serão reutilizados na Entrega 10.
- [x] Em TCC técnico, signos representam conceitos do domínio compreensíveis ao usuário, não apenas variáveis/estruturas internas.
- [x] Padrões como dashboard, relatório, filtros, administração e CRUD possuem objetivos e signos correspondentes.
- [x] A interface comunica não só o resultado técnico, mas também seu significado para a tarefa.
