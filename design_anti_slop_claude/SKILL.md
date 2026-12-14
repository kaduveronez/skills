---
name: design-anti-slop-claude
description: "Monta o setup anti-cara-de-IA do Claude Code para desenhar sites profissionais: escolhe um ponto de partida entre Hallmark, Taste, Impeccable e Astryx, instala na ordem certa, usa sites de referência como direção de arte e fecha o loop com Figma MCP e Playwright tirando print do próprio resultado. Use ao começar um site ou landing com o Claude, ao montar o ambiente de design do agente ou quando a página sai com cara de IA apesar das ferramentas instaladas."
---

# Setup Anti-Slop para o Claude — sites sem cara de IA

> Síntese original a partir de dois itens salvos: os 5 plugins grátis de @aalisonaraujo e o setup em 3 passos de @viniciusguimaraes.ia. Licenças e comandos de instalação conferidos nos repositórios e na documentação oficial de cada ferramenta em 2026-12-14. O catálogo detalhado das 5 ferramentas (Astryx, Hallmark, 21st Dev MCP, Hairline, Unslop) já vive em `landing_premium_sem_sinais_ia/references/ferramentas-claude.md` — esta skill não repete o catálogo; ela cuida do **setup e do workflow**: o que instalar, em que ordem, o que NÃO instalar junto, e como fechar o loop de verificação visual.

## Quando usar

- Use ao montar o ambiente do Claude Code para desenhar sites: quais skills de design instalar e como combiná-las sem conflito.
- Use ao começar uma landing ou site novo com o Claude e querer direção de arte de verdade, não o padrão genérico do modelo.
- Use quando a página já saiu com cara de IA mesmo com ferramentas instaladas — quase sempre o problema é setup (duas direções brigando, nenhuma referência, nenhum loop visual), não falta de plugin.
- Não use para auditar/corrigir uma página pronta isoladamente: isso é `landing_premium_sem_sinais_ia` (auditoria dos sinais + Unslop). Esta skill é o ambiente que evita o problema desde o início.

## O princípio: um diretor de arte por vez

Hallmark, Taste, Impeccable e Astryx disputam o mesmo papel — decidir tipografia, paleta, layout e o que é "slop". Instalar os quatro e deixar todos ativos no mesmo projeto faz o agente receber ordens contraditórias (um manda tema fechado, outro manda direção livre a partir de referência, outro impõe o design system). O resultado é média morna: exatamente a cara de IA que você queria evitar.

A regra do setup: **escolha UM ponto de partida por projeto** e trate os outros como ferramentas de papel complementar (revisão, motion, componentes, correção), nunca como segunda direção de arte.

### Qual ponto de partida escolher

| Situação | Ponto de partida | Por quê |
|---|---|---|
| Landing/página nova, sem design system, quer identidade própria rápido | **Hallmark** | Constrói do zero em um dos ~50 temas fechados (tipografia, paleta e textura coerentes) e confere o resultado no navegador contra sinais de página feita por máquina. |
| Página nova e você tem referências visuais fortes (sites que admira) | **Taste** (`design-taste-frontend`) | A direção de arte vem das suas imagens/sites de referência, não de tema pronto; já nasce com checagem no navegador. |
| Interface que já existe (app, dashboard, site no ar) e vai iterar muito | **Impeccable** | É o mais forte em cima do que existe: vocabulário de comandos (`critique`, `audit`, `polish`, `bolder`, `quieter`...), detector de slop com regras determinísticas e hook que revisa cada arquivo de UI editado. |
| App com muitas telas, React 19+, precisa de consistência de produto | **Astryx** | Design system da Meta: componentes e templates prontos em vez de desenho livre. Comece de template, nunca do zero. |

Trocar de ponto de partida no meio do projeto é recomeçar a direção de arte: só faça se a primeira escolha se mostrar errada, e registre a troca no `CLAUDE.md` do projeto para o agente não misturar as duas.

### Papéis complementares (estes combinam com qualquer escolha)

- **Emil Kowalski (`emilkowalski/skills`)** — motion e acabamento de interface: curvas, durações, o que animar e o que não animar. Não decide identidade visual, então não briga com o diretor de arte. É o complemento padrão do setup.
- **21st Dev MCP** — catálogo de componentes React/Tailwind: quando falta um componente específico, busca-se um pronto antes de pedir para o Claude inventar. Componente buscado entra adaptado aos tokens do projeto, nunca com a cara original do catálogo.
- **Hairline** — o momento memorável: uma figura de linhas que reage ao cursor, uma por página, no herói ou numa seção de destaque. Enfeite espalhado vira slop.
- **Unslop** — correção de página pronta que já parece feita por IA (auditoria + refação em 9 passadas). Ferramenta de resgate, não de construção.
- **Figma MCP** — quando o design nasce (ou já existe) no Figma: o agente lê estrutura, variáveis e screenshot do frame em vez de adivinhar pelo print.
- **Playwright MCP** — os olhos do agente: abre a página construída, tira screenshot, compara com a referência e corrige. É a peça que transforma "acho que ficou bom" em verificação.

## Instalação, na ordem certa

Instale nesta ordem: primeiro o diretor de arte escolhido, depois o complemento de motion, por último os MCPs. Reinicie a sessão (ou rode `/reload-plugins`) depois de instalar skills/plugins, senão o Claude não enxerga o que acabou de entrar.

### 1. O diretor de arte (escolha um)

Hallmark (MIT):

```bash
npx skills add nutlope/hallmark -g
```

Taste (MIT):

```bash
npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"
```

Impeccable (Apache-2.0) — o instalador detecta suas ferramentas e oferece o hook de design; aceite o hook, é ele que pega o slop na hora da edição:

```bash
npx impeccable install
```

Depois, uma vez por projeto, `/impeccable init` (escreve o `PRODUCT.md` com público, objetivo e restrições) e `/impeccable document` se já existe sistema visual para capturar em `DESIGN.md`.

Astryx (MIT, React 19+) — plugin, pacotes ou só a documentação via MCP; detalhes e comandos completos no catálogo da skill `landing_premium_sem_sinais_ia`:

```bash
claude plugin marketplace add meta/astryx
claude plugin install astryx@astryx
```

### 2. Motion e acabamento: Emil Kowalski (MIT)

```bash
npx skills@latest add emilkowalski/skills
```

Ou como plugin do Claude Code: `/plugin marketplace add emilkowalski/skills` e depois `/plugin install emil@emilkowalski` (as skills ficam com namespace, ex.: `/emil:animate`).

### 3. Os olhos: Playwright MCP (Apache-2.0)

```bash
claude mcp add playwright npx @playwright/mcp@latest
```

### 4. Se o design vive no Figma: Figma MCP

Plugin oficial (recomendado pela Figma, já traz as skills dela junto):

```bash
claude plugin install figma@claude-plugins-official
```

Ou o servidor remoto manual:

```bash
claude mcp add --scope user --transport http figma https://mcp.figma.com/mcp
```

Na primeira sessão, rode `/mcp`, selecione **figma**, autentique no navegador. Atenção ao limite de chamadas do seu plano Figma: assentos de visualização têm cota mensal baixa; gaste as chamadas em frames que importam, não em exploração.

### 5. Opcionais, sob demanda

Não instale por padrão; instale quando o papel aparecer:

- Componente faltando: 21st Dev MCP — `npx @21st-dev/cli@latest init --client claude` (chave gratuita em 21st.dev/mcp; parte da recuperação de código e a geração por IA são pagas — confira antes de prometer).
- Momento memorável: Hairline — `npm i @lucasmarkes/hairline` e as skills com `npx skills add lucasmarkes/hairline`.
- Página pronta com cara de IA: Unslop — `claude plugin install unslop --marketplace heydamir/unslop`.

## O workflow

### Passo 0 — Referência antes de prompt

"Taste" não é adjetivo, é material: junte 2–4 sites ou prints que representam o nível e a direção que você quer (e, se ajudar, 1 exemplo do que você NÃO quer). Entregue as referências ao agente junto com o brief — com a Taste skill elas viram a direção de arte; com Hallmark, servem para escolher/validar o tema; com Impeccable, alimentam o `PRODUCT.md`/`DESIGN.md`. Sem referência, o modelo volta para a média estatística dele: gradiente roxo, Inter em tudo, card dentro de card.

Brief mínimo que acompanha as referências: para quem é, o que o visitante veio fazer, o que a página precisa provar, restrições (marca, stack, prazo). Direção de arte sem objetivo vira enfeite.

### Passo 1 — Contexto gravado no projeto

Deixe a direção registrada onde o agente relê toda sessão: `PRODUCT.md`/`DESIGN.md` (Impeccable), o tema escolhido (Hallmark), as referências salvas no repo (Taste) ou o template base (Astryx), mais uma linha no `CLAUDE.md` dizendo qual é o diretor de arte do projeto e que os outros não devem ser invocados para direção. Isso evita a deriva entre sessões.

### Passo 2 — Construir em fatias verificáveis

Peça uma seção por vez (herói, prova social, preço...), não a página inteira num prompt só. Fatia pequena = screenshot comparável, correção barata, e o agente não "resolve" o resto com preenchimento genérico enquanto você revisa o topo.

### Passo 3 — O loop visual (a parte que quase ninguém faz)

Depois de cada fatia, feche o loop com o Playwright MCP, sem exceção:

1. Suba o dev server e peça ao agente para abrir a página no Playwright, em desktop e mobile.
2. Screenshot da fatia pronta.
3. Comparação explícita contra a referência e contra o brief: hierarquia, espaçamento, tipografia, contraste, o que está genérico.
4. Correção pontual do que a comparação apontou — e novo screenshot para confirmar, não para torcer.

Prompt pronto para colar:

```text
Abre http://localhost:3000 no Playwright, tira screenshot desktop (1440px) e mobile (390px) da seção que você acabou de construir. Compara com as referências que te passei e lista, em ordem de impacto, o que está genérico ou fora da direção (hierarquia, espaçamento, tipografia, cor, movimento). Corrige os 3 primeiros itens e tira screenshot de novo para confirmar. Não declare pronto sem mostrar o antes e o depois.
```

Se o design veio do Figma, o loop compara contra o frame: passe o link do frame (Copy link to selection) e peça para o agente ler o contexto pelo Figma MCP, construir, e conferir o screenshot do Playwright contra o screenshot do frame.

### Passo 4 — Revisão com vocabulário, não com adjetivo

"Deixa mais bonito" devolve média. Use os comandos de revisão da ferramenta escolhida apontados para um alvo estreito: `/impeccable critique os cards de preço`, `/impeccable audit a landing`, `/hallmark audit <caminho>`. Alvo estreito revisado de perto vale mais que página inteira olhada de longe. Motion entra aqui também: peça a revisão de animações do Emil antes de considerar a página pronta — animação errada (curva, duração, excesso) é um dos sinais mais fortes de página feita por máquina.

### Passo 5 — Portão final anti-slop

Antes de entregar, passe o portão da skill `landing_premium_sem_sinais_ia`: auditoria dos sinais de design de IA e, se sobrar cara de máquina, Unslop como resgate. Confira também o básico que nenhum diretor de arte salva sozinho: contraste, foco visível, movimento reduzido, layout no celular, nenhum dado inventado (depoimento, número, logo de cliente que não existe).

## Erros comuns

- **Instalar tudo e ativar tudo.** Quatro diretores de arte = nenhuma direção. Um por projeto; o resto é papel complementar.
- **Pular a referência.** Sem material de taste, qualquer skill devolve o gosto médio do modelo com acabamento melhor.
- **Construir sem olhar.** Agente que não tira screenshot do próprio resultado está desenhando de olhos fechados; o loop visual é o setup, não um extra.
- **Componente de catálogo com a cara do catálogo.** 21st e afins entram adaptados aos tokens e à tipografia do projeto, senão a página vira colcha de retalhos reconhecível.
- **Trocar de tema/direção a cada sessão.** Direção gravada no projeto (Passo 1) e mudança só com motivo registrado.
- **Acreditar no "grátis" sem conferir.** Astryx é beta e exige React 19+; 21st tem partes pagas; Figma MCP tem cota por plano. Confira o limite antes de desenhar o workflow em cima dele.

## Licenças e ressalvas

Conferidas nos repositórios em 2026-12-14:

| Ferramenta | Fonte | Licença |
|---|---|---|
| Astryx | github.com/meta/astryx | MIT (beta; React 19+) |
| Hallmark | github.com/Nutlope/hallmark | MIT |
| 21st Dev MCP | github.com/21st-dev/magic-mcp | ISC (serviço com partes pagas) |
| Hairline | github.com/lucasmarkes/hairline | MIT |
| Unslop | github.com/heydamir/unslop | CC BY 4.0 |
| Emil Kowalski skills | github.com/emilkowalski/skills | MIT |
| Impeccable | github.com/pbakaus/impeccable | Apache-2.0 |
| Taste | github.com/Leonxlnx/taste-skill | MIT |
| Playwright MCP | github.com/microsoft/playwright-mcp | Apache-2.0 |
| Figma MCP | developers.figma.com | Serviço oficial da Figma; cota conforme o plano |

Números de temas, regras e componentes citados pelos projetos (ex.: ~50 temas do Hallmark, detector do Impeccable) são alegações das fontes e mudam com as versões; confira no repo antes de repetir como fato. Esta skill é síntese original em português; nenhum texto dos guias ou repositórios foi copiado.

## Skills relacionadas

- `landing_premium_sem_sinais_ia` — o catálogo detalhado das 5 ferramentas e a auditoria final dos sinais de IA; use junto com esta.
- `ui_ux_pro_max` — estilos, paletas, pares de fontes e diretrizes quando a direção precisa de repertório.
- `web_design_guidelines` — auditoria de interface contra as Web Interface Guidelines (acessibilidade e boas práticas).
- `principios_ux_animacao` — os 58 princípios de UX e animação com números, para julgar o que o setup produziu.
