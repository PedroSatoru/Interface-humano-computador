# Entrega 7 — Coleta de dados, necessidades e aspectos éticos

**Data:** 25/11/2026  
**Status:** 🟩 concluída

## Objetivo da atividade

Planejar dados necessários para compreender usuários e requisitos de IHC, escolher técnicas adequadas e documentar instrumentos de modo que a aplicação possa ser reproduzida por pessoas diferentes.

## Para escopos de IHC derivados de TCC técnico

Quando o usuário e a interface foram propostos pela disciplina, uma prioridade da coleta é investigar se esse **cenário de uso realmente faz sentido**. Não trate o exercício de comercialização da Entrega 1 como validação de mercado.

Perguntas úteis incluem:

- esse perfil realmente realiza a atividade imaginada?
- quais ferramentas usa hoje?
- quais informações consulta?
- quais decisões toma?
- que vocabulário utiliza?
- quais parâmetros compreende e quais deveriam ser abstraídos?
- precisa de dashboard, histórico, filtros, relatórios ou comparação? Por quê?
- quais erros são frequentes e quais são críticos?
- existem papéis/permissões diferentes?
- que resultados do algoritmo/modelo seriam úteis ou difíceis de interpretar?

Quando o acesso ao perfil profissional for difícil, discuta com o docente alternativas metodológicas (especialistas próximos, dados secundários, literatura, participantes proxy) e registre as limitações. **Não esconda a limitação da amostra.**

## Hipóteses e lacunas prioritárias herdadas da Entrega 1

Antes de decidir “que dados coletar”, retome os itens `[H]` e `[?]` da Entrega 1 e o registro de hipóteses em [`../RASTREABILIDADE.md`](../RASTREABILIDADE.md). A coleta deve responder perguntas reais do projeto, e não apenas produzir um formulário porque a técnica foi solicitada.

[F] A [Entrega 6, seções 4 e 5](06_prototipacao_papel.md) registra a entrevista final de 16/11/2026 com U01, colega de classe, em duas rodadas: percurso da base P01–P06 e análise das propostas P07/P03-R1. Seus achados orientam este planejamento. A participação de um colega constitui evidência formativa limitada àquela sessão; não confirma as rotinas dos perfis profissionais nem encerra H01/H02.

| ID | Hipótese/lacuna | Evidência atual | Decisão que depende da resposta | Prioridade |
|---|---|---|---|---|
| H01 | [H] Preferência por acompanhar etapas em timeline para compreender a resposta | Entrevista formativa com U01 em duas rodadas; a preferência entre formatos não foi comparada | Investigar necessidade de acompanhamento e formato conforme atividade e justificativa do usuário | alta |
| H02 | [H] ✓/✗ seria suficiente para comunicar verificação e refinamento | [F] Q6 e R03 da Entrega 6: U01 ainda conferiria as condições do exercício; a aprovação da etapa não foi tomada como garantia da resposta | Texto de critério, detalhe e necessidade de explicação junto ao indicador; investigar outros participantes | alta |
| L07-01 | [?] Perfis realizam T01–T04 e precisam conferir as informações propostas? | Personas/cenários hipotéticos; U01 é um perfil aproximado acadêmico. A02/A03 da Entrega 6 apontam questões de recuperação e expectativa de envio | Confirmar rotinas dos públicos, expectativa ao iniciar uma execução e critérios de continuar ou abandonar | alta |
| L07-02 | [?] Quais dados permitem comparar fluxos e interpretar consumo? | [F] A01/Q3–Q4 e R01 da Entrega 6: consulta do par; A04/Q7: necessidade de delimitar Contexto/Total, sem equivalência com dinheiro | Investigar preservação do par e compreensão de contexto/tokens; P07 continua proposta e custo exige referência externa | alta |

## Parte A — necessidades e requisitos de IHC

> **Responsabilidade:** solução individual por integrante.

### A01 — Pedro Henrique Correia de Oliveira

**Autor(a):** Pedro Henrique Correia de Oliveira — 22.222.009-7

#### Que dados coletar?

| Dado/informação | Hipótese/lacuna relacionada | Por que é necessário | Qual decisão de design pode afetar |
|---|---|---|---|
| Próprio usuário: atividade acadêmica e experiência em revisão de respostas, sem identificar instituição ou pesquisa | L07-01 | Verificar a pertinência do perfil P01 | Vocabulário e nível de explicação em T01 |
| Relação com tecnologia: ferramentas usadas e recursos disponíveis para alternar resposta e referência | H01, L07-01 | Conhecer a rotina e as limitações do ambiente | Apresentação e acesso às informações em T01 |
| Conhecimento do domínio: familiaridade com o assunto e termos usados para explicar uma premissa | H02, L07-01 | Distinguir dificuldade conceitual de falta de informação | Rótulos e explicações das verificações |
| Tarefas: estratégia de revisão, condição que invalida a dedução e referência usada | H01, H02, L07-01 | Saber como a pessoa confere sem aceitar apenas aparência/indicador | Prioridade de etapas e acesso ao detalhe em T01 |
| Motivações e valores: critério para aproveitar uma resposta, consequências de erro e disposição para conferir | H02, L07-01 | Compreender o que torna a análise defensável | Informação necessária antes da decisão em T01 |

#### De quem coletar?

| Perfil/stakeholder | Critério de inclusão | Relação com persona/público |
|---|---|---|
| Pesquisador ou pós-graduando que revisou resposta de IA em atividade acadêmica nos últimos 3 meses | Maior de 18 anos; episódio de conferência que possa descrever sem material inédito | P01 / C01 / T01 |

[H] Esse perfil utilizará a interface; coautores e orientadores poderão ser afetados pelo aproveitamento da resposta. A equipe definirá os objetivos e funcionalidades do recorte de IHC com orientação do docente e dados dos usuários. O pesquisador e seus colaboradores definirão o processo de revisão da própria atividade, a investigar sem solicitar nomes ou documentos.

#### Aspectos éticos

Analise voluntariedade, consentimento, minimização de dados, privacidade, riscos, gravação, anonimização, armazenamento e descarte. Não responda apenas “sim, por causa da LGPD”: explique **quais dados e riscos existem neste projeto**.

[H] Na aplicação prevista, a participação será voluntária, com possibilidade de pular questões ou parar sem prejuízo. Para questionário, observação de rotina e cartões, o [modelo de consentimento](../instrumentos/termo_consentimento_modelo.md) será adequado à técnica, sem gravação. A entrevista de I02 acompanhará um teste de usabilidade com gravação de tela e áudio, mediante aceite do [termo específico](../instrumentos/termo_consentimento_modelo.md). Os registros usarão ID C07-XX; convite e aceite ficarão separados das respostas. As gravações poderão identificar a voz e terão acesso restrito. A equipe guardará registros brutos, gravações, aceites e contatos em armazenamento privado com acesso restrito à equipe e ao docente quando necessário à avaliação, e os apagará até 90 dias após a avaliação final da disciplina, inclusive cópias, mantendo somente síntese anonimizada. Até a anonimização, será possível pedir retirada pelo ID entregue ao participante. O contato institucional do termo será confirmado antes do convite e do aceite. Material bruto não será publicado no Git.

Não coletar manuscritos inéditos, dados laboratoriais, nomes de orientadores ou prompts reais. Pedir exemplo anonimizado; se não for possível, aceitar relato abstrato e registrar perda de contexto.

### A02 — Vitor Monteiro Vianna

**Autor(a):** Vitor Monteiro Vianna — 22.223.085-6

#### Que dados coletar?

| Dado/informação | Hipótese/lacuna relacionada | Por que é necessário | Qual decisão de design pode afetar |
|---|---|---|---|
| Próprio usuário: atividade de avaliação técnica e responsabilidades, sem nome de empresa ou cliente | L07-01 | Verificar a pertinência do perfil P02 | Informação necessária à decisão em T02 |
| Relação com tecnologia: ferramentas de análise, planilhas e dados de execução disponíveis | L07-02 | Conhecer como combina informações atualmente | Apresentação dos dados de consumo |
| Conhecimento do domínio: significado atribuído a contexto, tokens, preço e critério de aceite | H02, L07-02 | Identificar ambiguidades e diferenças entre unidades | Rótulos e explicações de T02 |
| Tarefas: unidade de consumo, origem de preços e critério de continuar/rejeitar um caso | H02, L07-01, L07-02 | Separar tokens, contexto e dinheiro e compreender a decisão do parecer | Rótulos e limites de informação de T02 |
| Motivações e valores: evidência considerada suficiente e consequências de uma decisão equivocada | H02, L07-01 | Compreender limites e prioridades da avaliação técnica | Informações que apoiam a justificativa de T02 |

#### De quem coletar?

| Perfil/stakeholder | Critério de inclusão | Relação com persona/público |
|---|---|---|
| Profissional que avaliou saídas ou consumo de modelos em análise técnica nos últimos 3 meses | Maior de 18 anos; não exigir acesso a documentos da empresa | P02 secundária / C02 / T02 |

[H] O avaliador utilizará a interface; quem recebe o parecer poderá ser afetado pela decisão. A equipe definirá os objetivos e funcionalidades do recorte com orientação do docente e dados dos usuários. O avaliador e os responsáveis pela análise definirão os processos profissionais a investigar, sem presumir que o projeto atenderá governança ou seleção de fornecedores.

#### Aspectos éticos

Analise voluntariedade, consentimento, minimização de dados, privacidade, riscos, gravação, anonimização, armazenamento e descarte. Não responda apenas “sim, por causa da LGPD”: explique **quais dados e riscos existem neste projeto**.

[H] Na aplicação prevista, a participação será voluntária, com possibilidade de pular questões ou parar sem prejuízo. Para questionário, observação de rotina e cartões, o [modelo de consentimento](../instrumentos/termo_consentimento_modelo.md) será adequado à técnica, sem gravação. A entrevista de I02 acompanhará um teste de usabilidade com gravação de tela e áudio, mediante aceite do [termo específico](../instrumentos/termo_consentimento_modelo.md). Os registros usarão ID C07-XX; convite e aceite ficarão separados das respostas. As gravações poderão identificar a voz e terão acesso restrito. A equipe guardará registros brutos, gravações, aceites e contatos em armazenamento privado com acesso restrito à equipe e ao docente quando necessário à avaliação, e os apagará até 90 dias após a avaliação final da disciplina, inclusive cópias, mantendo somente síntese anonimizada. Até a anonimização, será possível pedir retirada pelo ID entregue ao participante. O contato institucional do termo será confirmado antes do convite e do aceite. Material bruto não será publicado no Git.

Não solicitar certidões, clientes, contratos, preços negociados ou planilhas empresariais. Usar números fictícios se precisar ilustrar; retirar qualquer nome citado espontaneamente.

### A03 — Pedro Henrique Satoru Lima Takahashi

**Autor(a):** Pedro Henrique Satoru Lima Takahashi — 22.123.019-6

#### Que dados coletar?

| Dado/informação | Hipótese/lacuna relacionada | Por que é necessário | Qual decisão de design pode afetar |
|---|---|---|---|
| Próprio usuário: experiência com experimentação e comparação de respostas | L07-01 | Verificar a pertinência do perfil P03 | Nível de detalhe necessário em T03 |
| Relação com tecnologia: ferramentas, recursos de tela e formas de manter registros da comparação | H01, L07-02 | Conhecer restrições da rotina atual | Consulta das duas respostas na sessão |
| Conhecimento do domínio: compreensão de entrada, configuração, contexto e referência de conferência | H02, L07-02 | Evitar confundir diferença de saída com explicação causal | Rótulos e limites dos dados exibidos |
| Tarefas: como mantém entrada/configuração, identifica o par e usa referência para decidir o próximo teste | H01, L07-01, L07-02 | Verificar se comparação da mesma questão ocorre e que diferenças importam | Coordenação do par em T03, proposta P07 |
| Motivações e valores: critérios de comparação útil e condições para repetir ou abandonar o caso | H01, L07-01 | Compreender o objetivo da investigação | Prioridade das informações em T03 |

#### De quem coletar?

| Perfil/stakeholder | Critério de inclusão | Relação com persona/público |
|---|---|---|
| Experimentador ou desenvolvedor que comparou saídas de IA nos últimos 3 meses | Maior de 18 anos; pode demonstrar caso público ou fictício, sem credenciais | P03 / C03 / T03 |

[H] O experimentador utilizará a interface; colaboradores que retomem a comparação poderão ser afetados pelos registros produzidos. A equipe definirá os objetivos e funcionalidades do recorte com orientação do docente e dados dos usuários. O experimentador e seus colaboradores definirão o processo de comparação, cujas condições serão investigadas sem acesso a repositórios privados.

#### Aspectos éticos

Analise voluntariedade, consentimento, minimização de dados, privacidade, riscos, gravação, anonimização, armazenamento e descarte. Não responda apenas “sim, por causa da LGPD”: explique **quais dados e riscos existem neste projeto**.

[H] Na aplicação prevista, a participação será voluntária, com possibilidade de pular questões ou parar sem prejuízo. Para questionário, observação de rotina e cartões, o [modelo de consentimento](../instrumentos/termo_consentimento_modelo.md) será adequado à técnica, sem gravação. A entrevista de I02 acompanhará um teste de usabilidade com gravação de tela e áudio, mediante aceite do [termo específico](../instrumentos/termo_consentimento_modelo.md). Os registros usarão ID C07-XX; convite e aceite ficarão separados das respostas. As gravações poderão identificar a voz e terão acesso restrito. A equipe guardará registros brutos, gravações, aceites e contatos em armazenamento privado com acesso restrito à equipe e ao docente quando necessário à avaliação, e os apagará até 90 dias após a avaliação final da disciplina, inclusive cópias, mantendo somente síntese anonimizada. Até a anonimização, será possível pedir retirada pelo ID entregue ao participante. O contato institucional do termo será confirmado antes do convite e do aceite. Material bruto não será publicado no Git.

Durante a observação, usar janela de teste e fechar notificações. Interromper a observação diante de chaves, repositório privado, identificadores de conta ou conteúdo de terceiros; registrar apenas a sequência sem elementos identificadores.

### A04 — Hugo Emílio Nomura

**Autor(a):** Hugo Emílio Nomura — 22.123.051-9

#### Que dados coletar?

| Dado/informação | Hipótese/lacuna relacionada | Por que é necessário | Qual decisão de design pode afetar |
|---|---|---|---|
| Próprio usuário: experiência de estudo com IA e tipo de atividade, sem notas ou identificação de turma | L07-01 | Verificar a pertinência do perfil P04 | Vocabulário e nível de explicação em T04 |
| Relação com tecnologia: ferramentas de estudo, dispositivo e alternância entre resposta e material | H01, L07-01 | Conhecer limitações da rotina e do espaço de leitura | Organização das informações em T04 |
| Conhecimento do domínio: termos compreendidos e tipo de dúvida ao conferir uma resolução | H02, L07-01 | Identificar explicações que precisam de contexto | Nomes e explicações dos conceitos |
| Tarefas: como identifica condição esquecida, decide que entendeu e agrupa pergunta/etapa/verificação/resposta | H01, H02, L07-01 | Conhecer a lacuna conceitual sem confundir fluência da resposta com aprendizagem | Organização dos signos de T04 |
| Motivações e valores: objetivo de aprender, critério de compreensão e momento de buscar ajuda | H02, L07-01 | Distinguir obtenção de resposta e aprendizagem desejada | Informação para apoiar a conferência em T04 |

#### De quem coletar?

| Perfil/stakeholder | Critério de inclusão | Relação com persona/público |
|---|---|---|
| Estudante de graduação que usou IA para estudar e conferiu uma resposta nos últimos 3 meses | Maior de 18 anos; não ser integrante da equipe; não coletar notas ou desempenho escolar | P04 / C04 / T04 |

[H] O estudante utilizará a interface; colegas com quem discute a resolução poderão ser afetados por seu aproveitamento. A equipe definirá os objetivos e funcionalidades do recorte com orientação do docente e dados dos usuários. O estudante organizará sua estratégia de estudo a partir de atividades propostas por professores, sem que a coleta avalie notas ou desempenho escolar.

#### Aspectos éticos

Analise voluntariedade, consentimento, minimização de dados, privacidade, riscos, gravação, anonimização, armazenamento e descarte. Não responda apenas “sim, por causa da LGPD”: explique **quais dados e riscos existem neste projeto**.

[H] Na aplicação prevista, a participação será voluntária, com possibilidade de pular questões ou parar sem prejuízo. Para questionário, observação de rotina e cartões, o [modelo de consentimento](../instrumentos/termo_consentimento_modelo.md) será adequado à técnica, sem gravação. A entrevista de I02 acompanhará um teste de usabilidade com gravação de tela e áudio, mediante aceite do [termo específico](../instrumentos/termo_consentimento_modelo.md). Os registros usarão ID C07-XX; convite e aceite ficarão separados das respostas. As gravações poderão identificar a voz e terão acesso restrito. A equipe guardará registros brutos, gravações, aceites e contatos em armazenamento privado com acesso restrito à equipe e ao docente quando necessário à avaliação, e os apagará até 90 dias após a avaliação final da disciplina, inclusive cópias, mantendo somente síntese anonimizada. Até a anonimização, será possível pedir retirada pelo ID entregue ao participante. O contato institucional do termo será confirmado antes do convite e do aceite. Material bruto não será publicado no Git.

Explicar que não é prova nem avaliação acadêmica; não registrar curso/turma se identificar a pessoa. Na classificação de cartões não há resposta certa; não interpretar dificuldade como incapacidade pessoal.

> Repita A02, A03...

## Parte B — ferramentas de coleta

> Cada integrante deve preparar uma técnica/instrumento completo. As técnicas devem ser diferentes entre si e **questionário deve estar entre as técnicas escolhidas**, conforme o enunciado da disciplina.

### Instrumento I01 — Questionário exploratório

**Autor(a):** Pedro Henrique Correia de Oliveira — 22.222.009-7  
**Técnica:** questionário / entrevista semiestruturada / observação / grupo focal / outra autorizada  
**Objetivo:** Investigar plausibilidade de T01–T04, estratégias atuais e compreensão de indicadores (H01/H02).  
**Público:** Adultos dos quatro perfis; amostra de conveniência exploratória, sem inferência populacional.

#### Procedimento padronizado de aplicação

1. Preparar questionário no Google Forms a partir de Q1–Q12, sem coleta de e-mail nem exigência de login; conferir essas condições no piloto. Recrutar por conveniência sem relação de avaliação; estimar 8–12 minutos. O formulário ainda não foi criado; o conteúdo integral previsto está abaixo.
2. Apresentar o termo com contato institucional preenchido, confirmar maioridade e aceite antes de Q2; sem aceite ou sem atividade pertinente, encerrar e não manter respostas. Atribuir C07-XX após o aceite, como código de resposta sem vínculo nominal.
3. Aplicar as perguntas na ordem; itens de rotina vêm antes de qualquer proposta. Q1 será necessária para prosseguir; Q2 definirá a pertinência. As demais questões poderão ser puladas. Explicar apenas dúvidas de vocabulário, sem sugerir resposta.
4. Agradecer e entregar cópia do termo e ID de retirada ao participante; não ensinar que formato a pessoa deveria preferir.
5. Salvar somente ID, respostas e data; retirar nomes incidentais e registrar ausências como NR, nunca como zero.

#### Instrumento

Cole aqui o questionário/roteiro completo ou forneça link **mais uma cópia textual no repositório**.

Q1. Você tem 18 anos ou mais e aceita participar após ler o termo? Sim / não (encerrar).

Q2. Nos últimos 3 meses, em qual atividade usou uma resposta de IA? Pesquisa / estudo / experimentação técnica / avaliação profissional / outra (descreva sem identificação) / nenhuma (encerrar).

Q3. Com que frequência fez essa atividade nesse período? Menos de uma vez por mês / mensal / semanal / diária / não sei.

Q4. Descreva um episódio recente: qual era sua atividade e experiência nela, o que queria obter, que ferramentas e dispositivo usou e como decidiu continuar ou parar? Como o ambiente afetou a conferência? Não inclua dados pessoais/confidenciais.

Q5. O que consultou para conferir a resposta? Marque quantos precisar: enunciado / livro ou artigo / gabarito com justificativa / cálculo próprio / outra pessoa / outra resposta de IA / não conferi / outro.

Q6. Que informação ou termo foi difícil de localizar ou entender? Qual era sua familiaridade com o assunto? Aberta; “nenhuma” é resposta válida.

Q7. Já comparou duas respostas para a mesma questão? Não / sim. Se sim: como manteve a pergunta e a configuração e como escolheu o que aproveitar? Se não, pule para Q8.

Q8. Sem uma explicação adicional, o que significaria “critério aprovado ✓” junto de uma etapa? Aberta; “não sei” é válido.

Q9. Esse indicador, sozinho, seria suficiente para você aproveitar a resposta? Sim / não / depende / não sei. Explique.

Q10. Que informações gostaria de acompanhar durante uma execução, se houver alguma? Que formato ajudaria e por quê? Aberta; “nenhuma, só o resultado” é válido. Não apresentar formatos sugeridos pela equipe.

Q11. Como entende “Contexto” e “Total de tokens”? O que precisaria saber para estimar custo em dinheiro? Aberta; “não uso/não sei” é válido.

Q12. Em que situação abandonaria ou repetiria uma execução? Que consequência teria aproveitar uma resposta errada? O que não perguntamos e seria relevante? Aberta e opcional.

#### Como os dados serão analisados

NR = não respondido. Contar categorias com denominador de respostas válidas por item e NR separados. Codificar Q4–Q12 por estratégia, dúvida, abandono e informação necessária; preservar contrapontos. Não calcular preferência por timeline sem exposição comparável. Confrontar H01/H02 com justificativas, sem tratar intenção como desempenho.

### Instrumento I02 — Entrevista semiestruturada

**Autor(a):** Vitor Monteiro Vianna — 22.223.085-6  
**Técnica:** questionário / entrevista semiestruturada / observação / grupo focal / outra autorizada  
**Objetivo:** Aprofundar os achados A01–A04 da Entrega 6 em entrevista durante e após um teste de usabilidade: comparação, recuperação, expectativa de envio e interpretação de indicadores; abordar H01/H02 e L07-01/02.  
**Público:** Profissionais de avaliação técnica (P02) e, como contraste explicitado, pesquisadores (P01).

#### Procedimento padronizado de aplicação

1. Prever aproximadamente 10 minutos, conforme o termo, em ambiente reservado presencial ou remoto; confirmar a estimativa no piloto e no convite. Registrar a versão e preparar interface, tarefas, roteiro R1–R9 e captura de tela/áudio. Está previsto Google Forms restrito à equipe para notas do entrevistador, sem e-mail/nome do participante; o formulário ainda não foi criado. Confirmar critério de inclusão; se houver participante proxy, discutir a alternativa com o docente e registrar a limitação.
2. Ler o termo com contato institucional preenchido, confirmar maioridade e obter aceite para participação e gravações antes de iniciá-las. Fechar notificações e conteúdos pessoais; limitar a captura à tela do teste e ao áudio da conversa. Não haverá filmagem por câmera.
3. Apresentar as tarefas abaixo sem ensinar o caminho; observar a interação e conduzir R1–R9 nos momentos indicados. Registrar dúvidas, ajudas e a versão observada, usando sondagens neutras. Se forem examinadas base e propostas, apresentar as propostas somente após a tentativa na base, como na Entrega 6. Pausar a gravação diante de conteúdo privado ou a pedido do participante.
4. Fazer a entrevista pós-teste, ler uma síntese curta para corrigir entendimento, perguntar se algo deve ser excluído e encerrar as gravações.
5. Usar ID C07-XX, entregar o código e cópia do termo ao participante e separar contato/aceite dos registros. Guardar tela, áudio e notas com acesso restrito; retirar elementos identificadores da síntese e excluir os arquivos brutos e cópias no prazo do termo.

#### Instrumento

Cole aqui o questionário/roteiro completo ou forneça link **mais uma cópia textual no repositório**.

Tarefas previstas: enviar uma pergunta fornecida pela equipe e conferir a resposta; localizar uma explicação e interpretar uma verificação; comparar duas respostas para a mesma pergunta/configuração com uma referência; reconhecer a falha apresentada e decidir como continuar. Esses percursos retomam comparação (A01), recuperação (A02), expectativa de envio (A03) e interpretação de critérios/consumo (A04) da Entrega 6. O roteiro e as condições serão conferidos no piloto, sem presumir que o participante completará as tarefas ou encontrará as informações.

A base P01–P06 e as propostas P07/P03-R1 terão registros separados. P07 propõe preservar a pergunta/configuração e o par durante a inspeção; P03-R1 propõe aviso e recuperação no Gráfico. Ambas continuam não implementadas. Na base descrita na Entrega 6, a recuperação está no Chat e o retorno à home não recompõe automaticamente a pergunta e o par. O resultado de U01 na segunda rodada não será antecipado ao novo participante como resposta esperada.

R1. Antes das tarefas: qual é sua atividade e experiência nesse tipo de análise? Conte uma análise recente em que precisou decidir se uma resposta poderia ser aproveitada.

R2. Antes de começar: ao receber esta tarefa, que resultado você pretende obter? O que precisará conferir antes de aproveitar uma resposta? Antes de acionar o controle escolhido, o que espera que aconteça?

R3. Durante a tarefa, quando não interromper a ação: o que você está procurando ou tentando fazer? Depois: o que verificou primeiro e por quê?

R4. Após a tarefa: que informação encontrou para aceitar, rejeitar ou deixar a conclusão pendente? O que faltou?

R5. Que informações de execução conseguiu localizar e que unidade cada uma tinha? O que ainda precisaria saber para estimar dinheiro? Que termos foram difíceis de entender? Como o dispositivo e o ambiente afetaram o uso?

R6. Houve dúvida, espera, falha ou informação ausente? Se houve, como percebeu e o que fez para continuar? Não apresentar esses eventos como se necessariamente tivessem ocorrido.

R7. Ao comparar, como identificou as condições e as respostas? Que referência consultou, inclusive se as respostas coincidem? O que conseguiu concluir e o que ainda investigaria?

R8. Ao encontrar uma verificação, o que ela permite concluir? O que ainda precisaria conferir? Se o indicador não tiver sido encontrado, registrar isso antes de apresentar um exemplo; não corrigir durante a resposta.

R9. No encerramento: o que foi fácil ou difícil e como avalia a experiência de uso? Que informação ajudou sua decisão e qual atrapalhou? Que consequência teria uma conclusão equivocada? Há algo que a equipe interpretou errado?

#### Como os dados serão analisados

Rever tela, áudio e notas por tarefa e versão; distinguir ação observada, fala durante a tarefa e comentário pós-teste. Codificar comparação, recuperação, expectativa de envio e interpretação de critérios/consumo, cotejando com A01–A04 da Entrega 6 sem tratar sua recorrência como resultado antecipado. Dois revisores da equipe cotejarão códigos, preservando contrapontos sem elementos identificadores. Relacionar H02 à interpretação espontânea; não inferir suficiência de ✓ por concordância induzida. O registro anterior de U01 será uma referência formativa, sem ser contado como aplicação dos instrumentos desta entrega. Restringir o acesso às gravações e divulgar somente síntese anonimizada.

### Instrumento I03 — Observação não participante

**Autor(a):** Pedro Henrique Satoru Lima Takahashi — 22.123.019-6  
**Técnica:** questionário / entrevista semiestruturada / observação / grupo focal / outra autorizada  
**Objetivo:** Observar a comparação e conferência de uma questão em ferramentas atuais, investigando H01 e L07-01/02 sem ensinar interface futura.  
**Público:** Experimentadores de IA (P03) com episódio de comparação; somente conteúdo público ou fictício.

#### Procedimento padronizado de aplicação

1. Reservar 20–25 minutos e combinar um caso sem segredos no ambiente habitual; não instalar nada nem acessar contas do participante.
2. Confirmar maioridade, aceite do termo com contato institucional preenchido e limites de observação; fechar notificações. Não haverá gravação.
3. Ler a instrução abaixo e observar sem interferir; registrar eventos O1–O7 com horário relativo. Pausar se surgirem dados privados.
4. Depois da atividade, perguntar o motivo de decisões que ficaram ambíguas; distinguir fala posterior e comportamento observado.
5. Usar notas por C07-XX, retirar títulos de abas/arquivos que identifiquem pessoa ou organização e entregar ao participante o código e cópia do termo.

#### Instrumento

Cole aqui o questionário/roteiro completo ou forneça link **mais uma cópia textual no repositório**.

Instrução: “Escolha uma questão pública ou fictícia que você queira conferir. Faça a comparação que costuma fazer para decidir o que aproveitar, usando seus recursos habituais. Pode parar a qualquer momento; não precisamos ver dados privados.”

Ficha a preencher durante a aplicação (não são resultados):

| Evento | O que registrar |
|---|---|
| O1 | Atividade, experiência relatada, ferramentas, dispositivo, ambiente e referência disponível, sem copiar conteúdo privado |
| O2 | Sequência de formulação/configuração/envio; repetições de entrada |
| O3 | Como identifica quais respostas pertencem ao mesmo caso |
| O4 | Informações procuradas; alternância, rolagem e retorno à referência |
| O5 | Dúvida, falha, espera e estratégia de continuar/parar |
| O6 | Critério de aceitar, rejeitar ou deixar pendente |
| O7 | Interrupções/contexto e qualquer intervenção do observador |

Pós-observação: “O que você procurava naquele momento?”, “Como sabe que são condições comparáveis?”, “Que termos foram difíceis de entender?”, “O que faltou para decidir?” e “O que o faria repetir ou abandonar a comparação?”. Não presumir erro pelo silêncio.

#### Como os dados serão analisados

Organizar sequências por atividade; separar observação [F], interpretação [H] e informação ausente [?]. Identificar reconstrução de entrada/par e uso de referências, sem atribuir causalidade ou tempo típico a uma sessão. Não equiparar este estudo de rotina ao teste de usabilidade acompanhado de entrevista.

### Instrumento I04 — Classificação aberta de cartões

**Autor(a):** Hugo Emílio Nomura — 22.123.051-9  
**Técnica:** questionário / entrevista semiestruturada / observação / grupo focal / outra autorizada  
**Objetivo:** Investigar agrupamento e nomes dos conceitos usados para conferir resoluções (H01/H02), sem impor arquitetura de tela.  
**Público:** Estudantes (P04); adultos com uso recente de IA para estudo.

#### Procedimento padronizado de aplicação

1. Preparar cartões abaixo em ordem embaralhada e espaço para novos nomes; sessão individual presencial de 15–20 minutos.
2. Confirmar maioridade e aceite do termo com contato institucional preenchido; dizer que não existe agrupamento certo e que não será avaliado desempenho escolar. Não haverá gravação.
3. Pedir agrupamento livre, nome de cada grupo e explicação; permitir sobrepor, deixar de fora ou criar cartão. Registrar posição e justificativa.
4. Perguntar quais conceitos são ambíguos e qual informação usaria primeiro ao conferir uma resposta; não mostrar organização proposta antes.
5. Salvar grupos e comentários por ID C07-XX, transcrevendo os nomes dos grupos sem fotografias; entregar ao participante o código e cópia do termo.

#### Instrumento

Cole aqui o questionário/roteiro completo ou forneça link **mais uma cópia textual no repositório**.

Abertura: “Em que atividade recente você usou IA para estudar? Qual era sua experiência com o assunto e como estudava? Que ferramentas e dispositivo usou? Como o ambiente afetou sua conferência? Como decidiu que havia entendido ou que precisava de ajuda?”. Não solicitar notas ou identificação de turma.

Instrução: “Agrupe as informações que fariam sentido juntas quando você confere uma resposta e dê um nome a cada grupo. Pode deixar itens separados, duplicar grupos ou acrescentar uma informação. Explique seus motivos.”

Cartões: K01 pergunta e condições; K02 modelo utilizado; K03 configuração da execução; K04 andamento da execução; K05 resposta final; K06 conteúdo de uma etapa; K07 resultado da verificação de um critério; K08 contexto da etapa; K09 total de tokens; K10 referência para conferência; K11 resposta do outro fluxo; K12 falha e forma de continuar.

Perguntas finais: “Que nome mudaria?”, “Qual informação não ajudaria?”, “O que falta?” e “Como distinguiria resposta final, verificação e evidência de correção?”. Referência de conferência é recurso da atividade, sem prometer armazenamento pela interface.

#### Como os dados serão analisados

Comparar nomes e coocorrência dos cartões por participante, incluindo itens excluídos e razões. Usar matriz simples de pares para orientar proximidade de informação, preservando agrupamentos minoritários. Classificação não demonstra que uma navegação funciona nem comprova preferência por timeline.

## Síntese

Explique quais lacunas de conhecimento sobre usuários o conjunto de técnicas pretende reduzir. Indique explicitamente quais hipóteses da Entrega 1 deverão ficar **sustentadas, refutadas ou refinadas** após a análise dos dados. Quando os dados forem coletados/analisados, atualize o histórico em `RASTREABILIDADE.md`.

[H] Esta entrega é uma previsão da coleta: I01 explorará rotina e linguagem; I02 será uma entrevista durante e após um teste de usabilidade, com gravação de tela e áudio e sem respostas previstas atribuídas a participantes; I03 permitirá contrastar relato e ação; I04 explorará organização dos conceitos. Pretende-se reduzir L07-01/02 e reunir dados para sustentar, refutar ou refinar H01/H02, inclusive considerar que acompanhamento não seja desejado. H01 permanecerá aberta quanto à preferência por timeline: os instrumentos investigarão necessidade e justificativas, mas não compararão representações. H02 poderá ser refutada ou refinada se ✓ for tomado como garantia, ou se forem necessárias explicações; eventual compreensão declarada deverá ser confrontada com observação posterior. Concordância declarada não bastará para validação. Registros discrepantes serão preservados na síntese futura.

[F] A entrevista final e a revisão em papel da Entrega 6 estão concluídas; P07 e P03-R1 foram mantidas como propostas, com envio por cartão e apresentação dos indicadores preservados para reavaliação. A Entrega 7 conclui o planejamento e os instrumentos revisados em 25/11/2026, incorporando esses achados. As falas de U01 permanecem vinculadas à sessão anterior, com sua limitação de perfil e contexto.

[?] A aplicação dos instrumentos planejados aqui não é apresentada como realizada. Para a coleta futura, serão necessários piloto, confirmação dos perfis, criação dos formulários on-line, confirmação do contato institucional no termo e definição do armazenamento privado. A amostragem prevista será de conveniência, com meta exploratória da equipe de ao menos um participante pertinente por técnica, sem generalizar quatro casos ao público. A entrevista formativa anterior orientará a investigação; não substituirá nem será contabilizada como aplicação destes instrumentos.


## Checklist

- [x] Hipóteses/lacunas prioritárias da Entrega 1 foram revisitadas.
- [x] Se o escopo de IHC foi derivado de TCC técnico, a coleta investiga a plausibilidade do usuário, tarefa e contexto adotados.
- [x] Perguntas não pressupõem que dashboard, CRUD, filtros ou relatórios sejam necessários; investigam a necessidade.
- [x] Cada dado a coletar responde uma dúvida concreta do projeto ou justifica outra necessidade de informação.
- [x] Parte A identifica dados e perfis de coleta de forma específica.
- [x] Aspectos éticos são contextualizados para o projeto.
- [x] Há uma técnica completa por integrante e técnicas distintas.
- [x] Questionário está incluído entre as técnicas.
- [x] Cada instrumento possui objetivo, público, procedimento e conteúdo integral.
- [x] Perguntas evitam indução e coletam apenas dados necessários.
- [x] Está claro como os dados serão analisados e usados no design.
