---
name: milhas-viagem-ia
description: "Busca emissões com milhas e compara pontos versus dinheiro usando o Travel Hacking Toolkit, calculando transferência de pontos do cartão e bônus sem transferir antes de confirmar o assento; use ao planejar viagem com milhas, avaliar alerta de voo ou decidir entre pagar em pontos ou em dinheiro."
---

# Milhas e Viagem com IA — Travel Hacking Toolkit

> Fonte: reel de @fabianocarvalhojr indicando o **Travel Hacking Toolkit**, plugin gratuito e open source de Michael Borohovski (borski), em https://github.com/borski/travel-hacking-toolkit — licença **MIT** (arquivo `LICENSE` conferido na fonte). Esta skill é uma síntese original em português: guia de uso do toolkit + método de decisão em milhas. Não copia o texto do repositório.

## Quando usar

- Use quando o usuário quiser emitir passagem com milhas/pontos e precisar saber **quantos pontos, em qual programa e se vale a pena** versus pagar em dinheiro.
- Use quando chegar um **alerta de voo barato** (ex.: Brasília–Barcelona, Brasília–Florianópolis) e for preciso decidir rápido: preço em dinheiro está bom ou a emissão com milhas ganha?
- Use antes de **transferir pontos do cartão** (Livelo, Esfera e afins) para um programa de fidelidade, principalmente em campanha de bônus de transferência.
- Use para montar o plano completo: busca de assento-prêmio, comparação pontos × dinheiro, cálculo de transferência e validade dos pontos.

## O que é o toolkit (conferido na fonte)

Plugin para agentes de IA (Claude Code, Codex, OpenCode, Hermes, Antigravity) com **42 skills** de viagem, **7 servidores MCP** (6 gratuitos + LiteAPI, que pede chave) e um subagente `travel-hacker`. A proposta: pedir em linguagem natural — "acha um voo em executiva para Tóquio por até 60 mil milhas" — e o agente busca disponibilidade de emissão em **27 programas de milhas**, compara com o preço em dinheiro, olha saldos de fidelidade e recomenda a melhor jogada.

### Instalação verificada (Claude Code)

```
/plugin marketplace add borski/travel-hacking-toolkit
/plugin install travel-hacker@borski
```

Para conferir a instalação: `/travel-hacker:getting-started` dentro do Claude Code (mostra quais chaves de API estão configuradas) ou `claude plugin list | grep travel-hacker` no terminal. No Codex: `codex plugin marketplace add borski/travel-hacking-toolkit`. Também funciona clonando o repositório e rodando o setup dele — caminho para OpenCode e para quem quer mexer no código.

### O que funciona grátis, sem chave nenhuma

Os 6 MCPs gratuitos funcionam de imediato, com zero chaves:

- **Skiplagged** — busca de voos, incluindo tarifas hidden-city.
- **Kiwi.com** — voos com conexões criativas entre companhias (virtual interlining).
- **Trivago** — metabusca de hotéis.
- **Ferryhopper** — balsas em 33 países.
- **Airbnb** — busca de hospedagem com preço.
- **Seats.aero (MCP oficial)** — disponibilidade de emissão **em cache para os próximos 60 dias, sem login**.

Ou seja, de graça já dá: preço em dinheiro de voo e hotel, e uma primeira olhada em emissão com milhas nos próximos 60 dias.

### O que pede chave paga (ressalva obrigatória)

- **Seats.aero Pro (~US$ 8/mês)** é a chave principal: destrava a **busca de emissão completa** nos 27 programas — busca ao vivo, alertas, hotéis com pontos, upgrades e ofertas. Sem ela, a busca de milhas fica limitada ao cache de 60 dias. **Não assine nem compre nada sem ordem explícita do usuário.**
- Outras chaves opcionais estendem skills específicas: Duffel (preço real de voo em dinheiro, grátis para buscar), Ignav (1.000 requisições grátis/mês), AwardWallet (saldos automáticos, exige conta business), LiteAPI, SerpAPI, RapidAPI, TripAdvisor etc.
- Chaves vão em **variáveis de ambiente do shell**, nunca coladas em chat. O toolkit tem script próprio de configuração com entrada mascarada; se for configurar, use-o e nunca exponha os valores.

### Cobertura brasileira: alegação NÃO verificada

O guia do Fabiano afirma que o toolkit cobre **Smiles, Azul Fidelidade, LATAM Pass, Livelo e Esfera**. Isso **não foi verificado** na fonte nem em teste real — os 27 programas do Seats.aero são majoritariamente internacionais. Trate como hipótese: antes de prometer qualquer busca nesses programas, teste com uma rota real (ex.: BSB–FLN) e confira se o programa aparece e se o assento mostrado existe no site da companhia. Se não cobrir, o método abaixo continua válido fazendo a busca manualmente nos sites dos programas.

## Método milhas (vale com ou sem o toolkit)

### 1. Pontos × dinheiro: calcule o valor do ponto

Nunca compare só "X milhas" contra "R$ Y" no olho. Calcule quanto cada ponto vale **naquela emissão**:

```
valor por ponto = (preço em dinheiro − taxas da emissão) ÷ pontos necessários
```

Exemplo: voo custa R$ 5.291 em dinheiro (alerta Brasília–Barcelona) ou 120 mil milhas + R$ 450 de taxas. Valor por ponto = (5.291 − 450) ÷ 120.000 ≈ **R$ 0,040 por ponto**. Compare com o seu custo de aquisição do ponto (quanto você pagou, em média, por ponto do cartão/programa) e com o valor de referência que você aceita: se a emissão rende bem acima do custo, milhas ganham; se rende abaixo, pague em dinheiro e guarde os pontos.

Inclua na conta: taxas de embarque e de emissão, bagagem (nem toda tarifa-prêmio inclui), e o custo de oportunidade — ponto guardado também vence (ver validade abaixo).

### 2. Bônus de transferência: 20–50% muda a conta, mas não manda nela

Campanhas de transferência do cartão para o programa costumam dar **20% a 50% de bônus**. Com 40% de bônus, 100 mil pontos do cartão viram 140 mil no programa — o custo efetivo por milha cai na mesma proporção. Recalcule o valor por ponto usando os pontos **do cartão** que você realmente gasta, já com o bônus.

Regras de ouro:

- **Nunca transfira antes de confirmar o assento.** Transferência é irreversível: ponto que entrou no programa não volta para o cartão. Primeiro ache a disponibilidade, confirme que o assento existe (idealmente segurando a reserva, quando o programa permite), só então transfira — e emita logo em seguida.
- Bônus bom em programa que você não usa é armadilha: ponto parado em programa errado vale zero. Transfira só com emissão concreta em vista, ou com plano de uso claro e validade confortável.
- Confira o **prazo de crédito** do bônus (às vezes o bônus cai dias depois dos pontos-base) e se a campanha exige cadastro prévio.

### 3. Validade e expiração

- Cada programa tem sua regra de validade (pontos do cartão, milhas do programa e bônus podem ter prazos diferentes — bônus costuma vencer antes).
- Antes de transferir, anote: saldo atual, validade de cada lote e o que vence nos próximos 6 meses. Ponto prestes a vencer muda a decisão: usar numa emissão mediana é melhor que perder tudo.
- Movimentação (acumular ou resgatar) renova a validade em alguns programas; confirme a regra do programa específico, não assuma.

### 4. Workflow completo

1. **Defina a viagem**: origem, destino, janela de datas flexível, cabine, quantas pessoas. Flexibilidade de data é o maior desconto em milhas.
2. **Preço em dinheiro primeiro**: busque o voo pago (MCPs gratuitos do toolkit ou Google Voos) — é a régua da comparação e, em alerta bom, pode ser a melhor opção.
3. **Busca de emissão**: Seats.aero (cache grátis de 60 dias; busca completa só com Pro) e/ou direto nos programas. Anote pontos + taxas por opção.
4. **Calcule o valor por ponto** de cada opção (fórmula acima) e compare com seu custo de aquisição.
5. **Se faltar ponto, calcule a transferência**: quantos pontos do cartão, com qual bônus vigente, custo efetivo final. Sem bônus ativo e sem urgência, esperar campanha costuma valer mais que transferir "seco".
6. **Confirme o assento** no programa (disponibilidade real, taxas finais) — só então transfira e emita.
7. **Registre**: programa, pontos gastos, taxas, validade do saldo restante. Isso alimenta a próxima decisão.

### 5. Usando com alertas de voo (caso do Kadu)

Ao receber alerta do Google Voos, rode o workflow em modo rápido:

- **Brasília–Barcelona** (alerta de jan: R$ 5.291 TAP / R$ 5.505 LATAM, bem abaixo do normal): preço em dinheiro forte é a régua. Só emita com milhas se o valor por ponto superar claramente o custo de aquisição — em executiva, milhas costumam ganhar; em econômica com tarifa promocional, dinheiro costuma ganhar.
- **Brasília–Florianópolis** (alerta de jun: R$ 494 direto Gol): tarifa doméstica barata raramente perde para milhas; confira mesmo assim, porque emissão doméstica promocional às vezes sai por poucos pontos.
- Alerta tem prazo: decida com os números na mão, não transfira ponto por impulso por causa do alerta.

## Limites e honestidade

- Disponibilidade mostrada por agregador (Seats.aero e afins) é **cache**: pode ter sumido. A verdade é o site do programa no momento da emissão.
- Hidden-city (Skiplagged) e conexões criativas (Kiwi) têm riscos próprios: bagagem despachada vai ao destino final do bilhete, pular trecho pode cancelar o resto da reserva e violar regras da companhia. Avise o usuário antes de recomendar.
- Não prometa cobertura de Smiles/Azul/LATAM Pass/Livelo/Esfera sem teste real (ver ressalva acima).
- Nada de assinar Seats.aero Pro, comprar milhas ou transferir pontos sem ordem explícita do usuário — esta skill analisa e recomenda; quem executa a compra/transferência é ele.
- Preços, bônus e regras de validade mudam: confira na fonte no dia da decisão, não reutilize número velho.
