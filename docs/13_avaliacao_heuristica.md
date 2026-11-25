# Entrega 13 — Avaliação de IHC por inspeção heurística

**Data:** 25/11/2026  
**Status:** 🟩 concluída  
**Responsabilidade:** 1 avaliação completa por integrante, sobre todas as telas/estados relevantes do projeto.

## Objetivo da atividade

Encontrar problemas de usabilidade por inspeção sistemática da interface com as **10 heurísticas de Nielsen**. Cada avaliador trabalha individualmente primeiro; depois a equipe consolida problemas duplicados e prioridades.

> **Parte de violações:** registre somente problemas reais. Não invente uma violação para “preencher” cada heurística. Para provar que todas foram exercitadas, use a **matriz de cobertura H1–H10**. Para heurísticas sem violação, a disciplina solicita um exemplo didático de boa prática.

## 1. Heurísticas adotadas

1. Visibilidade do status do sistema
2. Compatibilidade entre o sistema e o mundo real
3. Controle e liberdade do usuário
4. Consistência e padrões
5. Prevenção de erros
6. Reconhecimento em vez de memorização
7. Flexibilidade e eficiência de uso
8. Estética e design minimalista
9. Ajudar usuários a reconhecer, diagnosticar e recuperar-se de erros
10. Ajuda e documentação

## Cobertura especial para interfaces administrativas e analíticas

Quando existirem, não limite a avaliação às “telas principais”. Inspecione também:

- dashboard em estados normal, vazio e erro;
- filtros sem resultado e filtros combinados;
- relatórios e exportação;
- histórico/listas longas;
- formulários CRUD (criação, edição, exclusão, validação);
- alteração de perfil/permissão;
- confirmações de ações destrutivas;
- processamento/loading/progresso;
- falha e recuperação;
- comparação de resultados;
- mensagens de termos técnicos, métricas e recomendações;
- ajuda/documentação contextual.

Em TCCs técnicos, observe especialmente se a interface comunica o estado do processamento e traduz informações técnicas para o vocabulário do usuário escolhido.

## 2. Escopo da inspeção

| Item | Definição |
|---|---|
| Versão avaliada | [F] Figma [Equipe 18 — Ralph Loop](https://www.figma.com/design/xM3OURAVqzYAlJRBdXwD0h?node-id=7-2), base E11-2026-11-25-r1 da [Entrega 12](12_planejamento_avaliacao.md). Apresentação e nove capturas F01–F09 da [Entrega 11](11_figma.md) consultadas em 25/11/2026. Nenhuma alteração no Figma nesta revisão. |
| Telas/estados | [F] Material de referência: nove capturas e percursos documentados do protótipo. A01–A04 contemplam F01–F09 e suas variantes de entrada, configuração, espera, conclusão, ausência, falha, cancelamento, retomada e preservação do par, conforme o catálogo da [Entrega 11](11_figma.md#catálogo-de-telasestados). A cobertura complementar considera os estados descritos no catálogo. |
| Fluxos | M01–M04 da [Entrega 10](10_molic.md), UT01–UT04 da [Entrega 8](08_engenharia_usabilidade.md) e QA01–QA05 da [Entrega 12](12_planejamento_avaliacao.md). Histórico, benchmark, análise, administração, CRUD, filtros e exportação não integram o recorte navegável; aparecem apenas como contexto da barra original. Não são estados avaliados nem novas exigências de tela. |
| Dispositivo/viewport | [F] Base visual: capturas com largura de 1440 px e apresentação 1440 × 900 no Brave, monitor 1920 × 1080, scale-down; Escape no detalhe verificado. Resoluções de referência para A01–A04: 1440 × 900 e 1366 × 768, com rolagem da página e do painel conforme a Entrega 11. Navegação por Tab, leitor de tela e conformidade Web ficam fora deste escopo. |
| Avaliadores | A01–A04 = Pedro Correia, Vitor Vianna, Pedro Satoru e Hugo Nomura, identificados com nomes completos/matrículas nos blocos individuais; todos cobrem o mesmo escopo e H1–H10, com ênfases de análise distintas. |

[F] As Entregas 6–12 estão concluídas. A entrevista final de U01 da [Entrega 6](06_prototipacao_papel.md), em 16/11/2026, sustenta A01–A04/R01–R03: P07 e P03-R1 já estão materializadas no Figma. O envio por cartão foi mantido para reavaliação de expectativa; a conferência humana continua necessária. I01–I04 da [Entrega 7](07_coleta_dados.md) permanecem instrumentos previstos; esta inspeção não é sua aplicação. O01–O08/S01–S12 da [Entrega 9](09_modelo_conceitual.md) orientam a leitura dos controles e das mensagens. MU01–MU04 não foram medidas e H01/H02 e L07-01/02 continuam abertas.

## 3. Procedimento individual

Cada avaliador deve:

1. percorrer os fluxos/telas ao menos uma vez para familiarização;
2. inspecionar novamente aplicando sistematicamente H1–H10;
3. registrar cada problema com evidência e contexto;
4. atribuir severidade **depois de compreender bem o problema**, justificando a decisão;
5. não discutir achados com os demais antes de terminar a inspeção individual, quando o objetivo for preservar independência.

### Escala de severidade (0–4)

| Grau | Interpretação |
|---:|---|
| 0 | não é considerado problema de usabilidade |
| 1 | problema cosmético; corrigir se houver tempo |
| 2 | problema menor; baixa prioridade |
| 3 | problema maior; alta prioridade |
| 4 | catástrofe de usabilidade; correção imperativa antes de disponibilizar |

Ao justificar, considere **frequência, impacto e persistência** do problema no contexto real de uso.

### Processo/Fluxograma Avaliação Heurística

![Processo da avaliação heurística](../assets/13_heuristica/processo_avaliacao.png)

*Figura 1 — preparação, coleta, interpretação, consolidação e relato, com retorno para reinspeção após correções. Fonte: elaboração a partir de “Avaliação de Usabilidade por Inspeções”, pp. 8 e 15–16. [Fonte editável](../assets/13_heuristica/processo_avaliacao.svg).*

Os registros A01–A04 estão organizados pela sequência de análise individual e consolidação. O [formulário](../instrumentos/formulario_heuristica_modelo.md) orienta os registros.

**Percurso completo da inspeção — referência comum aos quatro registros, nas duas resoluções:**

- **F01:** entrada vazia/preenchida, seleção de Inferência Simples/Ralph, envio por cartão ou ação de envio e manutenção da pergunta ao abrir a configuração.
- **F02:** parâmetros de referência, limite zero com mensagem/envio bloqueado, correção/restauração, alternativa 25.000/0,5 e “Usar padrões e enviar”; catálogo com informações ausentes explícitas. Não se cria falha remota de catálogo que não integra o recorte.
- **F03:** espera antes do primeiro passo e processamento com registros; Gráfico/Chat, envio ocupado e cancelamento; repetição da alternância com reinício da espera, inclusive no Ralph do par.
- **F04:** conclusão em Gráfico/Chat, resposta e etapas, rolagem, resumo de contexto/total e aviso de que verificação automática não certifica a resposta.
- **F05:** abrir B.3 ou C.1 ausente, rolar painel, fechar por botão/fundo/Escape, consultar a mesma etapa no Chat e voltar sem reexecutar; preservar o par ao sair do detalhe.
- **F06:** falha antes do primeiro passo, aviso sem resposta final, detalhe técnico sob demanda, nova tentativa no modo atual e encerramento; falha do Direto e do segundo fluxo conservando a entrada.
- **F07:** par parcial, aguardando, com falha, cancelado e completo; Direto preservado, repetição somente de Ralph, retorno da inspeção e confirmação de novo par; desistir da mudança conserva o estado anterior.
- **F08:** cancelamento voluntário distinto de falha/conclusão, reexecução em Gráfico/Chat e encerramento; no par, manter Direto e executar somente Ralph.
- **F09:** espera, resposta, falha e nova tentativa do Direto; ausência de consumo/duração indicada; passagem para o par sem redigitar e sem acrescentar o cancelamento exclusivo do Ralph.

[H] Na resolução de 1366 × 768, considera-se o mesmo conteúdo e destinos da variante registrada na 11: informação abaixo da dobra é alcançada por rolagem, sem tratar recorte inicial como perda de conteúdo. Não foram acrescentados problemas específicos dessa resolução sem evidência. Histórico, filtros, exportação, administração e CRUD não têm estados funcionais nesses percursos e permanecem não aplicáveis. Os registros A01–A04 contemplam esta lista e a matriz H1–H10.

---

## Avaliador A01 — Pedro Henrique Correia de Oliveira — 22.222.009-7

**Registro de avaliação:** 25/11/2026 — E11-2026-11-25-r1. [H] Ênfase: conferência de premissas e previsibilidade das ações, tomando P01/M01 como ênfase, sem limitar a cobertura dos demais fluxos. Percurso completo F01–F09/M01–M04 e variantes listadas no §3, em 1440 × 900 e 1366 × 768.

### 4. Matriz de cobertura das 10 heurísticas

| Heurística | Telas/fluxos examinados | Houve violação? | IDs dos achados | Exemplo de boa prática se não violada |
|---|---|---|---|---|
| H1 | F01–F09/M01–M04; foco F03/F04/F06–F09 | sim | A01-V03 | — |
| H2 | F01–F09/M01–M04; foco F01/F02/F04/F05 | sim | A01-V02 | — |
| H3 | F01–F09/M01–M04; foco F03/F05–F08 | não | — | Cancelar execução, Fechar/Escape e Manter o par atual |
| H4 | F01–F09/M01–M04; foco F01/F03–F09 | sim | A01-V01 | — |
| H5 | F01–F09/M01–M04; foco F01/F02/F07 | sim | A01-V01 | — |
| H6 | F01–F09/M01–M04; foco F01/F02/F04/F05/F07/F09 | não | — | Pergunta, configuração e respostas do par identificadas |
| H7 | F01–F09/M01–M04; foco F03–F05/F07 | sim | A01-V03 | — |
| H8 | F01–F09/M01–M04; foco F01–F09 e rolagem | não | — | Detalhe lateral sob demanda e resumo agrupado |
| H9 | F01–F09/M01–M04; foco F02/F06–F09 | não | — | Falha com nova tentativa no modo atual e entrada mantida |
| H10 | F01–F09/M01–M04; foco F01/F02/F04/F05/F07 | sim | A01-V02 | — |

### 5. Declaração de violações

| ID | Heurística | Tela/estado | Problema observado | Evidência | Severidade | Justificativa da severidade | Recomendação |
|---|---|---|---|---|---:|---|---|
| A01-V01 | H4/H5 | F01 — cartões com pergunta preenchida | O cartão parece selecionar a abordagem, mas envia quando a pergunta está preenchida. No cenário de conferir parâmetros antes de executar, a consequência não é anunciada pelo controle. | [Print anotado](../assets/13_heuristica/v01.png); F01 preenchida → cartão Ralph → F03 (7:8 → 7:29); Direto: 7:14 → 7:113 | 2 | [H] Frequência potencial: cada troca com pergunta pronta. Impacto: envio antes da conferência; Ralph permite cancelar. Persistência: a mesma aparência conserva a ambiguidade nas próximas entradas. | Explicitar o envio no texto do cartão quando houver pergunta: “Enviar com Inferência Simples”/“Enviar com Ralph”; manter seleção com campo vazio e reavaliar a expectativa em UT02. |
| A01-V02 | H2/H10 | F02 — controle Temperatura; também F01 | O parâmetro Temperatura apresenta valor/controle sem explicar seu efeito. Ao preparar condições comparáveis, a pessoa não encontra orientação no próprio campo. | [Print anotado](../assets/13_heuristica/v03.png) | 2 | [H] Frequência: consulta à configuração por quem desconhece o termo. Impacto: escolha sem entender o efeito, contornável mantendo padrões. Persistência: ausência de ajuda em toda nova consulta. | Acrescentar explicação de variação das respostas e orientação para manter o mesmo valor na comparação, com padrões/valores disponíveis visíveis e sem promessa de exatidão. |
| A01-V03 | H1/H7 | F03 — espera Gráfico/Chat; Ralph em F07 | A alternância é oferecida durante a execução, mas reinicia a espera local sem aviso; consultar outro formato adia a resposta na apresentação. | [Print anotado](../assets/13_heuristica/v04.png); [condição da 12](12_planejamento_avaliacao.md#f-plano-de-análise) | 2 | [H] Frequência: alternância antes de concluir. Impacto: espera adicional que interfere em MU02, contornável mantendo o modo. Persistência: o reinício reaparece a cada troca. | Preservar temporizador comum entre modos. Até isso ser possível, manter a condição de espera fixa da 12, explicar a restrição e registrar integralmente as alternâncias; reinspecionar antes de permitir troca livre na espera. |

**Qualidade do relato:** o problema deve ser observável e localizado. Evite “interface confusa” sem dizer **o que**, **onde**, **quando** e **para quem**.

![A01-V01 — envio implícito pelo cartão](../assets/13_heuristica/v01.png)

*Figura 2 — F01 com os cartões destacados. O percurso confirma a consequência descrita em A01-V01. [Fonte editável](../assets/13_heuristica/v01.svg).*

### 6. Boas práticas — heurísticas não violadas (atividade didática)

#### Uso das Heurísticas

| Heurística sem violação | Exemplo no sistema | Evidência | Por que atende |
|---|---|---|---|
| H3 | Cancelar execução, Fechar/Escape e Manter o par atual | [F05](../assets/11_figma/f05.png); [F08](../assets/11_figma/f08.png); [F07 e confirmação](11_figma.md#f07--par-incompletocompleto-na-sessão) | Oferecem saídas explícitas; fechar detalhe ou desistir da mudança conserva o trabalho anterior. |
| H6 | Pergunta, configuração e respostas do par identificadas | [F07](../assets/11_figma/f07.png); [F04](../assets/11_figma/f04.png) | Permite reconhecer condições e comparar sem memorizar uma resposta nem reconstruir a entrada. |
| H8 | Detalhe lateral sob demanda e resumo agrupado | [F04](../assets/11_figma/f04.png); [F05](../assets/11_figma/f05.png) | Mantém a síntese localizável e separa conteúdo da etapa dos metadados, com rolagem quando necessária. |
| H9 | Falha com nova tentativa no modo atual e entrada mantida | [F06](../assets/11_figma/f06.png); [recuperações](11_figma.md#f06--falha-e-recuperação-no-modo-atual) | Indica que não houve resposta final e oferece retomada; falha, espera e cancelamento têm mensagens distintas. |

## Avaliador A02 — Vitor Monteiro Vianna — 22.223.085-6

**Registro de avaliação:** 25/11/2026 — E11-2026-11-25-r1. [H] Ênfase: interpretação de configuração e recursos, tomando P02/M02 como ênfase, sem limitar a cobertura dos demais fluxos. Percurso completo F01–F09/M01–M04 e variantes listadas no §3, em 1440 × 900 e 1366 × 768.

### 4. Matriz de cobertura das 10 heurísticas

| Heurística | Telas/fluxos examinados | Houve violação? | IDs dos achados | Exemplo de boa prática se não violada |
|---|---|---|---|---|
| H1 | F01–F09/M01–M04; foco F03/F04/F06–F09 | sim | A02-V03 | — |
| H2 | F01–F09/M01–M04; foco F01/F02/F04/F05 | sim | A02-V01 | — |
| H3 | F01–F09/M01–M04; foco F03/F05–F08 | não | — | Cancelar execução, Fechar/Escape e Manter o par atual |
| H4 | F01–F09/M01–M04; foco F01/F03–F09 | sim | A02-V02 | — |
| H5 | F01–F09/M01–M04; foco F01/F02/F07 | não | — | Limite zero bloqueia envio e permite corrigir/restaurar |
| H6 | F01–F09/M01–M04; foco F01/F02/F04/F05/F07/F09 | não | — | Pergunta, configuração e respostas do par identificadas |
| H7 | F01–F09/M01–M04; foco F03–F05/F07 | sim | A02-V03 | — |
| H8 | F01–F09/M01–M04; foco F01–F09 e rolagem | não | — | Detalhe lateral sob demanda e resumo agrupado |
| H9 | F01–F09/M01–M04; foco F02/F06–F09 | não | — | Falha com nova tentativa no modo atual e entrada mantida |
| H10 | F01–F09/M01–M04; foco F01/F02/F04/F05/F07 | sim | A02-V01 | — |

### 5. Declaração de violações

| ID | Heurística | Tela/estado | Problema observado | Evidência | Severidade | Justificativa da severidade | Recomendação |
|---|---|---|---|---|---:|---|---|
| A02-V01 | H2/H10 | F02 — controle Temperatura; também F01 | Temperatura não tem explicação contextual. No cenário de justificar as condições de uma comparação, o valor isolado não ajuda a decidir o que manter ou alterar. | [Print anotado](../assets/13_heuristica/v03.png), área Temperatura da captura F02 | 2 | [H] Frequência: preparação e revisão dos parâmetros. Impacto: interpretação inadequada das condições; padrões e explicação externa permitem prosseguir. Persistência: lacuna reaparece enquanto a ajuda não existir. | Acrescentar explicação de variação das respostas e orientação para manter o mesmo valor na comparação, com padrões/valores disponíveis visíveis e sem promessa de exatidão. |
| A02-V02 | H4 | F01 — cartões com pergunta preenchida | Depois de preencher a questão, escolher outro fluxo pelo cartão executa imediatamente. O rótulo da abordagem não diferencia a seleção anterior do envio atual. | [Print anotado](../assets/13_heuristica/v01.png), F01 → F03/F09 | 2 | [H] Frequência potencial: escolha de abordagem com entrada válida. Impacto: execução não planejada, sem perda obrigatória da pergunta. Persistência: diferença de efeito precisa ser lembrada em cada uso. | Explicitar o envio no texto do cartão quando houver pergunta: “Enviar com Inferência Simples”/“Enviar com Ralph”; manter seleção com campo vazio e reavaliar a expectativa em UT02. |
| A02-V03 | H1/H7 | F03 — espera Gráfico/Chat; Ralph em F07 | Trocar Gráfico/Chat reinicia o temporizador da apresentação. Isso adiciona espera decorrente de navegação, embora a interface a apresente como mudança de visualização. | [Print anotado](../assets/13_heuristica/v04.png); [condição da 12](12_planejamento_avaliacao.md#f-plano-de-análise) | 2 | [H] Frequência: mudança de modo na espera. Impacto: tempo de interação deixa de depender apenas do percurso previsto; a condição fixa da 12 contorna o problema. Persistência: cada troca pode repetir o atraso. | Preservar temporizador comum entre modos. Até isso ser possível, manter a condição de espera fixa da 12, explicar a restrição e registrar integralmente as alternâncias; reinspecionar antes de permitir troca livre na espera. |

**Qualidade do relato:** o problema deve ser observável e localizado. Evite “interface confusa” sem dizer **o que**, **onde**, **quando** e **para quem**.

![A02-V01 — temperatura sem explicação contextual](../assets/13_heuristica/v03.png)

*Figura 3 — F02 com o parâmetro destacado. [Fonte editável](../assets/13_heuristica/v03.svg).*

### 6. Boas práticas — heurísticas não violadas (atividade didática)

| Heurística sem violação | Exemplo no sistema | Evidência | Por que atende |
|---|---|---|---|
| H3 | Cancelar execução, Fechar/Escape e Manter o par atual | [F05](../assets/11_figma/f05.png); [F08](../assets/11_figma/f08.png); [F07 e confirmação](11_figma.md#f07--par-incompletocompleto-na-sessão) | Oferecem saídas explícitas; fechar detalhe ou desistir da mudança conserva o trabalho anterior. |
| H5 | Limite zero bloqueia envio e permite corrigir/restaurar | [F02 e regras de validação](11_figma.md#f02--configuração-válidainválida); [captura](../assets/11_figma/f02.png) | Na variante descrita, impede execução com limite inválido e mantém a pergunta; a confirmação também previne substituir o par sem aviso. |
| H6 | Pergunta, configuração e respostas do par identificadas | [F07](../assets/11_figma/f07.png); [F04](../assets/11_figma/f04.png) | Permite reconhecer condições e comparar sem memorizar uma resposta nem reconstruir a entrada. |
| H8 | Detalhe lateral sob demanda e resumo agrupado | [F04](../assets/11_figma/f04.png); [F05](../assets/11_figma/f05.png) | Mantém a síntese localizável e separa conteúdo da etapa dos metadados, com rolagem quando necessária. |
| H9 | Falha com nova tentativa no modo atual e entrada mantida | [F06](../assets/11_figma/f06.png); [recuperações](11_figma.md#f06--falha-e-recuperação-no-modo-atual) | Indica que não houve resposta final e oferece retomada; falha, espera e cancelamento têm mensagens distintas. |

[F] A lacuna de explicação de contexto e total registrada em 24/11/2026 não permanece como violação da versão atual: [F04](../assets/11_figma/f04.png) explica contexto da etapa, total e necessidade de tarifas externas; [F05](../assets/11_figma/f05.png) explicita que contexto não é consumo total nem acesso integral ao raciocínio. O limite de ✓ também está escrito no resultado/detalhe. Não se atribui essa solução à inspeção atual, pois já integra a Entrega 11. Os exemplos são didáticos; compreensão efetiva será investigada em MU04.

## Avaliador A03 — Pedro Henrique Satoru Lima Takahashi — 22.123.019-6

**Registro de avaliação:** 25/11/2026 — E11-2026-11-25-r1. [H] Ênfase: comparação do par e continuidade entre modos, tomando P03/M03 como ênfase, sem limitar a cobertura dos demais fluxos. Percurso completo F01–F09/M01–M04 e variantes listadas no §3, em 1440 × 900 e 1366 × 768.

### 4. Matriz de cobertura das 10 heurísticas

| Heurística | Telas/fluxos examinados | Houve violação? | IDs dos achados | Exemplo de boa prática se não violada |
|---|---|---|---|---|
| H1 | F01–F09/M01–M04; foco F03/F04/F06–F09 | sim | A03-V01 | — |
| H2 | F01–F09/M01–M04; foco F01/F02/F04/F05 | sim | A03-V03 | — |
| H3 | F01–F09/M01–M04; foco F03/F05–F08 | não | — | Cancelar execução, Fechar/Escape e Manter o par atual |
| H4 | F01–F09/M01–M04; foco F01/F03–F09 | sim | A03-V02 | — |
| H5 | F01–F09/M01–M04; foco F01/F02/F07 | não | — | Limite zero bloqueia envio e permite corrigir/restaurar |
| H6 | F01–F09/M01–M04; foco F01/F02/F04/F05/F07/F09 | não | — | Pergunta, configuração e respostas do par identificadas |
| H7 | F01–F09/M01–M04; foco F03–F05/F07 | sim | A03-V01 | — |
| H8 | F01–F09/M01–M04; foco F01–F09 e rolagem | não | — | Detalhe lateral sob demanda e resumo agrupado |
| H9 | F01–F09/M01–M04; foco F02/F06–F09 | não | — | Falha com nova tentativa no modo atual e entrada mantida |
| H10 | F01–F09/M01–M04; foco F01/F02/F04/F05/F07 | sim | A03-V03 | — |

### 5. Declaração de violações

| ID | Heurística | Tela/estado | Problema observado | Evidência | Severidade | Justificativa da severidade | Recomendação |
|---|---|---|---|---|---:|---|---|
| A03-V01 | H1/H7 | F03 — espera Gráfico/Chat; Ralph em F07 | A comparação em andamento oferece Gráfico/Chat, mas alternar reinicia a espera. Trocas repetidas podem impedir que o temporizador termine enquanto a pessoa acompanha os dois formatos. | [Print anotado](../assets/13_heuristica/v04.png), controle Gráfico/Chat e mensagem de espera; percurso 7:29 ↔ 7:32; [catálogo da 11](11_figma.md#catálogo-de-telasestados); [condição da 12](12_planejamento_avaliacao.md#f-plano-de-análise) | 3 | [H] Frequência condicional: cada troca durante a espera. Impacto alto: a alternância repetida pode impedir conclusão e comprometer MU02. Persistência: o efeito se renova a cada mudança; parar de alternar é um contorno, mas exige conhecer uma restrição que a mensagem não comunica. | Preservar temporizador comum entre modos. Até isso ser possível, manter a condição de espera fixa da 12, explicar a restrição e registrar integralmente as alternâncias; reinspecionar antes de permitir troca livre na espera. |
| A03-V02 | H4 | F01 — cartões com pergunta preenchida | O cartão é usado como seleção com campo vazio e como envio após preencher. Essa mudança implícita pode iniciar a abordagem antes de terminar de conferir o par de condições. | [Print anotado](../assets/13_heuristica/v01.png), F01 → F03/F09 | 2 | [H] Frequência potencial: preparação de cada novo par. Impacto: execução extra contornável, sem custo monetário medido. Persistência: a regra de mudança de efeito permanece implícita. | Explicitar o envio no texto do cartão quando houver pergunta: “Enviar com Inferência Simples”/“Enviar com Ralph”; manter seleção com campo vazio e reavaliar a expectativa em UT02. |
| A03-V03 | H2/H10 | F02 — controle Temperatura; também F01 | A configuração exibe Temperatura sem ajuda. A pessoa consegue copiar um valor, mas precisa de conhecimento anterior para interpretar a escolha na comparação. | [Print anotado](../assets/13_heuristica/v03.png) | 2 | [H] Frequência: ajuste de condições entre pares. Impacto: escolha sem orientação de efeito; manter o padrão contorna. Persistência: falta de ajuda acompanha todas as comparações. | Acrescentar explicação de variação das respostas e orientação para manter o mesmo valor na comparação, com padrões/valores disponíveis visíveis e sem promessa de exatidão. |

**Qualidade do relato:** o problema deve ser observável e localizado. Evite “interface confusa” sem dizer **o que**, **onde**, **quando** e **para quem**.

![A03-V01 — alternância durante a espera](../assets/13_heuristica/v04.png)

*Figura 4 — F03 com alternância e mensagem destacadas; a imagem localiza o problema temporal descrito no registro, sem funcionar como cronometração. [Fonte editável](../assets/13_heuristica/v04.svg).*

### 6. Boas práticas — heurísticas não violadas (atividade didática)

| Heurística sem violação | Exemplo no sistema | Evidência | Por que atende |
|---|---|---|---|
| H3 | Cancelar execução, Fechar/Escape e Manter o par atual | [F05](../assets/11_figma/f05.png); [F08](../assets/11_figma/f08.png); [F07 e confirmação](11_figma.md#f07--par-incompletocompleto-na-sessão) | Oferecem saídas explícitas; fechar detalhe ou desistir da mudança conserva o trabalho anterior. |
| H5 | Limite zero bloqueia envio e permite corrigir/restaurar | [F02 e regras de validação](11_figma.md#f02--configuração-válidainválida); [captura](../assets/11_figma/f02.png); confirmação do par: 7:101 → 13:943 → Manter o par atual → 7:101 | Na variante descrita, impede execução com limite inválido e mantém a pergunta; a confirmação também previne substituir o par sem aviso. |
| H6 | Pergunta, configuração e respostas do par identificadas | [F07](../assets/11_figma/f07.png); [F04](../assets/11_figma/f04.png); retorno do detalhe: 7:71 → Voltar ao par → 7:95 | Permite reconhecer condições e comparar sem memorizar uma resposta nem reconstruir a entrada. |
| H8 | Detalhe lateral sob demanda e resumo agrupado | [F04](../assets/11_figma/f04.png); [F05](../assets/11_figma/f05.png) | Mantém a síntese localizável e separa conteúdo da etapa dos metadados, com rolagem quando necessária. |
| H9 | Falha com nova tentativa no modo atual e entrada mantida | [F06](../assets/11_figma/f06.png); [recuperações](11_figma.md#f06--falha-e-recuperação-no-modo-atual) | Indica que não houve resposta final e oferece retomada; falha, espera e cancelamento têm mensagens distintas. |

## Avaliador A04 — Hugo Emílio Nomura — 22.123.051-9

**Registro de avaliação:** 25/11/2026 — E11-2026-11-25-r1. [H] Ênfase: vocabulário e recuperação para estudante, tomando P04/M04 como ênfase, sem limitar a cobertura dos demais fluxos. Percurso completo F01–F09/M01–M04 e variantes listadas no §3, em 1440 × 900 e 1366 × 768.

### 4. Matriz de cobertura das 10 heurísticas

| Heurística | Telas/fluxos examinados | Houve violação? | IDs dos achados | Exemplo de boa prática se não violada |
|---|---|---|---|---|
| H1 | F01–F09/M01–M04; foco F03/F04/F06–F09 | sim | A04-V03 | — |
| H2 | F01–F09/M01–M04; foco F01/F02/F04/F05 | sim | A04-V02 | — |
| H3 | F01–F09/M01–M04; foco F03/F05–F08 | não | — | Cancelar execução, Fechar/Escape e Manter o par atual |
| H4 | F01–F09/M01–M04; foco F01/F03–F09 | sim | A04-V01 | — |
| H5 | F01–F09/M01–M04; foco F01/F02/F07 | sim | A04-V01 | — |
| H6 | F01–F09/M01–M04; foco F01/F02/F04/F05/F07/F09 | não | — | Pergunta, configuração e respostas do par identificadas |
| H7 | F01–F09/M01–M04; foco F03–F05/F07 | sim | A04-V03 | — |
| H8 | F01–F09/M01–M04; foco F01–F09 e rolagem | não | — | Detalhe lateral sob demanda e resumo agrupado |
| H9 | F01–F09/M01–M04; foco F02/F06–F09 | não | — | Falha com nova tentativa no modo atual e entrada mantida |
| H10 | F01–F09/M01–M04; foco F01/F02/F04/F05/F07 | sim | A04-V02 | — |

### 5. Declaração de violações

| ID | Heurística | Tela/estado | Problema observado | Evidência | Severidade | Justificativa da severidade | Recomendação |
|---|---|---|---|---|---:|---|---|
| A04-V01 | H4/H5 | F01 — cartões com pergunta preenchida | O cartão com nome de abordagem envia a pergunta sem uma indicação de envio no próprio texto. No cenário de experimentar a seleção, isso pode iniciar uma execução antes da intenção de enviar. | [Print anotado](../assets/13_heuristica/v01.png), F01 → F03/F09 | 2 | [H] Frequência potencial: escolha após preencher a questão. Impacto: envio involuntário, recuperável pelo cancelamento Ralph. Persistência: ambiguidade reaparece; o comportamento precisa ser aprendido por tentativa. | Explicitar o envio no texto do cartão quando houver pergunta: “Enviar com Inferência Simples”/“Enviar com Ralph”; manter seleção com campo vazio e reavaliar a expectativa em UT02. |
| A04-V02 | H2/H10 | F02 — controle Temperatura; também F01 | O estudante encontra Temperatura (0,3), mas nenhuma explicação de uso junto ao controle. A semelhança com uma palavra cotidiana não esclarece seu significado na configuração. | [Print anotado](../assets/13_heuristica/v03.png) | 2 | [H] Frequência: contato de iniciante com configuração. Impacto: escolha sem compreender o parâmetro, com padrões como contorno. Persistência: ajuda continua ausente nas próximas sessões. | Acrescentar explicação de variação das respostas e orientação para manter o mesmo valor na comparação, com padrões/valores disponíveis visíveis e sem promessa de exatidão. |
| A04-V03 | H1/H7 | F03 — espera Gráfico/Chat; Ralph em F07 | A mensagem permite alternar o formato durante a execução sem avisar que a apresentação reinicia a espera; a pessoa pode interpretar o atraso como dificuldade de processamento. | [Print anotado](../assets/13_heuristica/v04.png); [condição da 12](12_planejamento_avaliacao.md#f-plano-de-análise) | 2 | [H] Frequência: troca de modo enquanto aguarda. Impacto: atraso e possível interpretação errada do andamento, sem perda obrigatória da entrada. Persistência: reinício repetido; manter o modo permite concluir. | Preservar temporizador comum entre modos. Até isso ser possível, manter a condição de espera fixa da 12, explicar a restrição e registrar integralmente as alternâncias; reinspecionar antes de permitir troca livre na espera. |

**Qualidade do relato:** o problema deve ser observável e localizado. Evite “interface confusa” sem dizer **o que**, **onde**, **quando** e **para quem**.

### 6. Boas práticas — heurísticas não violadas (atividade didática)

| Heurística sem violação | Exemplo no sistema | Evidência | Por que atende |
|---|---|---|---|
| H3 | Cancelar execução, Fechar/Escape e Manter o par atual | [F05](../assets/11_figma/f05.png); [F08](../assets/11_figma/f08.png); [F07 e confirmação](11_figma.md#f07--par-incompletocompleto-na-sessão); Escape no detalhe e reexecução no Chat | Oferecem saídas explícitas; fechar detalhe ou desistir da mudança conserva o trabalho anterior. |
| H6 | Pergunta, configuração e respostas do par identificadas | [F07](../assets/11_figma/f07.png); [F04](../assets/11_figma/f04.png) | Permite reconhecer condições e comparar sem memorizar uma resposta nem reconstruir a entrada. |
| H8 | Detalhe lateral sob demanda e resumo agrupado | [F04](../assets/11_figma/f04.png); [F05](../assets/11_figma/f05.png) | Mantém a síntese localizável e separa conteúdo da etapa dos metadados, com rolagem quando necessária. |
| H9 | Falha com nova tentativa no modo atual e entrada mantida | [F06](../assets/11_figma/f06.png); [recuperações](11_figma.md#f06--falha-e-recuperação-no-modo-atual); Gráfico: 7:77 → Tentar de novo → 7:29; falha no Chat: 7:80 | Indica que não houve resposta final e oferece retomada; falha, espera e cancelamento têm mensagens distintas. |

> Repita a seção para A02, A03... um avaliador por integrante.

## 7. Consolidação da equipe

Problemas iguais ou muito semelhantes encontrados por avaliadores diferentes devem ser consolidados, preservando quem os encontrou.

**Consolidação:** os 12 registros individuais foram agrupados por causa e consequência em três problemas únicos. Os responsáveis abaixo orientam o plano de correção.

| ID consolidado | Achados individuais | Heurística | Problema | Severidade final | Prioridade | Responsável pela correção |
|---|---|---|---|---:|---|---|
| HC01 | A01-V01, A02-V02, A03-V02, A04-V01 | H4/H5 | Envio pelo cartão sem consequência explícita | 2 | baixa | Pedro Correia — texto dos cartões |
| HC02 | A01-V02, A02-V01, A03-V03, A04-V02 | H2/H10 | Temperatura sem explicação contextual | 2 | baixa | Vitor Vianna — conteúdo da ajuda; Hugo Nomura — apresentação |
| HC03 | A01-V03, A02-V03, A03-V01, A04-V03 | H1/H7 | Alternância reinicia a espera da apresentação | 3 | alta | Pedro Satoru — continuidade do temporizador; Hugo Nomura — comportamento dos controles |

[H] HC01/HC02 permanecem em 2 porque há contornos pelos controles atuais/padrões e não se demonstrou impedimento da tarefa. Em HC03, A01/A02/A04 atribuíram 2 e A03 atribuiu 3. A consolidação adota 3 pelo impacto da alternância repetida na conclusão e na medição de UT02/MU02: a condição de espera fixa da 12 permite o estudo sob restrição, mas não corrige a inconsistência da interface. Não se usa média das notas. Não é 4 porque o percurso permanece concluível sem alternar e há cancelamento/retomada.

## 8. Síntese e plano de melhoria

- Quantidade de problemas por heurística e severidade.
- Problemas críticos/graves que bloqueiam teste ou release.
- Padrões recorrentes entre telas.
- Correções que serão feitas antes/para a avaliação com usuários.

[F] **Quantidade:** 12 registros individuais, sendo 11 com severidade 2 e um com severidade 3, consolidados em três problemas únicos: dois de severidade final 2 e um de severidade final 3. Contando problemas consolidados por heurística: H1 = 1, H2 = 1, H3 = 0, H4 = 1, H5 = 1, H6 = 0, H7 = 1, H8 = 0, H9 = 0, H10 = 1. São seis associações para três problemas, sem dupla contagem dos problemas associados a mais de uma heurística. A quantidade de registros por problema não representa frequência observada de erros de usuários.

[H] **Bloqueios/prioridade:** HC03 deve ser tratado antes de permitir alternância livre durante a espera e antes de medir MU02 nessa condição. Enquanto isso, o piloto e o teste podem seguir somente a condição de modo fixo já planejada na 12, registrando as trocas e seus tempos integrais. Não foi definido problema de severidade 4. Esse julgamento não é liberação de um produto real.

[H] **Padrões:** HC01 e HC03 têm diferença entre a ação aparente e sua consequência: selecionar também envia; alternar também reinicia a espera. HC02 exige conhecimento prévio para configurar. HC01 retoma A03 da entrevista da 6 e S02/M01–M04/UT02; HC02 relaciona S03/O05 à manutenção de condições em UT02; HC03 afeta S04/O06/M01–M04 e MU02. P07/P03-R1 são soluções já presentes na versão avaliada, sem se tornarem novas correções desta inspeção.

[H] **Plano de melhoria e verificação:**

1. Pedro Satoru/Hugo: manter estado/temporizador ao alternar Gráfico/Chat. Critério de reinspeção: uma execução continua a mesma após trocas, sem reiniciar a espera; pergunta, modo, eventual Direto disponível e ações de saída permanecem coerentes. Se a ferramenta impedir, manter a restrição da 12 e o aviso correspondente.
2. Pedro Correia: explicitar o envio dos cartões com pergunta preenchida. Critério: a consequência aparece antes do clique, a seleção com campo vazio é preservada e o percurso ainda mantém a configuração/entrada; retomar a expectativa no pós-UT02.
3. Vitor/Hugo: incluir ajuda de Temperatura, com alcance e orientação de manter condições comparáveis. Critério: texto acessível junto ao parâmetro, valores/padrões legíveis e nenhuma promessa de correção científica; os valores escolhidos continuam identificados no par.
4. Registrar revisão E11-2026-11-25-r2 após aplicar mudanças; repetir o percurso completo do §3 nas duas resoluções, sobretudo F02 inválida, falhas Ralph/Direto, preservação do par, C.1 e rolagem. Usar os critérios acima como roteiro de reinspeção, depois pilotar UT02/UT03 e congelar a versão para a Entrega 14.

A entrega reúne quatro registros H1–H10, variantes contempladas, boas práticas, duplicatas consolidadas, severidades e plano de correção. As correções do plano e a reinspeção após implementá-las são ações futuras, não mudanças feitas no Figma/TCC nesta revisão. Não há nova coleta, MU01–MU04 medida, validação de H01/H02/L07-01/02 ou execução da Entrega 14.

Fontes: IHC-FEI/index.html, Tópico 13; “Avaliação de Usabilidade por Inspeções”, arquivo 2544, pp. 2–16 (atividade individual p. 8, frequência/impacto/persistência pp. 11–14 e processo/prints/exercício didático pp. 15–16); “Modelo 02 Avaliacao Heuristica.doc”, arquivo 2546, tabelas 1–3; catálogo de estados da Entrega 11 e condições da Entrega 12. O vídeo complementar do Tópico 13 não pôde ser recuperado na consulta anterior; não é evidência de conteúdo assistido. A atividade remota da p. 17 pertence à observação, tratada no planejamento da 12 e na Entrega 14.

Revisão de 25/11/2026: Figma pronto incorporado e entrevista final da 6 reconhecida; explicações de contexto/total registradas como boa prática; envio implícito, Temperatura sem ajuda e reinício da espera registrados em A01–A04/HC01–HC03. Evidências, percursos e boas práticas integrados aos quatro registros individuais. A severidade final 3 de HC03 está justificada no §7. Feedbacks das Entregas 3/4, sem data interna, preservados quanto a perfis, decisão humana e distinção hipótese/evidência; não há parecer específico do professor para a 13.

## Checklist

- [x] Cada integrante fez uma inspeção completa e identificada.
- [x] Todas as telas/estados relevantes foram examinados.
- [x] Estados administrativos, filtros, relatórios, históricos, processamento e erros foram incluídos quando existentes.
- [x] A inspeção avaliou a interface/protótipo, não o mérito técnico do algoritmo/modelo.
- [x] H1–H10 aparecem na matriz de cobertura de cada avaliador.
- [x] Parte de violações contém apenas violações, sem “forçar” exemplos.
- [x] Todo problema tem print/localização e contexto.
- [x] Severidade possui justificativa, não apenas número.
- [x] Recomendação resolve a causa ou reduz o impacto.
- [x] Achados duplicados foram consolidados ao final.
