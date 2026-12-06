# As 5 ferramentas do Claude para sites profissionais

Fonte: guia "5 plugins grátis pro Claude criar sites como profissional", de Igor Henrique (@igao.ia). Os comandos, links e limites abaixo foram conferidos na documentação oficial de cada projeto em 2026-12-05. O texto do guia não foi copiado; o que está aqui é uma síntese.

## A ordem de uso

1. A página já existe e parece feita por IA: comece pelo **Unslop** (auditoria + correção em 9 passadas).
2. A página ainda não existe: comece pelo **Hallmark** (constrói do zero em um dos 50 temas) ou pelo **Astryx** (monta a partir de templates e componentes prontos).
3. Precisa de um componente específico que não existe no projeto: busque no **21st Dev MCP** antes de pedir para o Claude inventar um.
4. Falta o momento memorável da página: use o **Hairline** para uma figura de linhas que reage ao cursor.
5. Feche com a auditoria dos 20 sinais desta skill e com a checagem do Hallmark (`sloplint --render`) antes de entregar.

## Astryx — o design system da Meta

- O que é: o design system que a Meta usa em mais de 13 mil apps internos, aberto sob licença MIT. São mais de 150 componentes acessíveis, 52 templates de página inteira e 7 temas prontos (neutral, butter, chocolate, matcha, stone, gothic, y2k), com modo escuro. Precisa de React 19 ou superior.
- Quando usar: quando a página é um app ou precisa de muitas telas com o mesmo visual. Comece sempre de um template, nunca do zero.
- Instalação do plugin no Claude Code:

```bash
claude plugin marketplace add meta/astryx
claude plugin install astryx@astryx
```

- Instalação no projeto (pacotes + guia escrito em `AGENTS.md` ou `CLAUDE.md`):

```bash
npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex
npx @astryxdesign/cli init --features agents
```

- Sem instalar nada, dá para conectar o Claude só à documentação hospedada:

```bash
claude mcp add --transport http astryx https://astryx.atmeta.com/mcp
```

- Teste: peça para o Claude montar uma página de login a partir de um template Astryx e trocar o tema para matcha sem tocar em nenhum componente.
- Fonte: https://github.com/meta/astryx

## Hallmark — construir do zero sem cara de IA

- O que é: skill de design feita pela Together AI, sob licença MIT, para Claude Code, Codex, Cursor e OpenCode. Traz 50 temas de design, cada um com tipografia, paleta, texturas e identidade próprias. O trabalho dela é construir a página em torno do que o visitante veio fazer e depois conferir o resultado em um navegador real contra os sinais de página feita por máquina.
- Quando usar: quando a página ainda não existe. É a ferramenta de construção, não de correção. Para corrigir uma página pronta, use o Unslop.
- As travas, em três níveis: o piso (Floor) nunca entrega (contraste, foco, movimento reduzido, dados inventados, layout quebrado no celular); os reflexos (Reflex) são os vícios que o modelo repete e só podem ser quebrados com motivo registrado; o acabamento (Finish) é detalhe de ofício que nunca bloqueia a entrega.
- Instalação:

```bash
npx skills add nutlope/hallmark -g
```

- Sem o `-g`, instala só no projeto atual. Precisa de Node 18 ou superior. As checagens no navegador (`sloplint --render`, capturas de tela) precisam também de `npm i -g puppeteer-core` e do Chrome; sem eles, as checagens estáticas continuam funcionando.
- Uso: `/hallmark <o que você quer construir>`. Para redesenhar uma página existente sem perder conteúdo e ligações, `/hallmark redesign <caminho>`; só para auditar, `/hallmark audit <caminho>`. Dizer `custom` faz ela abrir mão dos temas e desenhar só a partir do seu pedido.
- Teste: peça para o Hallmark construir a mesma landing em dois temas diferentes e compare qual deles combina com o produto antes de escolher.
- Fonte: https://github.com/Nutlope/hallmark

## 21st Dev MCP — o catálogo de componentes

- O que é: o servidor MCP oficial do 21st.dev, que liga o agente de código ao catálogo da plataforma: busca de componentes, temas e templates, além de geração de interface. O nome antigo era Magic MCP; o servidor antigo foi substituído pelo 21st MCP unificado.
- Quando usar: quando falta um componente específico (um seletor, uma tabela, um formulário) e você não quer que o Claude invente um do zero. Busque primeiro, adapte depois.
- Instalação (recomendada, com a CLI oficial):

```bash
npx @21st-dev/cli@latest init --client claude
```

- A chave gratuita é gerada em https://21st.dev/mcp. Chaves antigas do console do Magic foram zeradas e não funcionam mais; gere uma chave nova.
- Limites: a busca no catálogo é gratuita, mas parte da recuperação de código é paga, e a geração de novos componentes por IA só aparece quando o acesso de IA está liberado na conta. Confira com a ferramenta `get_usage` se o `aiGenerationEnabled` está ativo; com a IA desligada, use `search` e `get_component` e adapte o código com o seu agente. Os componentes gerados partem de primitivas shadcn; instale as que faltarem (por exemplo, `npx shadcn add button card`).
- Teste: peça para o agente buscar um componente de precificação no 21st, instalar no projeto e adaptar cores e textos à marca.
- Fonte: https://21st.dev/mcp

## Hairline — a figura que reage ao cursor

- O que é: biblioteca de 33 figuras isométricas de linhas, de Lucas Marques, sob licença MIT, sem dependências. Cada figura reage ao ponteiro do mouse ou ao toque. Funciona em React e em qualquer página com DOM.
- Quando usar: para o momento memorável da página, um só por página. Uma figura no herói ou em uma seção de destaque vale mais do que enfeite espalhado. Não use para cor, preenchimento ou brilho: o estilo é só linha fina.
- Instalação do pacote:

```bash
npm i @lucasmarkes/hairline
```

- Com shadcn, que adiciona o pacote e um invólucro que lê os tokens do tema:

```bash
npx shadcn@latest add https://hairline.lucasmarkes.com/r/hairline.json
```

- Instalação das skills do agente (criar figura nova a partir de uma ideia, ou adaptar um SVG que você já tem):

```bash
npx skills add lucasmarkes/hairline
```

- Uso: `/hairline-create <ideia>` desenha uma figura nova e entrega um único arquivo HTML; `/hairline-adopt <arquivo.svg>` transforma um ícone ou logo que você já tem em uma figura. Veja todas as 33 figuras ao vivo em https://hairline.lucasmarkes.com antes de escolher.
- Teste: peça `/hairline-create um funil de vendas` e veja se a figura entrega a ideia sem precisar de rótulo para ser entendida.
- Fonte: https://github.com/lucasmarkes/hairline

## Unslop — auditar e refazer em 9 passadas

- O que é: skill de Damir Sokolovsky, sob licença CC BY 4.0, para Claude Code, Codex e Google Antigravity. Ela audita uma tela pronta contra a lista de sinais de design de IA (gradientes roxos, brilhos, emoji como rótulo, texto gritado, espaçamento irregular), propõe uma direção tirada do produto antes de editar qualquer coisa e depois corrige a tela em 9 passadas, sempre nesta ordem: espaçamento, cor, ícones, texto, tipografia, layout, detalhes, visuais e movimento.
- Quando usar: quando a página já existe e parece feita por IA. É a ferramenta de correção, não de construção. Se a página já estiver boa, ela diz isso e sugere no máximo dois ou três ajustes pequenos em vez de redesenhar.
- A ideia central: tirar o exagero é só metade do trabalho. O exagero espalha cor e efeito por botões, bordas e fundos; o acabamento deixa o entorno quieto e coloca a riqueza em um ou dois momentos memoráveis do conteúdo, como um objeto renderizado, um bom gráfico ou uma imagem do mundo do produto.
- Instalação como plugin no Claude Code:

```bash
claude plugin install unslop --marketplace heydamir/unslop
```

- Em um Claude Code antigo, sem `--marketplace`, em dois passos:

```bash
claude plugin marketplace add heydamir/unslop
claude plugin install unslop@heydamir
```

- Depois de instalar, comece uma sessão nova ou rode `/reload-plugins`. Uso: `/unslop minha landing page`. Peça para mostrar a auditoria e a direção primeiro e só editar depois que você escolher uma.
- Funciona com Next.js, React, Vue, Svelte, Tailwind ou HTML e CSS puros, e até com um site no ar quando tudo que você tem é o link.
- Teste: rode `/unslop` em uma página que você já acha boa e veja se ela encontra sinais ou confirma que está limpa.
- Fonte: https://github.com/heydamir/unslop
