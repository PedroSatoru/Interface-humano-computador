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
| Usuário escolhido para IHC | Estudante / Pesquisador / Empresa / Entusiasta de IA | `[H]` Por necessitarem de respostas de alta acurácia em tarefas lógicas complexas | H |
| Objetivo principal do usuário | Obter respostas com acurácia e qualidade superiores em perguntas complexas de linguagem natural. | `[H]` Necessidade de obter respostas precisas e entender a construção do raciocínio da IA | H |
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
| R01 | Orquestração stateless (Ralph Loop) | Mitigar context rot e obter alta acurácia lógica em perguntas complexas | P01, P04 | C01, C04 | T01, T04 | docs/05_analise_tarefas.md (T01, T04) | PENDENTE | PENDENTE | PENDENTE | PENDENTE | PENDENTE | [Entrega 6](docs/06_prototipacao_papel.md): P01–P04; conferência por timeline/Result; simulação pendente |
| R02 | Monitoramento de contexto/tokens | Avaliar eficiência de custos, consumo de tokens e renovação Fresh Context | P02, P03 | C02, C03 | T02, T03 | docs/05_analise_tarefas.md (T02, T03) | PENDENTE | PENDENTE | PENDENTE | PENDENTE | PENDENTE | [Entrega 6](docs/06_prototipacao_papel.md): P03–P05; janela e Σ por card; sem custo monetário ou contexto integral |
| R03 | Comparação de fluxos (Ralph Loop vs Direto) | Comparar respostas dos fluxos Ralph e Direto para a mesma questão | P03 | C03 | T03 | docs/05_analise_tarefas.md (T03) | PENDENTE | PENDENTE | PENDENTE | PENDENTE | PENDENTE | [Entrega 6](docs/06_prototipacao_papel.md): seleção visual em P01/P02; comparação efetiva limitada pelo envio fixo do front |
| R04 | Verificação de critérios de aceite (✓/✗) | Conferir critérios e justificativas antes de decidir o aproveitamento da resposta | P01, P02, P04 | C01, C02, C04 | T01, T02, T04 | docs/05_analise_tarefas.md (T01, T02, T04) | PENDENTE | PENDENTE | PENDENTE | PENDENTE | PENDENTE | [Entrega 6](docs/06_prototipacao_papel.md): P05; verificação e nova tentativa por rolagem; H02 aberta |

### Registro da revisão dos modelos de tarefas — 04/11/2026

| Tarefa | Origem preservada | Modelos revisados | Resultado descrito na análise de tarefas |
|---|---|---|---|
| T01 | P01 / C01 / R01, R04 | HTA, GOMS e CTT | Auditar etapas e síntese antes de decidir aproveitamento; registrar pendências. |
| T02 | P02 / C02 / R02, R04 | HTA, GOMS e CTT | Configurar execução, conferir consumo e critérios e documentar custo quando houver dados. |
| T03 | P03 / C03 / R02, R03 | HTA, GOMS e CTT | Obter e preservar respostas direta e Ralph para a mesma questão, inspecionar contexto e comparar. |
| T04 | P04 / C04 / R01, R04 | HTA, GOMS e CTT | Conferir condições do exercício e registrar explicação própria ou dúvida. |

Fonte: [Análise de tarefas revisada](docs/05_analise_tarefas.md). São 12 modelos, com oito diagramas Mermaid no próprio Markdown e GOMS textuais. A revisão é documental; não acrescenta evidência empírica às hipóteses H01/H02.

## 4. Rastreabilidade de padrões de interface

Use esta tabela quando o projeto incorporar padrões como dashboard, relatório, histórico, filtros ou administração. O objetivo é **justificar o padrão**, não apenas listar telas.

| ID da tela/fluxo | Padrão de interface | Objetivo/tarefa que justifica | Informação/ação principal | Evidência de necessidade | Artefatos relacionados |
|---|---|---|---|---|---|
| F01 | dashboard / timeline | Visualizar o progresso de pensamento em tempo real | Exibição de cards de tarefas por fases (Setup, Loop, Síntese) | `[H]` Necessidade de auditoria e acompanhamento de tarefas da IA | P01, P03, P04, docs/03_personas_contexto_jornada.md; [Entrega 6, P03–P05](docs/06_prototipacao_papel.md) |
| F02 | seletor / parametrização | Ajustar modelo e fluxo de forma simplificada | Botões de seleção de modelo (Llama 3.1 8B/70B/405B) e tipo de fluxo | `[F]` (demo já possui esse seletor inicial) | P02, P03, docs/03_personas_contexto_jornada.md; [Entrega 6, P01/P02](docs/06_prototipacao_papel.md), seleção visual sem ligação efetiva ao envio |
| F03 | entrada compacta/expandida | Inserir e revisar a pergunta e suas condições | Campo de texto, ↗/↙ e Enviar | `[F]` Controles em App.tsx; tarefas T01–T04 | [Entrega 6, P01/P02](docs/06_prototipacao_papel.md) |
| F04 | resultado em painel | Conferir a resposta junto às etapas recebidas | Open Thinking/Result e rolagem da timeline | `[F]` Layout em App.tsx/App.css; T01/T04, inspeção parcial de T02/T03 | [Entrega 6, P04/P05](docs/06_prototipacao_papel.md) |

## 5. Registro de mudanças de escopo

| Data | O que mudou | Evidência/feedback que motivou | Artefatos afetados | Responsável |
|---|---|---|---|---|
| 22/08/2026 | Derivação inicial do escopo e hipóteses baseadas no TCC | Criação inicial do repositório da disciplina | README.md, docs/01_conhecendo_o_problema.md | Equipe de IHC |
| 09/09/2026 | Análise de concorrência com 4 interfaces de IA (Claude Code, Google Antigravity IDE, ChatGPT, Copilot do Windows), identificando ausência de timeline gráfica estruturada por fases nos chats e CLIs inspecionados | Pesquisa de mercado e documentação oficial de cada produto (2026) | docs/02_analise_concorrencia.md | Equipe de IHC |
| 16/09/2026 | Conclusão da Entrega 3: definição de 4 personas (P01 Dra. Mariana, P02 Carlos Prado, P03 Lucas Zanin, P04 Beatriz Fagundes), mapa de empatia para P01, contexto de uso consolidado nas 7 dimensões e mapeamento da jornada do usuário | Validação de perfis baseada em literatura de LLMs, benchmarks GPQA/MMLU e análises de concorrência | docs/03_personas_contexto_jornada.md, RASTREABILIDADE.md, assets/03_personas/* | Equipe de IHC (Pedro Correia, Vitor Vianna, Pedro Satoru, Hugo Nomura) |
| 16/09/2026 | Conclusão da Entrega 4: elaboração de 4 cenários de análise/problema (C01 a C04) com autoria individual, questões de refinamento via taxonomia SBD, cenários refinados e extração de elementos canônicos | Necessidade de aprofundar as dores reais do usuário (pesquisa acadêmica, governança corporativa, engenharia de código aberto e tutoria de graduação) sem antecipar a interface | docs/04_cenarios_problema.md, RASTREABILIDADE.md | Equipe de IHC (Pedro Correia, Vitor Vianna, Pedro Satoru, Hugo Nomura) |
| 29/09/2026 | Conclusão da Entrega 5: modelagem completa de tarefas HTA, GOMS e CTT (1 de cada por integrante, totalizando 12 modelos) ancoradas na arquitetura do TCC e nos cenários C01 a C04 | Necessidade de decompor formalmente as tarefas humanas de parametrização, auditoria de Fresh Context, critérios de aceite e visualização em tempo real | docs/05_analise_tarefas.md, RASTREABILIDADE.md, assets/05_tarefas/* | Equipe de IHC (Pedro Correia, Vitor Vianna, Pedro Satoru, Hugo Nomura) |
| 12/10/2026 | Revisão da Entrega 5: planos HTA, metas completas GOMS, relações CTT, duas execuções em T03, falhas/cancelamento e sincronização de figuras | Conferência com hta.md e goms_e_ctt.md | Histórico de revisões em docs/05_analise_tarefas.md | Revisão documental assistida; autorias originais preservadas |
| 04/11/2026 | Revisão da análise de tarefas: organização dos 12 modelos por aluno, simplificação e diagramas Mermaid no Markdown | Revisão documental baseada nas Entregas 1–4 e nos materiais da disciplina | docs/05_analise_tarefas.md, RASTREABILIDADE.md | Autorias originais preservadas |
| 09/11/2026 | Entrega 6: seis estados de baixa fidelidade derivados do front do TCC; simulação pendente | Orientação do usuário para refletir a interface disponível e preservar os padrões; inspeção de App.tsx/App.css e dados demonstrativos | docs/06_prototipacao_papel.md, assets/06_prototipos/, instrumentos/06_roteiro_simulacao.md | Equipe 18; autoria preservada, preparação assistida |

## Como usar

- Use identificadores estáveis (`H01`, `P01`, `C01`, `T01`, `M01`, `F01`, `UT01`).
- Quando uma necessidade/problema tiver origem em hipótese da Entrega 1, cite o ID correspondente.
- Em TCC sem interface original, pelo menos uma linha deve mostrar claramente **como uma capacidade técnica chega até uma tarefa de usuário e uma tela/fluxo**.
- Uma linha pode se desdobrar quando um objetivo possui múltiplos caminhos.
- Não force relação inexistente: se algo ainda não foi modelado, marque `PENDENTE`.
- Ao remover uma funcionalidade, registre a decisão em vez de apagar silenciosamente o histórico.
- Dashboard, CRUD, filtros e relatórios só devem aparecer quando houver objetivo/tarefa que os justifique.
