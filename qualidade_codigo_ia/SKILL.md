---
name: qualidade-codigo-ia
description: "Mantém qualidade e simplicidade em código gerado por IA: menor mudança que resolve o problema (Ponytail), princípios de subtração do Pstack e revisão termo-nuclear pré-PR repetida em loop até não achar simplificação. Use antes de abrir PR, ao revisar diff grande de agente ou quando o código gerado inchou."
---

# Qualidade de Código Gerado por IA — Ponytail, Pstack e revisão termo-nuclear

> Fontes verificadas em 2026-12-14: **Ponytail**, de Dietrich Gebert — https://github.com/DietrichGebert/ponytail (MIT, arquivo LICENSE conferido no repo); **Pstack**, de Lauren Tan (@poteto) — https://github.com/cursor/plugins/tree/main/pstack (MIT, LICENSE conferido na pasta do plugin), com port para Claude Code em https://github.com/ericlitman/open-pstack (MIT); **Thermo-Nuclear Code Quality Review** é uma skill dentro do Pstack (`plugins/pstack/skills/thermo-nuclear-code-quality-review/` no open-pstack). Síntese original em português a partir dessas fontes e do reel de @youraveragetechbro que juntou as três; nenhum texto copiado verbatim. Números de benchmark citados são alegações dos autores, não medições nossas.

O problema: agente de IA escreve código demais — abstração que ninguém pediu, wrapper sobre wrapper, arquivo que passa de mil linhas, condicional especial espalhada. As três peças atacam em momentos diferentes: **Ponytail** ao escrever (menor código que funciona), **Pstack** como princípios de engenharia durante o trabalho (subtrair antes de adicionar) e a **revisão termo-nuclear** antes do PR (auditoria dura de manutenibilidade). Rodadas juntas e repetidas, cada passada acha simplificações que a anterior não viu.

Esta skill é sobre **qualidade e simplicidade do código gerado**. Não é segurança — para vulnerabilidades, use `seguranca_claude_code`. Não é teste de comportamento — para isso, `teste_webapp`. E não é revisão adversarial de outro modelo — para isso, `plugin_codex_claude_code` (Codex revisando o Claude). As quatro se complementam no pré-PR; esta aqui pergunta "dá pra ser menor e mais simples sem mudar o comportamento?".

## Quando usar

- Antes de abrir PR com código gerado por agente, principalmente diff grande ou com muitos arquivos novos.
- Quando o agente entregou algo que funciona mas inchou: arquivo gigante, camadas novas, dependência nova para poucas linhas.
- Ao revisar o próprio diff ou o de outro agente e querer um critério duro de aprovação, não só "funciona".
- Como modo permanente de escrita: instalar o Ponytail para o agente já nascer escrevendo menos.

## As três peças

### 1. Ponytail — o menor código que resolve

Uma skill só (`skills/ponytail/SKILL.md` no repo): o agente vira o dev sênior preguiçoso — resolve o problema inteiro com o mínimo de código novo. A decisão segue uma escada, da primeira opção que funciona por completo:

1. **Precisa existir?** Pula feature, opção e flexibilidade que ninguém pediu; pedido vago ganha a menor versão que faz o núcleo do trabalho.
2. **Já existe no codebase?** Helper, componente, serviço ou padrão existente, usado do jeito que o código ao redor usa.
3. **Biblioteca padrão ou recurso da plataforma?** Usa — salvo se o projeto tem o seu próprio (componente da casa vence widget nativo).
4. **Dependência já instalada?** Usa. Nunca adicionar dependência por poucas linhas.
5. **Cabe em uma linha legível de relance?** Uma linha.
6. **Senão:** o mínimo de código que funciona.

Regras que acompanham: preguiça é na solução, não na entrega — termina tudo que a tarefa exige (chamadores, testes, fixtures que a mudança quebra); nada de abstração, wrapper, conversão de tipo, opção ou config "para depois"; deletar vence adicionar; o diff mais curto que funciona vence, mas uma linha que exige decodificação não é curta; comentário só para o porquê que o código não mostra; bug se corrige na causa raiz no código compartilhado, depois de mapear os chamadores; lógica nova não trivial deixa um teste pequeno ou self-check; atalho com limite conhecido ganha comentário no formato `shortcut: <limite>, <quando evoluir>`. Níveis: `lite` (constrói o pedido e aponta a opção menor), `full` (padrão) e `ultra` (questiona o próprio pedido).

**Nunca cortar**, mesmo no modo preguiçoso: validação em fronteira de confiança, tratamento de erro que evita perda de dados, segurança, acessibilidade e o que o usuário pediu explicitamente.

Instalar no Claude Code (dois prompts separados):

```
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

Só a skill, sem hooks e status line: copiar `skills/ponytail/SKILL.md` para `.claude/skills/ponytail/` do projeto (ou `~/.claude/skills/ponytail/` para todos os projetos). O plugin completo roda hooks a cada sessão e grava dados locais em `~/.config/ponytail/` — saiba disso antes de instalar o plugin em vez da skill solta. Instalar só do repo oficial ou do pacote npm `@dietrichgebert/ponytail`, como o próprio README alerta.

Alegação do autor: benchmark próprio no Claude Code reporta bem menos código, tempo e custo com a skill; testes independentes acharam ganho menor. Trate os números como alegação da fonte — o valor está no comportamento, não na porcentagem.

### 2. Pstack — princípios de subtração

O Pstack inteiro é um sistema grande de orquestração de engenharia (playbooks, princípios, verificação, paralelismo) criado por Lauren Tan no Cursor; para qualidade de código, os princípios que importam aqui são os de subtração:

- **Protocolo da preguiça** — viés para deletar e para a menor mudança que resolve; desconfie de abstração, camada e repasse de sinal novos.
- **Subtrair antes de adicionar** — antes de construir em cima, remova o peso morto; construa sobre a base mais simples.
- **Minimizar a carga do leitor** — conte camadas e estado escondido; colapse wrapper de um chamador só; encolha o escopo mutável.
- **Redesenhar dos primeiros princípios** — requisito novo num design existente: redesenhe como se ele fosse fundacional desde o dia um, em vez de remendar.
- **Pensamento fundacional** — antes da lógica: tipos e estruturas de dados centrais primeiro; a forma dos dados decide o resto.
- **Nomear o princípio que mudou a decisão** — citar princípio sem dizer qual escolha ele alterou é enfeite.

Instalar o sistema completo é opcional para esta skill: no Cursor, o original; no Claude Code, o port open-pstack (não instale dois ports ao mesmo tempo, eles colidem no prefixo `pstack:`). Os princípios acima funcionam como checklist mesmo sem instalar nada.

### 3. Revisão termo-nuclear — auditoria dura pré-PR

Skill do Pstack para revisão incomumente estrita de manutenibilidade sobre as mudanças da branch. O espírito: não coletar notas de limpeza, e sim achar **"code judo"** — reestruturação que preserva o comportamento e deixa a implementação dramaticamente menor, mais direta e mais fácil de raciocinar. Critérios inegociáveis, resumidos:

- **Ambição estrutural:** não pare em "dá pra limpar um pouco"; procure a reformulação que faz ramos, helpers, modos e camadas inteiros desaparecerem. Se dá para deletar complexidade em vez de rearranjar, empurre para deletar.
- **Arquivo cruzando 1.000 linhas:** PR que empurra arquivo de menos de 1k para mais de 1k linhas sem motivo muito forte é cheiro de problema — extraia helpers/módulos antes.
- **Nada de crescimento espaguete:** condicional ad-hoc e caso especial espalhado em fluxo alheio é problema de design, não detalhe de estilo; empurre a lógica para abstração, máquina de estados ou módulo dedicado.
- **Limpar o design vence aceitar o que funciona:** se o comportamento fica igual e a estrutura fica mais limpa, exija a versão limpa.
- **Direto e chato vence esperto:** desconfie de mecanismo genérico escondendo forma de dados simples, abstração fina, wrapper identidade e helper pass-through.
- **Tipos e fronteiras limpos:** questione opcionalidade desnecessária, `any`/`unknown` e código cheio de cast quando um contrato explícito simplifica o fluxo; fallback silencioso escondendo invariante pede fronteira explícita.
- **Lógica na camada canônica, reusando helpers existentes** — o mesmo degrau 2 da escada do Ponytail, agora como critério de revisão.

Saída priorizada: (1) regressões estruturais de qualidade, (2) oportunidades perdidas de simplificação dramática, (3) crescimento de espaguete/complexidade de ramificação — sempre com `arquivo:linha`. A barra de aprovação não é "o comportamento parece certo".

## Workflow pré-PR executável

1. **Mapeie o escopo antes de julgar.** `git status` e `git diff --stat` contra a branch base: arquivos tocados, linhas adicionadas/removidas, arquivo que cruzou 1k linhas. Leia o código que a mudança toca e os chamadores — a escada do Ponytail roda depois de entender o problema, não em vez disso.
2. **Passe de subtração (Pstack).** Antes de qualquer adição nova no diff: o que dá para deletar? Código morto, wrapper de um chamador, opção que ninguém usa, dependência que entrou por poucas linhas. Delete primeiro, construa sobre a base menor.
3. **Passe da escada (Ponytail) em cada arquivo novo ou crescido.** Para cada bloco novo, pergunte na ordem: precisava existir? já existia no codebase? stdlib/plataforma resolvia? dependência instalada resolvia? cabe menor? Registre o que foi pulado e o risco em uma ou duas linhas — é a assinatura do Ponytail no fim da resposta.
4. **Revisão termo-nuclear sobre o diff.** Rode a skill do Pstack se instalada, ou o prompt pronto em `references/prompts-prontos.md`. Achados ordenados por severidade, com `arquivo:linha` e a simplificação proposta preservando comportamento.
5. **Aplique e repita em loop.** Corrija os achados estruturais, rode os testes e revise de novo: a segunda passada costuma achar simplificações que só aparecem depois que a primeira limpeza muda a forma do código. Repita até uma passada completa não achar simplificação estrutural nova — só nitpick de estilo.
6. **Respeite o custo do loop.** Cada passada relê o diff inteiro e consome tokens; diff grande em loop infinito é o oposto da proposta. Critério de parada prático: no máximo 3 passadas, ou parar quando a passada só trouxer achados menores que o custo de aplicá-los. Se o diff é grande demais para revisar assim, o problema é o tamanho do PR — quebre antes.
7. **Feche com evidência.** Diff final menor que o inicial (linhas removidas ≥ adicionadas quando era limpeza), testes passando, e a nota de uma ou duas linhas do que foi pulado/não conferido e do risco restante.

## Checklist rápido

- [ ] Algum arquivo cruzou 1.000 linhas neste PR? Motivo forte ou extrair?
- [ ] Entrou dependência nova? Por quantas linhas ela se paga?
- [ ] Wrapper/abstração nova tem mais de um chamador real?
- [ ] Condicional especial nova está na camada certa ou espalhada?
- [ ] Dá para deletar algo em vez de adicionar? O que foi deletado?
- [ ] Validação, erro que evita perda de dados, segurança e acessibilidade intactos?
- [ ] Segunda passada de revisão rodou? O que ela achou que a primeira não viu?
- [ ] Nota final: o que foi pulado e qual risco sobrou?

## Ressalvas

- Benchmarks do Ponytail são do autor, no setup dele; não prometa os mesmos percentuais em outro modelo ou projeto.
- O Pstack completo é um sistema de orquestração inteiro, não só qualidade de código; esta skill usa só os princípios de subtração e a revisão termo-nuclear. Instalar o sistema todo é decisão separada (e um port por vez).
- Revisão termo-nuclear é propositalmente dura: em PR pequeno e trivial ela é exagero. Reserve para diff de agente, arquivo crescendo ou código que vai viver muito.
- Simplificar não é encurtar a qualquer custo: linha ilegível, corte de validação/segurança/acessibilidade e remoção de tratamento de erro são regressão, não qualidade.

## Cross-references

- `seguranca_claude_code` — vulnerabilidades e patches (Claude Security); rode junto no pré-PR, mas é outra pergunta.
- `plugin_codex_claude_code` — revisão adversarial com outro modelo (Codex); combina com o loop daqui como uma passada externa.
- `teste_webapp` — provar comportamento com Playwright depois de simplificar.
- `governanca_agente_autonomo` — tetos e auditoria quando o agente roda sozinho; qualidade de código é um dos tetos práticos.
