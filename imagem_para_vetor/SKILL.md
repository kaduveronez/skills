---
name: imagem-para-vetor
description: "Transforma qualquer imagem em vetor editável em SVG por 4 caminhos — Unlimited-SVG da Baidu, VTracer, Claude e OpenVector — com recomendação por objetivo, revisão antes de entregar e solução de problemas, a partir do Guia VETOR de Jonathan Lopes."
---

# Qualquer Imagem vira Vetor Editável

## Quando usar

- Use esta skill quando o usuário pedir para transformar uma imagem (logo, ícone, ilustração, diagrama, gráfico, planta ou foto) num vetor editável em SVG.
- Use esta skill quando o usuário pedir para refazer um logotipo que só existe em JPG ou PNG, criar ícones ou estampas, ou aproveitar um diagrama ou gráfico de relatório num carrossel.
- Use esta skill quando o usuário pedir para escolher entre as ferramentas de vetorização — Unlimited-SVG da Baidu, VTracer, Claude ou OpenVector — conforme o tipo de imagem.
- Não use esta skill quando o objetivo for apenas redimensionar ou converter de raster para raster (PNG para JPG, por exemplo) — vetorizar redesenha a imagem como formas, não troca o formato.
- Não use esta skill para vetorizar imagens de terceiros sem permissão — use só imagens próprias ou com licença para uso.

## O que é vetor e quando vale

Uma imagem raster (PNG, JPG) é uma grade de pixels: ao ampliar, ela borra. Um vetor (SVG) é um conjunto de formas e traços descritos por código: amplia sem perder qualidade e cada parte pode ser editada — cor, forma, texto — no Figma ou no Illustrator.

Vetor é necessário quando o destino exige escala e edição: logomarcas, ícones, impressão e materiais físicos como camisetas, adesivos e copos. Para foto comum de rede social, raster basta.

## O panorama: 4 caminhos

| Caminho | Melhor para | Ponto fraco |
| --- | --- | --- |
| Unlimited-SVG da Baidu (demo no navegador) | Fotos e imagens complexas, planta baixa e desenho técnico | Cota diária limitada; pede o plano pago quando acaba |
| VTracer (navegador) | Logo, marca e ícone | Texto vira desenho — as letras não ficam editáveis |
| Claude (claude.ai ou Claude Code) | Diagrama, fluxo e imagem com texto | Ilustração muito detalhada sai pior |
| OpenVector (navegador ou app) | Converter imagens de qualquer site, inclusive em massa | Sem o controle fino dos outros caminhos |

Comece pela Baidu. Se a cota do dia acabar, use a alternativa indicada para o seu tipo de imagem.

## Caminho 1 — Unlimited-SVG da Baidu (demo no navegador)

É um modelo de IA aberto, lançado pela Baidu em 30/11/2026. Você manda uma imagem (PNG ou JPG) e ele devolve um SVG. Ele não copia pixel por pixel: primeiro identifica objetos, contornos, cores e como cada parte se liga ao resto, e depois redesenha traço por traço, com cada parte numa camada separada. Funciona também com PDF de layout complexo, desenho técnico (CAD) e planta baixa. O código e o modelo são públicos, em `huggingface.co/baidu/Unlimited-SVG` e `github.com/baidu/Unlimited-SVG`, com o blog técnico em `unlimited-svg.github.io`.

Passo a passo na demo:

1. Abra `huggingface.co/spaces/baidu/Unlimited-SVG` no computador. Não precisa instalar nada.
2. Espere aparecer "Model online" no topo — a página está pronta.
3. Se quiser render mais imagens no dia, entre com uma conta grátis do Hugging Face antes de começar (`huggingface.co/join`).
4. Clique em "Upload image" ou arraste a imagem para o quadro da esquerda.
5. Em "Decoding settings", escolha a temperatura: de `0` a `0,3` para logo, ícone e diagrama; de `0,5` a `0,8` para ilustração detalhada.
6. Clique em "Generate SVG" uma só vez e espere — cada clique gasta cota.
7. Clique em "Download SVG". O arquivo vai para a pasta Downloads.
8. Arraste o arquivo para o Figma. No Illustrator, use Arquivo e depois Abrir.

**A cota:** a demo roda numa placa de vídeo compartilhada e cada imagem gasta um pedaço da cota do dia. Sem conta, rende 1 ou 2 imagens por dia; com conta grátis do Hugging Face, rende um pouco mais. A cota renova sozinha no dia seguinte. Sem limite, só no plano pago do Hugging Face (US$ 9 por mês) ou rodando o modelo num computador com placa NVIDIA. Baixar e rodar o código exige Linux com placa NVIDIA, então não serve para Mac nem para a maioria dos notebooks — para o uso local completo, veja a skill `unlimited_svg`.

**Se a página demorar ou não abrir:** tente a demo alternativa `huggingface.co/spaces/akhaliq/Unlimited-SVG-ZeroGPU`, que também tem cota por dia.

## Caminho 2 — VTracer (navegador)

Sem conta e sem limite. Use para logo, ícone e ilustração. O ponto fraco é que o texto vira desenho: não dá para reescrever as letras depois.

1. Abra `visioncortex.org/vtracer` no navegador do computador.
2. Arraste a imagem para o quadro "Drop an image here", ou clique em "Open Image".
3. Em "Clustering", clique em "Color". Para logo de uma cor só, use "B/W".
4. Deixe "Color Precision" no máximo (8) e "Filter Speckle" entre 2 e 4.
5. Clique em "Save as SVG", no canto de cima à direita. O arquivo vai para a pasta Downloads.
6. Arraste o arquivo para o Figma, ou abra no Illustrator.
7. Clique duas vezes no desenho para entrar nas formas e recolorir ou apagar.
8. Se a imagem tinha texto, apague as letras desenhadas e escreva por cima com a fonte certa.

Ignore o aviso "Try VTracer 2" no topo da página — é um convite para outra versão, e você não precisa dele.

## Caminho 3 — O Claude redesenha

Precisa de uma conta do Claude (o plano grátis tem limite de mensagens por dia). Use para diagrama, fluxo e imagem com texto: os textos voltam editáveis e com o português certo. O ponto fraco é a ilustração muito detalhada.

1. Abra `claude.ai` e entre na sua conta.
2. Comece uma conversa nova e anexe a imagem, no clipe ao lado da caixa de texto.
3. Cole o pedido abaixo e envie.
4. Baixe o arquivo `.svg`. Se vier só o código, copie tudo e cole no Figma (Cmd + V no Mac, Ctrl + V no Windows): o Figma transforma o código em vetor.

Pedido para adaptar e enviar:

> Leia a imagem anexada. Redesenhe tudo como um SVG limpo e editável: cada forma separada, todos os textos como `<text>` com a mesma escrita em português (acentos certos), cores e proporções iguais às da imagem, mesmo fundo. Me entregue como um arquivo `.svg` para baixar.

Ficou algum detalhe diferente? Peça na mesma conversa, por exemplo: a seta do REFAZ é tracejada, corrija. No teste do guia, este pedido no Claude Code levou 42 segundos e devolveu os 23 textos de um diagrama editáveis.

## Caminho 4 — OpenVector (navegador ou app)

Não precisa instalar nem criar conta, e a imagem não sai do seu computador. Também tem app para Mac, Windows e Linux (`github.com/Microck/openvector`).

1. Abra `openvector.app/editor`.
2. Clique em "Open image" e escolha a imagem.
3. Clique em "Fully automatic".
4. Ao terminar, clique em "Export" e salve o SVG.

## Recomendação por objetivo

- **Logo do cliente** — o cliente mandou o logo em JPG pelo WhatsApp. Gere o vetor com temperatura baixa e troque as cores pelos códigos oficiais no Figma. Alternativa se a cota acabar: VTracer.
- **Ícone ou ilustração** — tem um ícone ou ilustração só em PNG. Gere e ajuste as cores no painel do Figma. Alternativa: VTracer.
- **Diagrama ou fluxo** — precisa editar um print de diagrama ou fluxograma. As caixas e os textos voltam editáveis; revise os acentos. Alternativa: Claude.
- **Gráfico de relatório** — quer usar um gráfico de relatório num carrossel. Os números voltam como texto, e você troca a fonte pela da marca. Alternativa: Claude.
- **Planta ou desenho técnico** — segundo a Baidu, planta baixa e desenho técnico são um ponto forte do modelo. Guarde a cota do dia para eles. Só Baidu.

## Aplicações práticas

- Refazer uma logomarca que só existe em JPG.
- Criar estampas e camisetas a partir de uma ilustração.
- Gerar ícones a partir de uma imagem.
- Obter fundo transparente num logo ou ícone.
- Montar pacotes de ícones e logos para venda.

## Revise antes de entregar

Vale para qualquer caminho. Vetor automático economiza horas, mas a última olhada é sua:

1. **Leia palavra por palavra.** A demo da Baidu pode trocar letras — no teste do guia, saiu "REFAAZ" e "aproveitu". Confira acentos e palavras pequenas.
2. **Troque a fonte.** O SVG costuma vir com fonte genérica, como Arial. Ponha a fonte da marca.
3. **Confira cor e detalhe pequeno.** Setas finas, tracejados e sombras são o que mais se perde. Compare com o original.
4. **Use as cores oficiais.** No Figma, troque os tons pelos códigos da marca do cliente, em vez de confiar na cor que veio.

## Se der problema

- **A Baidu pediu o PRO** — acabou a cota do dia. Use o VTracer ou o Claude, que funcionam agora, ou volte amanhã.
- **A página da Baidu demora ou não abre** — tente a demo alternativa `huggingface.co/spaces/akhaliq/Unlimited-SVG-ZeroGPU`.
- **O VTracer deixou tudo mais escuro** — em "Clustering", escolha "Color" e suba o "Color Precision" para 8.
- **O vetor ficou com sujeirinhas** — suba o "Filter Speckle" para 6 ou 8.
- **O Claude respondeu só com código** — copie o código inteiro e cole no Figma, ou peça: me entregue como arquivo `.svg` para baixar.
- **Foto virou arquivo pesado** — foto vira um SVG enorme em qualquer caminho. Prefira logo, ícone, ilustração e diagrama.

## Cuidados

- **Imagem de entrada:** prefira imagens de alto contraste e fundo limpo, e evite JPG com ruído. Confira o SVG exportado antes de entregar.
- **Licença:** use apenas imagens próprias ou com permissão. Vetorizar a imagem de outra pessoa não dá direito de uso sobre ela.
- **Foto:** foto vira um SVG enorme em qualquer caminho — para foto, avalie se o vetor vale o tamanho do arquivo.

## Links úteis

- Demo da Baidu — `huggingface.co/spaces/baidu/Unlimited-SVG`
- Demo alternativa — `huggingface.co/spaces/akhaliq/Unlimited-SVG-ZeroGPU`
- Conta no Hugging Face — `huggingface.co/join`
- Modelo da Baidu — `huggingface.co/baidu/Unlimited-SVG`
- Código da Baidu — `github.com/baidu/Unlimited-SVG`
- Blog técnico — `unlimited-svg.github.io`
- VTracer no navegador — `visioncortex.org/vtracer`
- Claude — `claude.ai`
- OpenVector no navegador — `openvector.app/editor`
- OpenVector app — `github.com/Microck/openvector`
- Figma — `figma.com`

## Fonte

Guia VETOR — "Qualquer imagem vira vetor editável", de Jonathan Lopes (@jonathan.webp), recebido por DM em 5 de dezembro de 2026 (PDF no Google Drive: `https://drive.google.com/file/d/1X0lBEULGRL7_rP34KEKglsBrjfxrNqw3/view?usp=drivesdk`). Conteúdo abstraído e sintetizado a partir do PDF, conferido em 2026-12-06. Para o uso local do modelo Unlimited-SVG (Transformers e vLLM), veja a skill `unlimited_svg`.
