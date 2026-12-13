---
name: rea-video
description: "Descobre como qualquer vídeo foi feito — filmado, gerado por IA ou feito em código — plano a plano, e entrega o relatório e o plano de remake em VIDEO.md, com evidências medidas e prompt de engenharia reversa por shot, a partir do rea-video de JuneYaooo."
---

# Engenharia Reversa de Vídeo — rea-video

## Quando usar

- Use esta skill quando o usuário pedir para descobrir como um vídeo foi feito — filmado, gerado por IA ou feito em código — plano a plano, e como refazer.
- Use esta skill para vídeos de referência antes de produzir: comerciais, TikToks, clipes, motion graphics e tutoriais.
- Use esta skill quando o usuário pedir o prompt de um vídeo de IA ou o plano de remake de um vídeo que ele admira.
- Use esta skill para separar, num vídeo misto, o que é gravação real, o que é IA e o que é código.
- Não use esta skill esperando uma cópia exata do original — ela entrega o breakdown e o plano de remake, não o arquivo do autor.

## O que a skill faz

O rea-video quebra qualquer vídeo plano a plano e responde três perguntas por plano: foi filmado, gerado por IA ou feito em código — e como refazer. Cada breakdown sai em dois formatos: um relatório legível para você (`report.html` ou PDF) e um `VIDEO.md` em camadas, aberto, para a IA ler só o que a pergunta precisa, gastando menos tokens.

## Como funciona

1. **Divide:** corta o vídeo em shots e separa o áudio em voz, música e efeitos.
2. **Reúne evidências:** mede (cadência de frames, ruído de sensor, se a imagem inteira se move como um plano só, tags AIGC nos metadados), olha (mãos, texto, física) e ouve (BPM, tom, canto vs. fala).
3. **Decide:** evidência forte — como tags AIGC e cadência de frames — vence o "parece". Conflitos são sinalizados para o agente conferir visualmente.
4. **Planeja o remake:** agrupa os shots conforme o que o modelo de vídeo escolhido consegue fazer (duração máxima do clipe, suporte a multi-shot, quantas imagens de referência aceita).

## O que cada breakdown cobre

- **O que o vídeo é:** live footage, vídeo de IA, avatar, 3D ou animação, código ou template, screen recording, ou misto — cada shot julgado separadamente e remontado na timeline original.
- **Visual:** setups e posições de câmera, enquadramento, movimentos, iluminação (com listas de equipamento) e color grading.
- **Texto e legenda:** início e fim de cada linha, com exportação para SRT e ASS, cor, contorno e forma de entrada.
- **Edição:** onde estão os cortes, o ritmo e se batem no beat.
- **Áudio:** voz humana ou de IA, música de IA ou de biblioteca com BPM, e onde cai cada efeito sonoro.
- **Material que você precisa fornecer:** gravações de tela, screenshots e fotos do produto.
- **Para vídeos de mágica:** encontra o reveal de cada truque, quadro a quadro com clipe em câmera lenta; e, se pedir, os destaques (reviravoltas, clímax e erros).

## Exemplos do que a skill entrega

- **Anúncio de TikTok filmado no celular vs. remake de IA:** o original é todo live footage, um cenário e duas posições de câmera; o remake é todo IA, 8 shots em 3 gerações.
- **Explainer 3D:** todo em 3D, com narração de IA — refaz em 10 gerações de vídeo ou com código Blender e Three.js escrito por um LLM.
- **Promo de produto em motion de código:** 83% motion em código e 12% gravação de tela — nenhum modelo de vídeo necessário, um projeto Remotion resolve.
- **Clipe de música de IA:** identifica a música como gerada por IA e sinaliza os shots que o modelo visual classificou errado.

## Precisão

- Em arquivos originais, só as ferramentas offline já acertam cerca de 98% a 99% na pergunta "como foi feito".
- Vídeos baixados de plataformas são recomprimidos, o que apaga a evidência de ruído — aí é preciso a checagem visual para voltar acima de 99%.
- Detecção de material real fica entre 97% e 99%; os limites de shot chegam a 95% de recall e 94% de precisão.

## Instalação

- Peça ao agente: *"Instale https://github.com/JuneYaooo/rea-video e faça o breakdown deste vídeo: /caminho/do/video.mp4"*.
- Ou como plugin: no Codex, `codex plugin marketplace add JuneYaooo/rea-video` e `codex plugin add rea-video@rea-video`; no Claude Code, `claude plugin marketplace add JuneYaooo/rea-video` e `claude plugin install rea-video@rea-video`; no Antigravity, `npx skills add JuneYaooo/rea-video -g -a antigravity -y`.
- Requisitos: ffmpeg e Python 3.10+.
- Opcional: conecte um modelo com capacidade de vídeo (Gemini ou Doubao) informando endpoint e chave ao agente — isso deixa as decisões de live, IA e 3D mais precisas e adiciona um prompt de engenharia reversa por shot. Funciona sem ele; se o agente enxerga imagens, ele mesmo confere os shots incertos.

## Como usar com as outras skills

- Use o breakdown como entrada do `video_editor_method`: o plano de remake vira o briefing da edição.
- Use junto com o `cinematic_skills` (shot-director) para transformar os movimentos de câmera do breakdown em direção para o seu vídeo.
- Use junto com o `claude_video` quando quiser só assistir e resumir o vídeo antes do breakdown completo.

## Fonte

rea-video, de JuneYaooo — https://github.com/JuneYaooo/rea-video (licença Apache-2.0, cerca de 17 mil stars). Citada no vídeo "Aprenda a Editar Vídeos com IA do Zero (Antigravity + HyperFrames)", de Guilherme Lazarotto — https://www.youtube.com/watch?v=TcDEQkFp3zY.
