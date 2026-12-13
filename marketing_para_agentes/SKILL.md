---
name: marketing-para-agentes
description: "Executa marketing com agentes de IA: contexto de produto como fundação e 52 sub-skills de CRO, copy, SEO, anúncios, analytics e crescimento, a partir da coleção marketingskills de Corey Haines."
---

# Marketing para Agentes de IA

## Quando usar

- Use esta skill quando o usuário pedir ajuda com qualquer tarefa de marketing usando um agente de IA — otimização de conversão, copy, SEO, anúncios, analytics ou engenharia de crescimento.
- Use esta skill quando o usuário pedir para planejar, executar ou julgar uma ação de marketing de um produto de software — de uma página de vendas a um lançamento.
- Comece sempre pela fundação (`product-marketing`) antes das outras skills: sem contexto de produto, público e posicionamento, as demais trabalham no escuro.

## A fundação: product-marketing primeiro

A skill `product-marketing` é a fundação — **toda outra skill a consulta primeiro** para entender o produto, o público e o posicionamento antes de fazer qualquer coisa.

Crie e mantenha o documento de contexto de marketing do produto em `.agents/product-marketing.md`:

1. **Visão geral do produto** — descrição em uma linha, o que ele faz (2–3 frases), categoria (a "prateleira" em que ele fica — como os clientes buscam), tipo (SaaS, marketplace, e-commerce, serviço) e modelo de negócio e preço.
2. **Público-alvo** — tipo de empresa (indústria, tamanho, estágio), decisores (cargos, departamentos), caso de uso principal e jobs to be done (2–3 coisas que os clientes "contratam" o produto para fazer).
3. **Personas (B2B)** — usuário, champion, decisor, comprador financeiro e influenciador técnico: o que cada um valoriza, o desafio e o valor prometido.
4. **Posicionamento e mensagem** — posicionamento, diferenciação, linguagem do cliente e voz da marca.
5. **Concorrentes** — quem são e o que afirmam.

**Como montar:** o recomendado é o rascunho automático a partir do código — o agente estuda o repositório (README, landing pages, copy, package.json) e redige a v1 para o usuário revisar, corrigir e preencher as lacunas. A cada mudança substancial, suba a versão e registre no changelog do documento. Se existir um contexto antigo em `.claude/product-marketing.md` ou com o nome legado `product-marketing-context.md`, ofereça mover para o caminho canônico `.agents/product-marketing.md`.

## O mapa das 52 skills

| Grupo | Skills |
|---|---|
| **SEO e conteúdo** | `seo-audit`, `ai-seo`, `site-architecture`, `programmatic-seo`, `schema`, `content-strategy`, `aso`, `link-building` |
| **CRO** | `cro`, `signup`, `onboarding`, `popups`, `paywalls` |
| **Conteúdo e copy** | `copywriting`, `copy-editing`, `cold-email`, `emails`, `social`, `image` |
| **Pago e mensuração** | `ads`, `ad-creative`, `ab-testing`, `analytics`, `conversion-tracking`, `attribution` |
| **Crescimento e retenção** | `referrals`, `free-tools`, `churn-prevention`, `community-marketing`, `lead-magnets`, `marketing-loops` |
| **Vendas e GTM** | `revops`, `sales-enablement`, `cold-email`, `launch`, `pricing`, `competitors`, `competitor-profiling`, `prospecting`, `directory-submissions` |
| **Estratégia** | `marketing-ideas`, `marketing-psychology`, `customer-research`, `reverse-engineer-marketing`, `marketing-plan`, `marketing-council`, `offers`, `events`, `co-marketing`, `public-relations`, `influencer-marketing`, `sms` |

As skills se referenciam e constroem contexto compartilhado — veja a seção de skills relacionadas de cada uma para o mapa de dependências completo. Cruzamentos comuns: `copywriting` ↔ `cro` ↔ `ab-testing`; `revops` ↔ `sales-enablement` ↔ `cold-email`; `seo-audit` ↔ `schema` ↔ `ai-seo`; `customer-research` → `copywriting`, `cro`, `competitors`.

## Destaques por uso

- **"Otimize minha landing page para conversão"** → `cro` (páginas e formulários) + `copywriting` + `ab-testing`.
- **"Escreva a copy da home do meu SaaS"** → `copywriting`, com `customer-research` antes para a linguagem do cliente.
- **"Configure o tracking de GA4 para signups"** → `analytics` + `conversion-tracking`.
- **"Crie uma sequência de 5 e-mails de boas-vindas"** → `emails`.
- **"Ser citado nas respostas de IA"** → `ai-seo` (AEO/GEO) + `link-building` em páginas citadas por IA.
- **"Planeje um lançamento"** → `launch` + `pricing` + `offers`.
- **"Descubra como outra empresa cresceu e o que copiar"** → `reverse-engineer-marketing` + `competitor-profiling`.
- **"Vídeo com ferramentas de IA ou código"** → `video` (a skill de vídeo da coleção).

## Instalação

- Com a CLI de skills (recomendado): `npx skills add coreyhaines31/marketingskills` (todas) ou `npx skills add coreyhaines31/marketingskills --skill cro copywriting` (só algumas). Dentro de uma sessão de agente, passe o agente explicitamente (`-a claude-code`) para não instalar só no diretório universal.
- Plugin do Claude Code: `/plugin marketplace add coreyhaines31/marketingskills` e `/plugin install marketing-skills`.
- Plugin do Codex: `codex plugin marketplace add coreyhaines31/marketingskills`.
- Clonar e copiar: `git clone https://github.com/coreyhaines31/marketingskills.git` e `cp -r marketingskills/skills/* .agents/skills/`.
- ZIPs para Claude Web e Perplexity Computer: baixe o `<nome>-claude-web.zip` ou `<nome>-perplexity.zip` da release mais recente.

## Ferramentas e contas (opcional)

Para o agente ler as contas de marketing do usuário, siga o fluxo guiado de conexão de ferramentas (`tools/SETUP.md` no repositório) — com credenciais de escopo limitado e um primeiro resultado só de leitura.

## Sobre a versão 2.0

A v2.0 renomeou 17 skills e consolidou `page-cro` + `form-cro` numa única `cro`. Se você instalou a v1.x, limpe as pastas com nomes antigos depois de atualizar — senão as duas versões convivem no diretório. Principais renomes: `ab-test-setup` → `ab-testing`, `analytics-tracking` → `analytics`, `aso-audit` → `aso`, `competitor-alternatives` → `competitors`, `email-sequence` → `emails`, `free-tool-strategy` → `free-tools`, `launch-strategy` → `launch`, `onboarding-cro` → `onboarding`, `paid-ads` → `ads`, `paywall-upgrade-cro` → `paywalls`, `popup-cro` → `popups`, `pricing-strategy` → `pricing`, `product-marketing-context` → `product-marketing`, `referral-program` → `referrals`, `schema-markup` → `schema`, `signup-flow-cro` → `signup`, `social-content` → `social`.

## Ressalva: parceiros verificados

A biblioteca é gratuita e MIT, e parceiros verificados financiam o trabalho — integrações de ferramentas examinadas e declaradas, listadas junto com as opções neutras. As regras dizem que os parceiros **nunca influenciam o que as skills recomendam** — mas as recomendações de ferramentas nas skills podem citar esses parceiros. Trate qualquer sugestão de ferramenta paga como sugestão a verificar, não como a única opção.

## Skills relacionadas no repo

- `linkedin_ads` — decide se vale anunciar no LinkedIn Ads e monta a estrutura de campanhas.
- `anuncios_imagem_chatgpt` — transforma a foto de um produto num anúncio de campanha com o ChatGPT.
- `onboarding_paywall_playbook` — desenha ou diagnostica o funil de onboarding e paywall de um app.
- `agentes_claude_negocios` — 4 agentes de IA no Claude para o negócio, com aprovação humana e governança.

## Fonte

Coleção de `coreyhaines31/marketingskills` — https://github.com/coreyhaines31/marketingskills (licença MIT), por Corey Haines. Esta skill é uma síntese do README e da skill `product-marketing` do repositório; o texto completo das 52 sub-skills está no repositório fonte.
