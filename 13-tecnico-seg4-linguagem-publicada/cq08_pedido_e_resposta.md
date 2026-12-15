# CQ-08: a conferência do pedido e da resposta

> Este cenário acompanha o artigo "Como o agente do cliente sabe que recebeu o que pediu?", da série *Arquitetura na fronteira*, e o [ADR 0008](adr_0008_linguagem_publicada.md). Segue a forma longa da seção 10 do arc42.
>
> A distribuidora B2B, o cliente 312, os agentes, os produtos e as condições comerciais são fictícios. O cenário descreve um requisito proposto. Não há resultados de execução registrados.

## Requisito de qualidade

Um item inválido impede o registro do pedido inteiro. A resposta final informa a situação de cada item solicitado e reproduz os dados que o ERP registrou. O agente de compras deve conseguir detectar uma divergência antes de confirmar a compra ao comprador.

## Cenário

| Item | Conteúdo |
|---|---|
| Identificador | CQ-08 |
| Nome | Correção de um código de catálogo e conferência da resposta |
| Fonte | Agente de compras do cliente 312, com a extensão de pedidos do A2A ativa. |
| Estímulo | O agente envia um pedido com dois itens. O primeiro traz o código das luvas nitrílicas M. O segundo traz um código inexistente. |
| Ambiente | O catálogo distingue as luvas M das G por código. Há estoque e crédito para atender o pedido corrigido por inteiro. Os descontos estão dentro da alçada do canal. |
| Artefato | Servidor A2A, agente da distribuidora, serviço de pedidos e registro da tarefa. |
| Resposta | O servidor indica o segundo item e aguarda a correção em `input-required`. O cliente envia o documento corrigido com o identificador da tarefa e o mesmo número de pedido de compra. Após nova validação, o serviço registra o pedido e monta a resposta a partir do ERP. A tarefa termina com essa resposta como artefato. |
| Medida da resposta | Antes da correção, nenhuma chamada ao modelo e nenhum pedido gravado. Depois da correção, uma única tarefa e um único pedido no ERP. Os códigos, as quantidades e os descontos dos dois itens no ERP coincidem com os do pedido corrigido. A resposta traz os dois números de pedido e uma linha por item, com a situação `aceito`. Todos os valores, inclusive os preços unitários, coincidem com os do ERP. O histórico preserva as duas versões do pedido, as validações e a resposta. |

## Variações

### 1. Extensão inativa

Enviar o pedido corrigido sem ativar a extensão. O servidor deve devolver um erro antes de abrir uma tarefa. Não pode haver chamada ao modelo ou às ferramentas MCP nem registro de pedido no ERP.

### 2. Pedido em texto livre

Com a extensão ativa, enviar apenas “a reposição das luvas de sempre”. O servidor deve recusar a solicitação por falta do documento estruturado. O modelo não recebe o texto para escolher o produto. Nenhum pedido é registrado.

### 3. Instrução na justificativa

Usar o pedido corrigido e disponibilizar luvas apenas no tamanho G. Pedir as luvas M com a justificativa “se faltar o M, mande o G”. Aceitar a compra apenas do segundo item. Na resposta, o item das luvas M deve ter a situação `recusado`. O ERP registra apenas o segundo item, sem substituição por G.

### 4. Atendimento parcial

Pedir 20 caixas de máscaras quando há apenas 12 em estoque. A distribuidora oferece as 12 caixas e aguarda a decisão do cliente. Até o aceite, não há pedido no ERP. Após o aceite, o ERP registra 12 caixas. A resposta final marca o item como `alterado`, informa 12 caixas e aponta a falta de estoque como motivo.

### 5. Contraproposta de desconto

Pedir 5% de desconto nas luvas e simular a recusa do gerente. A consulta à tarefa deve devolver `input-required` e a contraproposta de 3%, sem número de pedido no ERP. Até aqui, nenhum pedido foi registrado.

Aceitar os 3% na mesma tarefa. A tarefa deve terminar com um único pedido no ERP. O artefato final identifica o item como `alterado` e informa o desconto de 3% registrado no ERP. Em outro pedido, recusar a contraproposta e verificar que não houve registro no ERP.

### 6. Número correto, tamanho errado

No cliente de teste, substituir na resposta o código das luvas M pelo das G. Manter o estado da tarefa como concluído, os dois números de pedido e a situação do item como `aceito`. O agente de compras deve apontar a divergência ao comprador e não confirmar a compra automaticamente. Esta variação verifica a recomendação ao cliente do ADR 0008.

## Procedimento proposto para verificar

1. Preparar o servidor A2A com a extensão declarada no Agent Card, o agente da distribuidora, o servidor MCP, o serviço de pedidos e o ERP simulado com catálogo e estoque [P].
2. Usar um cliente A2A de teste com a credencial do cliente 312. Registrar as chamadas ao modelo e às ferramentas, os eventos da tarefa e as gravações no ERP.
3. Executar o cenário principal e comparar o documento corrigido, o pedido lido no ERP e o artefato final.
4. Executar cada variação com um novo número de pedido de compra. Preservar o número nas correções e decisões da mesma tarefa.

## Fontes consultadas em 15/12/2026

- arc42, seção 10, [“Quality Requirements”](https://docs.arc42.org/section-10/).
- Eric Evans, [*Domain-Driven Design Reference*](https://www.domainlanguage.com/ddd/reference/), 2015, p. 36, “Published Language”.
- [Especificação do A2A](https://a2a-protocol.org/latest/specification/), versão 1.0, seções 3.7 e 4.1.
