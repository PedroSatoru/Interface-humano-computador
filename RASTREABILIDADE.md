# Matriz de rastreabilidade de IHC

A matriz deve ser atualizada ao longo do semestre. Ela ajuda a demonstrar que a interface não surgiu arbitrariamente e registra **como o conhecimento da equipe evoluiu**.

Para projetos cujo TCC não previa interface, esta matriz é especialmente importante: deve ficar visível a passagem da **contribuição técnica do TCC** para um **cenário de uso plausível**, e desse cenário para as decisões de interação.

## 1. Derivação do escopo de IHC a partir do TCC

| Elemento | Registro da equipe | Evidência/justificativa | Estado |
|---|---|---|---|
| Tema do TCC | Aprimoramento de outputs de IA por meio de orquestração multi-fase baseada no Ralph Wiggum Loop para mitigar o decaimento de contexto (*context rot*). | Artigo/Paper do TCC e documentação do backend | definido |
| Resultado técnico esperado | Um harness de orquestração de IA (serviço backend local) e benchmarks comparativos nos datasets MMLU/GPQA. | Arquitetura de código e scripts de benchmark | definido |
| O TCC previa interface? | sim | Documentação inicial e demo web demonstrativa integrada | definido |
| Capacidade/contribuição central | Orquestrar e isolar o contexto das chamadas de LLM por meio de tarefas atômicas e transferência de aprendizados (*Fresh Context*). | Algoritmo stateless de raciocínio | definido |
| Possíveis beneficiários/stakeholders | Estudantes, pesquisadores, empresas e entusiastas de IA que utilizam LLMs para perguntas complexas. | `[H]` Levantamento de perfil de público-alvo | H |
| Usuário escolhido para IHC | Primários: P01 (pesquisa), P03 (experimentação de IA), P04 (aprendizagem). Secundário: P02 (avaliação técnica). | `[H]` Objetivos distintos e priorização de escopo na [Entrega 3 revisada](docs/03_personas_contexto_jornada.md#síntese-das-personas), após feedback; perfis a validar. | H |
| Objetivo principal do usuário | Defender análise científica (P01), investigar divergências (P03) e compreender uma resolução (P04); P02 justifica avaliação técnica. | `[H]` Conferência e decisão humanas; indicadores não certificam correção. Entrega 3. | H |
| Contexto de uso adotado | Ambientes acadêmicos, laboratórios de pesquisa, escritórios corporativos ou testes de entusiasmo tecnológico. | `[H]` Foco individual e necessidade de respostas precisas | H |
| Interface/recorte de IHC | Dashboard interativo contendo seleção de modelos, entrada de perguntas, linha do tempo de "Open Thinking" e exibição do resultado final. | `[H]` Permite submeter perguntas, escolher modelos e acompanhar o progresso em tempo real | proposta |
| Relação com o TCC | parte prevista | Interface demonstrativa oficial do projeto | definido |

> Se o escopo de IHC mudar ao longo do semestre, preserve a decisão anterior no histórico e registre **qual evidência motivou a mudança**.

## 2. Registro de hipóteses e lacunas da Entrega 1

Use esta tabela para itens importantes marcados como `[H]` ou `[?]`. Preserve o histórico: não apague uma hipótese refutada.

| ID | Afirmação / dúvida inicial | Tipo | Por que importa | Como/onde investigar | Evidência obtida | Estado atual | Impacto no projeto |
|---|---|---|---|---|---|---|---|
| H01 | Estudantes, pesquisadores, empresas e entusiastas preferem acompanhar a resolução lógica das subtarefas em formato de linha do tempo vertical (timeline) para entender a geração da resposta. | H | Define a estrutura visual principal da interface (Open Thinking). | Entrega 6 (Prototipação em papel) / Entrega 14 (Testes com usuários) | Indício inicial de mercado (Entrega 2, docs/02_analise_concorrencia.md): Antigravity IDE (C02) e Claude Code (C01) utilizam acompanhamento granular por etapa e checkpoints de aprovação, enquanto ChatGPT (C03) e Copilot do Windows (C04) utilizam fluxos lineares. A preferência específica do público-alvo por uma timeline vertical dividida em fases (Setup, Loop, Síntese) permanece como hipótese aberta a ser testada diretamente com os usuários. | aberta (indício de mercado favorável, teste com usuário pendente) | Alto |
| H02 | A sinalização de sucesso (✓) ou falha (✗) dos critérios de aceite na timeline é suficiente para indicar a autocorreção e o refinamento da resposta do modelo. | H | Evita a sobrecarga cognitiva do usuário ao ler logs de texto longos de autocrítica do modelo. | Entrega 13 (Heurísticas) / Entrega 14 (Testes com usuários) | Indício conceitual de mercado (Entrega 2): produtos agenticos (C01, C02) adotam checkpoints humanos de autorização prévia; o projeto propõe sinalizadores visuais (✓/✗) para comunicar verificações automáticas de critérios de aceite do modelo. A eficácia dessa comunicação para o usuário permanece como hipótese aberta a ser testada nas avaliações de usabilidade. | aberta | Médio |

## 3. Rastreabilidade entre contribuição técnica, necessidades e artefatos

| ID | Capacidade do TCC utilizada | Necessidade/problema | Persona | Cenário problema | Objetivo/tarefa | HTA/GOMS/CTT | Cenário de interação / signos | MoLIC | Tela(s) Figma | Heurística / problema | Tarefa no teste | Decisão/melhoria |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| R01 | Orquestração stateless (Ralph Loop) | `[H]` Conferir premissas de uma análise e compreender uma resolução antes de aproveitar a resposta | P01, P04 | C01, C04 | T01, T04 | docs/05_analise_tarefas.md (T01, T04) | PENDENTE | PENDENTE | PENDENTE | PENDENTE | PENDENTE | [Entrega 6](docs/06_prototipacao_papel.md): P01–P04; conferência por timeline/Result; simulação pendente |
| R02 | Monitoramento de contexto/tokens | `[H]` Interpretar consumo e dados de contexto disponíveis; custo monetário exige dados externos | P02, P03 | C02, C03 | T02, T03 | docs/05_analise_tarefas.md (T02, T03) | PENDENTE | PENDENTE | PENDENTE | PENDENTE | PENDENTE | [Entrega 6](docs/06_prototipacao_papel.md): P03–P05; janela e Σ por card; sem custo monetário ou contexto integral |
| R03 | Comparação de fluxos (Ralph Loop vs Direto) | `[H]` Comparar respostas dos fluxos Ralph e Direto para a mesma questão | P03 | C03 | T03 | docs/05_analise_tarefas.md (T03) | PENDENTE | PENDENTE | PENDENTE | PENDENTE | PENDENTE | [Entrega 5](docs/05_analise_tarefas.md): reutilizar pergunta/modelo e consultar as duas respostas na sessão; [Entrega 6](docs/06_prototipacao_papel.md): protótipo da seleção de fluxo em P01/P02 |
| R04 | Verificação de critérios de aceite (✓/✗) | `[H]` Conferir critérios e justificativas antes de decidir o aproveitamento da resposta | P01, P02, P04 | C01, C02, C04 | T01, T02, T04 | docs/05_analise_tarefas.md (T01, T02, T04) | PENDENTE | PENDENTE | PENDENTE | PENDENTE | PENDENTE | [Entrega 6](docs/06_prototipacao_papel.md): P05; verificação e nova tentativa por rolagem; H02 aberta |

### Registro da revisão dos modelos de tarefas — 15/11/2026

| Tarefa | Origem preservada | Modelos revisados | Resultado descrito na análise de tarefas |
|---|---|---|---|
| T01 | P01 / C01 / R01, R04 | HTA, GOMS e CTT | Conferir premissas e fontes; reconstruir a dedução ou localizar a dúvida no caderno de cálculo de C01. |
| T02 | P02 / C02 / R02, R04 | HTA, GOMS e CTT | Conferir consumo e regras do caso; estimar custo na planilha e justificar continuidade da avaliação no parecer técnico de C02. |
| T03 | P03 / C03 / R02, R03 | HTA, GOMS e CTT | Inserir a pergunta uma vez, executar os dois fluxos com entrada/modelo mantidos e comparar ambas as respostas na sessão contra o gabarito/justificativa; inspecionar contexto e decidir o próximo teste. |
| T04 | P04 / C04 / R01, R04 | HTA, GOMS e CTT | Conferir condições e reconstruir a resolução ou localizar a dúvida no caderno de estudo de C04. |

Fonte: [Análise de tarefas revisada](docs/05_analise_tarefas.md). São 12 modelos, com oito diagramas Mermaid no próprio Markdown e GOMS textuais. A revisão é documental, baseada nas Entregas 1–4 corrigidas e nos slides do Tópico 5; H01/H02 permanecem abertas. A retenção de pergunta/modelo e das duas respostas durante T03 é uma decisão de design derivada de F03, sem exigir redigitação ou arquivamento externo para comparar. Os GOMS aprofundados usam códigos hierárquicos GOAL/METHOD/OP. e regras de seleção para revisão, configuração, conferência e encerramento, mantendo os mesmos vínculos.

## 4. Rastreabilidade de padrões de interface

Use esta tabela quando o projeto incorporar padrões como dashboard, relatório, histórico, filtros ou administração. O objetivo é **justificar o padrão**, não apenas listar telas.

| ID da tela/fluxo | Padrão de interface | Objetivo/tarefa que justifica | Informação/ação principal | Evidência de necessidade | Artefatos relacionados |
|---|---|---|---|---|---|
| F01 | entrada compacta/expandida | Enviar uma pergunta complexa em linguagem natural | Campo de texto, ↗/↙ e Enviar | `[H]` Formular pergunta e condições (P01–P04); inserir uma vez e reutilizar a entrada em T03 | [Entrega 1, §9.2](docs/01_conhecendo_o_problema.md#92-que-ações-o-usuário-deverá-conseguir-realizar), [Entrega 3](docs/03_personas_contexto_jornada.md); [Entrega 6, P01/P02](docs/06_prototipacao_papel.md) |
| F02 | seletor / parametrização | Selecionar o modelo de LLM | Botões Llama 3.1 8B/70B/405B | `[H]` Identificar a configuração e manter o mesmo modelo nas duas execuções de T03 | P01–P03; [Entrega 1, §9.2](docs/01_conhecendo_o_problema.md#92-que-ações-o-usuário-deverá-conseguir-realizar), [Entrega 3](docs/03_personas_contexto_jornada.md); [Entrega 6, P01/P02](docs/06_prototipacao_papel.md) |
| F03 | seletor / fluxo | Alternar Ralph Wiggum Loop e Inferência Simples para comparação | Escolha Direto/Ralph | `[H]` Comparar condições equivalentes (P03), alterando apenas o fluxo e mantendo as duas respostas consultáveis na sessão | R03, T03; [Entrega 1, §9.2](docs/01_conhecendo_o_problema.md#92-que-ações-o-usuário-deverá-conseguir-realizar), [Entrega 3](docs/03_personas_contexto_jornada.md); [Entrega 6, P01/P02](docs/06_prototipacao_papel.md) |
| F04 | dashboard / timeline e resultado em painel | Acompanhar etapas/métricas e conferir a síntese | Open Thinking/Result, etapas, checagens e dados disponíveis | `[H]` Conferência e retomada; H01/H02 abertas. Etapas e indicadores apoiam a inspeção, sem certificar correção ou explicação causal | P01–P04; [Entrega 3](docs/03_personas_contexto_jornada.md); T01/T04, inspeção parcial de T02/T03 na [Entrega 6, P03–P05](docs/06_prototipacao_papel.md) |

## 5. Registro de mudanças de escopo

| Data | O que mudou | Evidência/feedback que motivou | Artefatos afetados | Responsável |
|---|---|---|---|---|
| 22/08/2026 | Derivação inicial do escopo e hipóteses baseadas no TCC | Criação inicial do repositório da disciplina | README.md, docs/01_conhecendo_o_problema.md | Equipe de IHC |
| 09/09/2026 | Análise de concorrência com 4 interfaces de IA (Claude Code, Google Antigravity IDE, ChatGPT, Copilot do Windows), identificando ausência de timeline gráfica estruturada por fases nos chats e CLIs inspecionados | Pesquisa de mercado e documentação oficial de cada produto (2026) | docs/02_analise_concorrencia.md | Equipe de IHC |
| 16/09/2026 | Conclusão da Entrega 3: definição de 4 personas (P01 Dra. Mariana, P02 Carlos Prado, P03 Lucas Zanin, P04 Beatriz Fagundes), mapa de empatia para P01, contexto de uso consolidado nas 7 dimensões e mapeamento da jornada do usuário | Formulação inicial de perfis; a alegação original de validação foi corrigida em 09/11/2026: literatura e concorrência não validam rotinas de usuários | docs/03_personas_contexto_jornada.md, RASTREABILIDADE.md, assets/03_personas/* | Equipe de IHC (Pedro Correia, Vitor Vianna, Pedro Satoru, Hugo Nomura) |
| 16/09/2026 | Conclusão da Entrega 4: elaboração de 4 cenários de análise/problema (C01 a C04) com autoria individual, questões de refinamento via taxonomia SBD, cenários refinados e extração de elementos canônicos | Necessidade de aprofundar as dores reais do usuário (pesquisa acadêmica, governança corporativa, engenharia de código aberto e tutoria de graduação) sem antecipar a interface | docs/04_cenarios_problema.md, RASTREABILIDADE.md | Equipe de IHC (Pedro Correia, Vitor Vianna, Pedro Satoru, Hugo Nomura) |
| 29/09/2026 | Conclusão da Entrega 5: modelagem completa de tarefas HTA, GOMS e CTT (1 de cada por integrante, totalizando 12 modelos) ancoradas na arquitetura do TCC e nos cenários C01 a C04 | Necessidade de decompor formalmente as tarefas humanas de parametrização, auditoria de Fresh Context, critérios de aceite e visualização em tempo real | docs/05_analise_tarefas.md, RASTREABILIDADE.md, assets/05_tarefas/* | Equipe de IHC (Pedro Correia, Vitor Vianna, Pedro Satoru, Hugo Nomura) |
| 12/10/2026 | Revisão da Entrega 5: planos HTA, metas completas GOMS, relações CTT, duas execuções em T03, falhas/cancelamento e sincronização de figuras | Conferência com hta.md e goms_e_ctt.md | Histórico de revisões em docs/05_analise_tarefas.md | Revisão documental assistida; autorias originais preservadas |
| 04/11/2026 | Revisão da análise de tarefas: organização dos 12 modelos por aluno, simplificação e diagramas Mermaid no Markdown | Revisão documental baseada nas Entregas 1–4 e nos materiais da disciplina | docs/05_analise_tarefas.md, RASTREABILIDADE.md | Autorias originais preservadas |
| 09/11/2026 | Entrega 3 revisada: P01/P03/P04 primárias e P02 secundária; biografias/avatares; mapa e jornada hipotéticos; F01–F04 sincronizados com a Entrega 1 | Feedback do professor, sem data, itens 1–7 (fonte: `FeedBacks/Feedback_Professor_Entrega03_Equipe18.md`); slides de personas pp. 3–17. H01/H02 abertas; não houve validação empírica | README.md, docs/01–03, prioridade em docs/05–06, assets/03_personas/ | Autorias originais preservadas; revisão assistida |
| 09/11/2026 | Entrega 6: seis estados de baixa fidelidade derivados do front do TCC; simulação pendente | Orientação do usuário para refletir a interface disponível e preservar os padrões; inspeção de App.tsx/App.css e dados demonstrativos | docs/06_prototipacao_papel.md, assets/06_prototipos/, instrumentos/06_roteiro_simulacao.md | Equipe 18; autoria preservada, preparação assistida |
| 15/11/2026 | Entrega 3 reaplicada ao template original, preservando conteúdo corrigido e autoria; âncoras sincronizadas e links a arquivos externos convertidos em citações textuais | Solicitação do usuário; template original somente lido; feedback da Entrega 03, itens 1–7, reconferido. H01/H02 permanecem abertas. | docs/03_personas_contexto_jornada.md, links em README e docs/01–02/05, referências em docs/06 e nesta matriz | Autorias originais preservadas; revisão documental assistida |
| 15/11/2026 | Entrega 4 revisada após feedback: sete elementos e 28 perguntas com respostas localizadas; continuidade dos episódios e distinção entre hipóteses e evidências; vínculos C01/R01/R04, C02/R02/R04, C03/R02/R03 e C04/R01/R04 preservados. Prioridade de personas mantida. | Feedback da Entrega 04, sem data interna, itens 1–7; slides de cenários/refinamento do Tópico 3. H01/H02 abertas; sem coleta humana ou comprovação de desempenho. | README.md, docs/04_cenarios_problema.md, esta matriz | Autorias originais preservadas; revisão documental assistida |
| 15/11/2026 | Entrega 5 comparada ao template literal; 12 modelos e autoria preservados; tarefas alinhadas às Entregas 3–4 corrigidas | Solicitação do usuário; slides HTA pp. 2–10 e GOMS/CTT pp. 3–14, 19–24; feedbacks das Entregas 03/04 sem data interna. Sem feedback específico da Entrega 5 ou validação empírica | docs/05_analise_tarefas.md, RASTREABILIDADE.md | Autorias originais preservadas; revisão documental assistida |
| 15/11/2026 | Entrega 5 reavaliada: T03 com entrada única e duas respostas na sessão; referência usada na comparação; registros de T01/T02/T04 com destino e finalidade definidos | Observações do usuário sobre redigitação, referência e registros; C01–C04 e slides HTA/GOMS/CTT. Sem nova funcionalidade de histórico persistente ou coleta empírica | docs/05_analise_tarefas.md, RASTREABILIDADE.md | Autorias originais preservadas; revisão documental assistida |
| 15/11/2026 | GOMS01–GOMS04 aprofundados: operadores elementares com código OP., GOALs internos e métodos com regras de seleção; mesmos vínculos T01–T04 e autoria | Solicitação do usuário; exemplos detalhados dos slides GOMS pp. 7–14. Mantidos entrada única, referência na comparação e produtos das atividades, sem nova validação empírica | docs/05_analise_tarefas.md, esta matriz | Autorias originais preservadas; revisão documental assistida |

## Como usar

- Use identificadores estáveis (`H01`, `P01`, `C01`, `T01`, `M01`, `F01`, `UT01`).
- Quando uma necessidade/problema tiver origem em hipótese da Entrega 1, cite o ID correspondente.
- Em TCC sem interface original, pelo menos uma linha deve mostrar claramente **como uma capacidade técnica chega até uma tarefa de usuário e uma tela/fluxo**.
- Uma linha pode se desdobrar quando um objetivo possui múltiplos caminhos.
- Não force relação inexistente: se algo ainda não foi modelado, marque `PENDENTE`.
- Ao remover uma funcionalidade, registre a decisão em vez de apagar silenciosamente o histórico.
- Dashboard, CRUD, filtros e relatórios só devem aparecer quando houver objetivo/tarefa que os justifique.
