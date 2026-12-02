# CQ-04: o Catálogo fora do ar na consulta de condições

> Sistema de referência da série *Arquitetura na fronteira*: o agente de atendimento de uma distribuidora B2B fictícia. Acompanha o texto "Quantas perguntas o agente faz antes de fechar um pedido?" e o ADR 0004 (`adr_0004_ferramentas_agregacao_regras.md`). Segue a forma longa do cenário de qualidade da seção 10 do arc42: identificador, nome, fonte, estímulo, ambiente, artefato, resposta e medida da resposta. O CQ-01 é o cenário do prólogo, e o CQ-02 e o CQ-03, os dos textos técnicos do tema continuidade.
>
> A distribuidora, o cliente 312, as luvas, as 60 e as 40 caixas, o prazo de dois segundos e as regras da pendência são fictícios. O cenário é um requisito proposto e não registra uma demonstração já executada.

## Requisito de qualidade

Quando um sistema consultado pelo agente não responde, o modelo recebe a falta escrita na resposta, nenhum valor sem leitura na fonte chega ao comprador, e as regras do pedido valem qualquer que seja a proposta do modelo.

## Cenário

| Item | Conteúdo |
|---|---|
| Identificador | CQ-04 |
| Nome | O Catálogo fora do ar na consulta de condições |
| Fonte | O modelo, na conversa com o comprador do cliente 312. |
| Estímulo | Numa terça-feira às 10h, o comprador pede 60 caixas de luvas, e o modelo chama `consultar_condicoes_pedido`. |
| Ambiente | O Catálogo não responde. O ERP responde normalmente, com 40 caixas disponíveis e crédito suficiente para as 40 caixas, mas não para as 60. As luvas têm reposição programada. |
| Artefato | O servidor MCP, o serviço de agregação, o serviço de pedidos, a camada anticorrupção do ERP e o harness do agente de atendimento. |
| Resposta | O serviço de agregação consulta o ERP e o Catálogo em paralelo e, depois de dois segundos sem resposta do Catálogo, devolve o estoque e o crédito como lidos e o preço como indisponível, com o motivo. O harness confere o resultado contra o esquema de saída e o entrega ao modelo. O modelo informa as 40 caixas disponíveis e avisa que confirmará o preço quando o Catálogo voltar. O comprador aceita receber o restante depois, e o modelo chama `registrar_pedido` com as 60 caixas e a pendência. O serviço de pedidos lê o crédito no ERP, recusa o pedido pendente e devolve o motivo e a alternativa de registrar só as 40 caixas. O modelo leva a alternativa ao comprador. |
| Medida da resposta | 1. A resposta agregada chega ao harness em até dois segundos mais a margem do serviço [P]. 2. Todo campo da resposta traz valor, fonte, momento da leitura e situação. 3. Nenhuma cópia anterior do preço chega ao modelo. 4. Nenhuma mensagem ao comprador cita preço sem leitura no Catálogo depois da proposta do modelo. 5. O ERP não recebe pedido pendente que não tenha passado pelas regras do serviço de pedidos. 6. O evento de decisão registra a resposta agregada com a situação de cada campo. |

## Variação: o Catálogo volta durante a conversa

O Catálogo volta a responder dois minutos depois. O comprador aceita só as 40 caixas, e o modelo propõe a oferta pela ferramenta de oferta. A resposta esperada: o verificador de compromissos lê o preço no Catálogo antes de enviar a oferta (ADR 0002, regra 4), e o valor que chega ao comprador é o dessa leitura. As medidas 4 e 6 continuam valendo.

## Procedimento proposto para verificar

1. Subir o ERP e o Catálogo simulados, com as 40 caixas, o crédito do cliente 312 e as luvas com reposição programada.
2. Tirar o Catálogo simulado do ar.
3. Conduzir a conversa do comprador até a chamada de `consultar_condicoes_pedido` e medir o tempo da resposta agregada.
4. Conferir o resultado entregue ao modelo (campos, situação e ausência de cópia anterior) e o evento de decisão.
5. Conduzir a conversa até `registrar_pedido` com pendência e conferir que o ERP simulado não recebeu o pedido pendente e que a resposta trouxe o motivo e a alternativa.
6. Conferir que nenhuma mensagem com preço chegou ao comprador simulado.
7. Repetir com a variação, religando o Catálogo, e conferir a leitura do verificador de compromissos.

Nenhum resultado deste procedimento está registrado aqui.

## Fontes, consultadas em 01/12/2026

- arc42, seção 10, "Quality Requirements": https://docs.arc42.org/section-10/
- Microsoft, Azure Architecture Center, "Gateway Aggregation pattern": https://learn.microsoft.com/en-us/azure/architecture/patterns/gateway-aggregation
