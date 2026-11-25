# Entrega 12 — Planejamento da avaliação de usabilidade (DECIDE)

**Data:** 25/11/2026  
**Status:** 🟩 concluída
**Responsabilidade:** 1 solução por equipe

## Objetivo da atividade

Planejar a avaliação antes de executá-la, ligando perguntas de avaliação a métodos, participantes, tarefas, métricas, aspectos práticos, ética e forma de análise.

## O que está sendo avaliado

Em projetos cuja interface foi criada ou ampliada para a disciplina, o plano deve declarar explicitamente que a avaliação investiga **a qualidade da interação/protótipo**, não a validade científica ou o desempenho técnico do algoritmo/modelo do TCC.

Exemplos de perguntas:

- o DBA consegue localizar e comparar duas execuções?
- o analista entende o significado de um indicador?
- o administrador consegue alterar uma permissão sem risco de erro não percebido?
- o usuário compreende que o processamento está em andamento e consegue recuperar-se de uma falha?
- os filtros ajudam a localizar o histórico relevante?
- um relatório permite identificar a informação necessária para a decisão?

Se o protótipo utiliza dados ou resultados simulados, documente isso no plano.

[F] Este plano parte das Entregas [6](06_prototipacao_papel.md)–[11](11_figma.md) concluídas: a entrevista final com U01 (16/11/2026, A01–A04/R01–R03) é evidência formativa; I01–I04 da [Entrega 7](07_coleta_dados.md) são instrumentos previstos, sem nova aplicação; UT01–UT04/MU01–MU04 da [Entrega 8](08_engenharia_usabilidade.md), O01–O08/S01–S12 da [Entrega 9](09_modelo_conceitual.md) e M01–M04 da [Entrega 10](10_molic.md) mantêm seus vínculos. O [Figma pronto](https://www.figma.com/proto/xM3OURAVqzYAlJRBdXwD0h?node-id=7-2&starting-point-node-id=7%3A2&scaling=scale-down) materializa P07/P03-R1 como simulações de IHC, sem implementação dessas propostas no TCC. Pergunta, respostas, tokens e processamento são preparados; H01/H02 e L07-01/02 continuam abertas. Não serão avaliados acurácia, latência de IA, custo financeiro real ou aprendizagem.

## A. Método DECIDE

| Etapa | Aplicação no projeto |
|---|---|
| **D — Determine the goals** | Quais objetivos da avaliação? Relacione às metas de usabilidade da Entrega 8.<br><br>Avaliar conclusão/recuperação (MU01), tempo de comparação (MU02), satisfação declarada (MU03) e significado de verificação/consumo (MU04). Conferir premissas e decidir o aproveitamento da resposta são ações humanas; indicadores não certificam correção. H01/H02 permanecem abertas. |
| **E — Explore the questions** | Quais perguntas específicas a avaliação deve responder?<br><br>QA01–QA05 abaixo: conferência, comparação, recuperação, compreensão de unidades e satisfação. Retomar A01/A02/A04 e, no pós-UT02, a expectativa de envio por cartão de A03. Investigar preferência com justificativa, sem inferir H01 por apenas conseguir usar Gráfico. |
| **C — Choose the evaluation paradigm and techniques** | Quais métodos serão usados e por quê? Ex.: inspeção heurística + observação de usuários.<br><br>Inspeção heurística independente pelos quatro integrantes, cobrindo H1–H10 e os estados da Entrega 11, antes de consolidar duplicatas e corrigir bloqueios. Depois, observação individual de quatro adultos externos com UT01–UT04 e perguntas pós-tarefa. Inspeção prevê problemas; observação registra uso. A entrevista da 6 não substitui os novos testes. |
| **I — Identify the practical issues** | Participantes, recrutamento, ambiente, equipamentos, piloto, cronograma, responsáveis, riscos técnicos.<br><br>[F] Figma pronto, com acesso e navegação registrados na Entrega 11 em 25/11/2026. Planejam-se sessões presenciais, dupla moderador/observador e mesma versão/dispositivo. A duração será aferida no piloto e compatibilizada com convite/termo antes da coleta; os 10 minutos do termo atual correspondem à previsão da Entrega 7. Ordem: inspeção → correções → piloto → recrutamento/confirmação → quatro sessões → análise. Responsáveis e condições abaixo; datas de campo serão combinadas com os participantes. A limitação do temporizador ao trocar Gráfico/Chat será controlada conforme a seção F. |
| **D — Decide how to deal with ethical issues** | Consentimento, privacidade, gravação, anonimização, interrupção, dados sensíveis.<br><br>Usar o termo com contato institucional unifpoliveira@fei.edu.br, gravação de tela e áudio mediante aceite, sem câmera; participação voluntária de adultos, interrompível. IDs U01–U04 exclusivos da rodada final, sem nomes nos resultados. Registros privados sob guarda de Vitor, separados dos aceites/contatos, acesso da equipe e docente quando necessário; excluir brutos e cópias em até 90 dias após a avaliação final. Retirada pelo código até anonimização. |
| **E — Evaluate, interpret and present the data** | Como dados quantitativos/qualitativos serão consolidados, comparados às metas e apresentados.<br><br>Registrar por participante/tarefa, aplicar as definições da seção F e confrontar MU01–MU04 com numeradores, denominadores e tempos individuais. Codificar observação e fala separadamente da interpretação, preservar contrapontos e vincular recomendações a tarefa/signo/MoLIC/frame. Dados ausentes serão não verificados, nunca sucesso ou zero. |

## B. Perguntas de avaliação

| ID | Pergunta | Método | Métrica/evidência | Critério esperado |
|---|---|---|---|---|
| QA01 | A pessoa consegue conferir a condição e encontrar evidência além do indicador? | observação — UT01 e pós-tarefa | sucesso, ajuda, erro; explicação de ✓ | MU01 ≥ 3/4; MU04 ≥ 3/4 para indicador |
| QA02 | Espera, falha e cancelamento são distintos e recuperáveis no modo atual? | heurística — H1/H3/H9; observação UT03 | violações H1 e H3/H9 localizadas; recuperação sem reconstruir entrada | Tratar bloqueios de tarefa/recuperação antes da amostra final; MU01 ≥ 3/4 em UT03 |
| QA03 | Duas respostas permanecem comparáveis e consultáveis na sessão? | Observação UT02 e pós-tarefa | Entrada única, configuração, retorno ao par, tempo e expectativa de envio | MU01 ≥ 3/4; MU02 ≤ 180 s com n ≥ 3 |
| QA04 | A pessoa distingue contexto, consumo e informação para dinheiro? | Observação UT04 e pós-tarefa | Localização e rubrica de compreensão | MU01 ≥ 3/4; MU04 ≥ 3/4 para custo |
| QA05 | A pessoa fica satisfeita com a realização da atividade e o formato de acompanhamento ajuda a decisão? | Pós-tarefa/entrevista breve | Escala 1–7, motivo e contrapontos; formato desejado | MU03 ≥ 5 por tarefa com n ≥ 3; H01 sem validação automática |

## C. Escopo e participantes

| Item | Planejamento |
|---|---|
| Perfis | [H] P01 pesquisador/pós-graduando, P03 experimentador de IA e P04 estudante como primários; P02 avaliação técnica como secundário. Meta de um representante de cada perfil, por conveniência. Registrar atividade real e proximidade com a tarefa; não atribuir a uma pessoa toda a biografia da persona. |
| Critérios de inclusão/exclusão | 18 anos ou mais, uso e conferência de resposta de IA nos últimos 3 meses e consentimento. Excluir integrantes da equipe e quem ajudou a elaborar os fluxos. Se o perfil P02 não for acessível, explicitar previamente o uso de proxy e a distância do domínio, consultando o docente quando necessário; não apresentar proxy como especialista. |
| Nº de participantes | 4 finais externos à equipe, além de 1 piloto interno que não contará; todos fazem UT01–UT04. Segue a exigência da Entrega 14 de um participante final por integrante. U01–U04 identificam somente esta rodada: o U01 da Entrega 6 e eventuais C07-XX não serão reaproveitados ou contados como novos registros. |
| Ambiente | presencial/remoto/campo/laboratório<br><br>Planejado presencial em sala tranquila, sem observadores interferindo. Convite individual explicará objetivo, duração e gravações; data/local serão combinados. Se remoto for necessário, revisar o plano e pilotar compartilhamento, privacidade e equipamento antes da rodada; não misturar modalidades sem registrar a limitação. |
| Dispositivo | Mesmo notebook/desktop, navegador, teclado/mouse e apresentação em 1440 × 900, com texto legível e escala registrada. A variante 1366 × 768 está pronta; se necessária, fixá-la para toda a rodada e registrar a mudança antes do piloto, sem misturar tempos das resoluções. |
| Protótipo/versão | [F] Arquivo xM3OURAVqzYAlJRBdXwD0h e apresentação vinculados na [Entrega 11](11_figma.md): 47 estados por resolução, F01–F09 e guia inicial. Versão-base deste plano: E11-2026-11-25-r1. Antes da inspeção e da coleta, salvar cópia/versão identificada; correções geram r2, r3 etc., registrando data e mudanças. Congelar a versão usada pelos quatro participantes e anotar seu link/ID em cada ficha. |
| Teste piloto | Previsto após a inspeção/correções e antes da amostra final: Hugo participa, Pedro Correia modera, Vitor observa e Pedro Satoru confere estados/registro. Validar instrução, duração, cliques, dados, falha, reinício, cronômetro, gravação e privacidade. Registrar ajustes, repilotar bloqueios e congelar a versão. Ainda não realizado. |

Distribuição prevista: Pedro Correia — convites/consentimento; Pedro Satoru — versão e estados; Hugo — ambiente/equipamentos; Vitor — guarda e consolidação. Todos farão a inspeção individual da Entrega 13. Nas sessões finais: U01 com Pedro Correia/Vitor; U02 com Vitor/Pedro Satoru; U03 com Pedro Satoru/Hugo; U04 com Hugo/Pedro Correia (moderador/observador). Cada integrante conduz e analisa um participante. São atribuições planejadas, sem pessoas recrutadas ou sessões agendadas.

Armazenamento definido para a execução: pasta local privada “IHC-Equipe18-Avaliacao”, na conta protegida do responsável pela guarda; aceites/contatos separados de notas, tela e áudio por ID. Restringir acesso à equipe; eventual envio ao docente será por canal institucional privado. Nada bruto será incluído no Git ou no Figma público. Antes do primeiro aceite, Vitor conferirá acesso restrito e possibilidade de excluir todas as cópias; sem essa condição, não iniciar a coleta. Pausar diante de conteúdo privado, excluir o trecho e permitir pular questões, parar ou retirar registros pelo código até anonimização. O prazo é o do termo: até 90 dias após a avaliação final da disciplina.

## D. Lista de tarefas de avaliação

| ID | Cenário neutro entregue ao usuário | Objetivo oculto da avaliação | Critério de sucesso | Tempo-limite (se houver) |
|---|---|---|---|---|
| UT01 | Você está revisando a questão fornecida para decidir se pode aproveitar a resolução. Obtenha uma resposta pelo fluxo de resolução em ciclos e mostre a informação que usaria para conferir uma condição. Diga o que ainda verificaria antes de usar a resposta. | T01/T04; O01/O04/O05–O07; M01/M04; F01–F05 | Obtém resposta, localiza conteúdo de etapa/critério e confronta pelo menos uma condição com a referência; não basta apontar ✓ | 240 s |
| UT02 | Você precisa decidir o próximo experimento para a mesma questão. Obtenha as respostas das duas abordagens mantendo as condições e compare-as com a referência; ao consultar uma etapa, consiga voltar às duas respostas. | T03; O03/O05–O08; M03; F01/F02/F03/F04/F05/F07/F09 | Pergunta preparada carregada uma vez, mesma configuração, duas respostas identificadas e disponíveis ao voltar do detalhe; decide próximo passo com referência, mesmo se iguais | 300 s |
| UT03 | Esta tentativa foi interrompida antes de fornecer uma resposta completa. Descubra o que aconteceu e retome o trabalho com a mesma pergunta e condições. | Ruptura comum a T01–T04; O06; M01–M04; F03/F06; F07/F08 na inspeção | Reconhece falha (não espera/cancelamento), retoma no modo atual sem redigitar e mantém pergunta/configuração até obter resposta; preservação do par/cancelamento são variantes adicionais da inspeção | 180 s |
| UT04 | Você vai justificar a continuidade de uma avaliação. Identifique os dados disponíveis sobre uso de recursos e explique o que pode ou não concluir sobre o custo deste caso. | T02/T03; O02/O08; M02/M03; F04/F05 | Localiza contexto de etapa e total da execução; distingue os alcances e explica que faltam preços e consumo discriminado para estimar dinheiro | 180 s |

> Uma boa instrução descreve o objetivo do participante sem dizer **onde clicar** ou usar o rótulo exato do controle que está sendo testado.

Ordem padronizada: UT02 → UT01 → UT03 → UT04, reiniciando pelo frame indicado no [roteiro](../instrumentos/roteiro_teste_usabilidade.md). UT02 vem primeiro para medir a primeira comparação antes da familiarização com a inspeção nas demais tarefas. A repetição da mesma questão nas demais tarefas produz familiaridade; registrar essa limitação. A ficha com exercício e referência fica disponível desde o início. Na apresentação não há digitação livre: carregar a pergunta preparada uma vez corresponde à entrada única observada, sem medir velocidade de digitação.

## E. Instrumentos

- [Modelo de termo de consentimento](../instrumentos/termo_consentimento_modelo.md)
- [Roteiro de teste](../instrumentos/roteiro_teste_usabilidade.md)
- [Planilha de observação](../instrumentos/planilha_observacao_modelo.md)
- [Formulário de avaliação heurística](../instrumentos/formulario_heuristica_modelo.md)
- [Questionário pré/pós-teste](../instrumentos/12_questionario_pre_pos.md)

## F. Plano de análise

Defina antes dos testes:

- sucesso total / parcial / falha;
- o que conta como erro, dúvida, ajuda e abandono;
- como tempo será medido;
- escala de satisfação pós-tarefa;
- como observações/falas serão codificadas;
- como problemas serão priorizados;
- como comparar resultados às metas de usabilidade.

Sucesso total = todos os critérios da tarefa atingidos sem ajuda de navegação; parcial = apenas parte dos critérios ou conclusão após ajuda; falha = abandono, tempo-limite ou conclusão incorreta. Pausa por problema externo não vira falha de interface: marcar tentativa inválida e reprogramar, preservando a ocorrência.

Erro = ação que afasta do objetivo (por exemplo, executar fluxo diferente involuntariamente ou perder o par); contar cada ocorrência separada, sem contar o mesmo clique em dois tipos. Dúvida = pergunta ou incerteza verbalizada; hesitação silenciosa sozinha não prova erro. Ajuda = dica que revela procedimento/controle; esclarecimento neutro do contexto é registrado à parte. Abandono = participante declara parar, sem pressão para continuar. Abandono da tarefa por dificuldade conta como falha; retirada do consentimento exige retirar os registros, sem classificá-la como falha de interface.

Tempo = intervalo do fim da leitura da tarefa, com o estado inicial já pronto, até cumprir o critério, declarar conclusão/abandono ou atingir o limite. Incluir a espera simulada de 10 s por execução; descontar somente interrupções externas/sondagens, com início, fim e motivo anotados. Dificuldade de interface, nova tentativa ou execução extra não é descontada.

Condição padronizada informada antes das tarefas: durante a espera, manter a visualização; depois da conclusão, a alternância fica livre. No Figma atual, trocar Gráfico/Chat reinicia o temporizador local e não representa nova inferência. Se houver troca durante a espera, não interromper nem ensinar: registrar modo, número de reinícios e tempo integral, mantendo a tentativa em MU01. Para MU02, apresentar a mediana dos sucessos totais sem ajuda sob a condição de espera fixa, exigindo n ≥ 3 e limite ≤ 180 s; apresentar também os tempos dos desvios e a mediana de todos os sucessos totais, sem ocultá-los ou subtrair reinícios. Com menos de três casos comparáveis, a meta fica inconclusiva. Não repetir uma tarefa por dificuldade para produzir um sucesso.

Satisfação pós-tarefa: “Quão satisfeito(a) você ficou com a realização desta tarefa?”, 1 = muito insatisfeito, 7 = muito satisfeito; NR se não responder. Reportar mediana, distribuição e n por tarefa; não substituir falta por zero e não denominar esta pergunta como escala validada. MU03 exige pelo menos 3 respostas válidas por tarefa.

MU04: após UT01, perguntar “O que a verificação permite concluir?”; atende se explicar que ✓ registra verificação automática limitada, não certifica a resposta e ainda exige conferência. Após UT04, perguntar “O que Contexto e Total informam e o que falta para estimar dinheiro?”; atende se distinguir contexto de etapa de consumo total e indicar preços/unidades de consumo correspondentes. Registrar a fala antes de explicar. Codificar adequada/insuficiente/NR; “não sei” é resposta válida insuficiente. A meta exige ≥ 75% em cada pergunta e pelo menos quatro respostas válidas por item; NR não vira zero nem interpretação insuficiente, e n < 4 torna a medição inconclusiva. MU01 também exige ao menos quatro primeiras tentativas válidas por tarefa/versão e ≥ 75% de sucessos totais sem ajuda.

Codificação qualitativa: localização, vocabulário, interpretação de indicador, preservação do par, recuperação e contexto. Conservar fala com ID e instante, separando observação, interpretação e hipótese. Priorizar primeiro bloqueios de tarefa/recuperação e interpretação que induza uso indevido; depois frequência na amostra e impacto/persistência previstos. Frequência observada usa x/n, sem extrapolação populacional. Vincular cada recomendação a tarefa, signo, MoLIC e frame; consolidar somente após registros individuais.

Comparar MU01–MU04 com limites da Entrega 8 sem alterá-los retrospectivamente. Amostra prevista de quatro pessoas é formativa: descrever contagens e perfis, sem testes de significância ou alegação de validação de mercado. Coleta ausente, proxy ou versão modificada exigem limitação explícita. Não tratar ausência de problema na inspeção como prova de boa usabilidade.

[F] Planejamento e instrumentos concluídos; execução futura condicionada à confirmação dos quatro perfis, versão congelada após correções/piloto, ambiente e armazenamento conferidos e aceite antes de gravar. Recrutamento, piloto, inspeção e sessões serão registrados nas Entregas 13/14; sua execução não é resultado desta entrega. A entrevista da Entrega 6 e a revisão funcional da 11 não serão tratadas como teste final nem como aplicação integral de I01–I04.

Fontes: IHC-FEI/index.html, Tópico 12; “Planejamento da Avaliação de IHC”, arquivo 2541, pp. 25–38 (DECIDE, p. 37); “Teste de Usabilidade com Observação do Usuário”, arquivo 2550, pp. 2–10; templates das Entregas 12–14 e dependências 6–11 citadas acima. Feedbacks das Entregas 3/4, sem data interna, preservados quanto a perfis, decisão humana e distinção hipótese/evidência, sem novo parecer para a 12. Os dois vídeos complementares do Tópico 12 não puderam ser recuperados nesta consulta e não são usados como evidência.

## Checklist

- [x] As seis etapas DECIDE foram contextualizadas, não apenas expandidas por sigla.
- [x] Perguntas de avaliação têm método e evidência correspondentes.
- [x] O plano distingue avaliação de IHC de avaliação técnica/científica do TCC.
- [x] Dados ou processamentos simulados no protótipo estão declarados.
- [x] Tarefas vêm de objetivos/cenários relevantes.
- [x] Critérios de sucesso foram definidos antes da coleta.
- [x] Questões práticas e éticas estão resolvidas.
- [x] Instrumentos estão prontos antes da Entrega 13/14.
- [x] Plano diz como dados serão analisados e apresentados.
