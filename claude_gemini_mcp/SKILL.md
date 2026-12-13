---
name: claude-gemini-mcp
description: "Conecta o Claude Code ao Gemini pelo servidor MCP gemini-mcp (RLabs Inc, MIT): gera imagens com o Nano Banana Pro, analisa vídeos públicos do YouTube e narra roteiros com 30 vozes, tudo em português numa conversa só."
---

# Claude com Gemini (MCP)

## Quando usar

- Use esta skill quando o usuário pedir para o Claude criar imagens, analisar vídeos do YouTube ou narrar roteiros sem sair da conversa do Claude Code.
- Use esta skill quando o usuário pedir para conectar o Claude ao Gemini para produção de conteúdo, como capas de Reels, ganchos de vídeo viral e narração.
- Use esta skill para qualquer projeto de conteúdo em português, adaptando imagens, análises e narrações ao nicho do usuário.
- Não use esta skill como substituto de um editor de vídeo ou de um estúdio de gravação: o Gemini gera e analisa, o acabamento final continua sendo seu.

## A ideia central

- O Claude sozinho não cria imagens, não assiste vídeos e não narra.
- O servidor MCP gemini-mcp, de código aberto (RLabs Inc, licença MIT), liga o Claude Code às ferramentas do Gemini: o Claude pede, o Gemini faz e o resultado volta direto para a conversa.
- Em vez de pular entre várias ferramentas, você pede tudo em português numa conversa só: imagem, análise de vídeo e áudio.
- Funciona no Claude Code e também no app do Claude para computador.

## Passo 1 — criar a chave gratuita

- Crie a chave em https://aistudio.google.com/apikey, no Google AI Studio. É gratuita e leva segundos.
- Trate a chave como uma senha: nunca cole ela em chat público, em repositório ou em arquivo que vai para o Git.
- Guarde a chave em variável de ambiente (`GEMINI_API_KEY`) e não dentro do código.
- Atenção ao custo: gerar imagem com o Nano Banana Pro é pago por imagem na API do Gemini, e gerar vídeo com o Veo também é pago. A chave gratuita não cobre isso. Confira os preços antes de gerar em volume e conte os tokens antes das chamadas grandes com a ferramenta `gemini-count-tokens`.

## Passo 2 — instalar o servidor MCP

- Pré-requisito: Node.js instalado, porque o servidor roda com `npx`.
- No Claude Code, rode no terminal:

```bash
claude mcp add gemini -s user -- env GEMINI_API_KEY=<sua-chave> npx -y @rlabs-inc/gemini-mcp
```

- O `-s user` instala para todos os projetos. Para instalar só no projeto atual, use `-s project` e compartilhe o `.mcp.json`.
- No app do Claude para computador, adicione o servidor na configuração JSON de MCP (`claude_desktop_config.json`), com o mesmo pacote `@rlabs-inc/gemini-mcp` e a variável `GEMINI_API_KEY`.
- Confira a instalação:

```bash
claude mcp list
```

- Dentro de uma sessão do Claude Code, confira também com `/mcp`. Se o servidor não aparecer, reinicie a sessão e confira se a chave está certa.
- Em caso de erro 429, é limite de taxa da API: espere e tente de novo com menos chamadas.

## Uso 1 — gerar imagens com o Nano Banana

- Ferramenta: `gemini-generate-image`. O modelo é o Nano Banana Pro, com até 4K e 10 proporções: 1:1, 2:3, 3:2, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9 e 21:9.
- Peça 4 versões de cada imagem e escolha a melhor, em vez de aceitar a primeira.
- Defina o estilo uma vez e salve em um arquivo `ESTILO.md` no projeto, para todas as imagens do mesmo trabalho saírem com o mesmo visual. Descreva o estilo com palavras concretas: paleta, luz, textura, referência visual.
- Parâmetros úteis: `aspectRatio` (use 9:16 para capa de Reels, 16:9 para YouTube, 1:1 para feed), `imageSize` (1K, 2K ou 4K), `style` para reforçar o estilo salvo e `seed` para repetir um resultado.
- Os arquivos gerados caem na pasta de saída configurada do servidor; o guia usa `./gemini-output`. Confira a pasta antes de dizer que a imagem não foi criada.
- Para refinar uma imagem em conversa, use a edição em vários turnos (`gemini-start-image-edit`) em vez de gerar tudo de novo.
- Teste: peça 4 capas de Reels em 9:16 para o mesmo vídeo, todas seguindo o `ESTILO.md`, e escolha uma.

## Uso 2 — analisar vídeos públicos do YouTube

- Ferramenta: `gemini-youtube`. O Gemini assiste a qualquer vídeo público e explica por que ele funcionou.
- Peça a análise em cinco pontos: gancho, ritmo, som, loop e comentários.
- Use o recorte por tempo (`startTime` e `endTime`, como `1m30s` e `5m00s`) para analisar só o trecho que importa, em vez do vídeo inteiro.
- Para um resumo rápido, use `gemini-youtube-summary`, com o estilo `brief`, `detailed`, `bullet-points` ou `chapters`.
- O que tirar da análise: o gancho dos primeiros segundos, o que segura a atenção no meio, o que faz a pessoa rever (loop) e o que os comentários revelam sobre o público.
- Teste: peça os ganchos de três vídeos virais do seu nicho e escreva um gancho novo combinando o que eles têm em comum.

## Uso 3 — narrar roteiros com 30 vozes

- Ferramentas: `gemini-speak` para uma voz só, `gemini-dialogue` para diálogo com duas vozes e `gemini-list-voices` para ver as 30 vozes disponíveis.
- Exemplos de vozes: Kore, Puck, Zephyr, Charon e Aoede. Escolha a voz pelo tom do vídeo, não pelo nome: teste duas ou três vozes no mesmo trecho antes de decidir.
- A saída é um arquivo de áudio `.wav`. Confira o arquivo antes de usar: ouça o começo, o meio e o fim, porque erro de pronúncia aparece no detalhe.
- Escreva o roteiro para ser ouvido, não para ser lido: frases curtas, números por extenso e pausas marcadas com pontuação.
- Teste: narre um roteiro de 30 segundos com a voz escolhida e confira se o áudio cabe no tempo do vídeo.

## O pedido combinado

- Os três usos funcionam juntos em um único pedido: imagem, análise e narração na mesma conversa.
- Exemplo de fluxo para um Reels: primeiro analise dois vídeos virais do nicho e extraia os ganchos; depois gere 4 capas em 9:16 seguindo o `ESTILO.md`; depois escreva o roteiro de 30 segundos com o melhor gancho e narre com a voz escolhida.
- Valide cada etapa antes de passar para a próxima: gancho aprovado, capa escolhida, narração ouvida.
- Se uma etapa falhar, refaça só ela: não gere as imagens de novo porque a narração saiu errada.

## Os 3 testes sugeridos

1. Capas de Reels em 9:16: gere 4 capas para o mesmo vídeo, todas no mesmo estilo, e escolha uma.
2. Ganchos de vídeo viral do nicho: analise três vídeos virais e escreva um gancho novo com o que eles têm em comum.
3. Roteiro de 30 segundos narrado: escreva o roteiro, narre com a voz escolhida e confira se o áudio cabe no vídeo.

## Conectores disponíveis

- Use `muse.connector_search` para encontrar outros conectores e `muse.skill_search` para encontrar skills relacionadas.
- Se nada aqui servir, procure na web uma API ou um servidor MCP mantido e configure com [Conectores Personalizados e MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), ou crie um conector personalizado.

## Sites

- [gemini-mcp no GitHub](https://github.com/rlabs-inc/gemini-mcp) para o servidor, as ferramentas e a instalação.
- [Google AI Studio](https://aistudio.google.com/apikey) para criar a chave gratuita.
- [21st Dev MCP](https://21st.dev/mcp) para buscar componentes prontos quando a página também precisar deles.

## Fonte

- A partir do guia "Conecte o Claude ao Gemini", de Igor Henrique (@igao.ia), com comandos, ferramentas e links conferidos no README oficial do projeto gemini-mcp (RLabs Inc, licença MIT) em 2026-12-05.

## Alternativas para resultados melhores

- Salve o estilo em `ESTILO.md` antes de gerar a primeira imagem, para não ter que corrigir o visual depois.
- Analise o vídeo viral antes de escrever o roteiro, para o gancho vir do que já funcionou e não do achismo.
- Grave a narração de referência com a sua própria voz quando o vídeo precisar soar pessoal: a voz de IA serve para rascunho e para vídeos de rotina.
