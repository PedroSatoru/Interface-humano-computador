# Entrega 6 — Prototipação em papel

**Data:** 08/11/2026  
**Revisão:** 25/11/2026  
**Status:** 🟩 concluída
**Responsabilidade:** 1 solução integrada por equipe

## Objetivo da atividade

Externalizar rapidamente ideias de interação em baixa fidelidade para explorar alternativas antes de investir em detalhes visuais. O valor da atividade está no **ciclo construir → simular → observar → revisar**, não na beleza do desenho.

**Autoria:** Equipe 18 — Pedro Henrique Correia de Oliveira (22.222.009-7), Vitor Monteiro Vianna (22.223.085-6), Pedro Henrique Satoru Lima Takahashi (22.123.019-6) e Hugo Emílio Nomura (22.123.051-9). Preservam-se as autorias dos modelos da Entrega 5.

## 1. Escopo do protótipo

**Personas:** P01 — Dra. Mariana Siqueira; P02 — Carlos Eduardo Prado; P03 — Lucas Zanin; P04 — Beatriz Fagundes. P01, P03 e P04 são primárias; P02 é secundária. Mariana é o foco do mapa e da jornada da Entrega 3, sem ser a única prioridade.  
**Cenários/tarefas cobertos:** C01/T01 e C04/T04 no percurso de envio, acompanhamento e conferência; C02/T02 na leitura de critérios/consumo; C03/T03 na comparação proposta com pergunta/modelo mantidos e duas respostas na sessão, seguida de inspeção de tokens/contexto.  
**Objetivos principais:** enviar uma pergunta, acompanhar as etapas recebidas, conferir critérios e consultar a resposta final e os metadados disponíveis; em T03, comparar as duas respostas com o gabarito/justificativa antes de decidir o próximo teste.

O protótipo representa a interface do projeto: entrada da pergunta, configuração de execução, acompanhamento em **Gráfico/Chat**, consulta da resposta e detalhe de etapa. As alterações de interação são apresentadas após a primeira rodada, na seção 5.

**[H]** H01 (preferência pela timeline) e H02 (compreensão dos indicadores) permanecem abertas.

**Base:** [Entregas 3](03_personas_contexto_jornada.md), [4](04_cenarios_problema.md), [5](05_analise_tarefas.md) e [matriz de rastreabilidade](../RASTREABILIDADE.md). Fontes locais: interface do projeto em `AI-Harness-Beyond-Software-Engineering/apps/frontend`

## 1.1 Possíveis famílias de interface

Escolha apenas o que for coerente com tarefas e cenários. Para TCCs técnicos, o protótipo pode explorar:

| Família de interface | Onde se encaixa | Por que se encaixa |
|---|---|---|
| **configuração/parametrização** | P02 — modelo, provedor, limite de tokens e temperatura | Prepara a execução e permite manter as mesmas condições na comparação de T03. |
| **entrada/seleção de dados** | P01 — pergunta e condições do enunciado | Permite formular e revisar o problema antes do envio em T01–T04. |
| **acompanhamento de execução** | P03 e P05 — fases, tarefas, tentativas e contexto | Permite acompanhar o processamento e localizar a etapa que precisa de conferência em T01–T04. |
| **relatório/resultados** | P04 e P05 — resposta final, critérios e detalhes da etapa | Apoia o confronto da resposta com premissas, regras e materiais de referência em T01, T02 e T04. |
| **comparação** | PF02 — revisão apresentada na seção 5, após a primeira rodada | Atende T03: consultar as duas respostas para a mesma pergunta/configuração e confrontá-las com a referência. |
| **alertas/ocorrências** | P06 — falha e nova tentativa; recuperação revisada na seção 5 | Permite reconhecer uma execução incompleta e decidir como continuar, sem confundir falha, cancelamento e conclusão. |

> Não desenhe todas essas telas por obrigação. O objetivo da baixa fidelidade é experimentar a **estrutura da interação** necessária para as tarefas priorizadas.

## 2. Fluxos escolhidos

| Fluxo | Tarefa/objetivo | Por que foi priorizado |
|---|---|---|
| PF01 | T01/T04 — inserir a pergunta, acompanhar as etapas, conferir condições e confrontar a resposta com fontes/anotações | Percurso de P01 e P04, ambas primárias na Entrega 3 revisada; abrange entrada, acompanhamento e conferência em Chat/Gráfico. |
| PF02 | T03 — inserir a pergunta uma vez, obter Inferência simples e Ralph com o mesmo modelo, confrontar ambas as respostas com o gabarito/justificativa e inspecionar uma etapa; T02 na leitura de critérios/consumo | Atende P03, também primária, e à comparação prevista nos modelos de T03; permite examinar a consulta das duas respostas e a inspeção de uma etapa. |

## 3. Telas e estados

- Numere as telas/estados (`P01`, `P02`...).
- Indique controles que mudam o estado.
- Mostre pelo menos caminhos principais e estados de erro/retorno relevantes.

**Primeira rodada — base anterior às alterações:** seis estados de baixa fidelidade (P01–P06) e um mapa da interação do projeto. As folhas de revisão ficam somente na seção 5 e não integram a primeira rodada. PNGs servem à exibição; os [SVGs editáveis/imprimíveis](../assets/06_prototipos/) têm os mesmos nomes-base. P01–P06 identificam folhas nesta seção; P01–P04 em outras entregas continuam identificando personas. P02 é um recorte da configuração da mesma home por rolagem; P03–P06 são variações/recortes da execução Ralph. Inferência Simples usa chat sem o interruptor Gráfico/Chat exclusivo de Ralph.

![Protótipo](../assets/06_prototipos/prototipo_fluxo_01.png)

*Figura 1 — Mapa da primeira rodada: apenas a base P01–P06, anterior às alterações de interação. Fonte: interface do projeto e tarefas da Entrega 5.*

| Estado | Conteúdo e controles | Transição | Relação com tarefas |
|---|---|---|---|
| P01 — Tela inicial | TCC Harness, pergunta com envio por ícone, cartões Inferência Simples/Ralph Loop Adaptado e configuração abaixo | Vazio: selecionar não envia; pergunta válida + cartão/Enviar mensagem → P03; rolar → P02 | Preparação de T01–T04, F01–F03 |
| P02 — Configuração na home | Provedor, Máximo de tokens por sessão, Temperatura, Restaurar padrões e catálogo com Modelo, Entrada/Saída (1M tokens), Contexto e Vazão | Selecionar linha/ajustar campo altera configuração; rolar de volta → P01; Restaurar padrões redefine escolhas | Modelo comum de T03; configuração de T01/T02; F02 |
| P03 — Ralph em execução | Gráfico por padrão sem preferência salva: fases, tarefas, contexto e resumo; alternância Chat e Cancelar execução; envio ocupado | Novos eventos atualizam; resposta disponível + Chat → P04; passo → P05; falha + Chat → P06; cancelar → aviso e Executar de novo | Acompanhamento de T01–T04, F04 |
| P04 — Resposta no Chat | Pergunta e passos em coluna; Resposta final destacada e metadados disponíveis; campo para nova pergunta | Gráfico + passo → P05; nova pergunta → P03, substituindo execução Ralph; TCC Harness → P01 | Conferência com fontes em T01/T04; critérios/consumo de T02 |
| P05 — Gráfico e detalhe de etapa | Trilha, faixas por tarefa, contexto e resumo; Detalhe do passo lateral com conteúdo e estatísticas | Fechar/Escape/fundo → Gráfico sem painel; Ver no Modo Chat → P04, localizado no passo; trocar modo não reexecuta | Critérios em T01/T02/T04, inspeção de T03; F04 |
| P06 — Falha e nova tentativa | Chat com a pergunta/etapas disponíveis, mensagem de falha, Detalhe técnico e Tentar de novo | Tentar de novo → P03 com última pergunta, sem redigitar; não tratar saída parcial como resultado conferido | Limite comum de falhas da Entrega 5 |

![P01 — home com pergunta e cartões de fluxo](../assets/06_prototipos/p01_inicio.png)

*Figura 2 — P01. A pergunta aparece antes dos cartões de fluxo e da configuração. Clicar num cartão com pergunta válida envia; com campo vazio, apenas seleciona.*

![P02 — configuração e catálogo na mesma home](../assets/06_prototipos/p02_configuracao.png)

*Figura 3 — P02. Recorte da configuração por rolagem. Linhas e valores são espaços reservados; não representam catálogo, preço ou limite recuperados do servidor.*

![P03 — acompanhamento Ralph no modo Gráfico](../assets/06_prototipos/p03_processamento.png)

*Figura 4 — P03. Fases, tarefas, contexto e resumo permitem acompanhar a execução e cancelá-la. O envio fica ocupado, mas o campo permite preparar texto.*

![P04 — passos e resposta final no modo Chat](../assets/06_prototipos/p04_resultado.png)

*Figura 5 — P04. Pergunta, etapas e resposta final aparecem na mesma coluna. O desenho mostra um recorte da rolagem.*

![P05 — gráfico com detalhe de etapa aberto](../assets/06_prototipos/p05_verificacao_contexto.png)

*Figura 6 — P05. O detalhe abre à direita; Fechar/Escape/fundo retornam ao gráfico. Ver no Modo Chat localiza o mesmo passo sem nova execução.*

![P06 — falha e tentativa com a mesma pergunta](../assets/06_prototipos/p06_erro.png)

*Figura 7 — P06. A ação Tentar de novo reaproveita a última pergunta. A falha é um estado apresentado no percurso em papel.*

Figuras 2–7: esboços de baixa fidelidade da interface do projeto `[F]`. Pergunta, resposta, critérios e campos reservados são materiais de apoio da entrevista, sem execução de inferência ou medições de desempenho técnico.

O exercício de apoio pergunta qual número entre 2, 4 e 6 é primo, par e maior que 2, com A) 2, B) 4, C) 6 e D) Nenhuma das anteriores. O gabarito é D: 2 é primo e par, mas não é maior que 2; 4 e 6 não são primos. Conteúdo de resposta/rejeição nas folhas é material do protótipo, sem inferência executada. A referência permite avaliar se uma condição foi considerada, sem presumir vantagem de um fluxo. Para T01/T02, o exemplo exercita apenas localização/conferência, sem validar conteúdo científico ou financeiro.

## 4. Simulação / walkthrough

Realize uma simulação com uma pessoa que não participou da elaboração dessas telas. Um colega pode ser usado **para essa iteração formativa**, mas isso não substitui os participantes finais da Entrega 14.

**Entrevista final — 16/11/2026. Participante: U01**, colega de classe da equipe. A sigla substitui a identificação nominal. A entrevista compreendeu duas rodadas: percurso da interface existente e análise das revisões propostas `[F]`. O colega é um perfil aproximado para interação acadêmica, sem representar automaticamente pesquisadores ou consultores.

**Primeira rodada — interface existente:** U01 começou pelas folhas P01–P06, com o exercício e a referência descritos acima. As propostas de revisão foram apresentadas apenas após essa rodada. As falas da entrevista foram:

| ID | Pergunta | Fala de U01 na entrevista `[F]` |
|---|---|---|
| Q1 | Como começaria e o que conferiria antes de enviar? | **U01:** “Eu escreveria a questão e procuraria confirmar qual modelo está selecionado.” |
| Q2 | O que espera que aconteça ao escolher o cartão com a pergunta preenchida? | **U01:** “Pensei que o cartão só selecionava o fluxo. Eu esperava apertar enviar depois.” |
| Q3 | Como obteria a resposta do outro fluxo nas mesmas condições? | **U01:** “Voltaria ao início. Eu queria reaproveitar a pergunta e o modelo, sem montar tudo outra vez.” |
| Q4 | O que precisa consultar para comparar? | **U01:** “Quero ver as duas respostas identificadas e conferir com o gabarito. O histórico ajuda, mas preciso saber quais formam o mesmo par.” |
| Q5 | Como reconheceria esta falha e continuaria? | **U01:** “No Gráfico vazio, eu poderia achar que ainda estava carregando. Procuraria um aviso e um botão para tentar de novo.” |
| Q6 | O que a verificação aprovada significa para aproveitar a resposta? | **U01:** “Eu ainda conferiria as condições do exercício. O aprovado pode valer só para aquela etapa.” |
| Q7 | O que Contexto e Total permitem concluir? | **U01:** “Não parecem ser o mesmo valor. Eu precisaria saber o alcance de cada campo. Só isso não diz quanto custou em dinheiro.” |
| Q8 | Que mudança ajudaria mais? | **U01:** “Reaproveitar a pergunta para comparar e ver a falha no mesmo lugar em que acompanho a execução.” |

**Síntese do percurso:** ao tentar comparar, U01 procurou reutilizar a pergunta e consultar a primeira resposta; na falha do Gráfico, procurou recuperação no modo atual. As falas Q3–Q5 motivaram a exploração das duas revisões. A seguir, os problemas são relacionados às decisões de interação.

| Observação | Tela/ação | Evidência | Consequência para o design |
|---|---|---|---|
| A01 `[F]` — comparar exige reconstruir o par | PF02/T03: obter Inferência Simples, voltar à home e tentar Ralph para a mesma pergunta/modelo | Q3/Q4: U01 procura a pergunta e a primeira resposta no percurso. Na interface, voltar à tela inicial não recompõe automaticamente a pergunta e o par de respostas. | Prioridade de revisão: preservar pergunta/configuração e identificar ambas as respostas durante a comparação. Definir proposta somente após esta rodada. |
| A02 `[F]` — falha pode parecer ausência de progresso | P03 no Gráfico, especialmente sem passos; localizar recuperação | Q5: U01 relata que poderia interpretar o Gráfico vazio como carregamento e procura aviso e nova tentativa. A recuperação está no Chat; no Gráfico, a ausência de passos pode dificultar reconhecer a falha. | Propor mensagem de falha e Tentar de novo também no Gráfico, mantendo a última pergunta e distinguindo cancelamento. |
| A03 `[F]` — cartão foi interpretado como seleção | P01: pergunta preenchida e escolha do fluxo | Q2: U01 relata a expectativa de selecionar antes de enviar. O cartão envia quando há pergunta. | Manter o disparo por cartão nesta revisão; a expectativa relatada não registra, por si só, envio involuntário. Reavaliar nas próximas avaliações. |
| A04 `[F]` — critérios e metadados exigem delimitação | P04/P05: critério aprovado, Contexto e Total; confrontar com o gabarito | Q6/Q7: U01 distingue aprovação da etapa de conferência do exercício e solicita o alcance dos campos Contexto/Total, sem equiparar tokens a dinheiro. | Manter a conferência de cada condição com a referência; não converter tokens em custo, nem ✓ em prova de correção. H01/H02 continuam abertas. |

**Síntese da primeira rodada:** A01 impede completar T03 nas condições pretendidas sem reconstrução do par; A02 indica uma ruptura de recuperação. Esses achados da entrevista orientaram as revisões apresentadas na segunda rodada. A03/A04 geraram decisões de manutenção, sem novas funcionalidades.

## 5. Alterações após a entrevista

**Revisão após a primeira rodada da entrevista:** duas mudanças de interação respondem a A01/A02. A comparação já estava modelada em T03; nesta etapa são apresentadas as propostas P07 e P03-R1, ainda não implementadas.

| Antes | Problema | Depois | Justificativa |
|---|---|---|---|
| P01–P06: fluxos com estado separado, sem coordenação do par | A01: pergunta/configuração e primeira resposta precisam ser reconstruídas para comparar | **P07 `[H]` — comparação na sessão:** mesma pergunta/configuração, cartões dos fluxos reaproveitados e duas respostas rotuladas; primeira preservada durante o segundo envio e a inspeção | Atende T03/HTA03/GOMS03/CTT03, P03/C03/R02/R03 e F01–F04. O objetivo é comparar com referência, sem exigir cópia externa nem criar histórico novo. |
| P03: erro e Tentar de novo acessíveis pelo Chat | A02: recuperação fica dependente de descobrir outro modo | **P03-R1 `[H]` — variante de falha no Gráfico:** mensagem legível e Tentar de novo acima da visualização, com pergunta reaproveitada | Reutiliza o padrão de P06; torna a falha explícita no modo atual, sem trocar de modo, criar página ou apresentar saída parcial como sucesso. |
| Cartão de P01 envia quando a pergunta está preenchida | A03: U01 esperava selecionar antes de enviar | **Manter por enquanto**; reavaliar a expectativa nas próximas avaliações | A fala registra uma expectativa diferente, sem evidência de envio involuntário que justifique alterar o comando nesta revisão. |
| Critérios e metadados de P04/P05 | A04: necessidade de delimitar aprovação e alcance dos indicadores | **Manter a apresentação e a conferência no percurso** | As falas de U01 não encerram H01/H02; a compreensão dos indicadores e a preferência por timeline continuam como questões das avaliações seguintes. |

![P07 — proposta após a primeira rodada: comparação com pergunta/configuração mantidas](../assets/06_prototipos/p07_comparacao_sessao.png)

*Figura 8 — P07, revisão proposta após A01 na entrevista, não implementada na interface atual. Preserva coluna central/cartões e acrescenta coordenação e retenção do par. Fonte: T03 e interface do projeto.*

**Operação de P07 na segunda rodada:** configurar e inserir a pergunta uma vez; clicar Inferência Simples; após a espera do chat simples, mostrar P07 com Direto disponível e Ralph coberto como “ainda não executado”. Clicar Ralph Loop Adaptado já envia a mesma pergunta/configuração, sem outro clique obrigatório em enviar. Apresentar P03 mantendo Direto; revelar a segunda resposta ao terminar. As duas respostas do protótipo usam D, sem favorecer um fluxo. Confrontá-las com gabarito/justificativa, abrir Gráfico/Chat da resposta Ralph e retornar ao par preservado. Se o segundo fluxo falhar, manter Direto e marcar Ralph sem resposta; Tentar de novo reutiliza pergunta/configuração. A retenção durante a inspeção pertence à proposta.

![P03-R1 — proposta após a primeira rodada: falha visível e nova tentativa no Gráfico](../assets/06_prototipos/p03_falha_recuperacao.png)

*Figura 9 — P03-R1, variante proposta após A02 na entrevista: mensagem e recuperação no modo Gráfico. É uma variação proposta do mesmo estado, ainda não implementada.*

**Operação de P03-R1 na segunda rodada:** sobrepor a mensagem de falha ao Gráfico, suspender o indicador de espera e manter Tentar de novo junto ao aviso. A ação reaproveita a última pergunta; cancelar continua mostrando Execução cancelada. e Executar de novo, sem confundir cancelamento com falha. A proposta disponibiliza a mesma recuperação nos dois modos.

**Segunda rodada — repercurso das revisões na entrevista `[F]`:**

| Observação | Tela/ação | Evidência | Consequência para o design |
|---|---|---|---|
| R01 `[F]` — par permanece consultável | P07: primeiro fluxo → segundo fluxo → referência → detalhe → retorno | U01 percorreu a alternativa de comparação e disse: “Agora consigo consultar as duas sem refazer a pergunta.” A pergunta/configuração e Direto permaneceram no par apresentado. | Manter P07 como proposta para A01/T03, com base no percurso e no retorno de U01. |
| R02 `[F]` — recuperação disponível no modo atual | P03-R1: falha → Tentar de novo com a mesma pergunta | U01 percorreu a falha apresentada e disse: “Aqui eu sei que falhou e onde tentar de novo.” O aviso e a ação aparecem no Gráfico proposto. | Manter P03-R1 como proposta para A02, com aviso e recuperação no modo atual. |
| R03 `[F]` — respostas equivalentes ainda exigem conferência | Consultar as duas respostas e a referência, inclusive quando são equivalentes | Ambos os cartões usam D. U01 disse: “As duas deram D; ainda preciso conferir as condições.” Não se exige encontrar erro para inspecionar uma etapa. | Preservar a decisão humana e as limitações de contexto/consumo; não concluir acurácia, aprendizagem ou preferência pela visualização. |

**Decisão da entrevista final:** manter P07 para coordenar o par e P03-R1 para mostrar falha/recuperação no modo atual; manter o envio por cartão e a apresentação dos indicadores, com reavaliação de A03/A04 nas próximas avaliações. A entrevista foi concluída com as duas rodadas e decisões registradas.

## Checklist

- [x] O protótipo cobre tarefas relevantes da Entrega 5.
- [x] Cada tela/estado pode ser justificado por uma tarefa, decisão ou informação necessária.
- [x] O projeto não criou dashboard/CRUD/login apenas para parecer “completo”.
- [x] Telas/estados estão numerados e navegáveis na documentação.
- [x] Há pelo menos uma entrevista/walkthrough documentado.
- [x] Críticas não foram apenas listadas: geraram decisão de revisão.
- [x] O protótipo continua em baixa fidelidade; detalhes visuais não mascaram problemas de fluxo.

**Limite da entrega:** a entrevista final e a revisão em papel estão concluídas. P07 e P03-R1 permanecem propostas não implementadas; H01/H02 abertas, sem comprovação de acurácia, preferência ou aprendizagem.
