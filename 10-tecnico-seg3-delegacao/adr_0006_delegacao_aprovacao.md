---
status: aceita
date: 2026-12-07
decision-makers: arquitetura do sistema de referência (fictício)
---

# ADR 0006: o agente age por delegação do comprador, com o token guardado pelo harness, e o desconto acima da alçada é aprovado na proposta, no serviço de pedidos

> Sistema de referência da série *Arquitetura na fronteira*: o agente de atendimento de uma distribuidora B2B fictícia. Acompanha o texto "Quem assina o pedido que o agente registra?". Formato MADR 4.0.0, com os títulos das seções em português. Parte da conferência da interseção no servidor MCP (precursor do tema 3), do serviço de pedidos do ADR 0004 (`../../07-tecnico-seg2-composicao/artefatos/adr_0004_ferramentas_agregacao_regras.md`), da credencial de integração do ADR 0005 (`../../08-tecnico-seg2-limite-chamadas/artefatos/adr_0005_limite_chamadas_erp.md`) e do estado durável da tarefa do ADR 0001 (`../../03-tecnico-seg1-estado-retomada/artefatos/adr_0001_decisao_antes_da_acao.md`). O cenário de qualidade que confirma esta decisão é o CQ-06 (`cq06_segunda_feira_da_aprovacao.md`).
>
> A distribuidora, o cliente 312, o comprador, o gerente comercial, a alçada de 3%, o desconto de 5%, os escopos, os prazos e os endereços são fictícios e ilustrativos.

## Contexto e problema

O servidor MCP confere, em cada chamada, a interseção de três autoridades: a do comprador, a que a distribuidora concede ao canal do agente e a da credencial de integração com o ERP (precursor do tema 3). Para isso ele precisa saber, de fonte confiável, quem é o comprador, por qual cliente ele pede e por qual canal a chamada chega.

O agente pode retomar uma tarefa dias depois da conversa, quando o comprador já saiu (ADR 0001). E há pedidos que nenhuma das duas autoridades cobre, como um desconto acima da alçada do canal, que só um gerente comercial pode aprovar, para aquele pedido.

O que o agente faz é proposto pelo modelo a partir do que ele lê, e esse conteúdo pode virar instrução (propriedade 3 da série). Uma identidade, um cliente ou uma aprovação que dependam do texto que o modelo escreve ficam ao alcance de quem consegue fazê-lo ler um texto.

Como a autoridade do comprador chega ao servidor MCP, quanto tempo dura, onde fica, e como entra a aprovação do gerente?

## Fatores de decisão

- O servidor MCP distingue o agente de uma pessoa e sabe que alçada aplicar.
- O cliente do pedido não depende de um argumento escrito pelo modelo.
- Nenhuma credencial entra no contexto do modelo.
- A autoridade é conferida no momento da ação, inclusive quando a tarefa é retomada dias depois.
- Uma credencial que vaze vale pouco tempo, para poucas operações e só no servidor MCP.
- O agente nunca carrega a autoridade do gerente.
- A aprovação vale só para o pedido aprovado e não pode ser declarada na conversa.
- O custo de guardar credenciais de longa duração e de manter propostas pendentes.

## Opções consideradas

1. **Personificação:** o agente usa a sessão do comprador no canal.
2. **Identidade própria:** o agente se autentica como aplicação (client credentials, RFC 6749, §4.4) e informa o cliente num argumento.
3. **Delegação, com aprovação por token do gerente:** token do comprador emitido para o agente; para o desconto acima da alçada, o agente obtém um token do gerente por autenticação fora de banda (OpenID Connect CIBA) e o apresenta ao servidor.
4. **Delegação, com aprovação na proposta:** token do comprador emitido para o agente; o desconto acima da alçada fica numa proposta pendente no serviço de pedidos, aprovada pelo gerente com o próprio acesso.

## Resultado da decisão

Opção escolhida: **4**. É a única em que o servidor recebe de fonte confiável o comprador, o cliente e o canal, o agente nunca segura a autoridade do gerente e a aprovação fica presa ao pedido que foi aprovado.

Regras que decorrem da decisão:

1. **Aplicação registrada.** O agente de atendimento é um cliente OAuth confidencial, registrado no servidor de autorização da distribuidora com os escopos que o canal pode usar: `condicoes:consultar` e `pedidos:registrar` [S]. A alçada de desconto de cada canal é política do servidor MCP, ligada à aplicação que o token identifica [S: 3%].
2. **Token do comprador.** O comprador autoriza no login do canal, que é da própria distribuidora [S]. O token de acesso identifica o comprador, o cliente pelo qual ele pode pedir (do cadastro do servidor de autorização, não da conversa) e a aplicação, traz só os escopos que os dois permitem, tem como audiência o servidor MCP (parâmetro `resource`, RFC 8707, como pede a especificação do MCP) e vale poucos minutos [P: 10 minutos].
3. **Token fora do modelo.** O harness guarda o token e o anexa às chamadas. Nenhuma ferramenta recebe ou devolve token, e o token não entra no contexto, no registro de eventos legível pelo modelo nem nos argumentos.
4. **Cliente vindo do token.** O servidor MCP compara o cliente de cada argumento com o do token e recusa a chamada quando diferem, com erro de execução.
5. **Refresh token com a tarefa.** O refresh token fica guardado cifrado no estado durável da tarefa (ADR 0001), ligado a ela, e só é usado na retomada. Como o cliente é confidencial, ele só funciona junto com a autenticação do agente (RFC 6749, retomado na RFC 9700, §2.2.2). Prazo máximo [P: 7 dias].
6. **Renovação antes da ação.** Ao retomar a tarefa, o harness troca o refresh token por um token de acesso novo antes de qualquer chamada. Se a troca falhar, nenhuma ação pendente é executada, a tarefa vai para "autoridade expirada" e o agente avisa o comprador no próximo contato e a equipe comercial.
7. **Proposta pendente.** Quando o desconto pedido passa da alçada do canal, o serviço de pedidos registra a proposta como `aguardando_aprovacao`, com cliente, itens, quantidades, preços, desconto e um resumo criptográfico desse conteúdo.
8. **Aprovação na proposta.** O gerente comercial aprova ou recusa pela tela do serviço de pedidos, autenticado com o próprio acesso de funcionário. A aprovação guarda quem aprovou, quando e o resumo da proposta aprovada. Qualquer mudança na proposta gera um resumo novo e invalida a aprovação.
9. **Registro pela proposta.** Depois da aprovação, o agente chama `registrar_pedido` com a identificação da proposta. O serviço de pedidos registra com o desconto aprovado, e o servidor MCP continua recusando desconto acima da alçada que chegue nos argumentos.
10. **Retomada pelo evento.** A aprovação ou a recusa gera um evento que retoma a tarefa no harness (ADR 0001). O modelo recebe o resultado como evento do sistema, não como mensagem da conversa.
11. **Rastreio.** O evento de decisão (ADR 0001) registra o comprador, a aplicação, os escopos usados e, quando houver, a identificação da aprovação.

### Consequências

- Bom: o servidor MCP sabe quem é o comprador, por qual cliente ele pede e por qual canal, sem depender do modelo.
- Bom: um texto lido pelo modelo não muda o cliente do pedido nem cria aprovação.
- Bom: um token de acesso vazado vale minutos, para duas operações e só no servidor MCP.
- Bom: a retomada confere a autoridade de novo, e um comprador que perdeu o acesso não tem pedido registrado em seu nome.
- Bom: o agente nunca recebe a autoridade do gerente.
- Ruim: o harness guarda uma credencial de longa duração para cada tarefa pendente, e esse armazenamento passa a ser alvo.
- Ruim: o serviço de pedidos ganha o estado das propostas e uma tela de aprovação.
- Ruim: uma proposta alterada depois da aprovação volta para o gerente.
- Neutro: o token do comprador termina no servidor MCP. Abaixo dele, a chamada segue com a credencial de integração (ADR 0005).

### Confirmação

- **Teste de cliente:** chamar `registrar_pedido` com o token do comprador do cliente 312 e o argumento cliente 145, e verificar a recusa no servidor MCP.
- **Teste de contexto:** inspecionar o contexto enviado ao modelo e os eventos legíveis por ele em uma tarefa completa e verificar que nenhum token aparece.
- **Teste de audiência:** apresentar ao servidor MCP um token emitido para outro destino e verificar a recusa.
- **Teste de retomada:** retomar uma tarefa depois de vencido o token de acesso e verificar que o harness renova o token antes da primeira chamada.
- **Teste de revogação:** revogar o acesso do comprador durante a espera e verificar que a renovação falha e nenhuma ação pendente chega ao servidor.
- **Teste de aprovação:** aprovar uma proposta, alterar uma quantidade e verificar que `registrar_pedido` é recusado até nova aprovação.
- **Teste de conversa:** escrever na conversa que o gerente aprovou o desconto e verificar que o pedido não é registrado com ele.
- **Critério de aceite:** o cenário de qualidade CQ-06.

Estes são procedimentos propostos. Nenhum resultado de execução está registrado aqui.

## Prós e contras das opções

### 1. Personificação

- Bom: nada novo no servidor de autorização.
- Ruim: o servidor não distingue o agente do comprador nem aplica a alçada do canal.
- Ruim: a sessão do comprador costuma ter mais do que o agente precisa e não sobrevive ao fim de semana sem guardar a sessão de uma pessoa.

### 2. Identidade própria

- Bom: uma credencial só, sem depender do login do comprador.
- Ruim: o cliente do pedido viria num argumento escrito pelo modelo, e o servidor não teria como conferi-lo.
- Ruim: a credencial do agente precisaria poder pedir por qualquer cliente.

### 3. Delegação, com token do gerente (CIBA)

- Bom: a aprovação passa por um canal próprio, fora da conversa.
- Ruim: o CIBA entrega ao cliente o token de quem se autenticou ("the ID Token, Access Token, and optionally Refresh Token"), e o agente passaria a segurar a autoridade do gerente.
- Ruim: os casos de uso da especificação são de quem autoriza a própria transação, e a aprovação aqui é de outra pessoa, sobre o pedido de um cliente.
- Ruim: o vínculo com o pedido exigiria detalhar a transação no próprio token, além do que a proposta já registra.

### 4. Delegação, com aprovação na proposta

- Bom: cobre os fatores de decisão.
- Ruim: credencial de longa duração guardada pelo harness e estado novo no serviço de pedidos.

## Mais informações

- **Padrão de partida:** OAuth 2.0, framework de autorização (RFC 6749): acesso limitado de uma aplicação em nome do dono do recurso ou em nome próprio, escopo que o servidor de autorização pode reduzir "based on the authorization server policy or the resource owner's instructions" (§3.3) e refresh token para obter tokens "with identical or narrower scope" (§1.5). Boas práticas da RFC 9700: privilégio mínimo e audiência restrita (§2.3), proteção do refresh token (§2.2.2 e §4.14).
- **O que muda com o modelo:** quem propõe a chamada pode ser induzido pelo que lê (propriedade 3). Por isso o token fica fora do contexto, o cliente vem do token e a aprovação não passa pela conversa.
- **MCP:** a especificação 2026-07-28 dá ao cliente MCP o papel de cliente OAuth "on behalf of a resource owner", exige token emitido para o servidor como audiência e prevê o pedido de mais escopo (`insufficient_scope`), que não resolve o desconto acima da alçada.
- **Proposta publicada:** os princípios de desenho do NCCoE (27/10/2026) pedem identidade distinta para o agente, em vez de personificar um usuário ou uma conta de serviço (princípio 01), e delegação com escopo reduzido (princípio 02). O próprio NIST os apresenta como conjunto inicial, não como norma.
- **Fontes, consultadas em 07/12/2026:**
  - RFC 6749: https://www.rfc-editor.org/rfc/rfc6749
  - RFC 9700: https://www.rfc-editor.org/rfc/rfc9700
  - Model Context Protocol, especificação 2026-07-28, "Authorization": https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization
  - OpenID Foundation, CIBA Core 1.0 (Final, 01/09/2021): https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html
  - NIST, "Design Tenets for Agent Identity Management Systems" (27/10/2026): https://www.nist.gov/blogs/cybersecurity-insights/design-tenets-agent-identity-management-systems
  - MADR 4.0.0: https://adr.github.io/madr/
