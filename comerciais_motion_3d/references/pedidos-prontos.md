# Pedidos prontos — Comerciais em Motion 3D com o Claude

## Fonte

- Guia Comerciais em Motion 3D com o Claude, de Lucas Taguchi (@tagasai), em https://tagasai-skills.pages.dev/motion/guia-comerciais-motion-3d.pdf, com os quatro comerciais: Nubank, iFood, Mercado Livre e Zé Delivery.

- Os pedidos abaixo são a versão pronta para colar daquele guia, com os colchetes para trocar pela sua marca.

- Os quatro comerciais do guia são spec ads e não anúncios oficiais das marcas.

## Como usar

- Cole um pedido por vez no Claude, sempre na mesma conversa.

- Peça cada pedido e salve o arquivo inteiro que voltar antes de pedir o próximo.

- Troque o que está entre [colchetes] pela sua marca.

- Siga a ordem da base ao MP4 e não pule etapas.

- Já tem o storyboard pronto? Depois do pedido 4, use o pedido-mestre.

## Pedido 1 — A base

Você é meu diretor de motion e programador. Crie UM arquivo HTML que eu vou abrir no Google Chrome, com um comercial em three.js (importe pelo jsDelivr com import map e versão fixa).

Regras para o arquivo inteiro:

1. A imagem tem 1440 × 1080 (4:3) e se ajusta à janela sem distorcer. Para Reels em tela cheia, use 1080 × 1920.
2. Tudo é função do tempo: crie seek(t), em segundos, que coloca câmera, objetos, telas e letreiros no lugar certo do instante t. Nada de Math.random, relógio ou física: o mesmo t sempre dá o mesmo quadro.
3. Embaixo, uma barra para arrastar o tempo, um botão de play e o tempo atual na tela.
4. O comercial dura [12] segundos, a 30 quadros por segundo.
5. Trabalhe em milímetros, para os objetos terem o tamanho real.

Devolva o arquivo inteiro, pronto para salvar como comercial.html.

## Pedido 2 — O mundo da marca

A marca é [NOME]. Monte o mundo dela antes de qualquer objeto:

- fundo de cor chapada oficial [#HEX], fosca: sem degradê, sem brilho e sem vinheta escura;
- um grão fino de acabamento, como papel ou plástico fosco;
- um padrão tom sobre tom com um elemento da marca ([o logo / um ícone]), a cerca de 4% de contraste, que só se nota de perto; o padrão anda um pouco com a câmera;
- luz de estúdio de produto: uma luz grande e macia, um filete de recorte atrás dos objetos, um leve brilho da cor da marca no fundo e sombra de contato macia no chão;
- tone mapping ACES, saída em sRGB e profundidade de campo leve.

Não use anéis brilhando, halos, partículas nem fundo escuro.

## Pedido 3 — O produto herói

Modele o produto herói só com formas do three.js (caixas com cantos arredondados, cilindros e extrusões), sem arquivos externos: [ex.: um cartão de crédito / uma lata de 350 ml / uma mochila térmica com tampa].

- Use as medidas reais (um cartão tem 85,6 × 54 mm; uma lata de 350 ml tem 66 mm de diâmetro e 122 mm de altura).
- Copie o produto oficial: cor, posição do logo e proporções. Vou te mandar a foto oficial; compare e corrija antes de animar.
- Logo e textos vão como textura desenhada em canvas, nítida, sem cortar nenhuma letra.
- Materiais físicos: [plástico fosco / metal / papel]. Se for bebida gelada, gotas de condensação na superfície.
- Organize em grupos com o pivô no lugar certo (a tampa gira na dobradiça).

Comida e coisas orgânicas não ficam boas em código. Baixe um modelo escaneado no Sketchfab com licença CC BY, peça ao Claude para carregar o arquivo .glb no lugar do objeto e dê o crédito na legenda do post.

## Pedido 4 — A tela do app

Crie um celular em 3D (alumínio, vidro escuro, cantos arredondados) e desenhe a tela do app num canvas de 1179 × 2556, como textura que brilha um pouco.

- Refaça as telas oficiais do app [NOME] a partir dos prints que vou te mandar: cores, fonte parecida, ícones e a ordem dos botões.
- As telas mudam pelo tempo: [ex.: produto → toque em "Pedir" → "Pedido confirmado" com o relógio correndo de 15:00 para 13:36].
- Cada toque tem um círculo no ponto do dedo e o botão afunda um pouco.
- Uma tela nunca troca de um quadro para o outro: a nova sobe de baixo, como no iPhone, em 0,4 s.

## Pedido 5 — O letreiro

Adicione os letreiros do comercial, curtos (até 3 palavras) e um por plano:

- [0,5 s: "Bateu a fome?" · 4,5 s: "Pediu." · 10 s: o slogan];
- fonte parecida com a da marca (Google Fonts), do jeito que a marca escreve; a palavra-chave na cor da marca;
- cada letreiro entra junto com um movimento (sobe por uma máscara ou é empurrado pelo objeto) e sai antes do próximo; nunca aparece nem some de um quadro para o outro;
- cada letreiro fica pelo menos 1,5 s parado para dar tempo de ler, e nunca em cima do produto.

## Pedido 6 — Câmera, ritmo e transições

Crie a lista de planos do comercial, como num roteiro. Cada plano tem início, fim, posição da câmera, alvo, lente (fov) e movimento. Use o meu storyboard:
[cole aqui a tabela do seu storyboard]

Regras de ritmo:

- arranque macio: nada começa nem para de repente (easing de entrada e saída);
- tiro: quando algo corre (o caminhão, o cartão), ele acelera rápido e freia macio, com desfoque de movimento;
- troca de cena com chicote: a câmera gira rápido de um assunto para o outro em 1,2 a 1,4 s, com desfoque no meio;
- pouso com mola: o objeto passa um pouquinho do ponto e volta;
- nada aparece nem some de um quadro para o outro, e nenhum objeto anda mais que 1/20 da tela em um quadro.

## Pedido 7 — A assinatura

Feche o comercial com a cartela da marca, nos últimos [2,5] segundos:

- o logo oficial (vou te mandar o SVG) nasce do último objeto da cena: [a tela roxa encolhe e vira o quadrado do logo / a mochila vira a cartela];
- embaixo do logo, o slogan da campanha atual: ["Faz valer."];
- o logo inteiro, sem corte, com respiro em volta;
- a cartela fica parada no fim por pelo menos 1,5 s, sem nada se mexendo.

## Pedido 8 — Exportar o MP4

Adicione um botão "Exportar MP4" que grava o comercial quadro a quadro, sem gravar a tela:

- para cada quadro (30 por segundo), chame seek(t), desenhe e entregue o canvas a um VideoEncoder (WebCodecs, H.264);
- use a biblioteca Mediabunny (mediabunny.dev) para montar o MP4 e baixar o arquivo no fim;
- desfoque de movimento: em cada quadro, faça a média de 8 subquadros dentro de meio quadro (obturador de 180°);
- mostre o progresso na tela.

Chicote virou cópias do objeto? São poucos subquadros para a velocidade. Peça 16 subquadros só nos trechos de chicote e de tiro.

## Pedido-mestre — O storyboard vira filme

Com os pedidos 1 a 4 prontos (a base, o mundo, o produto e o app), entregue o storyboard inteiro de uma vez.

Este é o storyboard do meu comercial. Monte o filme inteiro no mesmo arquivo, seguindo os tempos, os planos, as ações e os letreiros de cada linha. Não mude o que já está pronto (o mundo, o produto e as telas):
[cole aqui a sua tabela, linha por linha]

Regras: cada acontecimento cai no segundo da tabela; trocas de cena com chicote de 1,2 a 1,4 s; nada aparece nem some num quadro só; o logo e o slogan ficam parados no fim.

No final, me devolva uma lista com o segundo exato de cada acontecimento (toques, pousos, trocas de tela e o logo), para eu colocar os efeitos de som no lugar certo.

### A tabela do seu storyboard

| Tempo | Plano | O que acontece | Texto | Som |
| --- | --- | --- | --- | --- |
| 0–2,8 s | close no produto | ex.: a caixa pousa e a pílula do frete aparece | ex.: "Pediu hoje?" | a caixa pousando |

Seis linhas bastam, uma para cada quadro do storyboard, nos 4 tempos: o gancho, o app, o acontecimento e a assinatura.

## Cores das marcas

- Nubank: roxo #820AD1 e creme #F4E2C0.

- iFood: vermelho #D90036.

- Mercado Livre: amarelo #FDE400 e azul #2D3277.

- Zé Delivery: amarelo #F7C600 e preto.

## Os tempos dos quatro comerciais

- Nubank, 12,8 s: gancho 0–3,4 s, acontecimento 3,4–5,0 s, app 5,0–10,0 s, assinatura 10,0–12,8 s.

- iFood, 16,5 s: gancho 0–2,8 s, app 2,8–5,8 s, acontecimento 6,0–12,2 s, assinatura 12,2–16,5 s.

- Mercado Livre, 14,5 s: gancho 0–2,8 s, app 3,0–5,4 s, acontecimento 5,4–10,6 s, assinatura 10,6–14,5 s.

- Zé Delivery, 14,5 s: gancho 0–2,8 s, app 2,8–6,0 s, acontecimento 6,0–9,8 s, assinatura 9,8–14,5 s.

## A montagem do Reels

- O vídeo do guia tem 64 segundos: gancho aos 0 s, Nubank aos 5,9 s, iFood aos 17,7 s, Mercado Livre aos 31,5 s, Zé aos 43,2 s, chamada aos 55,1 s e vinheta aos 60,3 s.
