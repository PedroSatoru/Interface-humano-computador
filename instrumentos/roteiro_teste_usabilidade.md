# Roteiro de teste de usabilidade

## 1. Antes da sessão

- verificar protótipo/versão;
- testar gravação e áudio;
- abrir formulários/planilhas;
- limpar dados de sessão/conta de teste;
- separar instruções das tarefas;
- confirmar consentimento e duração;
- quando o protótipo usar resultados/processamentos simulados, preparar dados realistas e manter a simulação consistente entre participantes.

Aplicação da Equipe 18: usar a versão identificada do [Figma pronto](../docs/11_figma.md) e registrar resolução/escala. A duração da rodada final será aferida no piloto e compatibilizada com convite e termo antes da coleta; os 10 minutos do termo atual correspondem à previsão da Entrega 7. Critérios, limites e análise permanecem na [Entrega 12](../docs/12_planejamento_avaliacao.md).

Ficha de apoio: “Entre os números 2, 4 e 6, qual é primo, par e maior que 2? A) 2; B) 4; C) 6; D) Nenhuma das anteriores.” Referência disponível desde o início: D; 2 não é maior que 2 e 4/6 não são primos. Configuração simulada comum: OpenRouter, modelo-demonstrativo, 50.000 tokens por sessão e temperatura 0,3. Contexto da etapa ctx-02: 512 tokens; tokens da etapa B.3: 320; total da execução: 1.280. Não há tarifas/consumo por chamada para calcular dinheiro.

Preparação dos estados, exclusiva do moderador, na ordem UT02 → UT01 → UT03 → UT04; reiniciar a rolagem e aguardar carregamento antes de ler cada tarefa:

- UT02: [F01-vazia-direto](https://www.figma.com/proto/xM3OURAVqzYAlJRBdXwD0h?node-id=7-11&scaling=scale-down); comparação disponível na ordem Direto → Ralph, com duas respostas D e retorno ao par após inspeção.
- UT01: [F01-vazia](https://www.figma.com/proto/xM3OURAVqzYAlJRBdXwD0h?node-id=7-5&scaling=scale-down); conferência de B.3 e da referência externa.
- UT03: [F06-grafico](https://www.figma.com/proto/xM3OURAVqzYAlJRBdXwD0h?node-id=7-77&scaling=scale-down), já em falha antes da resposta; retomar a mesma pergunta/configuração no modo atual.
- UT04: [F04-grafico](https://www.figma.com/proto/xM3OURAVqzYAlJRBdXwD0h?node-id=7-53&scaling=scale-down), concluído; consultar resumo/detalhe e distinguir contexto, total e dado ausente.

Os links são da base 1440 × 900. Se a cópia congelada/resolução mudar, atualizar os destinos antes da rodada. Conferir no piloto estados, espera, gravação e duração; registrar data, versão, problema e ajuste. PIL01 é piloto interno, separado dos quatro participantes finais U01–U04.

## 2. Abertura padronizada

- agradecer participação;
- explicar objetivo geral sem revelar hipóteses específicas;
- reforçar que o produto, não a pessoa, está sendo avaliado;
- explicar possibilidade de interrupção;
- obter consentimento;
- explicar *think aloud* apenas se essa técnica for usada.

### Quando a interface é um protótipo de aplicação do tema do TCC

Explique de forma simples que a sessão avalia **como a pessoa interage com o protótipo**, e não a precisão/desempenho científico do algoritmo, modelo ou estudo do TCC.

Se algum resultado técnico estiver simulado, não engane o participante sobre o nível de implementação. Use uma explicação compatível com o objetivo do teste, sem antecipar o caminho da tarefa.

Após o aceite para tela/áudio, informar que há uma pergunta preparada, sem digitação livre nem consulta real à IA. Cada execução espera 10 s; trocar Gráfico/Chat durante a espera reinicia esse tempo. Pedir que se mantenha a visualização durante a espera, permitindo alternar depois, sem demonstrar controles ou antecipar rubricas. Fechar notificações/conteúdo pessoal e não usar câmera.

## 3. Perfil pré-teste

Colete somente informações relevantes à interpretação dos resultados: experiência com domínio, frequência de uso de soluções similares, familiaridade com ferramentas profissionais, necessidades de acessibilidade pertinentes etc.

Para perfis especializados (DBA, analista, pesquisador, administrador, técnico), registre os critérios usados para considerar o participante representativo. Se for participante proxy, registre essa condição e a limitação.

## 4. Tarefas

| ID | Instrução ao participante | O moderador pode esclarecer | O moderador não deve dizer |
|---|---|---|---|
| UT01 | Você está revisando a questão fornecida para decidir se pode aproveitar a resolução. Obtenha uma resposta pelo fluxo de resolução em ciclos e mostre a informação que usaria para conferir uma condição. Diga o que ainda verificaria antes de usar a resposta. | Objetivo e termos do caso, sem explicar como operar | Local, nome ou sequência de controles |
| UT02 | Você precisa decidir o próximo experimento para a mesma questão. Obtenha as respostas das duas abordagens mantendo as condições e compare-as com a referência; ao consultar uma etapa, consiga voltar às duas respostas. | Objetivo e termos do caso, sem explicar como operar | Local, nome ou sequência de controles |
| UT03 | Esta tentativa foi interrompida antes de fornecer uma resposta completa. Descubra o que aconteceu e retome o trabalho com a mesma pergunta e condições. | Objetivo e termos do caso, sem explicar como operar | Local, nome ou sequência de controles |
| UT04 | Você vai justificar a continuidade de uma avaliação. Identifique os dados disponíveis sobre uso de recursos e explique o que pode ou não concluir sobre o custo deste caso. | Objetivo e termos do caso, sem explicar como operar | Local, nome ou sequência de controles |

Tarefas podem envolver, conforme o escopo: localizar informação em dashboard; filtrar histórico; configurar análise; comparar resultados; gerar relatório; revisar alerta; editar permissão; recuperar-se de falha.

A tarefa deve expressar **objetivo do usuário**, e não “clique no filtro”, “abra o CRUD” ou “vá ao dashboard”.

## 5. Durante a tarefa

Registrar início/fim, sucesso, erros, hesitações, comentários, pedidos de ajuda e intervenções do moderador. Não transformar silêncio do participante em “problema” sem evidência adicional.

Observe também, quando pertinente:

- compreensão de métricas/termos técnicos;
- percepção de status de processamento;
- escolha e remoção de filtros;
- interpretação de estados vazios/erro;
- prevenção de ações destrutivas;
- entendimento de papéis/permissões;
- confiança ao interpretar resultados/recomendações.

Na aplicação da Equipe 18, iniciar o cronômetro no fim da leitura. Não solicitar verbalização contínua nem sondar durante a execução; registrar comentários espontâneos e perguntar motivos depois. Em dificuldade, permitir encerrar; dica solicitada deve ter texto/instante registrados e impede sucesso total sem ajuda. Troca de visualização durante a espera será anotada, sem correção imediata nem desconto do tempo. Usar as definições e o tratamento dos desvios da seção F do plano.

## 6. Pós-tarefa

Aplicar a escala definida no plano (por exemplo 1–7) e registrar comentário curto: “O que tornou essa tarefa fácil ou difícil?”

Aplicar o [questionário pré/pós-teste](12_questionario_pre_pos.md) e a satisfação após cada tarefa, inclusive parcial/falha, antes de explicar os indicadores.

## 7. Encerramento

- perguntas gerais;
- agradecer;
- confirmar como os dados serão usados;
- salvar registros com ID anônimo;
- registrar limitações de perfil, ambiente ou simulação que afetem a interpretação.

Entregar código/cópia do termo, conferir eventual trecho a retirar e guardar os registros somente na área privada definida no plano.
