---
name: pixel-agents-vscode
description: "Instala a extensão gratuita Pixel Agents no VSCode e acompanha os agentes do Claude Code como personagens animados de pixel art num escritório virtual, com layout personalizável, sons de notificação e visualização de sub-agentes."
---

# Pixel Agents no VSCode

## Quando usar

- Use esta skill quando o usuário pedir para instalar ou configurar o Pixel Agents no VSCode.
- Use esta skill quando o usuário pedir para acompanhar os agentes do Claude Code em execução, com cada agente virando um personagem animado num escritório virtual.
- Use esta skill quando o usuário pedir para criar um novo agente, personalizar o escritório ou entender o que cada personagem está fazendo.
- Não use esta skill para outros editores: o Pixel Agents é uma extensão do VSCode (há também uma versão de linha de comando que abre o mesmo escritório no navegador).

## O que você precisa

- Visual Studio Code 1.105.0 ou mais recente.
- Claude Code CLI instalado e configurado no computador.
- A extensão gratuita Pixel Agents, do autor pablodelucca, no Marketplace do VSCode (item `pablodelucca.pixel-agents`, também no Open VSX). Projeto open-source, licença MIT.

## Como funciona

- O Pixel Agents é só um observador: ele lê os arquivos de transcrição (JSONL) que o Claude Code já grava e anima o personagem de acordo com o que o agente está fazendo. Ele não modifica o Claude Code nem interfere na execução.
- Cada terminal do Claude Code ganha um personagem animado no escritório virtual, que se move, senta numa mesa e reage em tempo real ao que o agente faz.
- Quando o Claude Code cria sub-agentes, cada um aparece como um personagem separado, ligado ao personagem do agente principal.
- Quando um agente termina uma tarefa ou fica esperando uma resposta, o personagem mostra isso com um balão — e a extensão pode tocar um som de notificação.

## Instalação (uma vez)

- Abra o VSCode.
- Abra Extensões na barra lateral esquerda (ou aperte Ctrl + Shift + X).
- Pesquise "Pixel Agents" e procure a extensão do autor pablodelucca.
- Clique em Install e espere alguns segundos.
- Depois de instalada, o painel do Pixel Agents aparece na parte de baixo do VSCode, junto com o terminal. Se não aparecer sozinho, abra a paleta de comandos (Ctrl + Shift + P) e digite "Pixel Agents: Focus".

## Criar o primeiro agente

- Clique no botão + Agent dentro do painel.
- Isso abre um terminal do Claude Code e um personagem animado aparece no escritório virtual.
- Comece a trabalhar com o Claude normalmente e observe o personagem reagir ao que o agente faz.
- Para abrir um agente já com permissões liberadas, use o botão direito no + Agent (modo `--dangerously-skip-permissions`). Só faça isso se o usuário pedir explicitamente, porque dispensa todas as aprovações de ferramentas.

## Personalização

- Clique em "Layout" para editar o escritório: colocar móveis, mudar paredes e piso e ajustar o visual.
- São 6 personagens diferentes de pixel art para representar os agentes.
- Ative os sons de notificação para ser avisado quando um agente terminar uma tarefa.
- O layout fica guardado e vale para todas as janelas do VSCode.
- Para detecção mais confiável do estado do agente (em vez de detecção por heurística), ative os Hooks nas configurações do painel. Isso instala um script de hook no `~/.claude/settings.json`.

## Limites conhecidos

- A ligação entre agente e terminal pode dessincronizar, principalmente quando terminais são abertos e fechados rápido ou restaurados entre sessões.
- A detecção do estado do agente é heurística: o formato JSONL não sinaliza com clareza quando o agente está esperando uma resposta ou terminou o turno. Os Hooks resolvem boa parte disso.
- A extensão foi testada principalmente no Windows 11; no macOS e no Linux pode haver comportamento inesperado com arquivos e caminhos.
- Hoje o suporte é ao Claude Code. Codex, Gemini, Cursor e outros estão no roteiro do projeto, não nesta versão.

## Fonte

- Guia "Como Instalar o Pixel Agents no VSCode", de Daniel Feitosa (@gestordeaudiencia), via Google Docs.
- Projeto Pixel Agents, de Pablo De Lucca: repositório em https://github.com/pixel-agents-hq/pixel-agents e extensão em https://marketplace.visualstudio.com/items?itemName=pablodelucca.pixel-agents.
- O guia do Daniel cobre a instalação em 6 passos e as dicas de personalização; os detalhes de funcionamento (observador só de leitura, hooks, limites) foram confirmados na documentação pública do projeto.
