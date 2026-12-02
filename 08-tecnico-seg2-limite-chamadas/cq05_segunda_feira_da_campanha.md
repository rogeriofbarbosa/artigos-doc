# CQ-05: a segunda-feira da campanha

> Sistema de referência da série *Arquitetura na fronteira*: o agente de atendimento de uma distribuidora B2B fictícia. Acompanha o texto "Quem segura o agente quando o ERP não aguenta?" e o ADR 0005 (`adr_0005_limite_chamadas_erp.md`). Segue a forma longa do cenário de qualidade da seção 10 do arc42: identificador, nome, fonte, estímulo, ambiente, artefato, resposta e medida da resposta. O CQ-01 é o cenário do prólogo, o CQ-02 e o CQ-03, os dos textos técnicos do tema continuidade, e o CQ-04, o do primeiro texto técnico do tema contrato.
>
> A distribuidora, os clientes 145 e 312, a campanha, a lista de 80 itens, os horários e os limites são fictícios. O cenário é um requisito proposto e não registra uma demonstração já executada.

## Requisito de qualidade

Quando o tráfego do agente passa da capacidade que o ERP reserva para ele, a carga fica com quem a gerou, as telas dos vendedores mantêm o tempo de resposta, os pedidos confirmados passam à frente das consultas e nenhuma chamada recusada volta ao ERP antes do horário indicado.

## Cenário

| Item | Conteúdo |
|---|---|
| Identificador | CQ-05 |
| Nome | A segunda-feira da campanha |
| Fonte | O modelo, nas conversas com os compradores, e os vendedores, nas telas do ERP. |
| Estímulo | Numa segunda-feira às 8h, com a campanha de reposição aberta, o comprador do cliente 145 manda uma lista de 80 itens, e o modelo chama `consultar_condicoes_pedido` item a item, repetindo os itens cujo preço veio indisponível. Às 8h01, o comprador do cliente 312 confirma o pedido de 60 caixas de luvas, e o modelo chama `registrar_pedido`. |
| Ambiente | Dezenas de conversas da campanha acontecem ao mesmo tempo. Os vendedores registram pedidos pelas telas do ERP. O ERP está perto do limite de chamadas simultâneas e começa a demorar. |
| Artefato | O servidor MCP, o contador compartilhado, o serviço de agregação, o serviço de pedidos, a camada anticorrupção do ERP e o harness do agente de atendimento. |
| Resposta | O servidor MCP recusa as chamadas do cliente 145 acima do limite dele, na entrada, com erro de execução que traz `limite_do_cliente`, o cliente 145 como escopo e o horário para tentar de novo. O harness não reenvia ao servidor as chamadas repetidas do cliente 145 antes desse horário. O modelo avisa o comprador que vai continuar a consulta da lista em instantes. Na camada anticorrupção, o `registrar_pedido` do cliente 312 passa à frente das consultas que esperam, e o pedido é registrado. Quando o ERP demora além do limite de tempo, a camada devolve erro de sobrecarga, o serviço de agregação não repete a consulta, e o modelo recebe `sistema_ocupado` com escopo `todos_os_clientes` e avisa o comprador que a confirmação vai demorar. |
| Medida da resposta | 1. As conversas dos outros clientes não recebem recusa por causa da lista do cliente 145. 2. O tempo de resposta das telas dos vendedores fica dentro do combinado [P]. 3. O `registrar_pedido` do cliente 312 chega ao ERP antes das consultas que esperavam no limite de capacidade. 4. Toda recusa entregue ao modelo traz situação, escopo e horário. 5. Nenhuma chamada recusada chega ao servidor antes do horário indicado. 6. Nenhuma consulta que voltou por sobrecarga é repetida pelo serviço de agregação. 7. O evento de decisão registra cada recusa com o limite e o escopo. |

## Variação: o modelo reformula a consulta

Depois da recusa por `limite_do_cliente`, o modelo chama `consultar_condicoes_pedido` para o cliente 145 com outro produto da lista, antes do horário indicado. A resposta esperada: o harness trata a chamada como da mesma ferramenta para o mesmo cliente, não a envia ao servidor e devolve a mesma recusa. As medidas 4 e 5 continuam valendo.

## Procedimento proposto para verificar

1. Subir o ERP e o Catálogo simulados, com limite de chamadas simultâneas e um gerador de carga que simula as telas dos vendedores.
2. Configurar o limite por cliente no servidor MCP e o limite de capacidade na camada anticorrupção com os valores de teste [P].
3. Conduzir várias conversas simuladas da campanha e a conversa do cliente 145 com a lista de 80 itens.
4. Durante a carga, conduzir a conversa do cliente 312 até `registrar_pedido` e medir a ordem de chegada ao ERP.
5. Deixar o ERP simulado lento e conferir o erro de sobrecarga e a ausência de retentativa no serviço de agregação.
6. Conferir as respostas entregues ao modelo, as chamadas que chegaram ao servidor depois das recusas e o tempo de resposta das telas simuladas.
7. Repetir com a variação.

Nenhum resultado deste procedimento está registrado aqui.

## Fontes, consultadas em 01/12/2026

- arc42, seção 10, "Quality Requirements": https://docs.arc42.org/section-10/
- Microsoft, Azure Architecture Center, "Throttling pattern": https://learn.microsoft.com/en-us/azure/architecture/patterns/throttling
