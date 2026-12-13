---
name: plugin-codex-claude-code
description: "Instala o plugin oficial do Codex dentro do Claude Code e usa a revisão adversarial dele antes do deploy, com os 8 comandos, o resgate de tarefas e o portão de revisão — sempre com uma pessoa decidindo o deploy."
---

# Plugin do Codex no Claude Code

## Quando usar

- Use esta skill quando o usuário pedir para instalar o plugin do Codex dentro do Claude Code.
- Use esta skill quando o usuário pedir uma segunda opinião do Codex sobre um código escrito no Claude Code, antes do deploy.
- Use esta skill quando o usuário pedir para o Codex assumir uma tarefa que o Claude Code não resolveu.
- Não use esta skill para contornar revisão humana: a revisão do Codex é um segundo olhar, não uma aprovação automática de deploy.

## O que você precisa

- Claude Code instalado e funcionando.
- Node.js 18.18 ou superior (exigência do plugin; versão anterior recusa a instalação).
- Codex CLI instalado (`npm install -g @openai/codex`) ou a disposição para instalar durante o setup.
- Uma conta ChatGPT (o plano gratuito conta) ou uma chave de API da OpenAI, para autenticar o Codex. A autenticação é herdada: se o Codex já estiver logado na máquina, o plugin reutiliza esse login sem pedir outro.

## Regras que nunca mudam

- Leia o que o plugin instala antes de instalar: um plugin roda com as suas permissões. Confira os comandos, agentes, skills, hooks e servidores MCP que ele adiciona.
- Rode a revisão adversarial antes do deploy, nunca depois.
- Nunca deixe uma revisão automática aprovar um deploy sozinha: uma pessoa decide se o deploy vai.
- Não invente comandos, nomes de marketplace ou custos. Se um comando não estiver nesta skill, confira na documentação oficial antes de usá-lo.
- Revisões contam contra os limites de uso do Codex. Confirme o plano e o custo na conta antes de uso pesado, e não ative o portão de revisão (review gate) sem o usuário pedir.

## O que é o plugin

- O plugin oficial da OpenAI para o Claude Code é o `codex-plugin-cc` (repositório `openai/codex-plugin-cc`, licença Apache-2.0, versão 1.0.6 de julho de 2026).
- Ele não é um runtime separado: é o Codex, invocado de dentro do Claude Code. Ele delega para o Codex CLI e o servidor de app já instalados na máquina, reutilizando a autenticação e a configuração existentes.
- Dentro de uma sessão do Claude Code, ele expõe os comandos `/codex:*` e um subagente de resgate.

## Instalação (sequência confirmada)

Faça dentro de uma sessão ativa do Claude Code, nesta ordem:

1. `/plugin marketplace add openai/codex-plugin-cc` — registra o marketplace publicado pela OpenAI.
2. `/plugin install codex@openai-codex` — instala o plugin. Atenção ao nome: o plugin é `codex` e o marketplace é `openai-codex`.
3. `/reload-plugins` — obrigatório. Sem ele, os comandos `/codex:*` não aparecem e o subagente de resgate não surge em `/agents`.
4. `/codex:setup` — verifica se o Codex está instalado e autenticado. Se o Codex estiver ausente e o npm existir, ele oferece rodar `npm install -g @openai/codex`; se estiver instalado mas sem login, pede para rodar `!codex login` no Claude Code.
5. Verifique antes de confiar: depois do setup sem erros, `/codex:review` deve responder e o subagente `codex:codex-rescue` deve aparecer em `/agents`.

Instalação também pode ser feita pelo shell, sem sessão: `claude plugin install <nome>@<marketplace>`. O marketplace oficial da Anthropic (`claude-plugins-official`) é adicionado sozinho na primeira sessão interativa; qualquer outro marketplace precisa ser adicionado antes.

## Os comandos

O guia de origem descreve 8 comandos. Os comandos abaixo são os documentados publicamente para este plugin:

| Comando | O que faz |
| --- | --- |
| `/codex:setup` | Verifica instalação e autenticação do Codex |
| `/codex:review` | Revisão de código nas mudanças locais (por exemplo, `--base main` ou `--uncommitted`) |
| `/codex:adversarial-review` | Revisão que desafia as decisões de design — autenticação, perda de dados, condições de corrida |
| `/codex:rescue` | Entrega uma tarefa inteira ao Codex, como subagente |
| `/codex:status` | Mostra trabalhos do Codex em andamento ou recentes |
| `/codex:result` | Traz o resultado de um trabalho em segundo plano |
| `/codex:cancel` | Cancela um trabalho ativo do Codex |
| `/codex:transfer` | Move a sessão atual do Claude para o Codex |

Trabalhos longos usam `--background` e depois `/codex:status` e `/codex:result`. Leia a tabela completa em `references/comandos.md`.

## Revisão adversarial antes do deploy

- Antes de qualquer deploy, rode `/codex:adversarial-review` no que mudou, com foco no que pode quebrar em produção: autenticação, perda de dados e condições de corrida.
- Também dá para revisar sem o plugin, no terminal, no diretório das mudanças: `codex review --uncommitted` ou `codex review --base main`.
- Para revisar o trabalho do Codex com o Claude Code, abra o Claude Code onde o Codex trabalhou e rode `/review` (apelido de `/code-review`).
- Trate cada achado como um item a decidir, não como erro automático: confirme se o achado procede, corrija ou registre por que não procede, e só então faça o deploy.

## Portão de revisão (review gate) — só se o usuário pedir

- `/codex:setup --enable-review-gate` adiciona um hook de parada que roda uma revisão do Codex toda vez que o Claude termina e bloqueia a parada se o Codex achar problemas.
- O aviso oficial é que isso pode esgotar os limites de uso rápido. Não ative sem o usuário pedir explicitamente, e avise do custo antes.

## Custos

- As revisões contam contra os limites de uso do Codex. O plano gratuito do ChatGPT qualifica para usar o Codex, e a alternativa é uma chave de API da OpenAI.
- A tabela de custo por plano do guia de origem não estava acessível (o guia completo fica atrás de formulário) — confira o custo no plano da conta antes de uso pesado. Veja "O que foi confirmado e o que precisa de revisão".

## O que foi confirmado e o que precisa de revisão

Confirmado por esta skill, contra a documentação pública (Anthropic e OpenAI) e o título do guia:

- A identidade do plugin (`openai/codex-plugin-cc`), os pré-requisitos e a sequência de instalação em 4 comandos.
- Os 8 comandos listados acima e o uso de `--background`, `/codex:status` e `/codex:result`.
- A revisão adversarial antes do deploy e o portão de revisão com o aviso de custo.

Pendente de revisão contra o texto completo do guia de origem (que fica atrás de formulário de captura e não foi legível nesta execução):

- Os 10 passos exatos do guia e os 10 pedidos prontos anunciados no título — esta skill não os reproduz e não inventa pedidos.
- A tabela de custo por plano do guia.

Se você tiver o texto completo do guia, confira os passos e os pedidos contra esta skill e atualize a seção "Instalação" e o `references/comandos.md`.

## Fontes

- Guia gratuito de Fabiano Carvalho (Vibehub): "Plugin do Codex no Claude Code: a instalação certa, os 8 comandos e a revisão adversarial" — https://guias.vibehub.academy/wx3fr (título e descrição confirmados; o conteúdo completo fica atrás de formulário de captura e não foi legível nesta execução).
- Documentação do Claude Code sobre plugins (Anthropic, code.claude.com): instalação, escopos e marketplaces.
- Repositório oficial do plugin `openai/codex-plugin-cc` e relatos públicos sobre seus comandos (versão 1.0.6, julho de 2026).
