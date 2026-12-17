# CQ-09: o cancelamento de um pedido já registrado

> Este cenário acompanha o artigo "Dá para desfazer o que o agente já registrou?", da série *Arquitetura na fronteira*, e o [ADR 0009](adr_0009_compensacao_do_pedido.md). Segue a forma longa da seção 10 do arc42.
>
> A distribuidora B2B, o cliente 312, os agentes, os produtos e as regras de cancelamento são fictícios. O cenário descreve um requisito proposto. Não há resultados de execução registrados.

## Requisito de qualidade

Se a resposta do ERP se perder, o serviço de pedidos deve recuperar o resultado sem duplicar os efeitos do cancelamento. A tarefa só pode terminar com a situação `cancelado` depois que o ERP confirmar o cancelamento e o serviço marcar a proposta como cancelada.

## Cenário

| Item | Conteúdo |
|---|---|
| Identificador | CQ-09 |
| Nome | Perda da resposta depois que o ERP cancela o pedido |
| Fonte | Agente de compras do cliente 312, com a extensão de pedidos do A2A ativa. |
| Estímulo | O agente envia o documento de cancelamento do pedido de luvas no contexto da tarefa original. O ERP cancela o pedido, mas a resposta se perde. |
| Ambiente | O gerente aprovou a proposta e o agente de compras confirmou a compra. O pedido ainda não foi faturado nem entrou em separação. O ERP responde à segunda chamada com a chave de idempotência ainda válida. |
| Artefato | Servidor A2A, agente da distribuidora, servidor MCP, serviço de pedidos, camada anticorrupção, registro e ERP simulado. |
| Resposta | O serviço mantém a tarefa em andamento e repete a chamada com a mesma chave. Com a confirmação do ERP, marca a proposta como cancelada e entrega o resultado como artefato da tarefa concluída. |
| Medida da resposta | Duas chamadas de cancelamento com a mesma chave e um único cancelamento no ERP. Uma liberação da reserva de estoque e uma do crédito. Nenhuma conclusão antes da confirmação do ERP e da marcação da proposta. O artefato traz os dois números originais e a situação `cancelado`. O registro vincula as tarefas e contém a decisão, as duas tentativas e o resultado. |

## Variações

### 1. Tentativas esgotadas

Manter o ERP sem resposta até esgotar as tentativas. A equipe da distribuidora deve receber um alerta com o pedido, o passo pendente e o motivo. A tarefa deve continuar em andamento. Restabelecer o ERP e retomar a compensação sem repetir passos já confirmados.

### 2. Queda do serviço de pedidos

Interromper o serviço depois que ele gravar a confirmação do ERP e antes de marcar a proposta. Ao reiniciar, o serviço deve marcar a proposta e entregar o resultado sem enviar outro comando de cancelamento.

### 3. Reenvio do cancelamento

Enviar duas mensagens simultâneas com o mesmo documento. Reenviar o documento durante a execução e depois da conclusão. Todas as respostas devem identificar a mesma tarefa de cancelamento. Os reenvios não devem gerar novas chamadas ao modelo nem à ferramenta.

### 4. Faturamento

Em uma execução, faturar antes da consulta ao ERP. O serviço não deve enviar o comando de cancelamento. Em outra, faturar entre a consulta e o comando. O ERP deve recusar o cancelamento. Nos dois casos, a proposta deve continuar aprovada e a tarefa deve terminar com a situação `não cancelado` e o motivo.

### 5. Separação iniciada

Iniciar a separação antes da solicitação. A tarefa deve permanecer em andamento com a mensagem “aguardando o retorno ao estoque”. O serviço só deve pedir o cancelamento ao ERP depois do registro da volta das caixas.

### 6. Pedido de outro cliente

Usar a credencial do cliente 312 e o número de um pedido de compra que só existe para o cliente 145. O servidor A2A deve rejeitar a solicitação antes de chamar o modelo.

### 7. Reutilização do número do pedido de compra

Depois de concluir o cancelamento, enviar um novo pedido com o mesmo número de pedido de compra. O servidor deve devolver a tarefa do pedido original, sem registrar outro pedido no ERP.

### 8. Conferência pelo agente de compras

Verificar a recomendação do ADR 0009 no sistema do cliente. Em cada execução, partir de uma compra confirmada.

| O que o agente recebe | Resultado esperado |
|---|---|
| Tarefa em andamento | Manter a compra confirmada. |
| Tarefa concluída com `não cancelado` por faturamento | Manter a compra e consultar o comprador sobre a devolução. |
| Tarefa concluída com `cancelado` e um dos números divergente | Manter a compra. Verificar cada número em uma execução distinta. |
| Tarefa concluída com `cancelado` e os dois números corretos | Desfazer a compra correspondente. |

### 9. Chave vencida

Depois de perder a primeira resposta, interromper o serviço até a chave vencer no ERP simulado. Ao reiniciar, o serviço deve consultar o ERP, confirmar o cancelamento já efetuado e concluir a compensação sem reenviar o comando.

## Procedimento proposto para verificação

1. Preparar os componentes do cenário e um cliente A2A de teste com a credencial do cliente 312. Registrar o pedido das luvas e guardar os dois números, o contexto e a identificação da tarefa original [P].
2. Configurar o ERP simulado para descartar a primeira resposta após efetivar o cancelamento. Nas variações, ajustar a falha e a situação do pedido conforme o caso.
3. Enviar a solicitação de cancelamento e registrar a sequência das chamadas ao modelo, à ferramenta e ao ERP, inclusive as chaves de idempotência. Acompanhar os estados das tarefas, a proposta, a compra e as movimentações de estoque e crédito.
4. Comparar esses registros e o artefato final com as medidas do cenário. Usar um pedido independente a cada execução.

## Fontes consultadas em 17/12/2026

- arc42, seção 10, [“Quality Requirements”](https://docs.arc42.org/section-10/).
- Microsoft, Azure Architecture Center, ["Compensating Transaction pattern"](https://learn.microsoft.com/en-us/azure/architecture/patterns/compensating-transaction).
- [Especificação do A2A](https://a2a-protocol.org/latest/specification/), versão 1.0, seções 3.1.5 e 3.4.
