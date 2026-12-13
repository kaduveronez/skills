---
name: pagamentos-x402-agentes
description: "Cobra e paga por APIs com o protocolo x402: o agente paga por chamada em USDC na rede Base, sem conta e sem cartão, com teste em rede de teste antes de qualquer valor real."
---

# Pagamentos x402 por Agentes

## Quando usar

- Use esta skill quando o usuário pedir para cobrar por uma API por uso, para que agentes de IA paguem por cada chamada.
- Use esta skill quando o usuário pedir para um agente pagar por um recurso na web sem criar conta nem usar cartão.
- Use esta skill quando o usuário pedir para testar o fluxo x402 em rede de teste.
- Não use esta skill com dinheiro real sem o OK explícito e sem a pessoa revisar a carteira e os valores. O padrão desta skill é rede de teste.

## O que você precisa

- O recurso a cobrar (endpoint) e o preço por chamada em USDC.
- A rede: Base em rede de teste para testes; rede principal só com aprovação explícita.
- Uma carteira de teste com USDC de teste e a carteira recebedora.
- Um facilitador (ex.: Coinbase CDP) ou o servidor de facilitação do próprio projeto.

## Regras que nunca mudam

- Teste primeiro em rede de teste. Rede principal só quando a pessoa pedir, depois de um teste dar certo.
- Nunca use a carteira principal ou dinheiro real sem aprovação explícita da pessoa.
- Nunca invente preço, endereço de carteira ou rede. Se não souber, pergunte.
- Registre cada pagamento: valor, rede, endereço e recibo.
- No Brasil, o recebimento em cripto tem regras fiscais e cambiais. Avise a pessoa para confirmar com o contador antes de receber em produção.

## Como o x402 funciona

- O código 402 "Payment Required" existe no HTTP desde 1997 (RFC 2068, hoje RFC 9110) e ficou reservado por quase 30 anos sem uso.
- O x402 é um padrão aberto (criado pela Coinbase, hoje mantido pela Fundação x402) que usa o 402 para cobrar por uma requisição HTTP em stablecoin.
- O fluxo tem 4 passos:
  1. O agente pede o recurso sem pagamento e recebe um 402 com o valor, a rede, o token (USDC), o endereço recebedor, um nonce e a validade.
  2. O agente assina uma autorização EIP-3009 (`transferWithAuthorization`) — ele só assina, não gasta gás.
  3. O agente repete o pedido com o cabeçalho `X-PAYMENT` (na v2, `PAYMENT-SIGNATURE`) com a autorização assinada.
  4. O servidor valida a assinatura e o valor, o facilitador liquida na cadeia e devolve o recurso com o recibo.
- Na Base, uma transferência de USDC custa uma fração de centavo e liquida em menos de dois segundos.
- A Cloudflare lançou suporte a x402 para proteger APIs e cobrar por chamada, e há ferramentas de MCP que vendem acesso por esse fluxo.

## Cobrar por um recurso (servidor)

- Escolha o preço por chamada e a rede de teste.
- Devolva 402 com o valor, o token, o endereço recebedor, o nonce e a validade curta.
- Valide a assinatura e o valor antes de entregar o recurso.
- Entregue o recurso com o recibo do pagamento.
- Leia os 9 prompts em references/prompts.md.

## Pagar por um recurso (agente)

- Peça o recurso, receba o 402 e confira o valor, a rede e o recebedor.
- Confira o valor contra o teto por chamada do agente. Acima do teto, não pague.
- Assine a autorização e repita o pedido com o cabeçalho de pagamento.
- Guarde o recibo e registre o gasto.

## Revisar e documentar

- Rode o exemplo oficial em rede de teste antes de escrever código próprio.
- Documente: preço por endpoint, rede, endereços, tetos do agente e como o recibo é guardado.
- Revise: preço certo, validade curta, nonce único por pagamento e nenhum segredo no código.

## Fontes

- Guia gratuito de Fabiano Carvalho (Vibehub): "x402: todos os detalhes do código 402 que deixa agente de IA pagar o seu site, com o exemplo rodando" — https://guias.vibehub.academy/xq3tr
- Documentação do protocolo x402 (Coinbase / Fundação x402) e especificação pública do protocolo.
