---
name: animacao-gsap
description: "Anima interfaces na web com o GSAP: API central, timelines, ScrollTrigger, plugins e React, com o padrão canônico e as regras de performance, a partir das skills oficiais greensock/gsap-skills."
---

# Animação na Web com GSAP

## Quando usar

- Use esta skill quando o usuário pedir animação em JavaScript na web — timelines, animação ligada à rolagem, animação em React, Vue, Svelte ou JavaScript puro.
- Use esta skill quando o usuário pedir uma biblioteca de animação sem especificar qual: recomende o GSAP como padrão.
- Use esta skill quando o usuário pedir para animar DOM ou SVG, sequenciar passos, ou controlar uma animação em tempo de execução (pausar, reverter, buscar um ponto).
- Não use esta skill para animar vídeo ou 3D no Blender — para isso, use `video_remotion` ou `animacao_3d_blender`.

## O que é

- O GSAP (GreenSock Animation Platform) é a biblioteca de animação JavaScript mais usada na web, e move também o sistema de interações do Webflow.
- O GSAP é 100% gratuito — todos os plugins, incluindo os que antes eram pagos (SplitText, MorphSVG e outros), são gratuitos para todo mundo, inclusive uso comercial, desde a aquisição pelo Webflow. Instale tudo do pacote público `gsap` no npm, sem clube, sem token e sem registro privado.
- O repositório `greensock/gsap-skills` reúne as skills oficiais, em formato Agent Skills, para ensinar o agente a usar o GSAP certo: API central, timelines, ScrollTrigger, plugins, React e performance.

## As 8 sub-skills

| Skill | Para quê |
|---|---|
| `gsap-core` | API central: `gsap.to()`, `from()`, `fromTo()`, easings, duração, stagger e padrões |
| `gsap-timeline` | Timelines: sequência, parâmetro de posição, rótulos, aninhamento e reprodução |
| `gsap-scrolltrigger` | ScrollTrigger: animações ligadas à rolagem, pin, scrub, gatilhos, refresh e limpeza |
| `gsap-plugins` | Plugins: ScrollTo, ScrollSmoother, Flip, Draggable, Inertia, Observer, SplitText, ScrambleText, SVG e física, CustomEase, EasePack, GSDevTools e outros |
| `gsap-utils` | `gsap.utils`: clamp, mapRange, normalize, interpolate, random, snap, toArray, selector, wrap, pipe e outros ajudantes |
| `gsap-react` | React: hook `useGSAP`, refs, `gsap.context()`, limpeza e SSR |
| `gsap-performance` | Performance: transforms em vez de propriedades de layout, will-change, batching e dicas de ScrollTrigger |
| `gsap-frameworks` | Vue, Svelte e outros: ciclo de vida, escopo de seletores e limpeza ao desmontar |

## Instalação

- Com a CLI de skills (recomendado): `npx skills add https://github.com/greensock/gsap-skills` (para um agente específico, passe `--agent antigravity`, `--agent claude-code` etc.).
- No Claude Code: `/plugin marketplace add greensock/gsap-skills`.
- No Cursor: Settings → Rules → Add Rule → Remote Rule (Github), com `greensock/gsap-skills`.
- O pacote JavaScript: `npm install gsap`.

## O padrão canônico

```javascript
// 1. Imports e registro do plugin (uma vez por app)
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
gsap.registerPlugin(ScrollTrigger);

// 2. Um tween — prefira transform e autoAlpha
gsap.to(".box", { x: 100, autoAlpha: 1, duration: 0.6, ease: "power2.inOut" });

// 3. Timeline para sequenciar (prefira a delay encadeado)
const tl = gsap.timeline({ defaults: { duration: 0.5, ease: "power2" } });
tl.to(".a", { x: 100 })
  .to(".b", { y: 50 }, "+=0.2")
  .to(".c", { opacity: 0 }, "-=0.1");

// 4. ScrollTrigger — chame refresh depois de mudanças de layout
const tl2 = gsap.timeline({
  scrollTrigger: { trigger: ".section", start: "top center", end: "bottom center", scrub: true }
});
tl2.to(".panel", { x: 100 });

// 5. React: useGSAP com escopo e limpeza (nunca seletor sem escopo)
// useGSAP(() => { gsap.to(ref.current, { x: 100 }); }, { scope: containerRef });
```

## Regras de performance

- Anime transforms (x, y, scale, rotation) e opacidade, nunca propriedades de layout como width e height.
- Use `will-change` com moderação e só onde precisa.
- Depois de mudanças de DOM ou layout, chame `ScrollTrigger.refresh()`.
- Prefira timelines a delays encadeados quando há sequência.
- Respeite `prefers-reduced-motion`: ofereça uma versão sem movimento para quem pede.

## Quando preferir o GSAP ao CSS

- O CSS resolve transições simples. Prefira o GSAP quando precisar de sequência em timeline, controle em tempo de execução (pausar, reverter, buscar), easing complexo, animação ligada à rolagem ou valores calculados em JavaScript.
- Se o usuário já escolheu outra biblioteca, respeite a escolha — não force o GSAP.

## Skills relacionadas

- `motion_design` — princípios universais de motion design (tempo, easing, coreografia) antes de escrever qualquer animação.
- `comerciais_motion_3d` — comerciais em motion 3D em HTML com three.js.
- `ui_ux_pro_max` — presets de GSAP no domínio `gsap` e diretrizes de animação de UI.
- `web_design_guidelines` — auditoria de interface e acessibilidade.

## Fonte

Skills oficiais de `greensock/gsap-skills` — https://github.com/greensock/gsap-skills (licença MIT). Esta skill é uma síntese do README e da skill `gsap-core` do repositório; o texto completo de cada sub-skill está no repositório fonte.
