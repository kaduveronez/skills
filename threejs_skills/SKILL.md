---
name: threejs-skills
description: "Dá ao agente conhecimento atual e verificado de three.js r186 para criar elementos e gráficos 3D dentro do HyperFrames sem cair em API desatualizada: 13 sub-skills de fundamentos a React Three Fiber, com exemplos que rodam e lista de erros comuns, a partir do threejs-skills de CloudAI-X."
---

# Gráficos 3D com Three.js — threejs-skills

## Quando usar

- Use esta skill quando o usuário pedir elementos e gráficos 3D dentro do HyperFrames — ou em qualquer cena three.js — e quiser que o código saia certo na primeira vez.
- Use esta skill quando o usuário pedir cena 3D, luzes e sombras, carregar modelo glTF, escrever shader, pós-processamento, interação ou otimização de performance.
- Use esta skill sempre que o modelo for escrever código three.js: o conhecimento de treino dele mistura várias versões e ele usa APIs removidas.
- Não use esta skill para motion 2D em HTML — para isso use a skill `video_editor_method` ou `comerciais_motion_3d`.

## O alvo: three.js r186

As skills miram o **three.js r186** (`three@0.186`), React Three Fiber 9.8 com drei 10.7 e gltf-transform 4.5. Os exemplos de render usam `WebGLRenderer`, direto ou via React Three Fiber; a seção de WebGPU e TSL de cada skill cobre o `WebGPURenderer`.

O motivo: muita coisa mudou entre a r160 e a r186 — `RGBELoader` virou `HDRLoader`, `Clock` deu lugar a `Timer`, `PostProcessing` virou `RenderPipeline`, o suporte a WebGL 1 acabou, e a documentação oficial hoje orienta usar `WebGPURenderer` com TSL para shaders e materiais personalizados. Estas skills dão ao agente a API atual, exemplos que funcionam e uma lista de erros comuns com os padrões desatualizados que os modelos ainda usam.

## As 13 sub-skills

| Skill | Cobre |
| --- | --- |
| **threejs-fundamentals** | Cena, câmeras, setup do renderer, loop de animação, hierarquia de objetos e transforms |
| **threejs-geometry** | Formas prontas, BufferGeometry, merge, instancing, BatchedMesh, pontos e linhas |
| **threejs-materials** | Tipos de material, PBR, blending, stencil, recompilações e node materials |
| **threejs-lighting** | Tipos de luz e unidades físicas, sombras, ambientes HDR e light probes |
| **threejs-textures** | Carregamento, espaços de cor, canais UV, tipos de textura, render targets e memória |
| **threejs-animation** | Keyframes, animation mixer, animação esquelética e morph, blending |
| **threejs-loaders** | glTF com Draco, meshopt e KTX2, outros formatos, HDR, progresso e disposal |
| **threejs-shaders** | ShaderMaterial e RawShaderMaterial, chunks de shader, TSL e node materials |
| **threejs-postprocessing** | EffectComposer, efeitos prontos do renderer e o RenderPipeline do WebGPU |
| **threejs-interaction** | Raycasting, controles de câmera, gizmos de transform, seleção por arraste e caixa |
| **threejs-performance** | Medir custo por frame, draw calls, memória de GPU, fill rate e travamentos de compilação |
| **threejs-react-three-fiber** | React Three Fiber 9 e um conjunto verificado de helpers drei, em WebGL ou WebGPU |
| **threejs-asset-pipeline** | gltf-transform: Draco, meshopt, KTX2, WebP e o setup de loader correspondente |

## Como o agente usa

O agente carrega a skill quando o pedido bate com a descrição dela:

- Criar uma cena 3D → `threejs-fundamentals`.
- Luzes e sombras → `threejs-lighting`.
- Carregar um modelo glTF → `threejs-loaders`.
- Shader personalizado ou efeito de tela → `threejs-shaders` e `threejs-postprocessing`.
- Deixar uma cena lenta mais rápida → `threejs-performance`.
- Montar a cena com React → `threejs-react-three-fiber`.
- Encolher um glTF antes de entregar → `threejs-asset-pipeline`.

Cada skill segue o mesmo formato: início rápido com um exemplo completo e executável, as seções do tópico com a API e exemplos, a seção de WebGPU e TSL, a lista de erros comuns (código desatualizado ou errado → a correção na r186, com o motivo) e as skills relacionadas.

## Verificação

As skills foram conferidas contra o pacote publicado `three@0.186.1` e o Migration Guide oficial, e contra `@react-three/fiber@9.8.2`, `@react-three/drei@10.7.9`, `@gltf-transform/cli@4.5.1` e `gltfjsx@6.5.3` onde se aplica: todos os caminhos de import, todas as classes `THREE.*` dos exemplos, todos os blocos JavaScript (que passam como ES modules), os nomes de chunks de shader e os comandos do gltf-transform existem nas versões citadas — nenhuma API removida ou renomeada aparece nos exemplos.

## Instalação

- Com o CLI de skills: `npx skills add cloudai-x/threejs-skills`.
- Ou manual: clone o repositório e copie `skills/*` para `~/.claude/skills/` (todos os projetos) ou `.claude/skills/` (um projeto).

## Fonte

threejs-skills, de CloudAI-X — https://github.com/CloudAI-X/threejs-skills (licença MIT). Citada no vídeo "Aprenda a Editar Vídeos com IA do Zero (Antigravity + HyperFrames)", de Guilherme Lazarotto — https://www.youtube.com/watch?v=TcDEQkFp3zY.
