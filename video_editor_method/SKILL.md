---
name: video-editor-method
description: "Edita qualquer vídeo conversando com a IA em português no Antigravity: cortes, motion graphics, som e revisão visual no HyperFrames, 100% local e gratuito com FFmpeg, faster-whisper e HyperFrames, com identidade do canal travada e revisão humana obrigatória, a partir do método de Guilherme Lazarotto."
---

# Edição de Vídeo com IA no Antigravity + HyperFrames

## Quando usar

- Use esta skill quando o usuário pedir para editar um vídeo conversando com a IA, em português normal, sem abrir uma timeline.
- Use esta skill para YouTube longo, vlog, gameplay, aula ou tutorial de tela, Reels/Shorts/TikTok e motion graphics sob medida.
- Use esta skill quando o usuário pedir para revisar o corte numa prévia visual antes de exportar.
- Use esta skill quando o usuário pedir para produzir vídeos em escala, com a identidade visual do canal travada.
- Não use esta skill para gerar o vídeo do zero com IA de vídeo — ela edita gravações reais e cria motion graphics em código; a geração fica para outras skills.

## O método em 3 passos

O método é 100% local e gratuito (Mac, Windows e Linux) e usa FFmpeg, faster-whisper e HyperFrames. Nada de mensalidade e nenhuma API paga.

1. **Instale em 1 frase:** abra o Antigravity (ou Claude Code, Cursor, Codex) numa pasta e mande instalar as skills e o ambiente do repositório `guilhermelaz/antigravity-video-editor`.
2. **Coloque a gravação em `projects/meu-video/raw/`** — se gravar tela/jogo e câmera em arquivos separados no OBS ou no OpenScreen, a IA alterna entre câmera em tela cheia e bolha circular automaticamente.
3. **Converse com a IA em português normal:** ela corta pausas e erros de fala, cria motion graphics sob medida, aplica zooms reais, ajusta o som e abre a prévia no HyperFrames para você assistir, pedir ajustes no chat e só depois exportar o vídeo pronto.

## Pré-requisitos

- `ffmpeg` e `ffprobe`, `node` e `npx`, `uv` ou Python.
- faster-whisper para a transcrição local com timestamps por palavra.
- HyperFrames para a prévia e a revisão visual (plano gratuito com 3 vídeos por mês; pago US$ 5 por mês).
- Google Antigravity — https://antigravity.google/download

Instalação dos pré-requisitos:

- **macOS:** `brew install ffmpeg node uv`
- **Windows (PowerShell):** `winget install -e --id Gyan.FFmpeg OpenJS.NodeJS.LTS astral-sh.uv`
- **Linux (Ubuntu/Debian):** `sudo apt install -y ffmpeg nodejs npm` e instale o `uv` pelo instalador oficial.

Depois, rode o instalador do repositório com as skills complementares (`scripts/setup.sh --with-extra-skills` no Mac/Linux ou `scripts\setup.ps1 -WithExtraSkills` no Windows) e valide com `ffmpeg -version`, `npx --yes hyperframes --version` e a importação do faster-whisper.

## Estrutura de pastas do projeto

- `brand/` — a identidade do canal: `piso.md` (o piso de qualidade anti-AI-slop) e `channel-style.md` (o tema neutro padrão, com variações como Preto Cinema, Estúdio Claro e Carvão Quente).
- `projects/` — os vídeos locais, com os brutos em `projects/meu-video/raw/`.
- `scripts/` — os scripts determinísticos de edição (abaixo).
- `skills/` — o pacote da skill para instalar com `npx skills add`.
- `templates/` — os templates neutros `youtube-16x9` e `shorts-9x16`.

## O fluxo de edição

- Peça em português normal, por exemplo: *"Edite este vídeo"*.
- A IA pergunta o arquivo, o formato (YouTube longo, aula etc.), a legenda e a música, e faz a primeira versão de cortes.
- Os scripts fazem o trabalho determinístico:
  - `transcribe.py` — transcrição local com timestamps por palavra e detecção de silêncios.
  - `audit_cuts.py` — auditoria de repetições e silêncios a partir de 0,38 s.
  - `apply_cuts.py` — cortes sincronizados, voz em -14 LUFS e legenda em SRT.
  - `reframe.py` — recorte de 16:9 para 9:16.
  - `inject_captions.py` — legendas dinâmicas no HyperFrames.
  - `check_parado.py` — detector de trecho estático maior que 2 s nos motions.
- O resultado pode ir para o Premiere, o DaVinci Resolve ou o CapCut.

## Exemplos do que pedir no chat

- **YouTube, vlog ou gameplay:** *"Edite o vídeo em `projects/meu-video/raw/`. Tira as partes mortas e erros de fala, cria uns motions limpos nos pontos principais, coloca música de fundo baixinha e abre a prévia pra eu revisar."*
- **Aula ou tutorial (tela + câmera separadas):** *"Edite `projects/aula-01/raw/screen.mp4` e `cam.mp4`. Abre e fecha comigo em tela cheia, bolha circular durante a aula, zooms nos cliques importantes e legenda só como arquivo pro YouTube."*
- **No estilo da sua referência:** *"Edite `projects/meu-video/raw/video.mp4` usando a cor verde-esmeralda de destaque (ou usando este vídeo/print aqui como referência de estilo)."*
- **Cortes verticais de um vídeo longo:** *"Escolhe os 3 melhores trechos desse vídeo de 35 a 55 segundos e transforma em Reels/Shorts com legenda na tela."*
- **Ajustes depois da prévia:** *"Tira o zoom em 01:40, troca o título do capítulo 2 para 'Como funciona' e abaixa um pouco a música."*

## Para quais tipos de vídeo funciona

- **YouTube geral e talking head:** cortes dinâmicos, alternância suave de plano nos cortes, motion graphics explicativos (comparativos, gráficos, diagramas, tipografia cinética) e trilha com ducking.
- **Vlogs e lifestyle:** limpa tropeços sem cortar o clima e as paisagens, trilha suave com o som ambiente preservado e títulos limpos.
- **Gameplays e reações:** tira tempos mortos mantendo jogadas e reações, zooms rápidos na facecam e extração rápida dos melhores clipes para Shorts, Reels e TikTok.
- **Aulas e tutoriais de tela:** câmera dinâmica (tela cheia na abertura e no fechamento, bolha circular aberta na demonstração), capítulos curtos e zooms reais nos cliques importantes.
- **Vídeos curtos verticais (9:16):** Reels, Shorts e TikTok do zero ou cortados automaticamente a partir de um vídeo longo, com legenda animada na tela.
- **Motion graphics sob medida:** comparativos, barras de dados, diagramas animados, 3D opcional e adaptação a qualquer vídeo de referência que você mandar.

## Revisão no HyperFrames Studio — obrigatória

- Revise a primeira versão no HyperFrames Studio antes de exportar.
- Anote os ajustes com minutagem e envie todos de uma só vez, por exemplo: tira o zoom em 01:40, troca o título do capítulo 2, abaixa a música.
- A IA sempre comete pequenos erros — revisão humana é obrigatória, não opcional.
- Comunique os acertos para ela aprender: diga o que ficou certo junto com o que precisa mudar, para a próxima versão errar menos.

## Identidade do canal

- Defina a identidade com prints e vídeos de referência e engenharia reversa do estilo — cor de destaque, tipografia, ritmo e jeito de abrir e fechar.
- Use o visual neutro e limpo por padrão e adapte para a identidade do canal ou de qualquer referência.
- Mantenha o piso de qualidade em `brand/piso.md`: é ele que impede o visual genérico de IA.

## Rough cut de talking head (método rough-cut)

- Antes do corte fino, transforme o bruto de talking head num rough cut a partir da transcrição com timestamps por palavra: remova takes ruins, falsos começos e ar morto.
- Corte por palavras, não por frames: leia a transcrição, marque o que sai e o que fica, e só então renderize.
- Fonte: skill rough-cut, de matt-j-penny — https://github.com/matt-j-penny/rough-cut (licença não informada no repositório).

## Produção em escala

- O fluxo ideal é deixar os arquivos prontos à noite e revisar de manhã: a IA faz a primeira versão sozinha e você só revisa.
- Separe um projeto por vídeo em `projects/` e reuse a mesma identidade de `brand/` em todos.
- Não pule a revisão: em escala, um erro de identidade ou de corte se repete em todos os vídeos.

## Ferramentas extras opcionais

- **OpenScreen:** gravador de tela gratuito e open source (Mac, Windows e Linux).
- **RobustVideoMatting:** remoção de fundo da câmera sem chroma key — requer GPU e PyTorch.
- **Handy:** ditado por voz, gratuito e open source.
- **HyperFrames:** https://hyperframes.studio/studio — plano gratuito com 3 vídeos por mês, pago US$ 5 por mês.

## Skills complementares

- **claude_video** (`claude_video/`) — deixa a IA assistir aos brutos, gameplays, vlogs e referências e revisar o render.
- **cinematic_skills** (`cinematic_skills/`) — direção de câmera cinematográfica e parallax 3D em imagens estáticas.
- **rea_video** (`rea_video/`) — engenharia reversa de vídeos de referência, plano a plano.
- **threejs_skills** (`threejs_skills/`) — elementos e gráficos 3D dentro do HyperFrames.
- **storyboard_comercial** (`storyboard_comercial/`) — planeja os motions em quadros estáticos revisáveis antes de animar.

## Fonte

Método de edição de vídeos com IA de Guilherme Lazarotto, do vídeo "Aprenda a Editar Vídeos com IA do Zero (Antigravity + HyperFrames)", publicado em 6 dez 2026 — https://www.youtube.com/watch?v=TcDEQkFp3zY. Repositório `guilhermelaz/antigravity-video-editor` — https://github.com/guilhermelaz/antigravity-video-editor (licença MIT). Esta skill é uma síntese do README do repositório e do método do vídeo; o texto completo da skill original (`skills/video-editor-method/SKILL.md`) está no repositório fonte.
