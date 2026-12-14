---
name: som-e-reels-motion
description: "Desenha o som de um comercial em motion 3D e monta o Reels em volta dele, do gancho à vinheta."
---

# Som e Reels de Motion

## Quando usar

- Use esta skill quando o usuário pedir para sonorizar um comercial em motion 3D.

- Use esta skill quando o usuário pedir para montar o Reels em volta dos comerciais com gancho, chamada e vinheta.

- Use esta skill para qualquer marca ou nicho e adapte trilha, efeitos e locução ao tom da marca.

- Não use esta skill para gravar música original ou para mixar um podcast.

## O som que vende

- Lembre que o 3D sai do navegador sem som e que o som é metade da sensação de produto caro.

- Escolha a trilha antes dos efeitos e não comece a música no refrão.

- Faça os acontecimentos caírem na batida da trilha com cada toque, pouso e troca de tela em uma batida.

- Use efeitos gravados de verdade e presos ao que aparece na tela.

- Use um som por objeto e por material com papel, grãos, lata, velcro, motor e pneu conforme a cena.

- Não use plim musical no lugar de efeito de verdade.

- Some um grave curto na assinatura quando o logo trava e use a nota do acorde que a trilha está tocando naquele momento.

- Coloque os efeitos pelo código quando o vídeo for gerado em código e trave cada som à animação no quadro exato em que a coisa acontece na tela.

- Coloque a música primeiro e some os efeitos por último.

- Use como referência de escala o exemplo do reel de Lucas Taguchi em https://www.instagram.com/reel/Dga_dwgv28Z/ com 391 sons colocados pelo código em 84 segundos.

- Faça a locução contar o comercial com uma frase por tempo e não use palavras soltas.

## A mixagem

- Deixe a voz na frente da mixagem.

- Deixe a música cerca de 11 dB abaixo da voz e os efeitos cerca de 8 dB abaixo da voz.

- Confira a mixagem sempre no celular porque é onde as pessoas assistem.

- Grave a voz no celular a um palmo da boca em um cômodo com cortina ou roupas para ter menos eco.

- Corte as pausas pela onda do áudio e não pela legenda automática.

- Busque música na biblioteca do próprio Instagram na hora de postar ou na Pixabay Music.

- Busque efeitos na Pixabay e no Freesound e filtre por CC0 no Freesound.

## Kit de som com IA — Openverse, RealSFX e Earshot

- Monte o kit nesta ordem quando o agente for sonorizar sozinho: ache o som pronto no Openverse, coloque cada som no quadro exato com o RealSFX e só gere com o Earshot o que não existir em biblioteca nenhuma. Kit do reel de @ultra.skills, com as três ferramentas conferidas nas fontes primárias em 2026-12-14.

- Busque efeitos e trilhas na API pública do Openverse (projeto do WordPress), sem chave de API: `GET https://api.openverse.org/v1/audio/?q=whoosh&license=cc0&page_size=10`. São mais de 5 milhões de áudios abertos do Freesound, do Jamendo e do Wikimedia Commons, e cada resultado traz o arquivo, o criador, a licença e a página de origem.

- Filtre por `license=cc0` para conteúdo de marca, porque CC0 é domínio público e não pede crédito. Use `license_type=commercial` só aceitando CC BY ou CC BY-SA com o crédito do autor na legenda, e nunca use licença NC (não comercial) em comercial.

- Confira a licença caso a caso antes de usar: o Openverse indexa a licença declarada, mas não a garante. Abra o `foreign_landing_url` do resultado, confirme a licença na página de origem e guarde título, criador, licença e link junto do arquivo baixado.

- Coloque os sons no quadro exato com o RealSFX, skill gratuita do Claude Code em https://github.com/Clipwing/skills (pasta `skills/real-sfx`): ele lê o vídeo ou a timeline, acha os momentos que pedem som, escolhe gravações reais da sua biblioteca, mantém voz e música intactas e devolve um MP4 novo mais a trilha de efeitos separada para remexer no editor.

- Instale o RealSFX copiando a pasta para `~/.claude/skills/real-sfx` e reiniciando o Claude Code. Ele precisa de Python 3.9+ e FFmpeg no PATH (no Mac, `brew install ffmpeg-full`, porque o FFmpeg comum não tem os filtros que ele usa).

- Alimente a biblioteca do RealSFX, porque ele não vem com sons: o `--uisfx` do setup baixa 78 sons de interface CC0 para começar, e o resto (whooshes, hits, foley) vem dos downloads do Openverse, do Freesound com filtro CC0 ou da Pixabay, apontados com `--library`.

- Trate a licença do RealSFX com ressalva: o repositório não declara licença dos scripts (artigos sobre o kit dizem MIT, não confirmado no repo em 2026-12-14); os 78 sons de interface são CC0 segundo o README dele.

- Gere o som que falta com o Earshot, em https://github.com/Leonxlnx/earshot (MIT): `earshot make "passo no cascalho"` renderiza um som novo de um catálogo de 922 designs, os realistas aprendidos de gravações em domínio público, e `earshot build` monta o que o catálogo não tem a partir de partes gravadas. Roda local em CPU como CLI, pacote Python, servidor MCP ou plugin do Claude Code, e o som gerado é seu para usar.

- Instale o Earshot com `npx skills add Leonxlnx/earshot` para as skills do agente e `pip install "earshot @ git+https://github.com/Leonxlnx/earshot"` para a ferramenta. Não instale `earshot` do PyPI, porque o nome lá pertence a outro projeto.

- Use a medição do Earshot a seu favor: cada som sai com duração, instante do pico e LUFS medidos, o que ajuda a casar o nível do efeito com a mixagem. Ouça você mesmo antes de publicar, porque ele não julga gosto nem licença.

- Normalize a entrega para -14 LUFS integrados, o alvo das plataformas de vídeo curto, mantendo a voz na frente e a música e os efeitos abaixo dela como na mixagem acima. Confira o resultado no celular antes de postar.

## Do comercial ao Reels

- Lembre que os comerciais sozinhos são portfólio e que a montagem em volta deles faz o Reels funcionar.

- Monte o Reels com gancho, comerciais, chamada e vinheta.

- Abra com o gancho nos 3 primeiros segundos com você falando com quem assiste sobre a dor dela.

- Coloque o assunto como letreiro ao lado da sua cabeça sem cobrir o rosto.

- Corte seco para os comerciais na batida e coloque um atrás do outro com uma passagem curta entre eles.

- Use como referência a montagem de 64 segundos do vídeo do guia: gancho aos 0 s, Nubank aos 5,9 s, iFood aos 17,7 s, Mercado Livre aos 31,5 s, Zé aos 43,2 s, chamada aos 55,1 s e vinheta aos 60,3 s.

- Coloque por cima só a sua voz e a locução de cada marca.

- Use legenda palavra por palavra curta no lado livre do quadro sem escurecer o fundo e sem tampar o rosto nem o produto.

- Feche com uma chamada com uma ação só e uma palavra para comentar.

- Termine com a vinheta da sua marca.

- Não descreva a imagem na sua voz por cima dos comerciais e acrescente o que o olho não vê.

- Conte o que está por trás como cada cena ser um arquivo de texto e os efeitos serem gravações reais.

- Fale curto e corrido e corte as pausas e as repetições para a frase acabar antes da troca de comercial.

## Formato e capa

- Faça o vídeo em 4 por 3 com 1440 por 1080 para ocupar bem o feed.

- Faça os comerciais em 1080 por 1920 desde o primeiro pedido quando for tela cheia.

- Faça a capa em 9 por 16 com todo o texto dentro do miolo 3 por 4 porque só essa parte aparece na grade do perfil.

## O checklist antes de postar

- Confira se o gancho com a dor em uma frase aparece no primeiro segundo.

- Confira se tem um acontecimento físico e não só produto flutuando.

- Confira se produto, logo e telas do app estão iguais aos oficiais e se nenhum logo está cortado.

- Confira se cada letreiro fica pelo menos 1,5 s e se nada aparece nem some de um quadro para o outro.

- Confira se os acontecimentos caem na batida e se cada objeto tem o seu som.

- Confira se a voz está clara no celular com a música por baixo.

- Confira se o comercial termina com o logo e o slogan parados.

- Confira se a legenda do post tem o aviso de spec ad e os créditos dos modelos.

## Comercial de portfólio

- Trate o comercial como spec ad quando você faz por conta própria para mostrar o seu trabalho.

- Poste no seu perfil e no portfólio com o aviso sem relação com as marcas na legenda e com o crédito de cada modelo baixado.

- Não diga que o comercial é oficial e não use para vender produto.

- Tire o comercial do ar se a marca pedir para tirar.

## Conectores disponíveis

- Use `muse.connector_search` para encontrar outros conectores e `muse.skill_search` para encontrar skills relacionadas.

- Se nada aqui servir, procure na web uma API ou um servidor MCP mantido e configure com [Conectores Personalizados e MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), ou crie um conector personalizado.

## Sites

- [Pixabay Music](https://pixabay.com/music/) para música grátis.

- [Pixabay Sound Effects](https://pixabay.com/sound-effects/) para efeitos sonoros grátis.

- [Freesound](https://freesound.org/) para efeitos sonoros com filtro por CC0.

- [CapCut](https://capcut.com/) para montagem, música e legenda.

- [Guia Comerciais em Motion 3D com o Claude](https://tagasai-skills.pages.dev/motion/guia-comerciais-motion-3d.pdf) para o guia original de Lucas Taguchi.

## Alternativas para resultados melhores

- Grave a locução depois da trilha escolhida para a voz cair no ritmo da música.

- Teste o Reels no celular antes de postar porque a capa e a legenda mudam na grade do perfil.
