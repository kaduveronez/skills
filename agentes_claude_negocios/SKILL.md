---
name: agentes-claude-negocios
description: "Monta 4 agentes de IA no Claude, do mais simples ao mais avançado: estrategista de conteúdo, assistente executivo de e-mail, prospecção diária de leads e suporte 24/7 num VPS, cada um com rotina, aprovação humana e governança, a partir do vídeo de Charlie compartilhado por Paulo Ary."
---

# 4 Agentes de IA no Claude para o Negócio

## Quando usar

- Use esta skill quando o usuário pedir para montar agentes de IA no Claude que trabalhem pelo negócio dele — criar conteúdo, cuidar da caixa de entrada, prospectar clientes ou atender suporte.
- Use esta skill quando o usuário pedir para transformar uma tarefa repetitiva do dia a dia em um agente com rotina própria, começando pelo mais simples e evoluindo para o mais avançado.
- Use esta skill quando o usuário pedir para comparar o que um agente faz com o trabalho de um funcionário (gestor de redes sociais, assistente executivo, vendedor ou suporte).
- Não use esta skill para colocar um agente para enviar e-mail, publicar ou cobrar sozinho sem aprovação humana. Nenhum agente aqui envia nada por conta própria.

## Fonte

Vídeo "250k $ - 4 AGENTES", de Charlie (@maarcoofdezz), compartilhado por Paulo Ary (@pauloaary) na DM. Vídeo em inglês legendado, 22:51. Os 4 agentes vão do mais simples ao mais avançado, e o vídeo compara cada papel a um salário anual de mercado. Os valores em dólar e as comparações salariais são do vídeo, não foram verificados aqui.

O trecho patrocinado do vídeo (VPS da Bluehost) não faz parte desta skill — a parte de VPS abaixo cobre só o que é preciso para rodar o agente de suporte.

## Visão geral — os 4 agentes

| # | Agente | O que ele faz | Onde roda | Papel que ele substitui |
|---|--------|---------------|-----------|--------------------------|
| 1 | Content Strategist | Transforma um vídeo em uma semana de conteúdo | Claude (Projects/Cowork) | Gestor de redes sociais |
| 2 | Inbox Agent | Triagem diária do e-mail e rascunhos no seu tom de voz | Claude (conectores ou MCP) | Assistente executivo |
| 3 | Lead Agent | Busca negócios locais todo dia e escreve e-mail de auditoria | Claude (agendado, 7h) | Vendedor / prospecção |
| 4 | Atendente de suporte 24/7 | Atende clientes o tempo todo | Claude Code num VPS | Suporte |

Monte nesta ordem. Cada agente ensina uma peça do próximo: o 1 ensina a dar contexto e melhorar com feedback, o 2 ensina a conectar ferramentas e aprovar antes de agir, o 3 ensina a agendar e registrar sem duplicar, o 4 ensina a rodar fora do seu computador.

## Agente 1 — Content Strategist

**O trabalho:** a partir de um vídeo (ou da transcrição dele), produzir uma semana inteira de conteúdo: Reels, posts para o X, posts para o LinkedIn e uma newsletter.

**Como montar:**

1. Crie um Project no Claude (ou use o Cowork) e dê a ele o contexto do negócio: quem é o público, qual é o tom, o que vende.
2. Envie o vídeo ou a transcrição e peça o plano da semana, um conteúdo por dia, cada um no formato da plataforma.
3. Guarde o que funcionou: quando um post performar bem, diga ao agente o que deu certo e por quê, e peça para ele registrar no playbook. O playbook melhora com feedback — é o que faz o agente ficar melhor a cada semana, em vez de repetir o mesmo padrão.

**Regra de ouro:** o agente propõe, você aprova. Nenhum post vai ao ar sem você ler.

## Agente 2 — Inbox Agent (assistente executivo)

**O trabalho:** abrir a caixa de entrada todo dia, separar o que precisa de você e deixar tudo pronto para responder.

**Como montar:**

1. Conecte o Gmail ao Claude — pelos conectores nativos do Claude ou por MCP (por exemplo, via Composio ou Zapier).
2. Crie o perfil de voz: peça ao agente para ler os e-mails que você já enviou e descrever como você escreve — direto ou formal, frases curtas ou longas, como você cumprimenta e como fecha. Guarde esse perfil no Project; é ele que faz os rascunhos parecerem seus.
3. Defina a triagem diária em 4 categorias:
   - **Precisa de decisão** — só você pode resolver; o agente resume e deixa a pergunta pronta.
   - **Rascunhar** — o agente escreve a resposta no seu tom e deixa como rascunho.
   - **Ler depois** — conteúdo útil, sem pressa; vai para uma pasta de leitura.
   - **Promoções** — ofertas e newsletters; o agente separa sem apagar nada.
4. O agente cria as etiquetas no Gmail e deixa os rascunhos prontos. Ele **não envia nada sozinho** — você revisa e envia.

**Regra de ouro:** rascunho não é envio. O agente prepara, você decide.

## Agente 3 — Lead Agent (prospecção automática)

**O trabalho:** toda manhã, às 7h, encontrar 5 negócios locais, analisar o site de cada um, registrar tudo numa planilha e escrever um e-mail de auditoria personalizado para cada um — sem falar duas vezes com o mesmo contato.

**Como montar:**

1. Agende a rotina para as 7h da manhã, todos os dias úteis.
2. Defina o alvo: tipo de negócio, cidade ou região, e o que conta como "negócio local" para você.
3. Para cada negócio encontrado, o agente analisa o site e anota as falhas que vê (ex.: site lento, sem botão de contato, sem versão de celular, textos confusos).
4. O agente registra tudo numa planilha "Lead Tracker": nome do negócio, site, contato, falhas encontradas, data do primeiro contato e status.
5. Para cada lead novo, o agente redige no Gmail um e-mail de auditoria personalizado — citando as falhas reais daquele site, não um texto genérico.
6. Antes de registrar ou escrever, o agente confere a planilha: se o contato já existe, pula. **Nunca duplicar contatos.**

**Regra de ouro:** um lead, um registro, um e-mail. Se já está na planilha, não entra de novo.

## Agente 4 — Atendente de suporte 24/7

**O trabalho:** responder clientes a qualquer hora, mesmo quando você está offline — por isso ele roda num servidor (VPS), não no seu computador.

**Como montar:**

1. Suba um VPS (qualquer provedor de sua escolha) e crie uma chave SSH no seu computador.
2. Conecte-se ao VPS pelo terminal com a chave SSH.
3. Instale o Claude Code dentro do VPS e configure o agente de suporte com o contexto do negócio: o que vende, preços, prazos, política de troca e o que ele nunca deve prometer.
4. Deixe o agente rodando no VPS. Ele atende enquanto você dorme; quando não souber resolver, ele registra a conversa e deixa para você responder depois.

**Regra de ouro:** o agente nunca inventa preço, prazo ou promessa. O que ele não sabe, ele registra e passa para você.

## Outras ideias de agentes (do vídeo)

Quando os 4 estiverem rodando, o vídeo sugere continuar com:

- **Monitor de concorrentes** — acompanha o que os concorrentes publicam e mudam, e resume para você.
- **Redator de propostas** — monta propostas comerciais a partir de um modelo e dos dados do cliente.
- **Relatório semanal** — toda semana, resume o que aconteceu no negócio em um relatório curto.

## Governança — leia junto

Estes agentes executam tarefas sozinhos, por isso as regras de controle valem para todos eles. Use junto a skill `governanca_agente_autonomo`: modo de teste antes de ligar qualquer rotina, teto por operação, log de auditoria de tudo que o agente fez e interrupção automática quando passar do limite. Esta skill ensina a montar os agentes; a de governança ensina a mantê-los sob controle.

## Checklist de lançamento

Antes de ligar qualquer um dos 4:

1. O agente só propõe ou rascunha — nada é enviado, publicado ou cobrado sem você aprovar.
2. O perfil de voz e o contexto do negócio estão escritos e guardados no Project.
3. A planilha (Lead Agent) ou as etiquetas (Inbox Agent) existem antes da primeira rodada.
4. A primeira semana roda em modo de teste, com você revisando tudo.
5. O log do que cada agente fez fica guardado para auditar depois.
