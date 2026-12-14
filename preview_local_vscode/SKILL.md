---
name: preview-local-vscode
description: "Compartilha um servidor local pelo port forwarding do VS Code (dev tunnels), gerando URL acessível de outro navegador sem deploy; use para mostrar preview, testar no celular ou receber webhook, sempre com visibilidade privada por padrão e fechando o túnel ao terminar."
---

# Preview Local pelo VS Code (Port Forwarding)

> Fonte do atalho: reel de @acadeller. Passos, visibilidade e limites conferidos na documentação oficial do VS Code e dos Microsoft dev tunnels em 2026-12-14. Síntese original em português.

O VS Code já traz port forwarding embutido, via Microsoft dev tunnels, sem instalar extensão. Você sobe o dev server normalmente (por exemplo, Vite na porta 5173 ou Next.js na 3000), encaminha essa porta na aba **Ports** e recebe uma URL `devtunnels.ms` que abre o seu `localhost` de qualquer navegador — celular, outro computador, cliente — sem deploy e sem a outra pessoa instalar o projeto.

## Quando usar

- Mostrar um preview em andamento para cliente, colega ou stakeholder sem publicar nada.
- Testar a interface no celular ou em outro dispositivo fora da sua rede.
- Receber webhook de um serviço externo (pagamento, mensageria) num endpoint local durante o desenvolvimento.
- Depurar junto com alguém que não tem o ambiente montado.

Não use como hospedagem: o link só funciona enquanto seu computador estiver ligado, o VS Code aberto e o servidor rodando. Os dev tunnels são um serviço em preview público, sem SLA, pensado para desenvolvimento e teste — não para produção.

## Segurança primeiro (leia antes de compartilhar)

Encaminhar uma porta é expor o seu `localhost` para a internet. O túnel em si é autenticado e o VS Code faz apenas conexões de saída (sem abrir listener na sua rede nem mexer no firewall), mas o que você publica através dele é responsabilidade sua:

- **Privado é o padrão — e deve continuar sendo.** Porta privada exige login com a mesma conta GitHub/Microsoft que criou o túnel. Só mude para **Public** quando a pessoa que vai abrir o link não puder se autenticar, e volte atrás (ou feche) assim que terminar.
- **Porta pública = qualquer pessoa com o link acessa.** Não há senha nem lista de convidados: quem tiver a URL entra, e link vaza (print, histórico, encaminhamento). Trate URL pública como página aberta na internet.
- **Nunca exponha** painel administrativo, rota de debug, banco de dados, ferramenta interna ou qualquer serviço sem autenticação própria.
- **Dados e segredos:** o app local costuma rodar com `.env` real, login já feito, banco de desenvolvimento com dados copiados de produção e APIs internas sem proteção. Antes de compartilhar, confira o que a tela mostra e o que as rotas permitem fazer — inclusive ações de escrita (criar, editar, apagar) que um visitante poderia disparar.
- **Compartilhe só com quem deve ver**, pelo canal mais fechado possível, e avise que o link é temporário.
- **Feche o túnel ao terminar** (passo a passo abaixo). Não deixe porta pública esquecida aberta "para amanhã".

## Passo a passo

1. **Suba o servidor local** do jeito normal e anote a porta (ex.: `npm run dev` → `http://localhost:5173`). Confirme que ele abre no seu navegador antes de encaminhar.
2. **Abra a view Ports** no painel inferior do VS Code (aba **Ports**, ao lado do Terminal; se não aparecer, use a Command Palette: `Ports: Focus on Ports View`).
3. **Clique em "Forward a Port"** e digite o número da porta (ex.: `5173`), depois Enter.
4. **Faça login se pedir.** Na primeira vez, o VS Code pede autenticação com conta GitHub (o serviço de dev tunnels aceita conta GitHub, Microsoft ou Microsoft Entra ID; não existe túnel anônimo). Sem conta, não cria o túnel.
5. **Copie o Forwarded Address.** A linha da porta mostra a URL gerada (formato `https://<id>-5173.<região>.devtunnels.ms`). Passe o mouse sobre ela para copiar, abrir no navegador ou abrir um preview dentro do editor.
6. **Decida a visibilidade antes de mandar o link** (próxima seção). O padrão é **Private**.
7. **Teste como visitante**: abra a URL numa janela anônima ou no celular. Se pedir login e a pessoa não tiver a sua conta, ela não entra — esse é o comportamento esperado do modo privado.
8. **Ao terminar, feche o túnel** (seção "Fechar o túnel") e confirme que a URL parou de abrir.

## Privado ou público?

| Visibilidade | Quem acessa | Quando usar |
|---|---|---|
| **Private** (padrão) | Só quem entrar com a mesma conta GitHub/Microsoft que criou o túnel | Testar no seu celular/outro dispositivo; qualquer coisa com login, dados ou rotas sensíveis |
| **Public** | Qualquer pessoa com o link, sem login | Mostrar preview para cliente/colega sem conta; receber webhook de serviço externo que não faz login |

Para mudar: clique com o botão direito na porta na view **Ports** → **Port Visibility** → **Public** (o VS Code mostra um aviso de exposição; leia antes de confirmar). Para voltar: mesmo caminho → **Private**.

Regra prática: se você hesitou entre os dois, é Private. Público só com motivo concreto e por tempo curto.

## E quando o front chama uma API local?

Se a página encaminhada faz chamadas para `localhost:3000` (backend separado), no navegador do visitante esse `localhost` é a máquina **dele** — a chamada falha. Opções, em ordem de preferência:

1. **Proxy do dev server**: configure o front para chamar a API por caminho relativo (ex.: `/api`) com proxy para o backend local. Assim só uma porta é exposta.
2. **Encaminhar o backend também** e apontar a URL da API para o endereço encaminhado dele. Funciona, mas expõe duas portas — redobre o cuidado: backend público sem autenticação é a superfície mais perigosa. Ajuste também o CORS para aceitar a origem do preview, só durante o teste.

Nunca encaminhe banco de dados ou serviço administrativo "só para funcionar rápido".

## Fechar o túnel

1. Na view **Ports**, clique com o botão direito na porta → **Stop Forwarding Port** (ou clique no **X** da linha).
2. Abra a URL de novo e confirme que ela não responde mais.
3. Se tinha mudado para Public, o fechamento encerra o acesso de todo mundo de uma vez — não depende de a pessoa "devolver" o link.

Fechar o VS Code ou parar o dev server também derruba o serviço, mas o hábito certo é parar o forwarding explicitamente: é a confirmação de que nada ficou exposto.

## Limites do serviço

Limites oficiais dos dev tunnels, renovados mensalmente e sujeitos a mudança:

| Recurso | Limite |
|---|---|
| Banda | 5 GB por usuário |
| Túneis | 10 por usuário |
| Portas | 10 por túnel |
| Conexões ativas | 1.000 por porta |
| Requisições HTTP | 1.500/min por porta |
| Taxa de transferência | até 20 MB/s por túnel |
| Corpo de requisição HTTP | máx. 16 MB |

Para preview e webhook de desenvolvimento, sobra. Se estourar banda ou taxa, o link começa a falhar — sinal de que o uso passou do temporário e pede deploy de verdade. O port forwarding do VS Code expõe apenas serviços rodando localmente; serviço que só existe numa máquina remota não entra por esse caminho.

## Alternativas (quando o VS Code não basta)

- **ngrok**: agente instalado à parte, exige conta e authtoken (`ngrok config add-authtoken ...`, depois `ngrok http 5173`). Faz sentido quando você precisa de recursos do agente dele (inspeção de tráfego, políticas de autenticação no endpoint, domínio estável da conta) ou está fora do VS Code.
- **Cloudflare Quick Tunnel**: `cloudflared tunnel --url http://localhost:5173` gera URL temporária `trycloudflare.com` sem conta nem domínio; qualquer pessoa com o link acessa (há opção de restringir por e-mail com PIN em versões recentes do `cloudflared`). Bom para um link descartável rápido fora do editor; a URL muda a cada execução e não há garantia de uptime.

A regra de segurança é a mesma nas três: URL pública expõe o serviço local para quem tiver o link.

## Problemas comuns

- **Visitante cai numa tela de login** → a porta está Private. Ou a pessoa entra com a sua conta (não compartilhe credencial!), ou você muda para Public sabendo do risco, ou usa uma alternativa com autenticação própria.
- **Página abre, mas dados não carregam** → o front está chamando API em `localhost` no navegador do visitante. Veja a seção de API local.
- **Link parou de funcionar** → computador dormiu, VS Code fechou, dev server caiu ou limite do serviço estourou. Confira os três primeiros antes de recriar o túnel.
- **Framework bloqueia o host do túnel** → alguns dev servers só aceitam hosts conhecidos (proteção contra DNS rebinding). Libere o domínio `devtunnels.ms` na configuração de hosts permitidos do framework, apenas em desenvolvimento.

## Checklist de segurança

- [ ] Servidor local testado no meu navegador antes de encaminhar
- [ ] Sei exatamente o que a tela e as rotas expostas mostram/permitem
- [ ] Visibilidade Private, salvo motivo concreto para Public
- [ ] Nenhum painel admin, debug, banco ou serviço sem autenticação exposto
- [ ] Sem dados reais de cliente nem segredo acessível pela página/API
- [ ] Link enviado só para quem deve ver, por canal fechado
- [ ] Túnel fechado ao terminar e URL conferida fora do ar

## Referências

- Documentação oficial: Port Forwarding no VS Code (code.visualstudio.com/docs/debugtest/port-forwarding) e Microsoft dev tunnels (learn.microsoft.com/azure/developer/dev-tunnels), incluindo a tabela oficial de limites.
- Relacionada: skill `teste_webapp` — testar o app local com Playwright antes de mostrar o preview para alguém.
