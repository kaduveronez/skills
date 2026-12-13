---
name: brand-harness
description: "Transforma o manual de marca em PDF num sistema operacional da marca que agentes de IA conseguem seguir: tokens (DTCG), componentes aprovados, voz, estratégia e julgamento, fluxos, validadores em três níveis, entrega por MCP e registro de procedência (C2PA), com os limites honestos do que ainda não está resolvido."
---

# Brand Harness — do manual de marca em PDF ao sistema de marca vivo

## Quando usar

- Use esta skill quando o usuário pedir para transformar um manual de marca em PDF num sistema que agentes de IA consigam seguir sem desviar.
- Use esta skill quando peças geradas por IA (posts, apresentações, landing pages, campanhas) estiverem saindo fora da marca e o usuário precisar de consistência em escala.
- Use esta skill quando o usuário pedir para montar ou avaliar um sistema de marca com tokens, componentes, voz, fluxos e validadores.
- Não use esta skill para criar uma marca do zero: para isso, use a skill de criar marca com GPT. O brand harness começa quando a marca já existe e precisa ser operada por pessoas e agentes.

## A tese, em poucas linhas

- O manual de marca em PDF funcionava quando poucas pessoas, bem treinadas, produziam a comunicação. Hoje boa parte das peças passa por um agente de IA em algum momento — e nenhum agente abre o PDF, nem sabe o que fazer com uma instrução vaga como "dê respiro ao logo".
- Sem contexto, o agente entrega a média do que já viu, em escala: uma diretriz confusa vira o mesmo erro repetido milhares de vezes antes de alguém perceber.
- A saída é ressignificar o manual como um sistema operacional da marca: em vez de um documento para consultar, a marca vira tokens, componentes, fluxos e algoritmos que validam o que sai, servidos ao mesmo tempo para pessoas e para agentes de IA.
- O entregável de quem cria marca muda: de manual para especificação. E o trabalho não acaba na entrega — abre manutenção do sistema, atualizações e fornecimento de assets sob demanda, num modelo mais parecido com SaaS do que com serviço tradicional.

## As quatro camadas

### 1. Tokens

- Valores nomeados de cor, tipografia, espaçamento e canto, num formato que a máquina lê: em vez de "laranja institucional", o sistema guarda um nome e um valor exato, e qualquer ferramenta puxa o mesmo número.
- É a camada mais madura, com padrão aberto e verificação automática. Siga o formato DTCG (grupo comunitário do W3C) e converta os tokens para cada plataforma com ferramentas como Style Dictionary.

### 2. Componentes e ativos

- Logo, ícones, fotos com direito de uso, templates e embalagens. O ponto é fazer o agente montar com o que já existe: é na versão parecida que ele desenha sozinho que a marca começa a escorregar.
- É a parte mais difícil na prática: criar templates inteligentes o suficiente para uso generativo com qualidade ainda é um gargalo. O caminho mais seguro é limitar o agente a um catálogo de componentes aprovados — logo, rótulo e produto entram por template, vetor ou render 3D, nunca redesenhados pelo gerador.

### 3. Voz

- Tom, termos proibidos e os claims que o jurídico aprovou, com acervo de textos públicos e aprovados e exemplos do que não fazer.
- Tecnicamente é uma das camadas mais fáceis de montar, mas difícil de medir: modelos instruídos a imitar uma marca continuam distinguíveis do texto real, e lista de palavras proibidas sozinha não segura a voz.

### 4. Estratégia e julgamento

- Posicionamento, valores que entram em conflito, o que é premium para aquela marca e o registro de por que uma exceção foi aprovada e outra não.
- É a camada que mais diferencia uma marca da outra e justamente a que menos dá para automatizar. Aqui uma pessoa continua com a palavra final.

### Em volta das camadas

- **Fluxos**: quem pode pedir o quê, quem aprova e para onde vai cada peça.
- **Validadores**: algoritmos que conferem o que saiu antes de chegar ao público, em três níveis (veja abaixo).

## As tecnologias por trás

- **Tokens**: formato DTCG, conversão com Style Dictionary.
- **Arquivos que o agente lê**: AGENTS.md (instruções gerais para agentes), DESIGN.md do Google (tokens + como aplicá-los, confere contraste de acessibilidade e exporta para DTCG) e BRAND.md (estratégia, voz, visual e governança, com tabela de frases que a marca usa e que nunca usa). Regra de ouro: o inegociável vai em script (hexadecimal exato, área de respiro do logo) e o julgamento fica na instrução.
- **Entrega sob demanda**: MCP serve a marca ao agente só com a parte que a tarefa pede, com permissão por pessoa, sem carregar o manual inteiro a cada pedido. Arquivo e servidor não competem: o arquivo é o registro que a marca possui e leva para onde quiser, o MCP é a forma de entregá-lo a cada ferramenta.
- **Validadores, em três níveis**:
  - Determinístico: a máquina confere cor por fórmula de diferença perceptual, além de fonte, contraste, termos proibidos e claims aprovados. Já é confiável.
  - Perceptual: modelos de visão e de leitura de texto em imagem conferem se logo, pessoa e texto certo estão na peça, a frações de centavo por imagem — desde que cada regra seja validada com peças da própria marca.
  - Julgamento: tom, composição e o que é premium. Um modelo pode opinar, mas quem decide é uma pessoa.
- **Procedência e registro**: C2PA grava no próprio arquivo a origem e as edições da peça, e um bom sistema guarda quem aprovou o quê e por quê — o que vira memória da marca e prova de que houve decisão humana.

## Quem já está fazendo

- **Marcas**: Unilever com Nvidia Omniverse (gêmeos digitais 3D de cada embalagem, imagens de campanha renderizadas a partir deles, com consistência declarada de 100%); Coca-Cola com Adobe Fizzion (o sistema captura decisões de layout e tipografia e as transforma num StyleID, identidade legível por máquina); Atlassian (DESIGN.md do seu design system servido por MCP — entregar só a parte pedida gastou bem menos processamento do que o arquivo inteiro e evitou o agente redesenhar componentes).
- **Plataformas**: Frontify (servidor MCP com 52 ferramentas e conector oficial no Claude, cada pessoa só acessa pelo agente o que já vê na plataforma); Adobe Brand Intelligence (aprende a marca com os guias e com aprovações, rejeições e comentários do time); brand.ai (Brand OS que transforma guias em regras legíveis por máquina e avalia o risco de marca de cada peça).
- **Agências**: R/GA (BRDNA Sequencer, transforma princípios e exemplos em habilidades criativas distribuídas para Figma, Claude, ChatGPT e Frontify); Omnicom com Adobe (nenhuma ação de IA passa por cima de uma decisão humana, tudo no ambiente do próprio cliente).

## Como avaliar um brand harness (5 critérios)

- Exporta tudo em formato aberto, para a marca sair com os próprios arquivos se trocar de fornecedor.
- Serve a marca para os agentes por MCP, só de leitura e com permissão por pessoa.
- Marca cada regra como determinística, perceptual ou de julgamento, e trata cada tipo de um jeito.
- Manda para uma pessoa com nome tudo o que não sabe julgar, e o que o sistema aprende entra como proposta, nunca como regra automática.
- Registra as decisões e mede o próprio acerto, porque validador sem número é só mais uma opinião.

## O que ainda não está resolvido — seja honesto sobre isso

- **Medição**: não há benchmarks validados do que funciona. Nenhum checador comercial encontrado publica taxa de acerto sobre as diretrizes do cliente; num estudo com dois revisores humanos avaliando consistência de marca, a concordância entre eles foi zero; mesmo com 70% de acerto, faixa dos melhores sistemas medidos, todo apontamento ainda precisa de alguém conferindo. O modelo que funciona na prática é o validador aconselhar e a pessoa aprovar no final.
- **Fidelidade**: os modelos de geração de imagem e vídeo avançaram, mas o controle não é absoluto só com o generativo — precisa de alguma etapa determinística no fluxo, como gerar o render em CGI.
- **Voz**: como dito acima, imitação de marca continua distinguível e lista de proibições não basta.
- **Aprisionamento e segurança**: o protocolo é aberto, mas o conteúdo nem sempre — as políticas de players como Canva e Adobe não deixam importar um brand guide de fora, que não viva dentro das plataformas deles.
- Não venda o brand harness como coisa pronta. O detalhe completo está em references/brand-harness-resumo.md.

## Fonte

- Artigo "Brand Harness: do manual de marca em PDF ao sistema de marca vivo", de Leo Becker (@leobeckerdesign), publicado em 16/11/2026 em https://blog.leobecker.com/brand-harness/.
- O artigo termina convidando para uma aula de Introdução à Engenharia Criativa (mais de 3 horas). A aula é uma oferta à parte e não faz parte desta skill.
