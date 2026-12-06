# Comandos do plugin do Codex no Claude Code

Fonte: documentação pública do plugin oficial `openai/codex-plugin-cc` e da documentação do Claude Code sobre plugins. O guia de origem anuncia 8 comandos; os 8 abaixo são os documentados publicamente.

## Instalação

```
/plugin marketplace add openai/codex-plugin-cc
/plugin install codex@openai-codex
/reload-plugins
/codex:setup
```

- Se o Codex estiver ausente e o npm existir, o setup oferece `npm install -g @openai/codex`.
- Se o Codex estiver instalado mas sem login, rode `!codex login` no Claude Code.
- Verificação: `/codex:review` responde e o subagente `codex:codex-rescue` aparece em `/agents`.

## Comandos

| Comando | O que faz |
| --- | --- |
| `/codex:setup` | Verifica instalação e autenticação do Codex |
| `/codex:review` | Revisão de código nas mudanças locais |
| `/codex:adversarial-review` | Revisão que desafia decisões de design (autenticação, perda de dados, condições de corrida) |
| `/codex:rescue` | Entrega uma tarefa inteira ao Codex, como subagente |
| `/codex:status` | Mostra trabalhos do Codex em andamento ou recentes |
| `/codex:result` | Traz o resultado de um trabalho em segundo plano |
| `/codex:cancel` | Cancela um trabalho ativo do Codex |
| `/codex:transfer` | Move a sessão atual do Claude para o Codex |

## Revisão sem o plugin (terminal)

```
codex review --uncommitted
codex review --base main
codex review --commit <hash>
```

## Portão de revisão

```
/codex:setup --enable-review-gate
```

Adiciona um hook que roda uma revisão do Codex toda vez que o Claude termina. Pode esgotar os limites de uso rápido — só ative se o usuário pedir.

## Observações

- Pré-requisitos: Node.js 18.18+, ChatGPT (o plano gratuito conta) ou chave de API da OpenAI.
- Os 10 pedidos prontos anunciados no título do guia de origem não foram reproduzidos aqui: o texto completo do guia não estava acessível (atrás de formulário) e esta skill não inventa pedidos.
