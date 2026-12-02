---
status: aceita
date: 2026-12-01
decision-makers: arquitetura do sistema de referência (fictício)
---

# ADR 0005: limite de chamadas por cliente no servidor MCP e por capacidade na camada anticorrupção, com a espera guardada pelo harness

> Sistema de referência da série *Arquitetura na fronteira*: o agente de atendimento de uma distribuidora B2B fictícia. Acompanha o texto "Quem segura o agente quando o ERP não aguenta?". Formato MADR 4.0.0, com os títulos das seções em português. Parte do caminho do pedido definido no ADR 0004 (`../../07-tecnico-seg2-composicao/artefatos/adr_0004_ferramentas_agregacao_regras.md`) e ajusta a regra 3 dele. O cenário de qualidade que confirma esta decisão é o CQ-05 (`cq05_segunda_feira_da_campanha.md`).
>
> A distribuidora, os clientes 145 e 312, a campanha, a lista de 80 itens, a credencial de integração, os horários e os limites são fictícios e ilustrativos.

## Contexto e problema

O ERP da distribuidora foi dimensionado para os vendedores que registram pedidos pelas telas. Desde o ADR 0004, o agente de atendimento também chega a ele, pelo servidor MCP, pelo serviço de agregação, pelo serviço de pedidos e pela camada anticorrupção. A camada se conecta ao ERP com uma única credencial de integração [S], e para o ERP todo o tráfego do agente vem de um só usuário.

Numa campanha, muitas conversas acontecem ao mesmo tempo, e uma delas pode repetir consultas, porque quem decide a próxima chamada é o modelo. O ERP passa a demorar, as telas dos vendedores ficam lentas, e um pedido já confirmado espera atrás de consultas que podem ser refeitas. Se o ERP recusar o usuário de integração, todas as conversas param juntas.

A especificação do MCP 2026-07-28 exige que o servidor limite as chamadas de ferramenta ("Servers MUST [...] Rate limit tool invocations"), mas não diz com que critério, em que ponto nem o que devolver.

Onde ficam os limites, quem cada um afeta, que trabalho passa à frente, o que o modelo recebe quando é recusado e quem garante a espera?

## Fatores de decisão

- A carga gerada por uma conversa não pode parar as conversas dos outros clientes.
- As telas dos vendedores mantêm o tempo de resposta combinado [P].
- Um pedido confirmado pelo comprador não espera atrás de consultas repetíveis.
- A recusa acontece antes do trabalho que ela evita.
- O modelo recebe uma recusa que consegue usar, e a espera não depende de ele decidir esperar.
- A sobrecarga do ERP chega a quem chama, e não é escondida por retentativas.
- O ERP legado não muda.
- O custo de operar o contador e de calibrar os limites.

## Opções consideradas

1. Deixar o limite com o ERP, que recusaria o usuário de integração quando saturasse.
2. Um limite único para todo o tráfego do agente, no servidor MCP.
3. Limite por cliente no servidor MCP e limite de capacidade na camada anticorrupção, com a espera conduzida pelas instruções do modelo.
4. Limite por cliente no servidor MCP e limite de capacidade na camada anticorrupção, com prioridade para o registro de pedidos, recusa como erro de execução com limite, escopo e horário, e espera guardada pelo harness.

## Resultado da decisão

Opção escolhida: **4**. É a única em que a carga de uma conversa fica com o cliente que a gerou, a capacidade das telas fica reservada, o pedido confirmado passa à frente e a espera não depende do modelo.

Regras que decorrem da decisão:

1. **Limite por cliente.** O servidor MCP conta as chamadas de ferramenta de cada cliente numa janela [P: algoritmo e valores a calibrar] e recusa as que passam do limite antes de encaminhá-las aos serviços. O cliente é o principal que o servidor já identifica ao conferir a permissão de quem chama (precursor do tema 2). Como o servidor não guarda sessão e roda em várias instâncias, o contador fica num armazenamento compartilhado.
2. **Limite de capacidade.** A camada anticorrupção limita as chamadas simultâneas do sistema de agentes ao ERP [P], abaixo da capacidade que fica reservada para as telas dos vendedores. Os limites podem ser mudados em operação, sem nova liberação.
3. **Prioridade.** Dentro do limite de capacidade, o registro de pedido (`registrar_pedido`, pelo serviço de pedidos) passa à frente das consultas (`consultar_condicoes_pedido`, pelo serviço de agregação). Quando o limite é atingido, as consultas são recusadas primeiro.
4. **Sobrecarga repassada.** Quando o ERP demora além do limite de tempo [P] ou recusa conexões, a camada anticorrupção devolve um erro de sobrecarga, distinto do erro genérico. O serviço de agregação não repete a consulta que voltou por sobrecarga. Esta regra ajusta a regra 3 do ADR 0004, que previa uma retentativa para erro transitório.
5. **Recusa entregue ao modelo.** Toda recusa por limite chega ao modelo como erro de execução da ferramenta (`isError`, MCP 2026-07-28), com campos estruturados:
   - `situacao`: `limite_do_cliente` ou `sistema_ocupado`;
   - `escopo`: o cliente afetado ou `todos_os_clientes`;
   - `tentar_a_partir_de`: o horário a partir do qual a chamada pode ser feita;
   - uma frase que diz o que aconteceu e que o pedido não foi recusado por regra de negócio.
6. **Espera guardada pelo harness.** O harness registra `tentar_a_partir_de` por cliente e por ferramenta. Uma nova chamada da mesma ferramenta para o mesmo cliente antes desse horário não é enviada ao servidor, e o modelo recebe a mesma resposta. Depois do horário, a chamada segue normalmente.
7. **Rastreio.** Cada recusa entra no evento de decisão (ADR 0001) com o limite, o escopo e o identificador de correlação do ADR 0004.

### Consequências

- Bom: a lista de um cliente não atrasa as conversas dos outros.
- Bom: as telas dos vendedores mantêm uma parte reservada da capacidade do ERP.
- Bom: o pedido confirmado é registrado antes das consultas que esperam.
- Bom: o modelo sabe a quem a recusa se aplica e quando a chamada pode ser feita.
- Bom: uma decisão diferente do modelo diante da recusa não vira carga nova sobre o ERP.
- Ruim: o contador compartilhado acrescenta uma consulta a cada chamada e é mais um componente para operar.
- Ruim: os limites por cliente e a reserva das telas precisam ser calibrados e revistos com o uso.
- Ruim: um comprador com uma lista grande espera mais.
- Neutro: cada recusa ainda é um passo do modelo e gasta tokens. O orçamento da conversa é tratado no tema plataforma e investimento.
- Neutro: o ERP continua sem limite próprio por usuário de integração. A proteção depende de todo o tráfego do agente passar pela camada anticorrupção.

### Confirmação

- **Teste de isolamento:** com o cliente 145 gerando chamadas acima do limite dele, verificar que as chamadas de outros clientes seguem sem recusa e sem aumento de tempo de resposta além da margem [P].
- **Teste de reserva:** com o limite de capacidade atingido, verificar que o tempo de resposta das telas simuladas do ERP fica dentro do combinado [P].
- **Teste de prioridade:** com consultas esperando no limite de capacidade, chamar `registrar_pedido` e verificar que ele chega ao ERP antes delas.
- **Teste de sobrecarga:** com o ERP simulado lento, verificar que a camada devolve erro de sobrecarga e que o serviço de agregação não repete a consulta.
- **Teste de espera:** depois de uma recusa, fazer o modelo chamar de novo a mesma ferramenta para o mesmo cliente antes de `tentar_a_partir_de` e verificar que o servidor não recebe a chamada.
- **Teste de resposta:** verificar que toda recusa entregue ao modelo traz `situacao`, `escopo` e `tentar_a_partir_de`.
- **Critério de aceite:** o cenário de qualidade CQ-05.

Estes são procedimentos propostos. Nenhum resultado de execução está registrado aqui.

## Prós e contras das opções

### 1. Limite só no ERP

- Bom: nenhum componente novo.
- Ruim: o ERP vê um só usuário e, ao recusá-lo, para todas as conversas ao mesmo tempo.
- Ruim: a recusa só chega depois que o ERP já saturou, com as telas lentas.
- Ruim: o modelo recebe um erro que não diz a quem se aplica nem quando tentar de novo.

### 2. Limite único no servidor MCP

- Bom: protege o ERP com um contador só.
- Ruim: uma conversa que repete consultas consome o limite de todas.
- Ruim: não distingue o registro de um pedido de uma consulta.

### 3. Limites em dois pontos e espera pelas instruções

- Bom: isola os clientes e reserva capacidade.
- Ruim: a espera seria cumprida na maior parte das execuções, e não em todas, e cada repetição antes do horário voltaria ao servidor.

### 4. Limites em dois pontos, prioridade, recusa estruturada e espera no harness

- Bom: cobre os fatores de decisão.
- Ruim: contador compartilhado e limites a calibrar.

## Mais informações

- **Padrão de partida:** Throttling, padrão de projeto do Azure Architecture Center. A página trata da demanda que passa da capacidade e propõe fixar um teto e recusar ou adiar requisições acima dele. Lista entre os usos impedir que um único cliente monopolize os recursos. Nas considerações, pede limite na dimensão que satura primeiro, recusa cedo e mais barata que o trabalho evitado, decisão sobre quem o limite afeta, contador compartilhado quando há várias instâncias, recusa primeiro do trabalho de menor valor ou mais fácil de repetir, resposta com o limite, o escopo e o tempo de espera, repasse dos sinais de sobrecarga das dependências, limites ajustáveis em operação e cache sem papel de limite.
- **O que muda com o modelo:** quem lê a recusa é o modelo, que pode repetir, refazer ou desistir (propriedade 1). Por isso a resposta leva escopo e horário em campos estruturados, e a espera fica com o harness. Cada recusa é um passo do modelo, com custo em tokens (propriedade 4).
- **MCP:** a especificação 2026-07-28 exige que o servidor limite as chamadas de ferramenta e recomenda que o cliente entregue ao modelo os erros de execução.
- **Fontes, consultadas em 01/12/2026:**
  - Microsoft, Azure Architecture Center, "Throttling pattern": https://learn.microsoft.com/en-us/azure/architecture/patterns/throttling
  - Model Context Protocol, especificação 2026-07-28, "Tools": https://modelcontextprotocol.io/specification/2026-07-28/server/tools
  - MADR 4.0.0: https://adr.github.io/madr/
