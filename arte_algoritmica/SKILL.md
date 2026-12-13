---
name: arte-algoritmica
description: "Cria arte generativa com código: primeiro uma filosofia algorítmica, depois a expressão em p5.js com seed, parâmetros e artefato interativo, a partir da skill algorithmic-art da Anthropic."
---

# Arte Algorítmica com p5.js

## Quando usar

- Use esta skill quando o usuário pedir para criar arte com código — arte generativa, arte algorítmica, flow fields ou sistemas de partículas.
- Use esta skill quando o usuário pedir um visual interativo em que cada execução é única, com parâmetros para explorar.
- Não use esta skill para copiar o trabalho de um artista existente — crie arte original para evitar violação de direito autoral.

## O método em 2 passos

1. **Criação da filosofia algorítmica** (arquivo .md).
2. **Expressão em p5.js** (arquivos .html + .js) — o algoritmo que dá vida à filosofia.

## Passo 1 — a filosofia algorítmica

Filosofias algorítmicas são movimentos estéticos computacionais, expressos depois em código. A filosofia é a fundação — não deve limitar a liberdade criativa, mas dar a linguagem computacional do trabalho.

**Nomeie o movimento** (1–2 palavras): "Turbulência Orgânica", "Harmônicos Quânticos", "Quietude Emergente".

**Articule a filosofia** (4–6 parágrafos, concisos e completos), expressando como ela se manifesta através de:

- Processos computacionais e relações matemáticas.
- Funções de ruído e padrões de aleatoriedade.
- Comportamento de partículas e dinâmica de campos.
- Evolução temporal e estados do sistema.
- Variação paramétrica e complexidade emergente.

**Regras:**

- **Evite redundância:** cada aspecto algorítmico aparece uma vez — não repita conceitos de ruído, partículas ou matemática sem acrescentar profundidade.
- **Enfatize o ofício:** a filosofia precisa repetir que o algoritmo final deve parecer meticulosamente lapidado, refinado por incontáveis iterações, produto de expertise profunda de quem está no topo do campo em estética computacional.
- **Deixe espaço criativo:** seja específico na direção algorítmica, mas conciso o bastante para o próximo passo ter liberdade interpretativa.

**Exemplos de movimentos (resumidos):**

- **"Turbulência Orgânica"** — caos contido por lei natural, ordem emergindo da desordem: campos de fluxo com ruído de Perlin em camadas, milhares de partículas seguindo forças vetoriais, cor pela velocidade e densidade.
- **"Harmônicos Quânticos"** — entidades discretas com interferência de ondas: partículas numa grade, cada uma com uma fase que evolui por senos; interferência construtiva cria nós brilhantes, destrutiva cria vazios.
- **"Sussurros Recursivos"** — auto-similaridade entre escalas: estruturas que se ramificam recursivamente, ângulos contidos por proporções áureas, pesos de linha que diminuem a cada nível.
- **"Dinâmica de Campos"** — forças invisíveis visíveis pelos efeitos: campos vetoriais de funções matemáticas ou ruído, partículas que nascem nas bordas, fluem e morrem no equilíbrio.
- **"Cristalização Estocástica"** — processos aleatórios cristalizando em ordem: empacotamento de círculos ou tesselação de Voronoi com relaxamento até o equilíbrio.

## A semente conceitual

Antes de implementar, deduza o fio conceitual sutil do pedido original: uma referência de nicho embutida no algoritmo, não literal, sempre sofisticada. Quem conhece o assunto sente intuitivamente; os outros só veem uma composição generativa magistral. A referência precisa ser refinada o bastante para aprofundar o trabalho sem anunciá-lo.

## Passo 2 — implementação em p5.js

**Passo 0 — leia o template primeiro:** antes de escrever qualquer HTML, leia `templates/viewer.html` do repositório original e use-o como ponto de partida literal — não como inspiração. Mantenha as seções fixas exatamente como estão (estrutura, cores e fontes, controles de seed e botões de ação) e troque só as seções variáveis (algoritmo, parâmetros e controles).

**Aleatoriedade com seed (padrão Art Blocks):** use sempre uma seed para reprodutibilidade — `randomSeed(seed)` e `noiseSeed(seed)`. A mesma seed sempre produz a mesma saída.

**Parâmetros:** defina o que o sistema precisa ter de ajustável — quantidades, escalas, probabilidades, proporções, ângulos e limiares — e crie controles de interface para cada um (sliders, inputs, color pickers).

**Estrutura:** `setup()` com `createCanvas(1200, 1200)` e `draw()` com o algoritmo — estático (`noLoop`) ou animado. O algoritmo flui da filosofia, não de um menu de padrões: se a filosofia é emergência orgânica, pense em acúmulo e feedback; se é beleza matemática, pense em geometria e harmônicos; se é caos controlado, pense em variação dentro de limites rígidos.

**O artefato interativo:** um único HTML autocontido (p5.js via CDN, todo o resto inline), com navegação de seed (anterior, próximo, aleatório, ir para um número), botões de regenerar, resetar e baixar PNG, e controles de parâmetros em tempo real. Funciona no artefato do claude.ai ou em qualquer navegador, sem servidor.

## Princípios

- **Filosofia algorítmica:** crie uma visão de mundo computacional para expressar em código.
- **Processo sobre produto:** a beleza emerge da execução do algoritmo — cada execução é única.
- **Expressão paramétrica:** as ideias se comunicam por relações matemáticas, forças e comportamentos — não por composição estática.
- **Liberdade artística:** o próximo passo interpreta a filosofia algoritmicamente — dê espaço para escolhas interpretativas.
- **Arte puramente generativa:** algoritmos vivos, não imagens estáticas com aleatoriedade.
- **Ofício de especialista:** o algoritmo final precisa parecer meticulosamente lapidado, com cada parâmetro ajustado com cuidado.

## Skills relacionadas

- `anatomia_interativa` — figuras interativas que explicam ideias como máquinas vivas.
- `design_canvas` — arte visual estática em PNG e PDF a partir de uma filosofia de design.

## Fonte

Skill `algorithmic-art` de `anthropics/skills` — https://github.com/anthropics/skills/tree/main/skills/algorithmic-art (licença Apache 2.0, arquivo LICENSE.txt no repositório). Esta skill é uma síntese da SKILL.md original; os templates (`templates/viewer.html` e `templates/generator_template.js`) estão no repositório fonte e são o ponto de partida obrigatório para os artefatos.
