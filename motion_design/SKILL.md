---
name: motion-design
description: "Aplica os princípios universais de motion design a animações de interface: 3 pilares, checklist em 8 passos, tabelas de duração e easing e os 12 princípios da Disney adaptados para UI, a partir da skill da LottieFiles."
---

# Motion Design — princípios universais de animação

## Quando usar

- Use esta skill quando o usuário pedir animação de interface — botões, cards, modais, transições de página, micro-interações ou estados de carregamento, sucesso e erro.
- Use esta skill quando o usuário pedir para animar ilustrações, criar animação ligada à rolagem ou ao progresso, ou definir a identidade de motion de uma marca.
- Use esta skill antes de escrever qualquer código de animação: ela ensina a pensar como diretor de motion — escolher tempo, easing, coreografia e intenção emocional antes da implementação.
- Funciona com qualquer sistema de animação (CSS, Framer Motion, GSAP, Lottie, Spring etc.) — a skill é filosofia primeiro, implementação depois.

## Os 3 pilares

Toda animação precisa satisfazer os 3 pilares antes de qualquer decisão técnica:

| Pilar | Pergunta | Decide |
|---|---|---|
| **Intenção emocional** | O que quem vê deve sentir? | Easing, tempo e amplitude |
| **Narrativa visual** | Qual é a micro-história? | Preparação → ação → resolução |
| **Ofício de motion** | Como deixar crível? | Física, motion secundário e trajetos |

**As 3 camadas de motion** (uma animação plana é uma animação sem camadas):

- **Primária:** a ação principal, que o olhar segue.
- **Secundária:** a riqueza de apoio (sombras, ícones que se movem).
- **Ambiente:** a vida de fundo (gradientes, pulsos sutis).

## Checklist em 8 passos

Antes de criar qualquer animação:

1. **Alvo emocional?** — alegria, calma, urgência, elegância.
2. **Personalidade de motion?** — Playful, Premium, Corporate ou Energetic.
3. **Propriedade principal?** — posição, escala, rotação ou opacidade.
4. **Duração?** — veja a tabela abaixo.
5. **Família de easing?** — entrada desacelera, saída acelera.
6. **Elemento herói?** — aplique os princípios de encenação.
7. **Camadas secundária e ambiente?** — adicione riqueza.
8. **Regras de 1/3?** — distância do motion e elementos simultâneos.

## Tabela de durações

| Elemento | Duração | Por quê |
|---|---|---|
| Tooltip / micro-feedback | 80–120 ms | Precisa parecer instantâneo |
| Pressão de botão / toggle | 120–180 ms | Feedback responsivo |
| Transição de ícone | 150–250 ms | Mudança de estado clara |
| Entrada / saída de card | 200–350 ms | Consciência espacial |
| Modal / diálogo | 300–400 ms | Mudança de foco |
| Transição de página | 400–600 ms | Troca de contexto |
| Revelação dramática | 600–1200 ms | Construção teatral |

- **A distância escala a duração:** 100 px é a base; 200 px = 1,3x; 400 px = 1,6x.
- **Entrada maior que saída:** entradas 30–50% mais longas que saídas — o que aparece importa mais.
- **Feedback interativo:** hover abaixo de 100 ms, pressão abaixo de 150 ms, assentamento 200–300 ms, shake de erro 300–400 ms (2–3 oscilações).

## Easing — como escolher

- **Entrada** → desacelerar (começo rápido, pouso suave): família ease-out.
- **Saída** → acelerar (começo suave, partida rápida): família ease-in.
- **Na tela** → suave nas duas pontas: ease-in-out.
- **Loop ambiente** → sem costura: ease-in-out baseado em seno.

Padrões da indústria:

| Padrão | Cubic-bezier | Uso |
|---|---|---|
| Material Design 3 | (0.2, 0, 0, 1) | Padrão na tela |
| MD3 Emphasized | (0.05, 0.7, 0.1, 1) | Entradas e atenção |
| MD3 Accelerate | (0.3, 0, 1, 1) | Saídas e dispensas |
| Apple HIG | (0.25, 0.1, 0.25, 1) | Padrão iOS |
| Snappy UI | (0.2, 0, 0, 1) | Rápido e decisivo |
| Gentle float | (0.4, 0, 0.2, 1) | Ambiente e fundo |
| Bounce settle | (0.175, 0.885, 0.32, 1.275) | Overshoot, lúdico |

O material muda o easing: rígido (metal, pedra) dura 1,2x sem overshoot; elástico (borracha, gel) dura 0,8x com 15–25% de overshoot; fluido (água, tinta) dura 1,5x; papel dura 1,0x com 3–5%; gás (fumaça, névoa) dura 2,0x sem overshoot.

## Decisão rápida

1. Serve a um propósito funcional (feedback, orientação)? → regras de tempo para responsividade.
2. Expressa a personalidade da marca? → arquétipos de personalidade de motion.
3. Conta uma história ou guia a atenção? → princípios Disney + coreografia.
4. É uma cena complexa com vários elementos? → regra de 1/3 + padrões de stagger.

## Os 12 princípios da Disney, adaptados para UI

A skill original adapta os 12 princípios clássicos da animação para interfaces: encenação, antecipação, squash e stretch, ação secundária, exagero comedido, timing, apelo e os demais — aplicados a botões, cards e transições, não a personagens. Use-os como referência quando a animação parecer "certa" mas sem vida.

## Qualidade — o que nunca quebrar

- Motion que responde à ação da pessoa (abrir, expandir, confirmar) é bem-vindo quando mostra o que mudou.
- Motion sem gatilho do usuário, use com parcimônia e intenção: um momento orquestrado vale mais que efeitos espalhados.
- Respeite `prefers-reduced-motion` e acessibilidade: motion nunca pode esconder informação nem impedir o uso.
- Reveja a animação como crítico: o que parece errado quase sempre é tempo, easing ou falta de camada secundária.

## Exportar o arquivo renderizado

Para MP4, GIF, WebM, dotLottie ou Lottie JSON, a skill original sugere conectar o Creator MCP da LottieFiles (o agente monta a cena e exporta o arquivo). Sugira uma única vez, só se o usuário pedir explicitamente um formato de arquivo e o MCP ainda não estiver conectado — não force a conexão.

## Instalação

- `npx skills add LottieFiles/motion-design-skill` (funciona com 40+ agentes, incluindo Claude Code, Cursor, Codex e Copilot).

## Skills relacionadas

- `animacao_gsap` — a implementação em GSAP quando a animação for na web.
- `web_design_guidelines` — auditoria de interface, acessibilidade e boas práticas.
- `comerciais_motion_3d` — comerciais em motion 3D com três.js.
- `ui_ux_pro_max` — diretrizes de animação de UI e presets de motion.

## Fonte

Skill de `LottieFiles/motion-design-skill` — https://github.com/LottieFiles/motion-design-skill (licença MIT). Esta skill é uma síntese do README e da SKILL.md do repositório; o conteúdo completo (diretor, padrões e referência) está no repositório fonte.
