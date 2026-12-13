---
name: video-remotion
description: "Cria vídeos por código com React usando o Remotion: composições, animações, mapas, legendas e renderização, com prévia no Studio, a partir da coleção remotion-dev/skills."
---

# Vídeo por Código com Remotion

## Quando usar

- Use esta skill quando o usuário pedir para criar um vídeo por código, com React — promo, explainer, vídeo de produto, mapa animado, vídeo com legendas ou vídeo para SaaS.
- Use esta skill quando o usuário pedir para renderizar um vídeo ou um quadro parado (still) a partir de um projeto Remotion.
- Use esta skill quando o usuário pedir para ver a prévia do vídeo no Studio antes de exportar.
- Não use esta skill para editar uma gravação real — para cortes, som e revisão de um bruto, use `video_editor_method`.

## O que é

- O Remotion é um framework que transforma código React em vídeo: cada quadro é uma função do tempo, e o vídeo é renderizado quadro a quadro.
- O repositório `remotion-dev/skills` reúne 14 skills de agente que ensinam as boas práticas do Remotion, do criar ao renderizar.
- A skill de boas práticas (`remotion-best-practices`) funciona como roteador: ela aponta qual sub-skill carregar para cada tarefa.

## As 14 sub-skills

| Skill | Para quê |
|---|---|
| `remotion-best-practices` | O roteador: use quando não souber qual sub-skill carregar |
| `remotion-create` | Criar um projeto novo ou uma composição nova |
| `remotion-markup` | Escrever markup React: composições, animações, layout, tipografia, mídia, efeitos, áudio, fontes e tempo |
| `remotion-studio` | Abrir o Studio e ver a prévia do vídeo |
| `remotion-render` | Renderizar o vídeo ou um still, ou exportar uma timeline editável (OpenTimelineIO) |
| `remotion-maps` | Animações de mapa: rotas animadas, marcadores, explicadores geográficos, Mapbox, MapLibre, MapTiler, GeoJSON e sobrevoo 3D com CesiumJS |
| `remotion-elements` | Buscar, instalar e usar Elements — componentes de vídeo reutilizáveis de bibliotecas |
| `remotion-captions` | Legendas e subtítulos |
| `remotion-saas` | Arquitetura de apps e integrações movidas a Remotion |
| `remotion-interactivity` | Deixar o código editável no Studio (elementos selecionáveis) |
| `remotion-docs` | Buscar a documentação do Remotion e trazer qualquer página como Markdown antes de implementar |
| `remotion-license` | Informações, perguntas e termos da licença do Remotion (com MCP, dá para abrir o checkout e gerenciar membros) |
| `remotion-upgrade` | Atualizar o Remotion, pacotes relacionados e as skills instaladas |
| `remotion-multimedia` | Multimídia no navegador com Mediabunny: metadados de vídeo e áudio, corte e recorte |

## Instalação

- Dentro de um projeto Remotion: `npx remotion skills add`.
- Com a CLI de skills: `npx skills add remotion-dev/skills`.
- Com o GitHub CLI: `gh skill install remotion-dev/skills`.
- Projeto novo já com as skills: `npx create-video@latest --skills`.

## O fluxo

1. **Criar:** peça a composição ou o projeto novo (`remotion-create`) — por exemplo: "faça um vídeo promocional para uma loja de discos".
2. **Escrever:** siga as boas práticas de markup (`remotion-markup`) — composições, animações, tipografia e tempo.
3. **Ver:** abra o Studio (`remotion-studio`) para o usuário ver a prévia e orientar os ajustes.
4. **Renderizar:** exporte o vídeo ou o still (`remotion-render`).
5. **Consultar:** antes de implementar algo que você não tem certeza, busque a documentação (`remotion-docs`) — não invente props nem APIs.

## Regras

- Preserve as mudanças que o usuário fizer no código fora da conversa: se detectar uma alteração inesperada, não sobrescreva — assuma que foi intencional ou pergunte antes.
- Quando criar ou editar um vídeo, abra o Studio assim que o projeto rodar, para o usuário ver a prévia e orientar.
- Para licenciamento, preços e termos, use a skill `remotion-license` — não invente valores.

## Skills relacionadas

- `video_editor_method` — edição de gravações reais com IA, cortes e revisão visual.
- `comerciais_motion_3d` — comerciais em motion 3D em um único arquivo HTML com three.js.
- `tutorial_ai_foto_para_video` — tutorial em vídeo a partir de fotos do trabalho real.

## Fonte

Coleção de skills de `remotion-dev/skills` — https://github.com/remotion-dev/skills. Esta skill é uma síntese do README do repositório; o texto completo de cada sub-skill está no repositório fonte.

> **Ressalva:** o repositório `remotion-dev/skills` não informa licença no GitHub (sem arquivo LICENSE). O Remotion em si tem licença própria — consulte a skill `remotion-license` e os termos oficiais antes de uso comercial.
