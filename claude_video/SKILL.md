---
name: claude-video
description: "Deixa a IA assistir a qualquer vídeo — URL ou arquivo local — e responder sobre ele com frames e transcrição com timestamps: analisa brutos, gameplays, vlogs e referências e revisa o render, com motor Gemini ou local, a partir da skill watch de bradautomates."
---

# Claude assiste vídeos — skill /watch (claude-video)

## Quando usar

- Use esta skill quando o usuário pedir para a IA assistir a um vídeo — uma URL ou um arquivo local — e responder sobre o que acontece nele, com timestamps.
- Use esta skill para analisar vídeos brutos, gameplays, vlogs e vídeos de referência antes de editar.
- Use esta skill para revisar o render: peça para a IA assistir ao vídeo final e apontar o que está errado.
- Use esta skill quando o usuário pedir um resumo com timestamps do que é visível e falado num vídeo.
- Não use esta skill no Claude Chat nem no Cowork — ela só funciona no Claude Code (sessão Code), no Codex e em outros agentes locais.

## O que a skill faz

A skill `/watch` transforma uma URL ou um arquivo local em frames com timestamps e transcrição, e entrega tudo ao Claude. A partir daí o agente responde perguntas sobre o vídeo com evidência visual e sonora, em vez de adivinhar.

## Instalação

- **Claude Code no terminal:** dentro da sessão, `/plugin marketplace add bradautomates/claude-video` e depois `/plugin install watch@claude-video`.
- **Claude Desktop (sessão Code):** em Customize, Plugins, Add marketplace, a partir do repositório, e instale o Watch.
- **Codex:** cole na caixa de mensagem para instalar a skill watch a partir de `https://github.com/bradautomates/claude-video/tree/main/skills/watch`, ou no terminal `codex plugin marketplace add bradautomates/claude-video` e `codex plugin add watch@claude-video`.
- **Outros agentes locais:** `npx skills add bradautomates/claude-video -g --skill watch`.

## Motores — Gemini ou local

- **Automático (padrão):** usa o Gemini quando há uma `GEMINI_API_KEY`, e o motor local quando não há. O modelo padrão é o `gemini-3.7-flash`.
- **Gemini:** o caminho mais rápido — pegue uma chave gratuita no Google AI Studio e informe ao agente. URLs do YouTube vão direto para o Google; arquivos locais são enviados e apagados depois da resposta.
- **Local:** não precisa de chave e nada sai da sua máquina — extrai frames e transcrição localmente com `ffmpeg` e `yt-dlp`. Force com `--engine local`.
- A skill nunca troca de motor sozinha: se o Gemini falhar, ela reporta a categoria do erro e você decide se roda de novo com `--engine local`.

## Requisitos

- Python 3.10+, FFmpeg e ffprobe, e `yt-dlp` atualizado (só a versão mais recente, porque os sites quebram as antigas).
- macOS: `brew install python ffmpeg yt-dlp` (a fórmula inclui Deno e EJS para o YouTube).
- Ubuntu/Debian: `sudo apt install python3 ffmpeg pipx`, depois `pipx install "yt-dlp[default,curl-cffi]"` e instale o Deno.
- Windows: instale Python 3.10+, depois `winget install --id Gyan.FFmpeg --exact`, `winget install --id yt-dlp.yt-dlp --exact` e `winget install --id DenoLand.Deno --exact`.

## Primeiro vídeo

1. Dê ao agente acesso a uma pasta com um vídeo curto, como `example.mp4`.
2. Peça: *"Use a skill watch em example.mp4 na pasta que eu compartilhei. Para a configuração, escolha detalhe equilibrado e só legendas (nenhuma). Resuma o que é visível, com timestamps."*
3. O sucesso é um resumo visual com timestamps. A primeira execução não precisa de transcrição por API nem de modelo local de fala.

## Detalhe e foco

- Peça o nível de detalhe (equilibrado ou alto) e o foco (só o visual, só a fala, ou os dois) antes de rodar vídeos longos.
- Legendas nativas vêm primeiro; para vídeos sem legenda, a transcrição opcional local (WhisperX) ou gerenciada (Groq/OpenAI) cobre a fala.
- Use `--start` e `--end` para restringir o trecho analisado.
- Resultados parciais: a skill entrega o que conseguiu extrair mesmo quando parte do vídeo falha — confira o que veio antes de concluir.

## Como usar com o método de edição

- Use junto com a skill `video_editor_method`: antes de editar, peça para a IA assistir ao bruto e listar os melhores trechos, os erros de fala e os tempos mortos; depois de renderizar, peça para assistir ao render e apontar cortes errados, textos ilegíveis e problemas de som.
- Para vídeos de referência, peça o breakdown plano a plano e use junto com a skill `rea_video` quando precisar da engenharia reversa completa.

## Limites

- Não funciona no Claude Chat, no Cowork nem em apps de navegador — só em agentes locais com acesso a arquivos e comandos.
- Em sessões na nuvem (como o Claude Code na web), o ambiente tem suas próprias ferramentas e rede; instalar o FFmpeg no seu Mac não instala dentro do sandbox.
- O acesso a URLs depende da fonte e das permissões de rede da sessão.

## Fonte

Skill watch (claude-video), de bradautomates — https://github.com/bradautomates/claude-video (licença MIT, cerca de 23 mil stars). Citada no vídeo "Aprenda a Editar Vídeos com IA do Zero (Antigravity + HyperFrames)", de Guilherme Lazarotto — https://www.youtube.com/watch?v=TcDEQkFp3zY.
