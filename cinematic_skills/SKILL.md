---
name: cinematic-skills
description: "Dirige filmes em vez de só gerá-los: planeja e revisa shots com linguagem de câmera precisa (shot-director) e transforma imagens estáticas em filme com parallax 3D real (still-to-film), para qualquer agente e qualquer modelo, a partir do cinematic-skills de AustinZ21."
---

# Direção Cinematográfica com IA — cinematic-skills

## Quando usar

- Use esta skill quando o usuário pedir algo "cinemático" e você precisar traduzir isso em direção de câmera concreta — onde a câmera começa, como se move, onde para e o que nunca muda.
- Use esta skill para planejar os shots de um filme, teaser ou comercial antes de gerar ou filmar.
- Use esta skill quando o usuário pedir para transformar imagens estáticas num filme com movimento real de câmera, em vez de um slideshow com zoom.
- Use esta skill para revisar um corte com notas de direção precisas.
- Não use esta skill pedindo só "deixa cinemático" — sem início, fim, direção e velocidade do movimento, o modelo adivinha.

## As duas skills

O repositório tem duas skills que se usam juntas: **shot-director** decide o que filmar e por quê; **still-to-film** filma a partir de imagens estáticas.

## shot-director — planejar e dirigir os shots

- Planeja, escreve e revisa shots como um diretor, com 22 movimentos de câmera e exemplos de prompt.
- Traz 9 pares de movimentos parecidos para não confundir (por exemplo, pan vs. truck, tilt vs. pedestal, zoom vs. dolly), templates de prompt e cheat sheets por sensação e por tarefa da cena.
- Inclui um checklist de falhas e direção de tempo e espaço no estilo Nolan: relógios em velocidades diferentes que se encontram.
- É agnóstica de ferramenta: Sora, Veo, Kling, Runway, HyperFrames, Remotion, Blender ou uma equipe real.

### Como pedir um shot

- Diga o plano inicial, o movimento, a direção, o início e o fim, a velocidade e o que fica parado — por exemplo: plano médio na altura dos olhos, câmera parada no início; a pessoa congela ao ouvir passos; a câmera avança devagar do plano médio para o close do rosto, em velocidade constante, e para no momento em que os olhos levantam; ela fica no lugar, sem zoom e sem órbita.
- O segundo pedido é mais longo — e é o único que um modelo consegue executar.
- Para revisar um corte, peça as notas no formato: shot, timestamp, movimento, direção, início → fim, velocidade, o que fica parado.

## still-to-film — de imagens estáticas a filme

- Transforma imagens estáticas num filme com movimento real de câmera: upscale de 4x, profundidade monocular, câmera WebGL com parallax de profundidade e motion blur, movimento dentro do quadro (sprites, água, energia), inserts de CG no Blender, finalização e QA automatizado.
- O fluxo é: estrutura primeiro (um animatic cronometrado na música), depois um shot até o final, e só então a produção.
- Requisitos para rodar os scripts: Python 3.10+, PyTorch e Transformers, OpenCV, FFmpeg, Node 18+ para o HyperFrames, e opcionalmente Blender e GPU NVIDIA.

## Princípios que fazem a diferença

- Uma imagem estática com zoom vira slideshow. Parallax real e movimento dentro do quadro viram um shot.
- Todo movimento precisa de início, fim e o que fica fixo.
- As notas são o prompt de verdade: shot, timestamp, o que você vê e o que você quer.
- O agente confere frames e números. Um humano confere sentimentos.
- Peça na ordem certa: planeje com o shot-director, filme com o still-to-film e revise com o shot-director.

## Exemplos do que pedir

- *"Planeje um teaser vertical de 60 segundos para uma colônia de mineração lunar, com trilha de 120 BPM. Use o shot-director: me dê os relógios, os beats e a lista de shots."*
- *"Aqui estão três imagens. Transforme em um filme de 20 segundos com parallax real e um push lento para a janela. Use o still-to-film."*
- *"Revise este corte com o shot-director. Notas como: shot, timestamp, movimento, direção, início → fim, velocidade, o que fica parado."*

## Instalação

- Peça ao agente: *"Instale as skills de https://github.com/AustinZ21/cinematic-skills"*.
- Ou manual: clone o repositório e copie `skills/*` para `~/.agents/skills/` (ou `~/.claude/skills`, `~/.codex/skills`, `~/.cursor/skills`, conforme o agente).
- Uma skill é só uma pasta com `SKILL.md`, arquivos de referência e scripts — nada é preso a um fornecedor.

## Fonte

cinematic-skills, de AustinZ21 — https://github.com/AustinZ21/cinematic-skills (licença MIT). Criadas durante o curta vertical de ficção científica HOME (2:03, 60 fps), feito com agente de IA, HyperFrames e Blender. Citadas no vídeo "Aprenda a Editar Vídeos com IA do Zero (Antigravity + HyperFrames)", de Guilherme Lazarotto — https://www.youtube.com/watch?v=TcDEQkFp3zY.
