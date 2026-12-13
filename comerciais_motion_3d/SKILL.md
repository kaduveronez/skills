---
name: comerciais-motion-3d
description: "Cria comerciais em motion 3D em um único arquivo HTML com three.js, do storyboard ao MP4, sem Blender e sem IA de vídeo."
---

# Comerciais em Motion 3D com Código

## Quando usar

- Use esta skill quando o usuário pedir para criar um comercial em motion 3D sem Blender e sem IA de vídeo.

- Use esta skill quando o usuário pedir para transformar um storyboard em um arquivo HTML com three.js que vira MP4.

- Use esta skill para qualquer marca ou nicho e adapte cores, produto, telas e slogan às referências oficiais da marca.

- Use esta skill quando o usuário quiser um comercial rápido gerado por IA com o Claude a partir de fotos do produto — veja a seção "Comercial 100 por cento com Claude a partir de fotos do produto".

- Não use esta skill para filmar um comercial com câmera real.

- Para gerar o vídeo com IA, use só o fluxo do Claude a partir de fotos do produto descrito nesta skill e não um gerador de vídeo genérico.

## O segredo do método

- Trate o comercial como um arquivo de texto e não como um vídeo editado na mão.

- Peça ao Claude para escrever o código e deixe o navegador desenhar o comercial a 30 quadros por segundo.

- Use three.js para desenhar 3D dentro do navegador e importe a biblioteca com versão fixa pelo jsDelivr.

- Faça cada quadro ser função do tempo e crie uma função seek que coloca câmera, objetos, telas e letreiros no lugar certo do instante pedido.

- Não use sorteio, relógio ou física no código porque o mesmo instante sempre dá o mesmo quadro.

- Trabalhe em milímetros para os objetos terem o tamanho real do produto oficial.

- Salve cada versão com número e guarde a anterior porque uma mudança pode estragar o comercial.

## O que você precisa

- Use o Claude no plano grátis para escrever todo o código do comercial.

- Use o Google Chrome para abrir o arquivo e desenhar o comercial.

- Use Mediabunny dentro do navegador para transformar os quadros em MP4.

- Use o CapCut na versão grátis para juntar o comercial, a voz, a música e os efeitos.

- Colete as referências públicas da marca antes de começar e guarde os prints do app, a foto do produto e o logo em uma pasta de referências.

- Crie uma pasta MEU COMERCIAL com uma subpasta referencias para os prints do app, a foto do produto e o logo da marca.

- Tire a cor das peças oficiais com conta gotas em um print e tire as telas dos prints da loja de apps.

- Tire o slogan da campanha do ano da marca e não invente um slogan novo.

## O mundo da marca

- Monte o mundo da marca antes de qualquer objeto.

- Use fundo de cor chapada oficial e fosca e não use degradê, brilho ou vinheta escura.

- Use as cores oficiais destes comerciais como referência: Nubank roxo #820AD1 e creme #F4E2C0, iFood vermelho #D90036, Mercado Livre amarelo #FDE400 e azul #2D3277, Zé Delivery amarelo #F7C600 e preto.

- Some um grão fino de acabamento como papel ou plástico fosco.

- Some um padrão tom sobre tom com um elemento da marca a cerca de 4 por cento de contraste e deixe o padrão andar um pouco com a câmera.

- Use luz de estúdio de produto com uma luz grande e macia, um filete de recorte atrás dos objetos e sombra de contato macia no chão.

- Use tone mapping ACES, saída em sRGB e profundidade de campo leve.

- Não use anéis brilhando, halos, partículas nem fundo escuro porque eles tiram a cara da marca.

- Não modele comida ou coisas orgânicas em código porque o resultado fica falso.

- Baixe um modelo escaneado no Sketchfab com licença CC BY para comida e veículos e dê o crédito na legenda do post.

## O caminho em 8 pedidos

- Faça um pedido por vez e sempre na mesma conversa com o Claude.

- Peça cada pedido e salve o arquivo inteiro que voltar antes de pedir o próximo.

- Siga a ordem da base ao MP4 e não pule etapas.

- Peça a base primeiro com o palco, o relógio do comercial e a barra para arrastar o tempo.

- Peça o mundo da marca em segundo com fundo chapado, textura e luz de estúdio.

- Peça o produto herói em terceiro só com formas do three.js e com as medidas reais do produto oficial.

- Peça a tela do app em quarto com um celular em 3D e as telas oficiais refeitas em canvas.

- Peça o letreiro em quinto com textos curtos de até 3 palavras e um por plano.

- Peça câmera, ritmo e transições em sexto com a lista de planos do storyboard.

- Peça a assinatura em sétimo com o logo e o slogan parados no fim.

- Peça a exportação do MP4 em oitavo com gravação quadro a quadro e desfoque de movimento.

## Os pedidos prontos

- Use os 8 pedidos prontos em references/pedidos-prontos.md e cole um por vez no Claude, sempre na mesma conversa.

- Troque o que está entre colchetes pela sua marca e não pule a ordem da base ao MP4.

- Depois do pedido 4, use o pedido-mestre do mesmo arquivo para transformar o storyboard inteiro em filme.

- Leia o detalhe completo em references/pedidos-prontos.md.

## O produto herói

- Modele o produto só com formas do three.js como caixas com cantos arredondados, cilindros e extrusões e não use arquivos externos.

- Use as medidas reais do produto e compare com a foto oficial antes de animar.

- Desenhe logo e textos como textura em canvas e não corte nenhuma letra.

- Use materiais físicos conforme o produto e some gotas de condensação quando for bebida gelada.

- Organize o produto em grupos com o pivô no lugar certo para a tampa girar na dobradiça.

## A tela do app

- Crie um celular em 3D com alumínio, vidro escuro e cantos arredondados.

- Desenhe a tela do app em um canvas de 1179 por 2556 como textura que brilha um pouco.

- Refaça as telas oficiais do app a partir dos prints com cores, fonte parecida, ícones e a ordem dos botões.

- Faça as telas mudarem pelo tempo e marque cada toque com um círculo no ponto do dedo e com o botão afundando um pouco.

- Faça a tela nova subir de baixo em 0,4 s como no iPhone e nunca troque de tela de um quadro para o outro.

## O letreiro

- Use letreiros curtos de até 3 palavras e um por plano.

- Use fonte parecida com a da marca e escreva do jeito que a marca escreve.

- Coloque a palavra chave na cor da marca.

- Faça cada letreiro entrar junto com um movimento e sair antes do próximo.

- Deixe cada letreiro pelo menos 1,5 s parado para dar tempo de ler e nunca coloque letreiro em cima do produto.

## Câmera, ritmo e transições

- Escreva a lista de planos como um roteiro com início, fim, posição da câmera, alvo, lente e movimento.

- Use arranque macio com easing de entrada e saída porque nada começa nem para de repente.

- Use tiro quando algo corre e faça ele acelerar rápido, frear macio e usar desfoque de movimento.

- Use chicote para trocar de cena e faça a câmera girar rápido de um assunto para o outro em 1,2 a 1,4 s com desfoque no meio.

- Use pouso com mola e deixe o objeto passar um pouquinho do ponto e voltar.

- Não deixe nada aparecer nem sumir de um quadro para o outro e não deixe nenhum objeto andar mais que um vigésimo da tela em um quadro.

## A assinatura e o MP4

- Feche o comercial com a cartela da marca nos últimos 2,5 segundos.

- Faça o logo oficial nascer do último objeto da cena e coloque o slogan da campanha atual embaixo do logo.

- Mostre o logo inteiro sem corte e com respiro em volta.

- Deixe a cartela parada no fim por pelo menos 1,5 s sem nada se mexendo.

- Some um botão de exportar MP4 que grava o comercial quadro a quadro sem gravar a tela.

- Chame seek para cada quadro a 30 por segundo, desenhe e entregue o canvas a um VideoEncoder com H.264.

- Use Mediabunny para montar o MP4 e baixar o arquivo no fim.

- Faça desfoque de movimento com a média de 8 subquadros dentro de meio quadro e use 16 subquadros só nos trechos de chicote e de tiro.

- Mostre o progresso da exportação na tela.

## Dirija como diretor

- Fale como diretor e não como cliente quando pedir uma mudança.

- Diga o segundo, o que a câmera vê e quanto tempo dura em cada pedido de ajuste.

- Peça o quadro parado para conferir detalhes e faça um ajuste por pedido sempre com o segundo do vídeo.

- Use medidas reais quando o produto estiver errado e diga o diâmetro, a altura e onde o logo deve subir.

- Use a posição exata do botão quando a tela do app estiver errada e cite o print como referência.

## Motion 100 por cento com gerador de imagem

- Use o gerador de imagem para desenhar o storyboard com 8 quadros e um quadro para cada cena.

- Entregue um quadro por vez ao Claude e peça para transformar aquele quadro em código HTML, CSS e JavaScript.

- Separe cada cena em camadas com fundo, recorte, tipografia e interface quando a cena mostrar o app.

- Lembre que uma imagem vira uma cena e que o código cuida das letras, dos cortes e das transições.

- Coloque a música primeiro e some os efeitos por último travados à animação e no quadro exato em que a coisa acontece na tela.

- Leia o detalhe completo em references/motion-100-por-cento.md e o reel original em https://www.instagram.com/reel/Dga_dwgv28Z/

## Comercial 100 por cento com Claude a partir de fotos do produto (caso Havaianas)

- Use este fluxo quando o objetivo for um comercial rápido gerado por IA a partir de fotos reais do produto, sem o controle quadro a quadro do método com código.

- Abra claude.ai/new e anexe várias fotos do produto oficial.

- Escreva um pedido solto em linguagem comum, como fez o criador no caso Havaianas: "manda ver aí meu patrão".

- Deixe o Claude passar pelas etapas de produção: briefing, roteiro e narração, tratamento de voz, animação e mixagem.

- O resultado é um anúncio animado com as cores do produto, frases de benefício e o slogan oficial no fim — no caso Havaianas, chinelos amarelo, rosa e azul, frases como "leve que você nem sente no pé" e "uma cor pra cada dia", fechando com "Havaianas. Todo mundo usa."

- Confira cada frase de benefício e o slogan nas referências oficiais da marca antes de publicar, porque a IA pode inventar um detalhe do produto.

- Use este fluxo para um spec ad rápido e o método com código quando precisar de controle exato de câmera, tempo e letreiro.

- Diga que o comercial é um spec ad e não um anúncio oficial da marca.

- Veja o reel original em https://www.instagram.com/reel/DgX0js6RgUs/ (Leandro Silva, 30 nov 2026).

## Apresente o resultado

- Entregue um arquivo HTML único pronto para abrir no Chrome com barra de tempo, botão de play e tempo atual na tela.

- Entregue o comercial em 1440 por 1080 para o feed e em 1080 por 1920 quando for tela cheia.

- Entregue o MP4 exportado quadro a quadro com desfoque de movimento.

- Diga quais referências da marca foram usadas e quais modelos baixados precisam de crédito.

- Diga que os quatro comerciais do guia são spec ads e não anúncios oficiais das marcas.

## Conectores disponíveis

- Use `muse.connector_search` para encontrar outros conectores e `muse.skill_search` para encontrar skills relacionadas.

- Se nada aqui servir, procure na web uma API ou um servidor MCP mantido e configure com [Conectores Personalizados e MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), ou crie um conector personalizado.

## Sites

- [three.js](https://threejs.org/) para a biblioteca de 3D e os exemplos do que dá para pedir.

- [Mediabunny](https://mediabunny.dev/) para montar o MP4 dentro do navegador.

- [Sketchfab](https://sketchfab.com/) para modelos 3D escaneados com licença CC BY.

- [Poly Haven](https://polyhaven.com/) para luzes de ambiente (HDRI) e texturas grátis.

- [Google Fonts](https://fonts.google.com/) para fontes grátis parecidas com as das marcas.

- [Guia Comerciais em Motion 3D com o Claude](https://tagasai-skills.pages.dev/motion/guia-comerciais-motion-3d.pdf) para o guia original de Lucas Taguchi com os quatro storyboards e os pedidos prontos.

## Alternativas para resultados melhores

- Faça o storyboard antes de abrir o Claude porque seis quadros escritos já resolvem metade do comercial.

- Quando o limite de mensagens do plano grátis acabar, salve o arquivo e continue depois em uma conversa nova com o arquivo atual.

- Use um acontecimento físico por comercial porque produto flutuando com tela trocando não segura ninguém.
