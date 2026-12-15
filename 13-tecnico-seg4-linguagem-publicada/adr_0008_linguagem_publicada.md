---
status: proposta
date: 2026-12-15
decision-makers: arquitetura do sistema de referência (fictício)
---

# ADR 0008: linguagem publicada para o pedido e a resposta entre agentes

> Este registro acompanha o artigo "Como o agente do cliente sabe que recebeu o que pediu?", da série *Arquitetura na fronteira*. Segue o formato MADR 4.0.0. A distribuidora B2B, o cliente 312, os agentes, os produtos e as condições comerciais são fictícios.
>
> A decisão parte das ferramentas e do serviço de pedidos do ADR 0004, da aprovação comercial do ADR 0006 e da tarefa A2A descrita no precursor do tema. O [CQ-08](cq08_pedido_e_resposta.md) descreve como verificar a decisão.

## Contexto e problema

O agente de compras do cliente 312 pediu “a reposição das luvas” com 5% de desconto. O cliente usa tamanho M, mas o modelo da distribuidora escolheu G. Quando o gerente aprovou o desconto, o agente de compras recebeu o número do pedido no ERP e confirmou a compra sem saber qual tamanho a distribuidora havia registrado.

Como identificar o produto sem deixar a escolha a cargo do modelo e permitir que o cliente confira o que a distribuidora registrou?

## Fatores de decisão

- Identificar produto, quantidade e desconto em campos que os dois sistemas possam conferir em código.
- Permitir que o comprador justifique o desconto em texto livre.
- Distinguir uma contraproposta de um pedido registrado.
- Preservar o contrato com os clientes quando mudarem as ferramentas internas.
- Considerar o custo de manter o contrato e a tradução dos códigos de material.

## Opções consideradas

1. Enviar o pedido em texto livre e devolver um resumo com o número do pedido no ERP.
2. Dar aos clientes acesso às ferramentas MCP que o agente da distribuidora usa.
3. Publicar uma linguagem comum para o pedido e a resposta na interface A2A.

## Resultado da decisão

A distribuidora adota a **opção 3**. Publica os esquemas do pedido e da resposta em JSON Schema e mantém as ferramentas MCP internas.

### Regras do contrato

1. **Declaração e ativação.** A distribuidora declara uma extensão de perfil em `capabilities.extensions` no Agent Card do agente que recebe pedidos. A extensão define os documentos, a correção de itens e o aceite ou a recusa de contrapropostas. A distribuidora exige sua ativação (`required: true`) e recusa a solicitação sem ela. O URI identifica a versão da especificação e muda a cada alteração incompatível.
2. **Pedido.** O agente de compras envia o documento como dado estruturado do A2A (`Part.data`). Informa o número do pedido de compra do cliente e, por item, o código do catálogo da distribuidora, a quantidade e o desconto solicitado. Só a justificativa do desconto admite texto livre.
3. **Tradução dos códigos.** O cliente 312 traduz seus códigos de material para os do catálogo publicado [S]. Cada tamanho de luva tem um código próprio. A validação do catálogo não detecta a escolha de um código válido para o tamanho errado.
4. **Validação e reenvio.** Antes de chamar o modelo, o servidor A2A identifica o cliente pela credencial e rejeita pedidos em nome de outro cliente. Usa o número do pedido de compra como chave de idempotência por cliente. Um reenvio devolve a tarefa existente.
5. **Correção.** O servidor recusa um pedido enviado apenas em texto livre. Valida o documento conforme o esquema e confere cada código no catálogo. Se um código não existir, indica o item e mantém a tarefa em `input-required`. Nenhum item segue para registro. O cliente envia a correção com o identificador da tarefa e o mesmo número de pedido de compra. O servidor valida de novo o documento inteiro.
6. **Proposta.** O serviço de pedidos compõe a proposta com os itens do documento validado e recusa substituições sugeridas pelo modelo. A justificativa do desconto não altera os campos estruturados. Qualquer mudança na proposta invalida a aprovação anterior. Descontos acima da alçada exigem nova aprovação do gerente (ADR 0006).
7. **Contraproposta.** Se o gerente recusar os 5%, o serviço de pedidos oferece 3% no formato da resposta, sem número do ERP. O item vem como `alterado` e a tarefa aguarda a decisão do cliente em `input-required`. A proposta continua disponível na consulta à tarefa. Só o aceite permite registrar o pedido nessas condições. A mesma regra vale quando, por falta de estoque, a distribuidora oferece uma quantidade menor ou apenas parte dos itens.
8. **Resposta final.** O serviço de pedidos confronta o documento validado com o registro lido no ERP. A resposta contém os números do pedido de compra e do pedido no ERP. O serviço a entrega como dado estruturado (`Part.data`) em um artefato da tarefa concluída. O modelo não redige o resultado.
9. **Itens da resposta.** Cada item solicitado tem uma linha na resposta, inclusive se for recusado. Para os itens registrados, o serviço informa código, quantidade, preço unitário e desconto conforme o ERP. Marca como `aceito` o item atendido como solicitado e como `alterado` o que teve mudança, com o motivo. Um item `recusado` conserva o código solicitado, sem valores de venda atribuídos pelo ERP.
10. **Rastreio.** O registro da tarefa preserva cada versão do pedido e o resultado de cada validação. Quando o modelo propõe uma ação, o evento de decisão é gravado antes da execução. O resultado do ERP e a resposta enviada entram em eventos posteriores, conforme os ADRs 0001 e 0002.

### Consequências

A distribuidora pode mudar suas ferramentas sem obrigar os clientes a refazer a integração. Em contrapartida, precisa manter as versões do contrato. Cada cliente precisa implementar a extensão e manter a correspondência entre os dois catálogos.

A conferência pelo agente de compras é uma recomendação ao cliente. Antes de confirmar a compra, o agente verifica se a tarefa terminou com o número do ERP e se a resposta corresponde ao número do pedido de compra enviado. Confere se há uma linha para cada item solicitado, sem omissões nem acréscimos. Compara códigos, quantidades e descontos com o pedido e as alterações aceitas. Qualquer divergência impede a confirmação automática.

Como o pedido não informa o preço unitário, o cliente só pode conferir o preço devolvido se tiver outra referência, como uma tabela de preços acordada com a distribuidora.

### Confirmação

O [CQ-08](cq08_pedido_e_resposta.md) cobre a correção de um código, a ativação da extensão, a justificativa em texto livre, o atendimento parcial e a contraproposta. Inclui uma verificação do lado do cliente para o caso em que o número do pedido está correto e o produto está errado.

Os procedimentos são propostos. Não há resultados de execução.

## Prós e contras das opções

| Opção | Vantagem | Limitação |
|---|---|---|
| Texto livre | O cliente descreve a compra sem implementar um esquema de pedido. | Os modelos interpretam tanto a descrição quanto o resumo. O número do ERP não identifica os itens. |
| Ferramentas MCP abertas | O cliente envia argumentos estruturados. | O cliente precisa conhecer as operações internas e acompanhar mudanças nas ferramentas. |
| Linguagem publicada | O cliente pode conferir o resultado em código sem conhecer as ferramentas. | As empresas precisam manter o contrato e a correspondência dos códigos. |

## Mais informações

O Published Language, padrão de projeto do Domain-Driven Design, orienta a tradução entre modelos de domínio por meio de uma linguagem comum documentada. Adotar o modelo interno de uma empresa como contrato restringiria a evolução desse modelo.

O A2A permite a colaboração sem que um agente exponha suas ferramentas. A especificação distingue as mensagens de acompanhamento dos artefatos que entregam o resultado. A obrigatoriedade da extensão é uma escolha da distribuidora para o agente de pedidos. O perfil rege também a interação entre os agentes, inclusive quando a tarefa precisa de uma decisão do cliente.

### Fontes consultadas em 15/12/2026

- Eric Evans, [*Domain-Driven Design Reference*](https://www.domainlanguage.com/ddd/reference/), 2015, p. 36, “Published Language”, CC BY 4.0.
- [Especificação do A2A](https://a2a-protocol.org/latest/specification/), versão 1.0, seções 1.2, 3.7, 4.1 e 4.4.
- A2A, [“Extensions”](https://a2a-protocol.org/latest/topics/extensions/).
- [Markdown Architectural Decision Records](https://adr.github.io/madr/), versão 4.0.0.
