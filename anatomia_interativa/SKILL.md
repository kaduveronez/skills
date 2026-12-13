---
name: anatomia-interativa
description: "Explica como algo funciona com uma máquina isométrica viva e interativa: o objeto é a explicação, com peças, números verdadeiros e leitura ao vivo, a partir da skill Anatomy de Ryan."
---

# Figuras Interativas — Anatomy

## Quando usar

- Use esta skill quando o usuário pedir para explicar como algo funciona com um desenho que se mexe — uma máquina isométrica viva que o leitor pode girar, apertar e ler.
- Use esta skill quando o usuário pedir um diagrama explicativo, uma ilustração técnica ou um explainer interativo — mesmo sem dizer "isométrico".
- Use esta skill quando o usuário pedir para transformar uma ideia (cache, hash map, motor, relógio) num objeto que funciona de verdade na tela.
- Não use esta skill para um diagrama de caixas e setas — a regra central proíbe: o objeto é a explicação.

## A regra central

> **O objeto é a explicação.**

Sem caixas, sem setas, sem rótulos flutuando no espaço. O agente precisa inventar uma coisa real e bem-feita cujo funcionamento *é* o conceito, e dizer numa frase o que se move e o que esse movimento significa.

Uma figura falha de dois jeitos: **abstrata demais** (placas empilhadas e caixas rotuladas que não lembram nada) ou **plana demais** (uma placa só com linhas, sem volume nem partes para descobrir). A cura é a mesma: uma máquina reconhecível, feita de muitas peças pequenas, cada uma fazendo alguma coisa. A máquina nunca é copiada de uma foto de referência — a referência dá o acabamento, os materiais e o clima; o objeto é inventado.

## Como pedir

O prompt é *a ideia*, não o desenho. Quase nunca diga o que desenhar — "explique como um cache LRU descarta entradas" basta, e decidir que deve ser uma estante é o trabalho do agente.

Três palavras mudam o resultado — escreva-as na linha quando quiser:

| Palavra | O que muda |
|---|---|
| `interactive` | A figura responde ao ponteiro e ao teclado: arrastar, apertar, segurar uma tecla. Sem ela, sai um desenho parado. |
| `WebGL` | Shaders de fogo, água, plasma, ar em movimento e luz, desenhados na mesma câmera isométrica das peças. |
| `3D` | Peças que giram de verdade em profundidade, reprojetadas a cada quadro. Lento: horas para construir, não minutos. |

Se já souber qual é o objeto, nomeie-o, com os números verdadeiros que importam. E se a figura vai para algum lugar específico, diga onde.

## Exemplos de ideia → objeto

- Uma fila é uma pista de bolinhas: dois funis alimentam uma rampa inclinada e as bolinhas esperam em ordem atrás de um escapamento até um tambor com temporizador pegá-las.
- Um cache que esquece a entrada mais antiga é uma estante com quatro lugares no topo, a mais usada recentemente à esquerda.
- Um bloom filter é uma máquina de frutas: os três rolos são as três funções de hash, e só paga quando as três bandeiras de uma palavra já estão levantadas.
- Um relógio mecânico: gire a coroa para dar corda, aperte `S` para ver o tempo em câmera lenta e `E` para levantar as pontes e ver o trem de engrenagens.
- Temperatura de amostragem é uma roleta: as dezesseis casas são os próximos tokens mais prováveis, cada uma larga conforme a probabilidade.

## O processo em 10 passos

1. **Dimensione:** diga de cara se é Figure, Hero ou Epic, e quanto tempo leva.
2. **Verdade primeiro:** junte os números e o comportamento reais e escreva um modelinho que o movimento e a leitura leem.
3. **Invente o objeto:** uma máquina cujo mecanismo mapeia um para um a ideia.
4. **Liste as peças:** pelo menos quarenta, em base, estrutura, mecanismo, controles e o sujeito iluminado. Cada uma apoiada em outra.
5. **Planeje o mundo:** unidades, planos, câmera e o ajuste ao cartão.
6. **Construa a geometria uma vez:** todo caminho estático pré-computado; as peças móveis são construídas paradas e depois movidas.
7. **Pinte de trás para frente:** ordenado por profundidade, peças que envolvem divididas em duas, com auditoria quando ficar denso.
8. **Enquadre:** um cartão com título, dica de interação e leitura ao vivo. Palavras fora do desenho.
9. **Dê vida:** movimento calmo baseado em tempo, tour parado, ponteiro e teclado, e quietude com `prefers-reduced-motion`.
10. **Verifique como crítico:** screenshots, pranchas de contato, recortes em 4x e duas checagens automáticas, até não sobrar nada para corrigir.

## Tamanhos e tempos

| Tamanho | O que cabe | Tempo |
|---|---|---|
| Figure | 40–80 peças, SVG com no máximo um shader | 30–90 min |
| Hero | 80–150 peças, vários shaders ou uma peça girando | 2–4 h |
| Epic | Um veículo, prédio ou planta inteira | 6 h ou mais |

Uma Figure é construída sem perguntar. Uma Hero é anunciada antes e depois construída. Uma Epic **nunca começa sem o usuário**: o agente dá a estimativa, propõe uma Hero que guarda o essencial e lista o que a versão completa acrescentaria. Em qualquer tamanho, há uma página funcionando no navegador dentro da primeira hora.

## Regras de desenho

- **Uma câmera:** isométrica, olhando de cima a 30° de um canto. Nada em perspectiva — arestas paralelas ficam paralelas.
- **Sólidos:** cada parte é preenchida e pintada em ordem, para o que está na frente esconder o que está atrás. Sem arestas transparentes.
- **Quatro tons:** cada lado é sombreado conforme encara a luz, com o topo mais claro.
- **Um acento:** exatamente uma parte acesa — a que o leitor deve observar.
- **Linhas resolvem:** toda linha termina numa face, noutra linha ou num ponto. Sem linhas-guia, balões ou setas.
- **Detalhe em 4x:** no tamanho normal, lê-se como uma máquina só; com zoom, cada região ainda tem algo verdadeiro para achar.
- **Sem palavras dentro:** o texto vive ao redor do desenho, nunca nele — no máximo um rótulo gravado minúsculo.
- **Números verdadeiros:** toda leitura vem do modelo que move as peças.

## Saídas

- **Na web:** TypeScript sem framework, gerando SVG e HTML, ou componentes React para Next.js, em tema claro ou escuro.
- **No código:** as figuras da coleção também são componentes React — `npm install anatomy-figures` — com cinco temas (dark, light, paper, blueprint e sepia) ou tokens próprios. Sem React, cada figura é também um custom element para HTML puro.
- **No papel:** peça a versão imprimível e o agente imprime da mesma página e do mesmo modelo — pôster de 1 página, desenho técnico de 1 página ou handout de 2–4 páginas, em A4 ou carta, limpo em preto e branco.

## Limites

- O agente é muito bom em construir as figuras e nem sempre bom em *vê-las*: uma peça pode estar certa em todos os números e ainda parecer errada. Os consertos que mais importaram vieram de assistir a figura e descrever o que parecia estranho.
- É lento quando é bom: a skill pede pelo menos quarenta peças em cada figura e não troca detalhe por velocidade sozinha. Se precisar de algo rápido, diga — e espere uma Figure, não uma Hero.
- 3D ainda é beta: gira um assunto por vez, e a auditoria completa de uma figura girando leva 15–20 minutos — só vale quando uma peça precisa mesmo se mover em profundidade.
- Referências são para o clima: dê uma foto e o agente pega o acabamento, não o objeto. Copiar o desenho de outra pessoa não é o propósito.
- Trate a primeira figura como rascunho: brinque com ela, note o que está errado, diga e peça de novo. A maior parte da qualidade vem do segundo olhar.

## Instalação

- `npx skills add wheresryan22/anatomy` — ou baixe o zip da skill e descompacte na pasta de skills (`~/.claude/skills`).

## Skills relacionadas

- `arte_algoritmica` — arte generativa com código (p5.js) a partir de uma filosofia algorítmica.
- `design_canvas` — arte visual estática em PNG e PDF a partir de uma filosofia de design.

## Fonte

Skill Anatomy, de Ryan — https://skills.wheresryan.sh/anatomy (licença MIT, para a skill e para as figuras). Instalação: `npx skills add wheresryan22/anatomy`. Esta skill é uma síntese da página do autor; a coleção tem 33 figuras publicadas e 6 exemplos completos acompanham a skill original.
