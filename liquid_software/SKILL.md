---
name: liquid-software
description: "Desenha os limites de um campo de melhorias em linguagem comum dentro de um app, em que um agente de IA implementa, testa, publica e relata a mudança — definindo o que pode mudar, o que fica travado, como desfazer e quem aprova, a partir do artigo de Leandro Rezende."
---

# Liquid Software — quando o usuário muda o app sozinho

## Quando usar

- Use esta skill quando o usuário pedir para desenhar, avaliar ou ligar um campo de "melhorias" em linguagem comum dentro de um app, em que um agente de IA implementa, testa, publica e relata a mudança na própria tela.
- Use esta skill quando o usuário pedir para decidir o que pode mudar por pedido em texto e o que deve ficar travado num produto.
- Use esta skill quando o usuário pedir para transformar uma ferramenta interna, uma planilha que virou app ou um protótipo em um app que o próprio usuário ajusta.
- Não use esta skill para liberar mudança livre em produto com dinheiro, saúde ou dados de outras pessoas sem um responsável definido — nesse caso, use-a só para desenhar os limites e o processo de aprovação.

## O conceito

Em 31 de outubro de 2026, Patrick Collison (CEO da Stripe) contou no X que colocou um campo de "improvements" em todos os apps pessoais que fez com IA. O usuário escreve o que quer mudar em linguagem comum e um agente de IA implementa a mudança, testa, publica e relata o que fez na própria tela. Num desses apps, outra pessoa já tinha feito 150 melhorias em poucos dias. Collison chamou isso de "liquid software": apps sem esse campo parecem rígidos e antiquados.

A ideia não é nova — Lisp, Smalltalk e HyperCard já permitiam mudar o software por dentro. O que mudou é que agora não precisa saber programar: basta descrever, e a IA escreve o código.

## O fluxo novo

O caminho tradicional some:

1. O usuário escreve o pedido em texto comum, dentro do próprio app.
2. Um agente de IA altera o código para atender ao pedido.
3. Testes rodam sobre a mudança.
4. A versão vai ao ar com o relato do agente, visível na tela.

Some o caminho suporte → backlog → priorização → sprint. A mudança acontece onde ela é pedida, por quem pediu.

## O novo papel de produto e design

Quando qualquer pessoa pode mudar o app, quem desenha o produto deixa de decidir o roadmap e passa a desenhar os limites do que pode mudar:

- **O que pode mudar e o que fica travado.** Pagamento, permissões e dados de outras pessoas são os exemplos clássicos de partes travadas. Defina a lista antes de ligar o campo, com o motivo de cada trava.
- **Como ver o que mudou e desfazer.** Toda mudança precisa de histórico e de volta à versão anterior em um clique, pela própria pessoa que pediu.
- **Quando a mudança de uma pessoa vira padrão para todos.** Uma mudança pode ficar só para quem pediu ou ser promovida para todos — e essa decisão precisa de um critério e de um responsável, não pode ser automática.
- **Quem responde quando algo quebra.** Se uma mudança feita por pedido em texto derruba uma função, alguém precisa ser avisado e saber o que fazer. Defina isso antes.

## O debate — e o meio-termo

**A favor:** cada pessoa recebe a função que precisa sem esperar o roadmap. Funciona muito bem para ferramentas pessoais.

**Contra:** código impossível de manter? Software colaborativo em que cada um muda uma parte? Seguro e confiável? Como dar suporte a um app diferente para cada pessoa?

**O meio-termo do artigo, que esta skill adota:** a ideia chega, mas não do mesmo jeito em todo produto. O formato depende do risco do app e de quem pede.

## Onde começar

Comece onde o risco é baixo e quem pede é quem usa:

- Ferramenta interna.
- Planilha que virou app.
- Protótipo.
- App feito para si mesmo.

Produto com dinheiro, saúde ou dados de outros ainda precisa de um responsável — aí o campo de melhorias só entra com aprovação humana.

**Dois exemplos do artigo, como régua de decisão:**

- No app interno de estoque, "avise quando um item ficar abaixo de 10 unidades" é seguro: só afeta quem pediu e não mexe em nada crítico. Aceite direto.
- No app de agenda, mudar a visão de calendário para lista só afeta quem pediu. Mas "deixar qualquer um apagar a reunião dos outros" mexe em permissão e afeta todos — deve parar para aprovação, não pode ser aplicado direto.

## Perguntas antes de ligar o campo

Responda as quatro antes de ativar o campo de melhorias em qualquer app:

1. O que fica fora do alcance do texto livre? (Liste as partes travadas e o porquê.)
2. A pessoa vê e desfaz sozinha? (Histórico visível e volta em um clique.)
3. Quem aprova uma mudança para todos? (Critério e responsável pela promoção de uma mudança individual a padrão.)
4. Quem fica sabendo quando um teste falha? (Quem é avisado e o que acontece nesse caso.)

Se alguma não tiver resposta, o campo ainda não está pronto para ligar.

## Prompt de desenho dos limites

Use este prompt, adaptado do artigo, para desenhar os limites do campo de melhorias num app próprio. Preencha entre colchetes com os dados reais do app — não invente dados sobre os usuários.

> Desenhe os limites do campo de melhorias do app [nome do app, o que ele faz, quem usa]:
>
> 1. Liste as partes que podem mudar sem risco e as partes travadas, explicando o porquê de cada trava.
> 2. Descreva como o usuário vê uma mudança e como desfaz ela em um clique.
> 3. Defina quando uma mudança fica só para quem pediu e quando ela precisa de revisão para virar padrão para todos.
> 4. Defina quem aprova, quem é avisado e o que acontece se um teste falhar.
> 5. Liste cinco pedidos realistas para este app e classifique cada um como aceitar, pedir confirmação ou recusar, justificando com as regras acima.

Depois de rodar o prompt, revise a lista de pedidos com as quatro perguntas da seção anterior. Um pedido classificado como "aceitar" que mexe em permissão, pagamento ou dados de outras pessoas está classificado errado.

## Regras que nunca mudam

- Nunca libere mudança livre em partes travadas: pagamento, permissões e dados de outras pessoas sempre param para aprovação humana.
- Nenhuma mudança vai ao ar sem teste rodando e sem relato visível do que foi feito.
- Toda mudança é reversível em um clique por quem pediu.
- Não invente dados sobre os usuários nem pedidos realistas genéricos: os cinco pedidos do desenho dos limites devem vir do uso real do app.
- Quando uma mudança afeta outras pessoas além de quem pediu, ela precisa de revisão — nunca é aplicada direto.

## Fontes

- Artigo de Leandro Rezende (Be Bold, 8 de novembro de 2026): "Liquid software: quando o usuário muda o app sozinho" — https://lp.boldschool.com.br/viral/liquid-software (lido na íntegra; a oferta de Black Friday da página foi ignorada e nada foi comprado).
- Publicação de Patrick Collison no X, 31 de outubro de 2026, sobre o campo de "improvements" e o termo "liquid software" (conforme relatado no artigo).
