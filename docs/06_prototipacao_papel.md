# Entrega 6 — Prototipação em papel

**Data:** 08/11/2026  
**Revisão:** 09/11/2026  
**Status:** 🟨 em andamento — simulação com participante pendente  
**Responsabilidade:** 1 solução integrada por equipe

## Objetivo da atividade

Externalizar rapidamente ideias de interação em baixa fidelidade para explorar alternativas antes de investir em detalhes visuais. O valor da atividade está no **ciclo construir → simular → observar → revisar**, não na beleza do desenho.

**Autoria:** Equipe 18 — Pedro Henrique Correia de Oliveira (22.222.009-7), Vitor Monteiro Vianna (22.223.085-6), Pedro Henrique Satoru Lima Takahashi (22.123.019-6) e Hugo Emílio Nomura (22.123.051-9). Preservam-se as autorias dos modelos da Entrega 5. A preparação dos esboços e desta revisão foi assistida por IA; não há sessão humana registrada.

## 1. Escopo do protótipo

**Personas:** P01 — Dra. Mariana Siqueira; P02 — Carlos Eduardo Prado; P03 — Lucas Zanin; P04 — Beatriz Fagundes. A persona prioritária continua sendo P01.  
**Cenários/tarefas cobertos:** C01/T01 e C04/T04 no percurso de envio, acompanhamento e conferência; C02/T02 e C03/T03 parcialmente na seleção visual e inspeção de tokens/contexto.  
**Objetivos principais:** enviar uma pergunta, acompanhar as etapas recebidas, conferir critérios e consultar a resposta final e os metadados disponíveis.

**[F] Base visual:** o front do TCC está em apps/frontend (fonte: `AI-Harness-Beyond-Software-Engineering/apps/frontend`). Foram lidos `src/App.tsx`, `src/App.css`, `src/index.css`, `package.json` e `vite.config.ts`. Os esboços v2 preservam a tela inicial, os rótulos dos controles, a timeline e a divisão entre **Open Thinking** (65%) e **Result** (35%) após o término. A verificação foi por inspeção do código; os SVGs são desenhos de baixa fidelidade, não capturas de execução do front.

**[H]** H01 (preferência pela timeline) e H02 (compreensão dos indicadores) permanecem abertas. **[?]** A simulação com alguém que não elaborou as telas ainda precisa ocorrer.

## 1.1 Possíveis famílias de interface

Foram adotadas apenas as famílias presentes no front e pertinentes às tarefas:

- **configuração/parametrização:** seletores visuais de fluxo e modelo na tela inicial;
- **entrada de dados:** pergunta em campo compacto ou expandido;
- **acompanhamento de execução:** timeline de mensagens agrupada em A — Setup, B — Loop de Raciocínio e C — Síntese Final;
- **resultados e inspeção:** resposta no painel Result e critérios/metadados nos próprios cards da timeline.

Não se acrescentaram telas ou botões de Gráfico/Chat, Detalhes, Copiar, histórico, custo monetário ou recuperação dedicada. A leitura dos detalhes usa a rolagem do painel; a cópia, quando necessária à tarefa, é a seleção de texto pelo navegador para registro externo.

### Limites encontrados no front disponível

- `selectedFlow` e `selectedModel` controlam a marcação dos seletores, mas não são usados por `doStream`. O envio utiliza sempre `/v1/message/reasoning`, com `openai/gpt-4o-mini` no corpo da requisição. Assim, a interface apresenta as opções Inferência simples/Ralph e Llama 3.1 8B/70B/405B, mas esta versão não implementa a comparação efetiva entre essas escolhas.
- `handleSend` limpa o campo e o resultado anterior; os seletores pertencem à tela inicial, que desaparece após o primeiro envio. Não há botão para voltar a ela nem garantia de preservar a pergunta. Reiniciar a página é uma ação do navegador, não um controle criado para o protótipo.
- A entrada vazia desabilita Enviar; não há mensagem de validação de campo obrigatório. Durante o envio, o campo fica desabilitado e o botão mostra `...`.
- Ao capturar uma falha, o front acrescenta uma mensagem `Erro:` à timeline e encerra o processamento. O painel Result pode ficar vazio. Não há tela própria de falha nem confirmação de sucesso baseada apenas na abertura desse painel.
- Tokens e janela de contexto aparecem no rodapé do card quando há `contextId`. `Σ` representa o acumulado recebido, e não uma parcela a somar. Não há painel agregado de custo ou inspeção integral de contexto.

Esses limites são registrados nesta entrega; o TCC foi mantido somente para leitura e as tarefas anteriores não foram alteradas para esconder as lacunas.

## 2. Fluxos escolhidos

| Fluxo | Tarefa/objetivo | Por que foi priorizado |
|---|---|---|
| PF01 | T01/T04 — inserir a pergunta, acompanhar as etapas, conferir condições e confrontar a resposta com fontes/anotações | Percurso de P01 e P04, ambas primárias na Entrega 3 revisada; usa a tela inicial, Open Thinking e Result do front. |
| PF02 | T02/T03 — localizar verificação, nova tentativa e metadados de janela/tokens por rolagem | Permite explorar a compreensão dos dados já exibidos, sem inventar modos de visualização, painel de custos ou tela de detalhes. |

A comparação efetiva entre Inferência simples e Ralph de T03 permanece limitada pela ligação dos seletores ao envio. A seleção visual pode ser simulada, mas não demonstra que o modelo/fluxo selecionado foi executado.

## 3. Telas e estados

Um protótipo integrado, composto por **seis estados de baixa fidelidade e um mapa**. As imagens abaixo são PNGs para exibição no Markdown; os [SVGs editáveis/imprimíveis](../assets/06_prototipos/) foram preservados com os mesmos nomes-base. P01–P06 identificam folhas nesta seção; P01–P04 nas entregas anteriores continuam identificando personas. Os estados de processamento, resultado, inspeção e erro representam variações da mesma interface, não novas páginas.

![Mapa do protótipo baseado no front do TCC](../assets/06_prototipos/prototipo_fluxo_01.png)

*Figura 1 — Navegação v2. Fonte: elaboração assistida por IA para a Equipe 18, com base no front do TCC.*

| Estado | Conteúdo e controles do front | Transição | Relação com tarefas |
|---|---|---|---|
| P01 — Tela inicial | Marca central, seletores Fluxo/Modelo, pergunta compacta, ↗ e Enviar; vazio desabilita envio | Digitar mantém P01; ↗ → P02; Enviar/Enter válido → P03 | Preparação de T01–T04; seletores com limitação funcional descrita acima |
| P02 — Entrada expandida | Mesma tela inicial com textarea, ↙ e dica Ctrl+Enter para enviar | ↙ → P01; Enviar/Ctrl+Enter válido → P03 | Revisar enunciado e condições em T01/T04 |
| P03 — Processando | Badge processando..., Open Thinking em toda a largura, contador de etapas e cards; entrada no rodapé desabilitada | Novas mensagens atualizam P03; término → P04; exceção capturada → P06 | Acompanhamento de T01–T04 |
| P04 — Resultado | Open Thinking à esquerda (65%) e Result à direita (35%); campo vazio no rodapé | Rolar timeline → P05; digitar nova pergunta e enviar → P03, substituindo execução anterior | Conferência em T01/T04; leitura de dados em T02/T03 |
| P05 — Inspeção por rolagem | Mesmo layout de P04, mostrando verificação rejeitada, nova tentativa e janela retomada | Rolar novamente → outro trecho de P04; não inicia execução | Critérios em T01/T02/T04 e contexto em T03 |
| P06 — Erro no painel | Mensagem Erro: no card de Execução; Result vazio na ocorrência ilustrada; campo liberado | Digitar novamente e enviar → P03; a entrada anterior não é recuperada automaticamente | Limite comum de falhas da Entrega 5 |

![P01 — tela inicial com seletores e entrada compacta](../assets/06_prototipos/p01_inicio.png)

*Figura 2 — P01. A disposição e os rótulos seguem o hero de App.tsx; a entrada vazia deixa Enviar indisponível.*

![P02 — tela inicial com entrada expandida](../assets/06_prototipos/p02_entrada_expandida.png)

*Figura 3 — P02. O controle ↗/↙ expande/recolhe a entrada; não abre detalhes de uma tarefa.*

![P03 — Open Thinking durante o processamento](../assets/06_prototipos/p03_processamento.png)

*Figura 4 — P03. Antes do término, a timeline ocupa a largura disponível; Result ainda não está visível.*

![P04 — Open Thinking e Result após o término](../assets/06_prototipos/p04_resultado.png)

*Figura 5 — P04. A divisão 65%/35% segue as regras de App.css. O campo de nova pergunta fica no rodapé.*

![P05 — inspeção dos cards por rolagem](../assets/06_prototipos/p05_verificacao_contexto.png)

*Figura 6 — P05. Recorte da timeline na tarefa de números pares: rejeição por resolver antecipadamente a questão, nova tentativa e metadados. Não é uma tela modal de detalhes.*

![P06 — erro apresentado na timeline](../assets/06_prototipos/p06_erro.png)

*Figura 7 — P06. Cenário de exceção compatível com catch/finally de App.tsx; não é evidência de falha ocorrida em teste.*

Figuras 2–7: elaboração assistida por IA para a Equipe 18 a partir do código do front. Conteúdos e valores de demonstração foram extraídos de `_RAW_MESSAGES`/`_TOKEN_META` em chain_of_thought_usecase.py (fonte: `AI-Harness-Beyond-Software-Engineering/apps/backend/src/application/usecases/chain_of_thought_usecase.py`). O serviço atual transmite uma sequência fixa, ignorando `_user_input`: esses dados são **demonstrativos**, não resultados de inferência ou avaliação com usuários.

O exemplo trata as opções (2, 4, 6), primalidade, paridade e valor maior que 2; a resposta demonstrativa é **D) Nenhuma das anteriores**. A rejeição da Tarefa 2 acontece por antecipar a resposta final e avaliar condições de outras tarefas, não por classificar incorretamente a paridade. Os cards ilustrados preservam essa distinção e os metadados originais.

## 4. Simulação / walkthrough

Simular com uma pessoa que não participou da elaboração das telas. Um colega pode participar desta iteração formativa; isso não substitui os participantes finais da Entrega 14. `[?]` O roteiro anteriormente referenciado como `instrumentos/06_roteiro_simulacao.md` não está presente neste checkout, conforme conferência de 15/11/2026; sua disponibilização permanece pendente junto da simulação.

| Observação | Tela/ação | Evidência | Consequência para o design |
|---|---|---|---|
| Sessão com participante pendente | PF01/PF02, P01–P06 | Nenhum registro de participação disponível | Não concluir a entrega nem afirmar validação; observar localização de critérios, distinção entre janela/acumulado e interpretação de erro. |

A inspeção do código e a revisão das folhas são verificações documentais, não uma simulação com participante.

## 5. Alterações após a simulação

| Antes | Problema | Depois | Justificativa |
|---|---|---|---|
| Não se aplica: sessão ainda não realizada | Não há achados de participante | Revisão pós-simulação pendente | Registrar observações reais e decisões de revisar/manter/investigar antes de avançar com alegação de validação. |

**Revisão documental de 09/11/2026, anterior à sessão:** os oito estados genéricos da v1 foram substituídos por seis estados derivados do front. Foram retirados controles inexistentes, preservada a disposição dos painéis e corrigida a origem dos dados demonstrativos. Essa revisão responde à orientação do usuário, não a feedback do professor ou resultado de teste. `[?]` O registro anteriormente referenciado como `docs/justificativas/06_prototipacao_papel/justificativas.md` não está presente neste checkout, conforme conferência de 15/11/2026; sua disponibilização permanece pendente.

## Referências e rastreabilidade

- App.tsx (fonte: `AI-Harness-Beyond-Software-Engineering/apps/frontend/src/App.tsx`): `heroInput`, `footerInput`, `expandBtn`, `sendBtn`, `handleSend`, `doStream` e JSX dos painéis/hero. Fonte da estrutura, dos rótulos e das limitações descritas; consulta em 09/11/2026.
- App.css (fonte: `AI-Harness-Beyond-Software-Engineering/apps/frontend/src/App.css`): `.hero__inner`, `.panels--split .thinking-panel`, `.result-panel--visible`, `.panel__content`, `.chat-bar` e `.input-wrap--expanded`; index.css (fonte: `AI-Harness-Beyond-Software-Engineering/apps/frontend/src/index.css`): base tipográfica. Cores/estética foram reduzidas a monocromia para manter baixa fidelidade.
- chain_of_thought_usecase.py (fonte: `AI-Harness-Beyond-Software-Engineering/apps/backend/src/application/usecases/chain_of_thought_usecase.py`): `_RAW_MESSAGES`, `_TOKEN_META` e `execute`; sequência e contagens demonstrativas. router.py (fonte: `AI-Harness-Beyond-Software-Engineering/apps/backend/src/infra/routes/v1/message/router.py`): `/reasoning` transmite essa sequência.
- [Entregas 1](01_conhecendo_o_problema.md), [3](03_personas_contexto_jornada.md), [4](04_cenarios_problema.md) e [5](05_analise_tarefas.md): requisitos F01–F04, personas/cenários e tarefas T01–T04; [matriz de rastreabilidade](../RASTREABILIDADE.md), tabelas existentes de relações e padrões.
- Slides de prototipação (fonte: `IHC-FEI/materiais/37158__CC8122-Prototipo.pdf`), pp. 2, 4 e 8 (wireframe e computador humano), 9–13 (fluxos, estados e sessão), 14 e 20 (critérios de saída/checklist). Exemplos visuais conferidos na preparação de 08/11/2026. Índice da disciplina (fonte: `IHC-FEI/index.html`), Tópico 6. Não houve consulta audiovisual nem correção específica do professor informada.

## Histórico de revisões

| Data | Revisão |
|---|---|
| 08/11/2026 | Preparação inicial da entrega, folhas e roteiro; simulação pendente. |
| 09/11/2026 | Revisão solicitada pelo usuário: esboços derivados do front disponível no TCC; registro dos limites reais; README e rastreabilidade preenchidos nas estruturas existentes. |
| 09/11/2026 | Correção de exibição: sete imagens renderizadas em PNG, com links do relatório/roteiro atualizados e SVGs preservados como fontes editáveis. |
| 15/11/2026 | Links a arquivos fora do projeto convertidos em citações textuais, conforme nova regra do usuário; duas referências internas ausentes registradas como pendências. Fontes, conteúdo dos protótipos e pendência de simulação preservados. |

## Checklist

- [x] O protótipo cobre tarefas relevantes da Entrega 5; limites de T02/T03 estão explícitos.
- [x] Cada tela/estado pode ser justificado por tarefa, decisão ou informação necessária e localizado no front.
- [x] O projeto não criou dashboard/CRUD/login apenas para parecer completo.
- [x] Telas/estados estão numerados e navegáveis na documentação.
- [ ] Há pelo menos uma simulação/walkthrough com participante documentado.
- [ ] Críticas da simulação geraram decisão de revisão.
- [x] O protótipo continua em baixa fidelidade; detalhes visuais não mascaram problemas de fluxo.

**Pendências:** realizar a simulação, registrar achados e verificar decisões de revisão. A comparação efetiva de fluxos/modelos de T03 não pode ser apresentada como disponível nesta versão do front; a inspeção não demonstra acurácia do harness.
