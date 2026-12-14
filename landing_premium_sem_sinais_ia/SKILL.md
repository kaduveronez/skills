---
name: landing-premium-sem-sinais-ia
description: "Audita uma landing page em busca dos sinais que denunciam design feito por IA e reconstrói ela em 6 passos até ficar premium."
---

# Landing Premium sem Sinais de IA

## Quando usar

- Use esta skill quando o usuário pedir para revisar uma landing page que parece feita por ChatGPT ou por IA.

- Use esta skill quando o usuário pedir para deixar uma landing page com cara premium e sem os clichês de design de IA.

- Use esta skill para qualquer empresa ou nicho e adapte o produto, o texto e o visual ao problema do usuário e não ao exemplo do caso.

- Não use esta skill para criar uma landing page do zero sem antes auditar o que já existe.

## A ideia central

- Todo mundo reconhece uma página feita por IA em poucos segundos e são os detalhes que entregam.

- Tirar os sinais não basta porque uma página sem nenhum sinal fica limpa mas esquecível.

- O trabalho tem duas partes e em ordem, primeiro auditar e tirar os sinais e depois aplicar os 6 passos premium.

- Faça uma ideia forte por página e deixe ela comandar o layout, a tipografia e o movimento.

## A direção de design (Frontend Design, Anthropic)

- Antes da auditoria, leia a referência completa da skill Frontend Design da Anthropic em references/frontend-design.md e aplique o fluxo dela: primeiro identifique o assunto, o público e o trabalho principal da página, depois escolha uma direção de design deliberada (paleta de 4 a 6 cores nomeadas, uma ou duas famílias tipográficas, um conceito de layout) e só então codifique.

- Compare o plano com os cinco visuais padrão que a IA sempre produz (creme com serifa e terracota, quase-preto com verde ácido, layout de jornal, kit de cartões arredondados idênticos, cromo de template) e revise qualquer parte que for padrão em vez de escolha, a não ser que o briefing peça.

- Use as regras de tipografia, estrutura e movimento da referência como complemento da auditoria dos 20 sinais: as duas listas se reforçam, não se substituem.

## A auditoria dos 20 sinais

- Audite a página antes de mudar qualquer pixel e liste cada sinal com o lugar exato onde ele vive.

- Procure os sinais de texto com pontos entre palavras, rótulo em maiúsculas acima de todo título, uma palavra em itálico no título, frases de duas palavras com ponto no meio e palavras de efeito como transforma e sem esforço.

- Procure os sinais visuais com ícone de brilho, bolinhas verdes, luzes borradas atrás do texto, bordas coloridas, efeito de foto pontilhada e três cartões com ícone em fila.

- Procure os sinais de estrutura com seções numeradas, dados dentro de cartões, selo em forma de pílula com a palavra novo e estatísticas inventadas sem fonte.

- Procure o sinal de tipografia com a fonte Instrument Serif usada como atalho de sofisticação.

- Diga ao usuário quantos sinais a página tem e onde cada um está antes de propor a direção.

- Leia a lista completa com os 20 sinais em references/sinais-20.md.

## Os 6 passos premium

- Aplique os 6 passos depois da auditoria e nesta ordem.

- Use uma letra gigante de ponta a ponta como primeiro passo e deixe o nome do produto ocupar a largura da tela.

- Deixe o produto flutuar centralizado acima do título como segundo passo e faça ele ser o herói da página.

- Use uma única luz de estúdio com sombra real como terceiro passo e tire os brilhos e as luzes borradas.

- Coloque os dados nos cantos com 60 por cento de espaço vazio como quarto passo e tire os dados de dentro dos cartões.

- Use um único elemento de interface em vidro como quinto passo e não espalhe barras e painéis pela página.

- Use um único movimento sutil como sexto passo e tire as animações que piscam e pulam sem motivo.

- Leia o detalhe de cada passo em references/passos-premium.md.

## As ferramentas para executar

- Use as ferramentas certas para cada parte do trabalho e não peça ao Claude para inventar componentes.

- Leia o detalhe de cada ferramenta, com instalação, quando usar e teste, em references/ferramentas-claude.md, a partir do guia de Igor Henrique (@igao.ia), com comandos e links conferidos na documentação oficial de cada projeto.

- Siga a ordem de uso: se a página já existe e parece feita por IA, comece pelo Unslop; se ela ainda não existe, comece pelo Hallmark ou pelo Astryx; busque o componente que falta no 21st Dev MCP antes de pedir para o Claude inventar um; use o Hairline para um único momento memorável por página; feche com a auditoria dos 20 sinais e a checagem do Hallmark antes de entregar.

- Use o Astryx para montar as telas com os componentes do design system da Meta, com mais de 150 componentes, 52 templates e 7 temas, em https://github.com/meta/astryx

- Use o Hallmark para construir do zero em um dos 50 temas e tirar a cara genérica de vibe coding, com as travas de piso, reflexo e acabamento, em https://github.com/Nutlope/hallmark

- Use o 21st Dev MCP para buscar componentes prontos em um catálogo com mais de 10 mil itens, com a chave gratuita em https://21st.dev/mcp — a busca é gratuita, a geração por IA só aparece com o acesso de IA liberado na conta.

- Use o Hairline para uma figura isométrica de linhas que reage ao cursor, uma só por página, em https://github.com/lucasmarkes/hairline

- Use o Unslop para auditar a tela e refazer ela em 9 passadas, sempre nesta ordem: espaçamento, cor, ícones, texto, tipografia, layout, detalhes, visuais e movimento, em https://github.com/heydamir/unslop

- Combine as ferramentas porque juntas elas cobrem o trabalho de um designer da base ao acabamento.

## O texto da página

- Reescreva o texto com palavras do produto e não com frases de demonstração.

- Tire as estatísticas inventadas ou troque por números reais com fonte.

- Tire os rótulos em maiúsculas com espaçamento largo acima de cada título.

- Escreva o título com o que o produto faz e não com um slogan vazio.

- Deixe o botão de ação dizer o que acontece depois do clique.

## Crítica e redesign de landing — método em 6 movimentos

- Use este método quando a página já existe mas não converte porque o hero é genérico, sem foco e sem personalidade, mesmo que ela não tenha cara de IA.

- Ele complementa a auditoria dos 20 sinais: a auditoria caça os clichês visuais de IA e este método caça a falta de oferta clara, na ordem da crítica para o redesign.

- A partir da crítica e do redesign do site da agência Wikala feitos por @ayzz.thedesigner, generalizado para qualquer landing de serviço ou produto.

- Primeiro movimento, diagnostique o hero antes de redesenhar qualquer coisa e liste o que falta: o que a empresa faz, para quem e por que ela, em uma leitura de poucos segundos.

- Segundo movimento, troque a headline vaga por uma oferta direta que diga o que é, para quem é e qual resultado entrega, aplicando a regra do título da seção O texto da página.

- Terceiro movimento, coloque uma figura visual ligada ao negócio como elemento principal do hero, mostrando o trabalho, o produto ou o universo da empresa em vez de imagem genérica de banco, porque é daí que vem a personalidade que faltava.

- Quarto movimento, troque a prova social genérica por um case específico, com cliente, contexto e resultado nomeados, em vez de logos soltos e números sem fonte.

- Quinto movimento, mostre o processo em passos curtos e contáveis, quatro no caso Wikala, para o visitante entender como funciona antes de ser chamado para agir.

- Sexto movimento, feche com depoimentos de clientes e um CTA claro, com o botão dizendo o que acontece depois do clique, como manda a seção O texto da página.

- Não invente case nem depoimento para preencher o movimento: se a prova real não existe, marque a lacuna para o usuário e siga com os outros movimentos.

- Entregue a crítica movimento a movimento, cada problema do antes ligado à mudança do depois, junto com a comparação lado a lado da seção Apresente o resultado.

## Apresente o resultado

- Entregue a lista da auditoria com cada sinal e o lugar onde ele estava.

- Entregue a página refeita com os 6 passos aplicados e diga qual passo mudou cada parte.

- Entregue a comparação lado a lado do antes com 20 sinais e do depois premium.

- Diga quais ferramentas foram usadas e quais modelos ou componentes precisam de crédito.

## Conectores disponíveis

- Use `muse.connector_search` para encontrar outros conectores e `muse.skill_search` para encontrar skills relacionadas.

- Se nada aqui servir, procure na web uma API ou um servidor MCP mantido e configure com [Conectores Personalizados e MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), ou crie um conector personalizado.

## Sites

- [Reel 20 sinais de IA e 6 passos premium](https://www.instagram.com/reel/Dgfm-ECtqL-/) de Andrés Gómez para o método completo com o exemplo Avra One.

- [Astryx](https://github.com/meta/astryx) para o design system da Meta.

- [Hallmark](https://github.com/Nutlope/hallmark) para os 50 temas premium.

- [21st Dev MCP](https://21st.dev/mcp) para o catálogo de componentes.

- [Hairline](https://github.com/lucasmarkes/hairline) para animações de linhas.

- [Unslop](https://github.com/heydamir/unslop) para a auditoria em 9 etapas.

## Alternativas para resultados melhores

- Comece com um esboço no papel antes de pedir código ao Claude.

- Use animações reais com propósito em vez de modelos prontos de IA.

- Teste a página no celular antes de entregar porque é onde as pessoas assistem.
