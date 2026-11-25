# Entrega 8 — Ciclo de vida e engenharia de usabilidade

**Data:** 25/11/2026  
**Status:** 🟩 concluída  
**Responsabilidade:** 1 solução por equipe

## Objetivo da atividade

Transformar o conhecimento acumulado sobre usuários, tarefas, plataforma e contexto em princípios e **metas de usabilidade verificáveis**, mantendo o caráter iterativo do projeto.

## Delimitação do sistema interativo

Antes das características da plataforma, separe:

| Camada | O que pertence ao projeto | O que será avaliado em IHC |
|---|---|---|
| contribuição técnica do TCC | [F] Harness de orquestração Ralph e inferência direta; investigação técnica de qualidade em MMLU/GPQA | desempenho técnico não é substituído pelo teste de IHC |
| camada de interação da disciplina | [F] Pergunta/configuração, acompanhamento Gráfico/Chat e inspeção de etapa representados na Entrega 6; [H] comparação na sessão (P07) e recuperação no Gráfico (P03-R1), ainda não implementadas | compreensão, eficácia, eficiência, satisfação, erros, acessibilidade etc. |
| integrações/dados simulados | [F] Exercício, gabarito, respostas e falha apresentados em papel na Entrega 6, sem chamada a modelo; [H] manter dados públicos/fictícios na avaliação futura | Localização, compreensão, comparação e recuperação; o exercício não valida conteúdo científico/profissional, acurácia, latência real ou economia do harness |

Em um protótipo de disciplina, é aceitável simular processamento ou resultados quando a implementação técnica não estiver integrada, desde que isso seja declarado e a simulação seja suficiente para avaliar a interação.

## 1. Características da plataforma

| Característica | Descrição | Consequência para IHC |
|---|---|---|
| Software | [F] Front web do projeto, revisão b1b95cc, inspecionado em código; Entrega 6 representa home, configuração, Gráfico/Chat e detalhe | Manter nomes, hierarquia e comportamentos da base; avaliar P07/P03-R1 separadamente |
| Hardware/dispositivos | [H] Notebook/desktop com navegador, teclado e mouse; referência de protótipo 1440 × 900 | Conferir rolagem e detalhe lateral em 1366 × 768; uso móvel fora deste teste |
| Capacidades | [F] Cartão envia com pergunta preenchida e apenas seleciona com campo vazio; configuração compartilhada, Gráfico/Chat, detalhe, cancelamento e nova tentativa no Chat; [H] P07 coordena o par e P03-R1 leva a recuperação ao Gráfico | Preservar o envio por cartão, reavaliando a expectativa de A03; trocar visualização sem reexecutar e distinguir capacidades atuais das propostas |
| Restrições | [F] Registros de etapas não são acesso integral ao raciocínio; contexto e tokens não comprovam correção; [H] par mantido é extensão de IHC | Não prometer transparência causal, vantagem de um fluxo nem preço por caso |
| Conectividade/latência | [F] Inferência depende de serviços; não executados nesta revisão. [H] Para a avaliação futura, propõe-se espera simulada fixa de 10 s por fluxo | Sinalizar espera e permitir cancelar; recuperação no Gráfico depende de P03-R1. Os 10 s são condição proposta, não tempo observado na Entrega 6 |
| Segurança/privacidade | [H] Questões fictícias/públicas sem contas reais; Entrega 7 prevê notas e, em I02, gravação de tela e áudio mediante aceite | Separar aceite e registros; acesso restrito à equipe/docente, síntese anonimizada e descarte em até 90 dias após a avaliação final, conforme o termo; sem segredos nos prompts |
| Volume de dados/histórico | [H] Uma pergunta e um par de respostas na sessão do teste; histórico geral fora do recorte | Não acrescentar busca/filtros/CRUD; preservar o par ao inspecionar detalhe |
| Tempo de processamento | [H] Mesma espera simulada para todos; duração real de inferência desconhecida | Tempo da tarefa avalia interação sob cenário controlado; não vira benchmark técnico |
| Papéis/permissões | [H] Um usuário consultando a sessão; não há administração de perfis no recorte | Sem login ou permissões artificiais; restrição de acesso às notas é procedimento da equipe |

## 2. Princípios gerais do projeto

Inclua apenas normas, leis, padrões e princípios realmente relevantes, explicando **como** afetam o projeto. Não transforme esta seção em lista de links.

| Princípio/norma | Aplicabilidade ao contexto | Decisão/requisito decorrente | Fonte |
|---|---|---|---|
| Contexto de uso | [H] Mariana retoma a conferência após interrupções no laboratório; Lucas compara execuções; Beatriz alterna materiais sob cansaço; Carlos compartilha a tela em reuniões | Preservar pergunta, resposta e retorno à etapa; oferecer síntese e detalhe, texto legível e teclado; confirmar as rotinas pelos instrumentos I01–I04 | Entregas 1/3; [contexto e personas](03_personas_contexto_jornada.md) e [coleta planejada](07_coleta_dados.md) |
| LGPD, se aplicável | Coleta acadêmica pode conter identificação e voz; a exceção acadêmica remete aos arts. 7º e 11 | Minimizar dados, obter aceite antes de teste/gravações, permitir interrupção e retirada por código até anonimização; aplicar acesso e descarte previstos na Entrega 7 | [Lei 13.709, art. 4º, II, b; arts. 7º e 11](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm); [termo previsto](../instrumentos/termo_consentimento_modelo.md) |
| Acessibilidade | Interface Web com texto, controles e painéis | Projetar contraste de texto 4,5:1 (3:1 para texto grande), foco visível e teclado; status não só por cor; avaliar no protótipo e depois na implementação | [WCAG 2.2, critérios 1.4.3, 1.4.1, 2.1.1 e 2.4.7](https://www.w3.org/TR/WCAG22/) |
| Feedback e recuperação | [F] A01/A02 da Entrega 6: dificuldade de recompor o par e de reconhecer a falha no Gráfico | [H] P07 preserva pergunta/configuração e primeira resposta; P03-R1 explicita falha e Tentar de novo no modo atual, distinguindo cancelamento e espera | [Entrega 6, seções 4–5](06_prototipacao_papel.md); processos de IHC, Parte A+B, p. 7: design iterativo; Parte C, pp. 11–12: protótipos e simulação |

## 3. Metas de usabilidade

Usabilidade deve ser discutida **no contexto de uso**. Metas quantitativas devem dizer o que será medido, em qual tarefa, com qual população e qual limite será considerado aceitável.

### 3.1 Metas qualitativas

| Meta | Para quem/tarefa | Evidência desejada | Justificativa |
|---|---|---|---|
| Compreender o que uma verificação significa | P01/P04, T01/T04 | Pessoa explica que ✓ registra verificação automática e ainda confronta as condições com referência | A04/Q6 e R03 da Entrega 6 orientam a meta; H02 permanece aberta |
| Comparar mantendo condições equivalentes | P03, T03 | Localiza as duas respostas rotuladas sem redigitar nem perder a primeira, confere com a referência e retorna ao par após inspecionar a etapa | P07 responde a A01/Q3–Q4 e R01; I02/I03 da Entrega 7 aprofundarão a investigação |
| Recuperar-se sem reconstruir a entrada | Todos, falha comum às tarefas | Distingue falha de espera/cancelamento e retoma a mesma pergunta no modo atual | A02/Q5 e R02 motivam P03-R1; P06 é a recuperação da base no Chat |
| Interpretar consumo com alcance definido | P02 secundária/P03, T02/T03 | Diferencia contexto da etapa, total de tokens e dado externo necessário para dinheiro | A04/Q7 e L07-02; não equiparar unidade técnica e custo |
| Prever o efeito do comando de envio | P01–P04, início de T01–T04 | Antes de agir, explica o que espera do cartão com a pergunta preenchida; observar se ocorre envio não pretendido | A03/Q2 registra expectativa de seleção, sem envio involuntário observado; manter o comportamento e reavaliar por I02/R2 |

### 3.2 Metas quantitativas

[H] As metas abaixo são limites formativos propostos, ainda sem medição. Para a observação final, planejam-se quatro adultos externos à equipe, conforme a quantidade do modelo da Entrega 14, com atividade recente pertinente aos perfis P01/P03/P04 e P02 quando acessível. A composição e eventual uso de participante proxy serão definidos no planejamento, com justificativa e limitação. Essa amostra é distinta da meta exploratória de ao menos um participante por técnica na Entrega 7; U01 da Entrega 6 não é contado como aplicação dos novos instrumentos nem como participante final.

[H] Recortes de teste a detalhar na Entrega 12: **UT01 (T01/T04)** — enviar a pergunta, localizar resposta/etapa e conferir as condições com a referência; **UT02 (T03)** — obter e consultar o par com entrada/configuração mantidas, confrontar a referência, inspecionar uma etapa e retornar ao par preservado; **UT03 (recuperação transversal a T01–T04)** — reconhecer a falha e tentar de novo com a mesma entrada/configuração no modo atual; **UT04 (T02/T03)** — localizar Contexto/Total e explicar seu alcance e a informação externa necessária para dinheiro. UT02 e a recuperação no Gráfico de UT03 requerem as propostas P07/P03-R1; registros da base e das propostas serão separados, conforme I02. O exercício da Entrega 6 avalia esse recorte de interação, sem validar a análise científica ou financeira das personas.

| ID | Dimensão | Métrica | Tarefa/escopo | Meta | Como medir | Justificativa |
|---|---|---|---|---|---|---|
| MU01 | eficácia | taxa de conclusão sem ajuda | UT01–UT04; quatro adultos dos perfis indicados acima | ≥ 75% por tarefa (≥ 3/4), com ao menos quatro tentativas válidas por tarefa/versão | sucessos totais sem ajuda / primeiras tentativas válidas; sucesso exige o resultado descrito para cada UT; registrar parcial, falha, erros e ajudas separadamente | [H] Prioriza conferência, comparação e recuperação de A01/A02; falha crítica exige revisão mesmo com média geral alta |
| MU02 | eficiência | tempo mediano | UT02/T03; mesma população, versão e espera simulada de 10 s por fluxo | ≤ 180 s e pelo menos 3 conclusões totais sem ajuda | cronômetro do fim da leitura da tarefa ao término da comparação e retorno ao par; incluir espera; descontar apenas interrupções externas e sondagens da entrevista, anotadas | [H] Três minutos são orçamento local para a comparação curta de A01; não derivam de tempo medido com U01 nem estimam inferência real |
| MU03 | satisfação | escala pós-tarefa | UT01–UT04; mesma população; 1 muito insatisfeito, 7 muito satisfeito | mediana ≥ 5 por tarefa, com respostas válidas de pelo menos 3 pessoas | perguntar após cada tarefa, inclusive parcial/falha: “Quão satisfeito(a) você ficou com a realização desta tarefa?”; registrar valor, comentário e NR | [H] Meta local de satisfação; manter distribuição e n, sem alegar aplicação de escala validada; complementa I02/R9 |
| MU04 | compreensão | proporção de interpretações adequadas, por pergunta | Pós-UT01 (verificação) e pós-UT04 (consumo); mesma população | ≥ 75% em cada pergunta (≥ 3/4), com ao menos quatro respostas válidas por item | perguntar, antes de explicar: “O que a verificação permite concluir?” e “O que Contexto e Total informam e o que falta para estimar dinheiro?”; rubrica: ✓ não certifica a resposta; contexto da etapa difere do total e dinheiro exige preço e unidade de consumo | [H] A04/H02/L07-02; “não sei” conta como interpretação insuficiente; não mede domínio científico nem valida H02 sozinho |

Contar uma primeira tentativa por pessoa/tarefa/versão; conclusão com ajuda não é sucesso sem ajuda e abandono por dificuldade é falha. Interrupção externa que inviabilize a tarefa será registrada como tentativa inválida, com motivo. NR significa não respondido, sem substituição por zero. Informar numeradores, denominadores e tempos individuais; com menos registros que o mínimo de cada meta, declarar medição inconclusiva. As sondagens de I02 não devem ensinar o caminho nem a interpretação esperada durante a tentativa.

### 3.3 Priorização das metas (se exigida na disciplina)

Se o professor solicitar porcentagens que somem 100%, trate-as como **peso de prioridade**, não como métrica de usabilidade.

| Meta | Peso de prioridade | Justificativa |
|---|---:|---|
| MU01 | 40% | Completar a conferência e recuperar o fluxo é prioritário |
| MU02 | 25% | Comparação sem reconstrução de entrada |
| MU03 | 15% | Satisfação com a realização da tarefa |
| MU04 | 20% | Significado dos indicadores antes de aproveitar a resposta |
| **Total** | **100%** | |

## 4. Como o ciclo será iterado

Explique que artefatos serão revisitados após protótipos e avaliações.

[F] A entrevista final da [Entrega 6](06_prototipacao_papel.md), em 16/11/2026, incluiu duas rodadas com U01: base P01–P06 e revisão em papel de P07/P03-R1. A01/A02 motivaram as propostas; A03/A04 mantiveram envio por cartão e apresentação dos indicadores para reavaliação. A [Entrega 7](07_coleta_dados.md), concluída em 25/11/2026, finaliza o planejamento e os instrumentos I01–I04, cuja aplicação permanece futura. H01/H02 continuam abertas; o retorno formativo de um colega não comprova preferência por timeline, suficiência de indicadores ou adequação aos perfis profissionais.

[H] Adota-se a engenharia de usabilidade de Mayhew como organização iterativa: perfis, contexto e tarefas das Entregas 1–5 e coleta planejada na 7 alimentam plataforma/princípios/metas da 8; o protótipo e a entrevista da 6 já realimentaram essa análise. Modelo conceitual/signos (9), MoLIC (10) e protótipo (11) incorporarão as decisões pertinentes. A Entrega 12 detalhará tarefas, critérios, recrutamento, piloto e versão; a inspeção da 13 identificará problemas e a observação da 14 medirá MU01–MU04. A inspeção não fornece medidas de satisfação ou conclusão por usuários. A instalação/manutenção do produto real fica fora da execução acadêmica atual. Os pesos acima organizam prioridade local; não são taxas de sucesso.

Após a aplicação de I01–I04, revisar apenas os vínculos afetados em personas/cenários/tarefas e os rótulos/agrupamentos no modelo conceitual; depois, propagar às cenas MoLIC e ao protótipo. Se a avaliação indicar falha de recuperação, perda do par ou interpretação inadequada, rever respectivamente P03-R1, P07 ou os signos/explicações, registrando evidência e decisão na [RASTREABILIDADE](../RASTREABILIDADE.md). Reavaliar os fluxos afetados com versão e condições registradas. Não alterar retrospectivamente uma meta para acomodar o resultado; eventual ajuste no piloto deve ser justificado e datado antes da rodada avaliada. Preparar a aplicação conforme a Entrega 7 e o termo, incluindo confirmação dos perfis, contato institucional e armazenamento privado. Responsáveis: Equipe 18, identificada no README.

Fontes consultadas: IHC-FEI, Tópico 8, “Processos de Projeto de IHC”, `2524__CC8122-Processos-Parte1.pdf`, pp. 7–15, e `2525__CC8122-Processos-Parte2.pdf`, pp. 2–5, 8–12, 15–18 e 21–25; front em `AI-Harness-Beyond-Software-Engineering/apps/frontend/src/`, revisão b1b95cc, componentes HomePage, RalphView e RalphChatMode. Lei e WCAG consultadas nas fontes oficiais acima em 25/11/2026. Os três vídeos do Tópico 8 não puderam ser consultados nesta revisão por bloqueio de acesso; não são usados como evidência. A conclusão desta entrega corresponde à definição de plataforma, princípios, metas e iteração; não declara metas atingidas nem coleta executada.

## Checklist

- [x] Capacidades e restrições têm impacto de IHC explicitado.
- [x] Está claro o limite entre contribuição técnica do TCC e camada interativa da disciplina.
- [x] Resultados/processamento simulados no protótipo foram explicitados.
- [x] Metas de usabilidade avaliam a interação, não substituem métricas técnicas do TCC.
- [x] Normas/princípios estão contextualizados, não apenas copiados.
- [x] Metas quantitativas são mensuráveis e associadas a tarefas/público.
- [x] Eficácia, eficiência e satisfação são consideradas quando pertinentes.
- [x] Metas poderão ser verificadas nas Entregas 12–14.
