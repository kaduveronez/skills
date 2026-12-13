---
name: animacao-3d-blender
description: "Cria o pipeline 3D completo no Blender 5.2+: modelagem, UV, PBR, rigging, animação, render e exportação para jogos e web, com as regras da API 5.x, a partir da coleção EL4CTEO/blender-skills."
---

# Animação 3D no Blender

## Quando usar

- Use esta skill quando o usuário pedir para criar ou trabalhar com 3D no Blender — modelagem, UV, texturas, rigging, animação, render ou exportação.
- Use esta skill quando o usuário pedir um asset pronto para jogo (Unity, Unreal, Godot, Roblox), para web (USD) ou um vídeo editado no Blender.
- Comece sempre por `blender-core`: ela roteia a tarefa para a sub-skill certa e traz as regras da API do Blender 5.x.
- Não use esta skill para comerciais em motion 3D por código sem Blender — para isso, use `comerciais_motion_3d`.

## Requisitos

- **Blender 5.2 LTS ou mais novo** (verificado na 5.3). Tutoriais e memória de modelo do Blender 4.x podem estar desatualizados — consulte a tabela de migração 4.x → 5.3 quando o código falhar.
- Um servidor MCP de Blender é opcional: com ele, o agente trabalha no Blender aberto do usuário; sem ele, roda o Blender em segundo plano.
- Todos os scripts da coleção foram testados num Blender de verdade.

## As 28 sub-skills

| Skill | Para quê |
|---|---|
| `blender-core` | Comece aqui: executa o código, roteia as tarefas e traz as regras da API 5.x |
| `blender-scene-setup` | Unidades, nomes, coleções e bibliotecas de assets |
| `blender-hardsurface-modeling` | Bevels, booleanas e normais ponderadas |
| `blender-sculpting` | Escultura orgânica |
| `blender-retopology-uv` | Retopologia, UVs e densidade de texel |
| `blender-pbr-materials` | Materiais PBR corretos a partir de texturas |
| `blender-texturing` | Desgaste de borda, sujeira, decals e trim sheets |
| `blender-texture-baking` | Normal, AO, curvatura e ORM |
| `blender-geometry-nodes` | Modelagem procedural a partir de JSON |
| `blender-character-rigging` | Rigify, skinning e esqueletos de jogo |
| `blender-facial-shapekeys` | 52 blendshapes ARKit e visemas |
| `blender-animation` | Actions, retarget de mocap, checagem de loop e root motion |
| `blender-clothing` | Roupas que seguem o corpo sem atravessar |
| `blender-hair-grooming` | Cabelo, pelo e hair cards de jogo |
| `blender-game-optimization` | Orçamentos, LODs e draw calls |
| `blender-export-pipelines` | Roblox, Unity, Unreal, Godot, web e USD |
| `blender-rendering` | Cycles, EEVEE e render em lote |
| `blender-lighting-lookdev` | Iluminação de estúdio, HDRI e turntables |
| `blender-stylized-npr` | Toon/anime, sombreamento estilizado e contornos |
| `blender-environment-kits` | Terreno, florestas e kits modulares |
| `blender-video-editing` | Edição de vídeo e tracking de câmera |
| `blender-simulation` | Corpos rígidos, pano e fluidos |
| `blender-time-of-day` | Golden hour, noite, névoa e clima de luz |
| `blender-weather-fx` | Chuva, neve, ruas molhadas, poças e raios |
| `blender-addon-development` | Extensões do Blender |
| `blender-pipeline-automation` | Trabalhos em lote e conversão de arquivos |
| `blender-asset-qa` | Z-fighting, partes flutuando, normais, pesos e texturas |
| `blender-workflow-recipes` | Playbooks completos de assets |

## Regras do blender-core

- **API de dados, não operadores:** use `bpy.data`, `bmesh`, `mesh.attributes` e `foreach_get/set` com numpy. Operadores dependem de contexto e seleção, e muitos precisam de uma 3D View, que o modo em segundo plano não tem.
- Se um operador for inevitável, use `temp_override` com objeto ativo e selecionados, e confira se o resultado é `{'FINISHED'}`.
- **Nunca confie em nomes padrão** ("Cube.001"): guarde as referências dos objetos, renomeie explicitamente e busque por `bpy.data.objects[nome]`.
- **Nós por tipo, nunca por nome:** os nomes são localizados — busque por `n.type == "BSDF_PRINCIPLED"`.
- **Escala:** 1 unidade = 1 metro. Aplique rotação e escala antes de bevels, modificadores com distância, rigging, física, baking e exportação.
- **Dados avaliados:** use `evaluated_get(depsgraph)` e depois `.to_mesh()` — e sempre `.to_mesh_clear()` depois.
- **Sessões ao vivo são o trabalho do usuário:** nunca restaure as configurações de fábrica, nunca apague dados que você não criou e faça backup antes de edições destrutivas em lote.
- **Verificação obrigatória antes de dizer "pronto":** olhe o resultado — no MCP com `look`, sem ele renderizando contact sheets de revisão.

## Instalação

- No Claude Code: `/plugin marketplace add EL4CTEO/blender-skills` e `/plugin install blender-agent-skills@blender-agent-skills`.
- Com npm (qualquer agente): `npx @el4cteo/blender-skills` (para todos os agentes, `--agent all`; para skills específicas, `--skills blender-core,blender-asset-qa`).
- Clonando: `git clone https://github.com/EL4CTEO/blender-skills` e `./blender-skills/install/install.sh` (macOS/Linux) ou `.\blender-skills\install\install.ps1` (Windows).

## Exemplos do que pedir

- "Faça uma caixa pronta para jogo para Unreal, com normals assadas e LODs."
- "Faça o rig desse personagem com Rigify e exporte para Unity com um ciclo de caminhada."
- "Transforme essa rua numa noite chuvosa, com poças e raios."

## Skills relacionadas

- `comerciais_motion_3d` — comerciais em motion 3D por código, sem Blender.
- `threejs_skills` — elementos e gráficos 3D com three.js dentro do HyperFrames (em staging, do vídeo do Lazarotto).
- `imagem_para_vetor` — imagem vira vetor editável (SVG).

## Fonte

Coleção de `EL4CTEO/blender-skills` — https://github.com/EL4CTEO/blender-skills (licença MIT). Esta skill é uma síntese do README e da skill `blender-core` do repositório; o texto completo de cada sub-skill está no repositório fonte.
