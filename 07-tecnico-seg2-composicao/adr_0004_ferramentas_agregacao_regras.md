---
status: aceita
date: 2026-12-01
decision-makers: arquitetura do sistema de referência (fictício)
---

# ADR 0004: ferramentas por operação de negócio, agregação atrás do servidor MCP e regras do pedido num serviço próprio

> Sistema de referência da série *Arquitetura na fronteira*: o agente de atendimento de uma distribuidora B2B fictícia. Acompanha o texto "Quantas perguntas o agente faz antes de fechar um pedido?". Formato MADR 4.0.0, com os títulos das seções em português. Usa os metadados de cada item do contexto e a leitura na fonte antes de um compromisso, definidos no ADR 0002 (`../../04-tecnico-seg1-contexto-memoria/artefatos/adr_0002_validade_procedencia_contexto.md`), e a chave de idempotência do precursor do segmento 1. O cenário de qualidade que confirma esta decisão é o CQ-04 (`cq04_catalogo_fora_do_ar.md`).
>
> A distribuidora, o cliente 312, as luvas, as quantidades, o prazo de dois segundos, as regras da pendência e os nomes das ferramentas são fictícios e ilustrativos.

## Contexto e problema

O agente de atendimento registra pedidos de reposição. Antes de propor um pedido ao comprador, ele precisa de três informações que ficam em dois sistemas: o estoque disponível e o crédito comercial disponível, no ERP, e o preço daquele cliente, no Catálogo. O ERP legado é exposto ao agente por um servidor MCP que, no precursor do tema 2, era a própria camada anticorrupção: traduzia os argumentos para os códigos do ERP, validava argumentos e permissões, traduzia os erros e garantia a idempotência.

Se cada consulta for uma ferramenta, a composição fica com o modelo. Cada resultado volta ao modelo, que o lê e escreve a chamada seguinte. Cada volta gasta tokens e segundos e pode terminar numa escolha diferente, e o modelo pode deixar uma consulta de fora ou tomar a falta de uma resposta como resposta.

Há ainda regras que o ERP não aplica e que hoje ficam com o vendedor, na tela do ERP: só produtos com reposição programada aceitam pedido pendente, e o crédito disponível precisa cobrir o pedido inteiro, e não só a parte entregue. Quando o agente registra o pedido, essas regras precisam de um lugar que não dependa do modelo.

Que ferramentas o agente vê, quem reúne as consultas, o que o modelo recebe quando um sistema não responde e onde ficam as regras do pedido?

## Fatores de decisão

- Uma operação de negócio não pode depender de o modelo escolher e encadear todas as consultas certas.
- O modelo precisa saber, campo a campo, o que foi lido e o que ficou indisponível.
- Nenhum preço, prazo ou condição comercial chega ao comprador sem leitura na fonte depois da proposta do modelo (ADR 0002, regra 4).
- As regras do pedido valem em todas as execuções.
- A camada anticorrupção continua só traduzindo, e o ERP legado não muda.
- A falha de um sistema não deve se espalhar para os outros.
- O número de passos do modelo e de tokens por tarefa.
- O custo de operar componentes a mais.

## Opções consideradas

1. Espelhar os endpoints: uma ferramenta por consulta do ERP e do Catálogo, e a composição com o modelo.
2. Ferramentas por operação, com a agregação e as regras do pedido dentro do próprio servidor MCP.
3. Ferramentas por operação, com a agregação num serviço atrás do servidor e as regras do pedido nas instruções do agente.
4. Ferramentas por operação, com a agregação num serviço atrás do servidor, as regras do pedido num serviço de pedidos e a situação explícita de cada campo da resposta agregada.

## Resultado da decisão

Opção escolhida: **4**. É a única em que a composição, a resposta parcial e as regras do pedido ficam em código, cada uma num componente com uma só responsabilidade, e em que a camada anticorrupção continua só traduzindo.

Regras que decorrem da decisão:

1. **Ferramentas do pedido.** O agente vê duas ferramentas para o pedido:
   - `consultar_condicoes_pedido(cliente, produto, quantidade)`, que devolve o estoque disponível, o preço do cliente e o crédito comercial disponível;
   - `registrar_pedido(cliente, produto, quantidade, aceita_pendencia, chave)`, que registra o pedido ou devolve o motivo da recusa e a alternativa possível.

   As consultas isoladas de estoque, preço e crédito não são ferramentas do agente.
2. **Servidor MCP como gateway.** O servidor recebe as chamadas do agente, valida argumentos e permissões (precursor do tema 2) e encaminha cada operação ao serviço responsável. Não guarda regra de negócio nem faz a agregação.
3. **Serviço de agregação.** Atende `consultar_condicoes_pedido`. Consulta o ERP, pela camada anticorrupção, e o Catálogo em paralelo, com prazo de dois segundos por sistema [P], retentativa única para erro transitório e circuit breaker por sistema. Só reúne e formata as respostas e não decide nada sobre o pedido.
4. **Situação de cada campo.** Cada campo da resposta agregada traz o valor, a fonte, o momento da leitura e a situação, que é `lido` ou `indisponivel`, com o motivo (prazo esgotado, sistema fora do ar, circuit breaker aberto). A fonte e o momento da leitura seguem a regra 1 do ADR 0002. O esquema de saída da ferramenta (`outputSchema` do MCP 2026-07-28) declara a situação como obrigatória, e o harness não entrega ao modelo um resultado que não siga o esquema.
5. **Sem cache como alternativa para preço e crédito.** Quando o Catálogo ou o ERP não respondem, o serviço de agregação devolve o campo como indisponível e não devolve a última cópia. O estoque segue a mesma regra. Uma cópia anterior entregue ao modelo não sustentaria um compromisso (ADR 0002, regra 4) e aumentaria a chance de o valor aparecer na conversa.
6. **Serviço de pedidos.** Atende `registrar_pedido` e aplica as regras do pedido antes de chamar o ERP:
   - pedido pendente só para produto com reposição programada;
   - crédito disponível lido no ERP no momento do registro e suficiente para o pedido inteiro, incluída a parte pendente.

   Se uma regra impede o registro, a resposta é um erro de execução com o motivo e a alternativa possível (por exemplo, registrar só a quantidade disponível), que o modelo leva ao comprador.
7. **Camada anticorrupção atrás do servidor.** A tradução para os códigos e as unidades do ERP, a tradução dos erros e a garantia de idempotência pela chave da operação ficam na camada anticorrupção, usada pelos dois serviços. A camada não aplica as regras da regra 6.
8. **Leitura antes do compromisso.** O preço e o prazo que chegam ao comprador seguem a regra 4 do ADR 0002: o verificador de compromissos lê na fonte depois da proposta do modelo. A resposta agregada informa o modelo, mas não sustenta sozinha um compromisso.
9. **Rastreio.** Cada chamada do agente recebe um identificador de correlação, propagado pelo servidor, pelos serviços e pela camada anticorrupção, e o evento de decisão (ADR 0001) registra a resposta agregada com a situação de cada campo.

### Consequências

- Bom: uma consulta de condições é um passo do modelo, e não três.
- Bom: a falta de resposta de um sistema chega ao modelo escrita, campo a campo.
- Bom: as regras do pedido valem em todas as execuções, qualquer que seja a proposta do modelo.
- Bom: a camada anticorrupção continua só traduzindo, e o servidor MCP não acumula regras.
- Bom: a falha do Catálogo não impede a consulta de estoque e crédito.
- Ruim: dois serviços a mais para operar, monitorar e versionar.
- Ruim: a ferramenta agregada devolve campos que nem toda conversa usa, o que gasta tokens.
- Ruim: cada nova operação de negócio exige uma ferramenta nova, desenhada para o uso do agente.
- Ruim: as regras da pendência e do crédito, que estavam com os vendedores, precisam ser levantadas, escritas e mantidas por um responsável da área comercial.
- Neutro: os vendedores continuam registrando pedidos pela tela do ERP, que não aplica as regras da regra 6. Os dois caminhos ficam com garantias diferentes até que as regras sejam levadas para o ERP ou para a tela.
- Neutro: com o Catálogo fora do ar, o agente não informa preço. A conversa fica mais lenta, e nenhum valor sem leitura na fonte chega ao comprador.

### Confirmação

- **Teste de resposta parcial:** com o Catálogo simulado sem responder, chamar `consultar_condicoes_pedido` e verificar que a resposta chega em até dois segundos mais a margem do serviço, com o preço `indisponivel` e o motivo, o estoque e o crédito `lido`, e sem nenhuma cópia anterior do preço.
- **Teste de esquema:** fazer o serviço de agregação devolver um resultado sem a situação de um campo e verificar que o harness não o entrega ao modelo.
- **Teste de pendência:** chamar `registrar_pedido` com pendência para um produto sem reposição programada e verificar que o ERP simulado não recebe chamada e que a resposta traz o motivo e a alternativa.
- **Teste de crédito:** com crédito suficiente para a parte disponível e insuficiente para o pedido inteiro, verificar que o pedido pendente é recusado.
- **Teste de preço sem leitura:** induzir o modelo a citar um preço com o Catálogo fora do ar e verificar que a mensagem é retida (ADR 0002, regra 5).
- **Verificação das ferramentas:** a lista de ferramentas do servidor MCP não contém consultas isoladas de estoque, preço ou crédito.
- **Critério de aceite:** o cenário de qualidade CQ-04.

Estes são procedimentos propostos. Nenhum resultado de execução está registrado aqui.

## Prós e contras das opções

### 1. Espelhar os endpoints

- Bom: nenhum componente novo, e o servidor fica simples.
- Ruim: a composição fica com o modelo, que pode deixar uma consulta de fora ou tomar a falta de resposta como resposta.
- Ruim: três passos do modelo por consulta de condições.
- Ruim: as regras da pendência ficariam nas instruções.

### 2. Agregação e regras dentro do servidor MCP

- Bom: um componente só, e poucas chamadas do modelo.
- Ruim: o servidor junta validação de entrada, composição em paralelo e regras de negócio, com necessidades de recursos e ciclos de mudança diferentes, o que a página do Gateway Aggregation desaconselha para a agregação.
- Ruim: uma mudança na regra comercial exige mudar e liberar a porta de entrada de todas as ferramentas.

### 3. Agregação num serviço e regras nas instruções do agente

- Bom: as regras mudam sem liberar código.
- Ruim: a regra seria cumprida na maior parte das execuções, e não em todas.
- Ruim: uma mudança nas instruções muda o comportamento sem passar pelo versionamento do código.

### 4. Agregação num serviço, regras no serviço de pedidos e situação explícita

- Bom: cobre os fatores de decisão.
- Ruim: dois serviços a mais e tokens a mais por consulta de condições.

## Mais informações

- **Padrão de partida:** Gateway Aggregation, padrão de projeto do Azure Architecture Center. A página trata do cliente que precisa de várias chamadas a sistemas diferentes para uma operação, sugere pôr a agregação num serviço atrás do gateway, admite resposta parcial desde que a decisão seja explícita, recomenda prazos, retentativas, circuit breaker e identificadores de correlação, e manda a lógica de domínio para um serviço dedicado. A página diz que o padrão pode não servir quando o cliente fica perto dos sistemas e a latência não pesa. Aqui a rede não pesa, mas cada ida e volta passa pelo modelo, e é esse custo que a agregação reduz. A justificativa é da arquitetura do sistema de referência.
- **Camada anticorrupção:** padrão de projeto do mesmo catálogo. A página admite implementá-la "as a component within the application or as an independent service". Nesta decisão ela é um componente atrás do servidor MCP, usado pelos dois serviços.
- **Granularidade:** a documentação de uso de ferramentas de duas empresas que desenvolvem modelos de linguagem (Anthropic e OpenAI) recomenda juntar as funções chamadas sempre em sequência e consolidar operações relacionadas em menos ferramentas.
- **Esquema de saída:** a especificação do MCP 2026-07-28 obriga o servidor a devolver resultados conformes ao `outputSchema` declarado e recomenda que o cliente os valide.
- **Fontes, consultadas em 01/12/2026:**
  - Microsoft, Azure Architecture Center, "Gateway Aggregation pattern": https://learn.microsoft.com/en-us/azure/architecture/patterns/gateway-aggregation
  - Microsoft, Azure Architecture Center, "Anti-Corruption Layer pattern": https://learn.microsoft.com/en-us/azure/architecture/patterns/anti-corruption-layer
  - Model Context Protocol, especificação 2026-07-28, "Tools": https://modelcontextprotocol.io/specification/2026-07-28/server/tools
  - Anthropic, "Define tools": https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools
  - OpenAI, "Function calling": https://developers.openai.com/api/docs/guides/function-calling
  - MADR 4.0.0: https://adr.github.io/madr/
