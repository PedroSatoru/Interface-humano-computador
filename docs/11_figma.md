# Entrega 11 — Protótipo no Figma

**Data:** 25/11/2026  
**Status:** 🟩 concluída  
**Responsabilidade:** 1 protótipo integrado por equipe cobrindo os fluxos MoLIC. Se a turma exigir divisão individual, identifique o responsável por cada fluxo/tela.

## Objetivo da atividade

Materializar o modelo de interação em um protótipo navegável, preservando a lógica dos objetivos, tópicos, signos, feedbacks, alternativas e recuperações definidos anteriormente.

## Biblioteca de possibilidades para projetos técnicos

O protótipo deve materializar os fluxos definidos nas entregas anteriores. Dependendo do escopo, podem fazer sentido:

1. **Dashboard:** indicadores, alertas, estado, tendências e atalhos para tarefas frequentes.
2. **Configuração/parametrização:** escolhas, presets, validação e explicação de opções técnicas.
3. **Entrada de dados:** upload, conexão, seleção, pré-visualização e validação.
4. **Processamento:** fila, status, progresso, cancelamento, falha e reexecução.
5. **Relatório/resultados:** síntese, métricas, gráficos, explicação, exportação e compartilhamento.
6. **Histórico:** busca, filtros, ordenação, paginação, detalhes e repetição de execução.
7. **Comparação:** antes/depois, modelo A/B, execução A/B, baseline ou períodos.
8. **Explicabilidade:** confiança, fatores, evidências, limitações e correção/contestação.
9. **Administração:** usuários, grupos, perfis, permissões, integrações e políticas.
10. **CRUDs de domínio:** somente quando criar/consultar/editar/excluir representa tarefa real.
11. **Auditoria/logs:** histórico de alterações e eventos em linguagem adequada.
12. **Alertas/ocorrências:** severidade, impacto, ação, responsável e resolução.
13. **Ajuda/documentação:** apoio contextual a tarefas complexas.

### Estados que não podem ser esquecidos

Quando aplicável, considere: vazio/sem dados; carregamento/processamento; sucesso; erro de entrada; erro de processamento; filtro sem resultados; permissão insuficiente; confirmação de ação destrutiva; cancelamento/desfazer/recuperação; dados desatualizados/conflito.

> Esta lista é repertório de design, **não uma exigência de quantidade de telas**. A rastreabilidade deve explicar por que cada tela existe.

## Link do Figma

**Protótipo:** [Abrir apresentação](https://www.figma.com/proto/xM3OURAVqzYAlJRBdXwD0h?node-id=7-2&starting-point-node-id=7%3A2&scaling=scale-down)  
**Arquivo editável:** [Equipe 18 — Ralph Loop | Entrega 11](https://www.figma.com/design/xM3OURAVqzYAlJRBdXwD0h?node-id=7-2)  
**Última verificação de permissão:** 25/11/2026 — arquivo e apresentação abertos em janela anônima, sem solicitação de acesso; visitantes podem visualizar e o proprietário mantém a edição.

[F] Um arquivo integrado, com 47 estados em 1440 × 900 e as mesmas variantes em 1366 × 768, nas páginas “01 · Protótipo” e “03 · 1366 × 768”. A página “02 · Componentes” reúne 32 componentes locais e nove capturas de página completa para exportação. Textos, controles, formas, cartões e painéis são camadas nativas editáveis; a marca original é um asset de imagem isolado, sem achatamento da interface. O guia inicial oferece os percursos UT01–UT04 e falhas preparadas. A auditoria conferiu 478 transições sem destinos inválidos; a revisão na apresentação verificou envio, falha, nova tentativa no Chat, cancelamento/reexecução, comparação com preservação do par, detalhe e rolagem. Trata-se de verificação do protótipo, sem novos testes com participantes.

[F] A base é a [Entrega 6](06_prototipacao_papel.md), entrevista final de 16/11/2026: A01/R01 → comparação P07; A02/R02 → recuperação P03-R1; A03 mantém o envio por cartão para reavaliação; A04/R03 preservam a conferência externa. P07/P03-R1 estão materializadas como interação simulada neste Figma e continuam sem implementação no TCC. Os instrumentos I01–I04 da [Entrega 7](07_coleta_dados.md) ainda serão aplicados; UT01–UT04 e MU01–MU04 da [Entrega 8](08_engenharia_usabilidade.md) orientam a avaliação futura, sem metas medidas. Objetivos/signos da [Entrega 9](09_modelo_conceitual.md) e M01–M04 da [Entrega 10](10_molic.md) mantêm seus identificadores. H01/H02 e L07-01/02 continuam abertas.

> Teste o link em janela anônima. O avaliador deve conseguir abrir o protótipo sem solicitar permissão.

## Cobertura MoLIC → Figma

| MoLIC | Objetivo | Fluxo/telas no Figma | Estados de erro/recuperação | Responsável |
|---|---|---|---|---|
| M01 | O01/O05/O06/O07 | F01 → F02 opcional → F03 → F04 ↔ F05 | Entrada inválida em F02; falha F06; cancelamento F08; detalhe ausente em F05 | Pedro Henrique Correia de Oliveira — 22.222.009-7 |
| M02 | O02/O05–O08 | F01 → F02 opcional → F03 → F04 ↔ F05; contexto/total no resumo e no detalhe | F06/F08; ausência como “não informado”; dinheiro depende de dados externos | Vitor Monteiro Vianna — 22.223.085-6 |
| M03 | O03/O05–O08 | F01 → F09 → F07 parcial → F03 → F07 completo ↔ F04/F05; F02 opcional | F07 preserva Direto na falha/cancelamento do Ralph; repete só o indisponível; mudança de condições confirma outro par | Pedro Henrique Satoru Lima Takahashi — 22.123.019-6 |
| M04 | O04/O05/O06/O07 | F01 → F02 opcional → F03 → F04 ↔ F05 | F02 inválido; F06/F08; encerrar com dúvida permanece válido | Hugo Emílio Nomura — 22.123.051-9 |

## Catálogo de telas/estados

### F01 — Pergunta vazia/preenchida

![F01 — Pergunta vazia/preenchida](../assets/11_figma/f01.png)

*F01 — captura de página completa exportada do Figma em 25/11/2026. Fonte: elaboração da Equipe 18 a partir da interface do projeto e das revisões da Entrega 6.*

**Objetivo do usuário:** Formular pergunta e escolher fluxo  
**Signos principais:** S01/S02  
**Origem no MoLIC:** M01–M04 / informar pergunta e configuração

A coluna central mantém pergunta antes dos cartões Inferência Simples/Ralph Loop Adaptado e da configuração. Com o campo vazio, o cartão apenas seleciona o fluxo. Ao clicar no campo, a apresentação carrega o exercício preparado; com pergunta preenchida, o cartão ou Enviar mensagem inicia F03 (Ralph) ou F09 (Direto), sem segundo clique obrigatório. Enter também envia com foco no protótipo. A apresentação usa textos preparados e não aceita digitação livre; o arquivo permite editar os textos.

> Documente também estados que muitas equipes esquecem: carregamento, vazio, confirmação, sucesso, erro, permissão negada, cancelamento, desfazer/voltar quando aplicável.

### F02 — Configuração válida/inválida

![F02 — Configuração válida/inválida](../assets/11_figma/f02.png)

*F02 — captura de página completa exportada do Figma em 25/11/2026. Fonte: elaboração da Equipe 18 a partir da interface do projeto e das revisões da Entrega 6.*

**Objetivo do usuário:** Conferir as condições da execução  
**Signos principais:** S02/S03  
**Origem no MoLIC:** M01–M04 / informar pergunta e configuração

É o recorte da configuração da mesma home, por rolagem: provedor OpenRouter, máximo de tokens por sessão, temperatura em controle deslizante e catálogo demonstrativo. A referência usa modelo-demonstrativo, 50.000 tokens por sessão e temperatura 0,3. Zero é inválido: a pergunta é mantida, a mensagem explica o intervalo e o envio fica desabilitado; corrigir ou Restaurar padrões retorna aos valores de referência. A variante 25.000/0,5 explora mudança de condições; o botão “Usar padrões e enviar” explicita o retorno aos parâmetros de referência antes de executar. Preços, contexto e vazão do catálogo ficam “não informado”, sem dados de serviço inventados. Valores livres e integração técnica não são simulados.

> Documente também estados que muitas equipes esquecem: carregamento, vazio, confirmação, sucesso, erro, permissão negada, cancelamento, desfazer/voltar quando aplicável.

### F03 — Processamento Ralph

![F03 — Processamento Ralph](../assets/11_figma/f03.png)

*F03 — captura de página completa exportada do Figma em 25/11/2026. Fonte: elaboração da Equipe 18 a partir da interface do projeto e das revisões da Entrega 6.*

**Objetivo do usuário:** Reconhecer o andamento e poder interromper  
**Signos principais:** S04/S06  
**Origem no MoLIC:** M01–M04 / acompanhar execução

A alternância Gráfico/Chat fica centralizada. Há espera antes do primeiro passo e processamento com registros demonstrativos, sem percentuais fictícios. O envio permanece ocupado; Cancelar execução leva a F08 ou ao par cancelado em F07. O temporizador preparado leva à resposta ou à falha após 10 s. Trocar a visualização não representa nova inferência, mas reinicia o temporizador da apresentação; essa limitação deve ser considerada na medição futura. No percurso de comparação, Direto permanece consultável durante o processamento do Ralph; para sair dessa espera, usa-se o cancelamento.

> Documente também estados que muitas equipes esquecem: carregamento, vazio, confirmação, sucesso, erro, permissão negada, cancelamento, desfazer/voltar quando aplicável.

### F04 — Resposta e conferência

![F04 — Resposta e conferência](../assets/11_figma/f04.png)

*F04 — captura de página completa exportada do Figma em 25/11/2026. Fonte: elaboração da Equipe 18 a partir da interface do projeto e das revisões da Entrega 6.*

**Objetivo do usuário:** Localizar síntese, etapas e verificação antes de aproveitar  
**Signos principais:** S05–S09  
**Origem no MoLIC:** M01/M02/M04 / conferir; M03 / inspecionar Ralph

O Gráfico mantém fases, tarefas, contexto, resposta final e resumo; o Chat organiza pergunta, etapas e resposta em coluna. A rolagem permite consultar o conteúdo completo. A inspeção clicável usa B.3 — Verificação e o estado de ausência C.1; os demais registros situam as fases. O critério registra uma verificação automática e não certifica correção. A referência da tarefa e os registros em caderno/parecer continuam externos. Na comparação, Voltar ao par conserva as duas respostas.

> Documente também estados que muitas equipes esquecem: carregamento, vazio, confirmação, sucesso, erro, permissão negada, cancelamento, desfazer/voltar quando aplicável.

### F05 — Detalhe aberto/fechado e dado ausente

![F05 — Detalhe aberto/fechado e dado ausente](../assets/11_figma/f05.png)

*F05 — captura de página completa exportada do Figma em 25/11/2026. Fonte: elaboração da Equipe 18 a partir da interface do projeto e das revisões da Entrega 6.*

**Objetivo do usuário:** Relacionar o registro à condição que está conferindo  
**Signos principais:** S06–S09  
**Origem no MoLIC:** M01–M04 / examinar etapa e seu alcance

O painel à direita mostra o conteúdo e as estatísticas da etapa selecionada. Fechar, Escape com foco no protótipo ou o fundo retornam ao Gráfico; Ver no Modo Chat leva à mesma etapa. C.1 possui variante própria no Chat: conteúdo, critério, resultado e contexto não informados, sem preencher ✓ ou zero. O painel tem rolagem nas duas resoluções. O retorno da inspeção preserva o par de M03.

> Documente também estados que muitas equipes esquecem: carregamento, vazio, confirmação, sucesso, erro, permissão negada, cancelamento, desfazer/voltar quando aplicável.

### F06 — Falha e recuperação no modo atual

![F06 — Falha e recuperação no modo atual](../assets/11_figma/f06.png)

*F06 — captura de página completa exportada do Figma em 25/11/2026. Fonte: elaboração da Equipe 18 a partir da interface do projeto e das revisões da Entrega 6.*

**Objetivo do usuário:** Reconhecer a falha e retomar a mesma entrada  
**Signos principais:** S04/S11/S12  
**Origem no MoLIC:** M01–M04 / recuperar falha

A falha preparada pode ocorrer antes do primeiro passo, sem resposta final. O aviso encerra a espera e mantém a pergunta/configuração. Tentar de novo retoma o fluxo correspondente; Chat e Gráfico do Ralph recuperam no modo atual, e o Direto usa sua própria espera. Encerrar permanece disponível. No Gráfico, a recuperação representa P03-R1; no Chat, reaproveita P06 da base. Se falhar o segundo fluxo, F07 conserva Direto e repete somente Ralph. O detalhe técnico descreve a falha simulada, sem logs reais.

> Documente também estados que muitas equipes esquecem: carregamento, vazio, confirmação, sucesso, erro, permissão negada, cancelamento, desfazer/voltar quando aplicável.

### F07 — Par incompleto/completo na sessão

![F07 — Par incompleto/completo na sessão](../assets/11_figma/f07.png)

*F07 — captura de página completa exportada do Figma em 25/11/2026. Fonte: elaboração da Equipe 18 a partir da interface do projeto e das revisões da Entrega 6.*

**Objetivo do usuário:** Comparar sem redigitar nem perder uma resposta  
**Signos principais:** S01–S03/S05/S10/S12  
**Origem no MoLIC:** M03 / comparar o par

P07 materializa o par na sessão: Direto disponível e Ralph ainda não executado, aguardando, indisponível, cancelado ou concluído. O cartão Ralph reutiliza a pergunta e a configuração de referência. Após concluir, ambas as respostas ficam rotuladas; inspecionar Ralph e retornar mantém o par. Alterar pergunta/configuração pede confirmação de outro par; cancelar a mudança conserva exatamente o estado anterior, inclusive quando ainda parcial ou com falha. As duas respostas demonstrativas coincidem em D, sem induzir superioridade de um fluxo. A proposta continua sem implementação no TCC.

> Documente também estados que muitas equipes esquecem: carregamento, vazio, confirmação, sucesso, erro, permissão negada, cancelamento, desfazer/voltar quando aplicável.

### F08 — Cancelamento e reexecução Ralph

![F08 — Cancelamento e reexecução Ralph](../assets/11_figma/f08.png)

*F08 — captura de página completa exportada do Figma em 25/11/2026. Fonte: elaboração da Equipe 18 a partir da interface do projeto e das revisões da Entrega 6.*

**Objetivo do usuário:** Distinguir interrupção voluntária de falha  
**Signos principais:** S04/S12  
**Origem no MoLIC:** M01–M04 / retomar após cancelamento

Cancelar execução apresenta “Execução cancelada.”, sem indicador de espera ativo nem mensagem de sucesso. Executar de novo mantém a entrada e retoma Ralph no modo atual; Encerrar também é possível. No par, Direto permanece disponível e somente Ralph é reexecutado. O cancelamento pertence ao Ralph, conforme o front consultado; não foi acrescentado ao Direto.

> Documente também estados que muitas equipes esquecem: carregamento, vazio, confirmação, sucesso, erro, permissão negada, cancelamento, desfazer/voltar quando aplicável.

### F09 — Direto aguardando/com resposta

![F09 — Direto aguardando/com resposta](../assets/11_figma/f09.png)

*F09 — captura de página completa exportada do Figma em 25/11/2026. Fonte: elaboração da Equipe 18 a partir da interface do projeto e das revisões da Entrega 6.*

**Objetivo do usuário:** Obter a resposta do outro fluxo em condições mantidas  
**Signos principais:** S01–S05/S10  
**Origem no MoLIC:** M03 / obter primeiro resultado; entrada comum aos demais

O chat de Inferência Simples apresenta pergunta, espera e resposta Direto, sem alternância Gráfico/Chat nem cancelamento exclusivo do Ralph. O resultado permite Comparar com Ralph → F07 parcial. A falha preparada oferece Tentar de novo com a mesma entrada → F09; dados de consumo/duração ausentes são identificados como não informados. Não se atribuem preço, acurácia ou latência real ao material demonstrativo.

> Documente também estados que muitas equipes esquecem: carregamento, vazio, confirmação, sucesso, erro, permissão negada, cancelamento, desfazer/voltar quando aplicável.

## Sistema visual e consistência

| Elemento | Regra adotada | Justificativa |
|---|---|---|
| Tipografia | Inter: corpo 16 px, rótulos 14 px, metadados 13 px; títulos 18/24/32 px; entrelinha 150% | Inter é a alternativa prevista no CSS do front e disponível no Figma; SF Pro Text não estava disponível. A hierarquia preserva leitura de respostas longas |
| Cores | Base clara do front: #F5F5F7, #FFFFFF e #1D1D1F; acentos com texto; ação #0066CC, verde #19763B e erro #B42318 | Preservar o vocabulário visual e reforçar contraste; cores claras de estado ficam nos fundos. Ausência não recebe aprovação |
| Componentes | Componentes locais com propriedades/variantes; campo de pergunta, cartões, configuração, controle de temperatura, alternância, mensagens, resumo e painel. Espaçamento em múltiplos de 4 px; cantos 6/10/14/20 px | Mesma disposição e vocabulário do front b1b95cc; componentes equivalentes compartilham suas definições editáveis |
| Feedback | Espera, conclusão, falha, cancelamento e ausência têm mensagens próprias; Tentar de novo e Executar de novo têm usos distintos | S04/S11/S12 e as saídas do MoLIC; P03-R1 mantém a recuperação no modo atual e P07 preserva a resposta disponível |

## Verificação de acessibilidade básica

Para produto Web, considere critérios pertinentes da WCAG vigente (por exemplo, contraste, foco, tamanho de alvo, texto alternativo e navegação por teclado quando aplicáveis). Para outras plataformas, use as recomendações adequadas ao contexto.


[F] Conferência visual nas duas resoluções, com rolagem de conteúdo e painel. Os controles principais têm alvos de pelo menos 24 × 24 px; botões de ação têm 44 px de altura. Há variante de foco e contorno no campo preenchido; cor é acompanhada de rótulos e mensagens. Na paleta usada, o menor contraste de texto conferido foi 4,66:1 (texto secundário sobre o fundo claro); os contornos dos campos foram reforçados. Enter para envio e Escape no detalhe dependem de foco no protótipo. A ordem completa de Tab, semântica de controles, texto alternativo da marca decorativa e leitor de tela devem ser verificados na implementação Web; o Figma não comprova conformidade do produto. Referência: [W3C, WCAG 2.2](https://www.w3.org/TR/WCAG22/), critérios 1.4.1, 1.4.3, 1.4.11, 2.1.1, 2.4.7 e 2.5.8, consultada em 25/11/2026.

[F] Toda inferência, falha, resposta e contagem deste arquivo é simulada. O exercício da Entrega 6 pergunta qual número entre 2, 4 e 6 é primo, par e maior que 2, com A) 2, B) 4, C) 6 e D) Nenhuma das anteriores; não se confunde D com ∅ de C04. Tokens/contexto são dados demonstrativos e não medições do TCC; dinheiro exige consumo por chamada e tarifas externas. O recorte permite examinar interação de T01–T04, sem validar conteúdo científico/financeiro, aprendizagem ou preferência por timeline.

[F] A apresentação usa pergunta e parâmetros preparados, sem entrada livre ou chamada ao serviço. O plano Starter limita ações avançadas: cada visita a um estado de processamento tem espera de 10 s; trocar Gráfico/Chat reinicia o temporizador visual. Para a medição futura de MU02 sob espera fixa, manter o modo durante a espera e registrar separadamente percursos que o alternarem; a decisão de teste deverá constar na Entrega 12 antes da coleta. Isso não altera retrospectivamente a meta nem declara resultado atingido. Histórico, benchmark, análise e administração de modelos não integram os percursos avaliados e aparecem apenas como contexto da barra original.

Fontes consultadas: IHC-FEI, index.html, Tópico 11, “Prototipação da Interface Usando Figma” (usar os resultados do papel e produzir a primeira versão); Entregas 6–10 nos vínculos acima; front em AI-Harness-Beyond-Software-Engineering/apps/frontend/src/, revisão b1b95cc: HomePage, RunConfigBar, Composer, RalphView, RalphGraphMode, RalphChatMode, StepDetailPanel, RunSummaryPanel, SimpleChatView e styles/tokens.css, sem executar os serviços de IA. Os vídeos do Tópico 11 não foram consultados integralmente e não são usados como evidência. Os feedbacks das Entregas 3/4, sem data interna, foram retomados quanto à prioridade dos perfis, conferência humana e limites dos indicadores; não há novo parecer do professor para a Entrega 11.

## Checklist

- [x] Link do Figma está acessível.
- [x] Há screenshots representativos no repositório.
- [x] Todos os MoLIC relevantes estão cobertos.
- [x] Estados de erro, feedback e recuperação foram prototipados.
- [x] Terminologia/signos são consistentes com Entrega 9.
- [x] Componentes equivalentes se comportam de forma consistente.
- [x] Fluxos críticos são clicáveis do início ao fim.
- [x] O protótipo está pronto para inspeção e testes, sem “links mortos” nas tarefas avaliadas.
- [x] Dashboards, relatórios, históricos, filtros, administração e CRUDs presentes possuem justificativa rastreável.
- [x] Estados de vazio, processamento, erro e recuperação foram considerados quando pertinentes.
- [x] Resultados técnicos são apresentados de forma interpretável para o perfil de usuário.
- [x] A equipe distingue no protótipo o que é interação simulada e o que é funcionalidade técnica realmente integrada, quando necessário.
