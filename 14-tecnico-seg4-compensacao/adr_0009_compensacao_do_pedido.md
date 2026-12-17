---
status: proposta
date: 2026-12-17
decision-makers: arquitetura do sistema de referência (fictício)
---

# ADR 0009: compensação do pedido cancelado pelo cliente

> Este registro acompanha o artigo "Dá para desfazer o que o agente já registrou?", da série *Arquitetura na fronteira*. Segue o formato MADR 4.0.0. A distribuidora B2B, o cliente 312, os agentes, os produtos e as regras de cancelamento são fictícios.
>
> A decisão parte do registro de eventos do ADR 0001, do serviço de pedidos do ADR 0004, da aprovação comercial do ADR 0006 e do contrato do ADR 0008. O [CQ-09](cq09_cancelamento_na_quarta.md) descreve como verificar a decisão.

## Contexto e problema

Na segunda-feira, o serviço de pedidos guardou a proposta aprovada pelo gerente, o ERP da distribuidora registrou o pedido de luvas e o agente de compras confirmou a compra no sistema do cliente 312. Na quarta-feira, o cliente desiste.

Como coordenar o cancelamento entre as duas empresas sem deixar a escolha das reversões a cargo do modelo?

## Fatores de decisão

- Respeitar o faturamento como limite para cancelar o pedido.
- Retomar a compensação após uma falha sem duplicar seus efeitos.
- Informar ao cliente o resultado confirmado pelo ERP.
- Manter o vínculo entre a compra original e cada passo do cancelamento.

## Opções consideradas

1. Deixar o agente da distribuidora desfazer o pedido com as ferramentas que já tem.
2. Dar ao agente uma ferramenta que cancela o pedido diretamente no ERP.
3. Compensar no serviço de pedidos, com as reversões gravadas no registro do pedido.

## Resultado da decisão

A distribuidora adota a **opção 3**. O serviço de pedidos executa as reversões em código. Cabe ao cliente desfazer a compra no próprio sistema.

### Regras da compensação

1. **Contrato.** A distribuidora publica os esquemas do cancelamento e da resposta na extensão do ADR 0008. Os documentos anteriores continuam válidos sem alteração, por isso a extensão mantém o mesmo URI. O agente de compras envia o número do pedido de compra no documento de cancelamento. Na mensagem, usa o `contextId` da tarefa original e indica essa tarefa em `referenceTaskIds`, sem preencher `taskId`.
2. **Validação.** Antes de chamar o modelo, o servidor A2A valida o documento e identifica o cliente pela credencial. Rejeita a solicitação se o número não identificar um pedido desse cliente ou se a referência apontar para outra compra.
3. **Reenvio.** O servidor abre uma tarefa de cancelamento no contexto da compra. Para cada cliente e número de pedido de compra, admite uma tarefa de registro e outra de cancelamento. O servidor devolve a tarefa correspondente a cada reenvio, mesmo se as solicitações chegarem juntas ou se a tarefa já tiver terminado.
4. **Ferramenta.** `cancelar_pedido` recebe do modelo apenas o número do pedido de compra. O servidor MCP identifica o cliente pela credencial e recusa a chamada se o número divergir do documento validado. O harness registra a decisão antes da chamada (ADR 0001).
5. **Faturamento e separação.** O serviço consulta a situação do pedido no ERP. Se o pedido estiver faturado, o serviço mantém a proposta aprovada e encerra a tarefa sem enviar o comando de cancelamento. Se o pedido ainda não foi faturado, mas a separação começou, o serviço aguarda o registro da volta das caixas ao estoque [S]. Até lá, a tarefa continua em andamento com a mensagem “aguardando o retorno ao estoque”.
6. **Operações simultâneas.** O ERP verifica as condições da regra 5 na mesma operação em que cancela o pedido [S]. Se o faturamento ocorrer entre a consulta e a tentativa de cancelamento, o ERP recusa a operação.
7. **Ordem das reversões.** Ao concluir cada passo da venda, o serviço de pedidos registra como desfazê-lo. Na reversão, o ERP cancela o pedido e libera o estoque reservado e o crédito comprometido numa só operação [S]. Só então o serviço marca a proposta como cancelada, sem apagar a aprovação do gerente. Repetir a marcação não altera o resultado.
8. **Falha e retomada.** Antes de enviar o comando ao ERP, o serviço grava a intenção e uma chave de idempotência própria do cancelamento. Registra cada tentativa e o resultado de cada passo. Se a resposta se perder, repete a chamada com a mesma chave enquanto ela for válida. Se a chave vencer, consulta o ERP para reconciliar o resultado, sem reenviar o comando (ADR 0001). Depois de uma queda, retoma o primeiro passo sem confirmação registrada.
9. **Intervenção.** Se as tentativas se esgotarem ou a consulta não esclarecer o resultado, o serviço alerta a equipe da distribuidora com o pedido, o passo pendente e o motivo. A tarefa continua em andamento até a resolução.
10. **Resposta.** O serviço de pedidos entrega o resultado como artefato da tarefa concluída. Informa os números do pedido de compra e do pedido no ERP. A situação `cancelado` exige a confirmação do ERP e a marcação da proposta. Em caso de faturamento, a resposta traz `não cancelado` e o motivo.
11. **Rastreio.** O registro vincula as duas tarefas e guarda quem solicitou o cancelamento, cada reversão e o resultado lido do ERP. O pedido cancelado permanece no ERP. Uma nova compra exige outro número de pedido de compra.

### Consequências

O modelo não escolhe a ordem das reversões nem redige o resultado. A cada mudança no processo, a distribuidora precisa rever e testar as reversões correspondentes.

Enquanto a compensação está em curso, o pedido pode constar como cancelado no ERP e a compra ainda estar confirmada no sistema do cliente.

A distribuidora recomenda que o agente de compras confira os dois números do artefato com os da compra original. Só deve desfazer a compra se ambos coincidirem e a tarefa estiver concluída com a resposta `cancelado`. Em caso de faturamento, o comprador decide sobre a devolução.

### Limites

A decisão cobre apenas o cancelamento integral solicitado pelo cliente. Se a distribuidora descobrir na separação que falta estoque, precisará avisar o cliente depois de concluída a tarefa original. O contrato não define como fazer esse aviso.

### Confirmação

O [CQ-09](cq09_cancelamento_na_quarta.md) descreve como verificar a recuperação após a perda da resposta do ERP, o reenvio, os limites do cancelamento e a conferência pelo cliente. Os procedimentos são propostos. Não há resultados de execução.

## Prós e contras das opções

| Opção | Vantagem | Limitação |
|---|---|---|
| Modelo com as ferramentas atuais | Nenhum componente novo. | O modelo escolhe as chamadas e a ordem. O registro das chamadas não define como concluir uma reversão interrompida. |
| Cancelamento direto no ERP | Uma chamada só. | A ferramenta não atualiza a proposta nem coordena a retomada com o serviço de pedidos. |
| Compensação no serviço de pedidos | As reversões são gravadas com o pedido, retomadas depois de uma falha e auditadas. | Cada mudança no processo do pedido exige manter a reversão correspondente. |

## Mais informações

A Saga trata a operação que passa por vários sistemas como uma sequência de transações locais e distingue os passos compensáveis do passo sem volta. Um orquestrador guarda o estado de cada passo e conduz a recuperação. O padrão Compensating Transaction orienta o sistema a registrar como desfazer cada passo, retomar a compensação do ponto da falha e tratar cada reversão como comando idempotente. Os dois são padrões de projeto do Azure Architecture Center.

No A2A, uma tarefa concluída não pode ser cancelada nem reaberta. A distribuidora trata o cancelamento do pedido como uma nova tarefa no mesmo contexto.

### Fontes consultadas em 17/12/2026

- Microsoft, Azure Architecture Center, ["Saga design pattern"](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga).
- Microsoft, Azure Architecture Center, ["Compensating Transaction pattern"](https://learn.microsoft.com/en-us/azure/architecture/patterns/compensating-transaction).
- [Especificação do A2A](https://a2a-protocol.org/latest/specification/), versão 1.0, seções 3.1.5, 3.4 e 4.6.3.
- A2A, ["Life of a Task"](https://a2a-protocol.org/latest/topics/life-of-a-task/).
- [Markdown Architectural Decision Records](https://adr.github.io/madr/), versão 4.0.0.
