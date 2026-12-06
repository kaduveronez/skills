# 9 prompts adaptados — fluxo x402

Estes prompts são adaptações para o fluxo de cobrança e pagamento x402. Use um de cada vez, na ordem, e só avance com a resposta do usuário ou do teste.

## 1. O que cobrar

"Liste os endpoints que vão ser cobrados por uso e, para cada um, diga o que ele entrega e por que vale pagar por chamada em vez de assinatura."

## 2. Preço por chamada

"Para cada endpoint, defina o preço em USDC por chamada em rede de teste. O preço cobre o custo do serviço e deixa margem? Mostre a conta."

## 3. Implementar o 402 no servidor

"Escreva o código do servidor que, sem pagamento, devolve 402 com valor, rede, token USDC, endereço recebedor, nonce e validade curta. Não coloque nenhum segredo no código."

## 4. Implementar o cliente pagante

"Escreva o código do agente que pede o recurso, lê o 402, assina a autorização EIP-3009 e repete o pedido com o cabeçalho de pagamento. O agente só assina; quem liquida é o facilitador."

## 5. Testar em rede de teste

"Rode o fluxo completo em rede de teste: pedido sem pagamento, 402, assinatura, pedido com pagamento e recurso entregue com recibo. Mostre cada passo e o recibo."

## 6. Teto de gasto do agente

"Defina o teto por chamada e o teto por dia do agente. O que acontece quando um preço passa do teto? O agente para e avisa, sem pagar."

## 7. Recibo e auditoria

"Desenhe o registro de cada pagamento: data, endpoint, valor, rede, endereço recebedor e recibo. Como consultamos depois se um pagamento foi liquidado?"

## 8. Recebimento no Brasil

"Liste o que muda para receber em cripto no Brasil: regras fiscais e cambiais, e o que precisa ser confirmado com o contador antes de ligar a cobrança em produção."

## 9. Documentação do fluxo

"Escreva a documentação do fluxo: preço por endpoint, rede, endereços, tetos do agente, como testar em rede de teste e como o recibo é guardado. Uma pessoa que nunca viu o projeto precisa conseguir rodar o teste só com esse documento."
