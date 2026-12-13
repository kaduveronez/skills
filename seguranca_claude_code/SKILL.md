---
name: seguranca-claude-code
description: "Instala o plugin oficial Claude Security no Claude Code e escaneia as mudanças do branch e a base inteira em busca de vulnerabilidades, com relatório por achado e patches revisados pelos 3 selos — nada é aplicado ou commitado sem revisão."
---

# Segurança no Claude Code — Claude Security

## Quando usar

- Use esta skill quando o usuário pedir para verificar a segurança de um código antes de ir para produção.
- Use esta skill quando o usuário pedir para escanear as mudanças de um branch antes de abrir ou aprovar um pull request.
- Use esta skill quando o usuário pedir um escaneamento completo da base de código em busca de vulnerabilidades.
- Use esta skill quando o usuário pedir para corrigir um achado de segurança com patch revisado.
- Não use esta skill para escanear código que o usuário não possui nem tem permissão para testar.
- Não use esta skill como aprovação automática de deploy: o escaneamento é um olhar a mais, e uma pessoa decide se o código vai para produção.

## O que você precisa

- Claude Code instalado e funcionando.
- Um repositório aberto no terminal, de preferência com Git (o escaneamento de mudanças e a geração de patches exigem Git; o escaneamento completo funciona em qualquer diretório).
- Um plano pago do Claude Code, acesso à API da Anthropic ou um provedor terceirizado — o escaneamento usa fluxos dinâmicos para orquestrar os agentes. No plano Pro, ative os fluxos dinâmicos na linha "Dynamic workflows" do `/config`.
- Python 3.9 ou superior disponível no `PATH` como `python3` (confira com `python3 --version`). A ferramenta do plugin usa só a biblioteca padrão do Python; nada é instalado.
- Linux, macOS ou Windows.

## Regras que nunca mudam

- Escaneie só código que você possui ou tem permissão para testar.
- Nada é aplicado sozinho e nada é commitado ou enviado sem revisão: o patch é um arquivo para você ler, e aplicar é uma decisão sua.
- Leia cada patch um a um antes de aplicar. Um patch por pull request, para cada um ser revisado e testado sozinho.
- Rode `git status` ao fim de um trabalho de patches: o agente pode editar arquivos seus por engano, e o relatório do escaneamento é a única mudança que o escaneamento faz no checkout.
- Não invente comandos, nomes de marketplace ou custos. Se um comando não estiver nesta skill, confira na documentação oficial antes de usá-lo.
- O escaneamento não é determinístico: dois escaneamentos do mesmo código podem trazer achados diferentes. Escaneie com regularidade.

## O que é o plugin

- O plugin oficial de segurança da Anthropic para o Claude Code é o `claude-security`, publicado no marketplace oficial `claude-plugins-official`.
- Ele roda um escaneamento de vulnerabilidades com vários agentes dentro de uma sessão do Claude Code, no seu terminal, usando os modelos aos quais você já tem acesso no Claude Code.
- O escaneamento segue seis fases: inventário, modelo de ameaças, pesquisa, varredura, painel e adversarial. Cada achado só entra no relatório depois de passar por agentes verificadores independentes, que tentam refutar o achado.
- Ele é diferente das outras ferramentas de segurança do Claude Code: o plugin de orientação de segurança revisa o código enquanto o Claude escreve, e a Revisão de Código (Code Review) revisa pull requests. O Claude Security escaneia a base inteira ou um conjunto de mudanças e transforma os achados escolhidos em patches.
- O plugin expõe um único comando, `/claude-security`, que abre um menu de trabalhos.

## Instalação (sequência confirmada)

Faça dentro de uma sessão ativa do Claude Code, nesta ordem:

1. `claude` — abra o Claude Code no diretório do repositório.
2. `/plugin install claude-security@claude-plugins-official` — instala o plugin a partir do marketplace oficial da Anthropic. O comando abre os detalhes do plugin, onde você escolhe o escopo da instalação. Escolha o escopo de usuário para ter o plugin em todos os projetos.
3. `/reload-plugins` — obrigatório. Sem ele, o plugin não é ativado na sessão atual.
4. Verifique antes de confiar: rode `/claude-security` e confirme que aparecem o banner e o menu de trabalhos.

A instalação do plugin não tem custo. Os escaneamentos contam no uso do seu plano — um escaneamento da base inteira pode custar muitos tokens, e o custo cresce com o tamanho do repositório, o esforço do escaneamento e o modelo.

Se a instalação falhar, combine a mensagem com a solução:

- `Marketplace "claude-plugins-official" not found`: adicione o marketplace com `/plugin marketplace add anthropics/claude-plugins-official` e tente de novo.
- `Plugin "claude-security" not found in marketplace "claude-plugins-official"`: o catálogo local do marketplace pode estar desatualizado. Atualize com `/plugin marketplace update claude-plugins-official` e tente de novo.

Para remover o plugin, desinstale no menu `/plugin` ou rode no terminal `claude plugin uninstall claude-security`. Para atualizar, veja a opção de atualização de plugins no Claude Code — o Claude Code também atualiza o plugin sozinho, a menos que a atualização automática esteja desligada. Se um comando ou opção não funcionar, confira se você tem a versão 0.13.1 ou posterior do plugin.

## Ativação do modo automático

- O plugin funciona melhor no modo automático, que deixa o escaneamento avançar sem um pedido de permissão a cada passo. Ative o modo automático antes de começar o escaneamento.
- Se o escaneamento parar antes de escrever o relatório, dá para continuar, a menos que a sessão diga que as salvaguardas pararam um dos agentes do escaneamento. Nesse caso, comece um escaneamento novo. Para continuar, deixe o checkout e o diretório `CLAUDE-SECURITY-<timestamp>/` do escaneamento sem mudanças e rode `/claude-security continue the scan` na mesma sessão (se você fechou a sessão, reabra ela antes).

## Scan das mudanças — primeiro

Escaneie as mudanças do branch atual antes de olhar a base inteira. É o escaneamento mais rápido e o mais útil no dia a dia, por exemplo antes de um merge.

1. Antes do escaneamento de mudanças, faça commit das edições que você quer escanear e guarde o resto com `git stash -u`. O escaneamento completo, que lê a árvore de trabalho, é a alternativa quando você não quer fazer commit nem stash.
2. No prompt do Claude Code, rode `/claude-security` e escolha escanear as mudanças, ou peça direto:
   - Branch atual: `/claude-security scan my branch`
   - Um pull request aberto: faça checkout do branch dele (`git checkout feature-auth`) e rode `/claude-security scan my branch`
   - Um commit específico: faça checkout do commit (`git checkout abc1234`) e rode `/claude-security scan commit abc1234`
3. Para um escaneamento de mudanças mais profundo, troque o esforço por `--change-scan-effort high`, por exemplo `/claude-security scan my branch --change-scan-effort high`. Mais agentes leem a mudança, então demora mais e custa várias vezes mais. O relatório também lista vulnerabilidades mais antigas que a mudança.

## Scan da base inteira — depois

Depois de escanear as mudanças, escaneie a base inteira para o panorama completo.

1. No prompt do Claude Code, rode `/claude-security` e escolha escanear a base de código, ou peça em linguagem comum, por exemplo "escaneie o repositório inteiro com o plugin Claude Security".
2. Em repositórios grandes, escaneie uma área por vez em vez da árvore inteira. Escolha um dos escopos focados que o plugin oferece, como a camada de API ou o código de autenticação — a execução se ajusta ao que você escolher. A seção de cobertura do relatório diz o que foi e o que não foi examinado. Rode outro escaneamento em outra área quando quiser.
3. Escolha o esforço do escaneamento: `low` é uma primeira olhada rápida (pula o mapa de arquitetura no escaneamento da base); `medium` é o padrão; `high` é o `medium` com mais busca por vulnerabilidades no mesmo código. Peça o esforço na hora, por exemplo `/claude-security scan my public API code at high` ou `/claude-security scan my branch at high`. Se um escaneamento de um repositório grande achar menos do que você esperava, escolha `high`, escaneie de novo, ou faça os dois.
4. Para gastar menos, escaneie uma área menor, escolha `low`, ou troque o modelo antes de começar (com `/model`).

Você também pode dar contexto ao escaneamento: indique até 10 arquivos da pasta que você escaneia ou escreva suas próprias notas, no pedido ou quando o escaneamento perguntar. Dê só notas e arquivos atualizados e confiáveis, porque uma afirmação errada pode esconder uma vulnerabilidade. Mantenha o README e o `SECURITY.md` atualizados, porque o escaneamento pesa o que eles dizem sobre usuários confiáveis e comportamento esperado.

## Leitura do relatório

Depois de um escaneamento na sua sessão, os resultados ficam num diretório com data e hora, `CLAUDE-SECURITY-<timestamp>/`, na pasta onde você iniciou o Claude Code:

- `CLAUDE-SECURITY-RESULTS.md` — o relatório, com o ID de cada achado (por exemplo `F1`), o impacto, o cenário de exploração, a severidade, a confiança e a recomendação.
- `CLAUDE-SECURITY-RESULTS.jsonl` — os mesmos achados em formato legível por máquina, um objeto JSON por linha.
- `CLAUDE-SECURITY-RESULTS.sarif` — os mesmos achados em SARIF 2.1.0, para o GitHub code scanning e outras ferramentas que leem o padrão. O escaneamento classifica os achados nas categorias de fraqueza CWE.
- `CLAUDE-SECURITY-REVISION-<commit>.json` — o carimbo da revisão, registrando qual commit foi escaneado, com qual esforço, se mudanças sem commit fizeram parte da árvore escaneada e quão verificada foi a execução. Um escaneamento fora de controle de versão carimba `UNVERSIONED` no lugar do commit.

Esse diretório é a única mudança que um escaneamento faz no seu checkout, e ele traz o próprio `.gitignore`, para um `git add` distraído não levar o relatório para um commit. Algumas ferramentas de empacotamento e deploy não leem esse arquivo — mova os diretórios de relatório para fora enquanto empacota ou publica. Para manter um relatório no histórico como trilha de auditoria, apague aquele `.gitignore` e faça commit do diretório.

Leia o relatório achado por achado: cada um traz o impacto, como a vulnerabilidade poderia ser explorada, a severidade e a confiança. Comece pelos de maior severidade e confiança.

## Fluxo de patches — os 3 selos

Nada é aplicado sozinho. O fluxo é:

1. Comece escolhendo **Suggest patches** no menu do `/claude-security`, ou peça em linguagem comum, por exemplo "corrija o achado F3", e escolha quais achados do relatório corrigir.
2. Cada patch é rascunhado numa cópia de trabalho do seu repositório. Antes da entrega, um agente independente daquele que escreveu o patch revisa o patch. Ele roda os testes do projeto quando consegue e lê o diff por conta própria, procurando qualquer coisa nova que o patch possa introduzir. Essa revisão precisa atestar 3 selos:
   - **Alvo específico** — o patch resolve o achado dele, e só ele.
   - **Sem nova vulnerabilidade** — o patch não introduz nenhuma vulnerabilidade nova.
   - **Sem mudança de comportamento** — o patch deixa o comportamento inalterado fora da correção.
3. Quando a revisão não consegue atestar os 3 selos, o plugin escreve uma nota curta explicando o porquê, em vez de um patch.
4. Os patches vão para a pasta `patches/` do relatório, um `F<n>.patch` por achado corrigido, com uma nota ao lado (`F<n>.md`) explicando a mudança. Leia a nota antes de aplicar: ela traz o comando exato, como `git apply`.
5. Aplique cada patch no seu próprio pull request, para cada um ser revisado e testado sozinho. Você pode pedir ao Claude para aplicar um e abrir um pull request, ou aplicar do terminal, na raiz do repositório. Se o `git apply` recusar um patch, leia a nota dele.
6. Rode `git status` ao fim do trabalho de patches e confira que nada além do esperado mudou.

Você também pode gerar patches a partir de um relatório mais antigo, desde que o commit escaneado esteja no seu histórico atual. Se não estiver, faça o escaneamento novo que o plugin oferece.

## Ordem recomendada — o hábito

1. Escaneie as mudanças do branch atual.
2. Escaneie a base inteira.
3. Leia os patches um a um.
4. Verifique antes de ir para produção — e repita o hábito a cada mudança relevante, não só antes do lançamento.

## A lição central

O valor está no agente que avalia o código, não só no que o produz. Gerar código ficou barato; o gargalo passou a ser saber se o código é seguro. O escaneamento com agentes independentes que tentam refutar cada achado é o que torna o relatório curto e digno de leitura — e é isso que transforma a verificação de segurança num hábito, em vez de um evento antes do lançamento.

## Custos

- A instalação do plugin não tem custo.
- Cada escaneamento conta no uso do seu plano (ou da conta dona da credencial do modelo, no GitHub Actions). Um escaneamento da base inteira pode custar muitos tokens, e o custo cresce com o tamanho do repositório, o esforço do escaneamento e o modelo.
- Para gastar menos: escaneie uma área menor, escolha o esforço `low`, ou troque o modelo antes de começar.

## O que foi confirmado e o que precisa de revisão

Confirmado por esta skill, contra a documentação pública oficial da Anthropic (code.claude.com/docs/en/claude-security):

- A identidade do plugin (`claude-security@claude-plugins-official`), os pré-requisitos (plano pago ou API, fluxos dinâmicos, Python 3.9+, Git) e a sequência de instalação em 2 comandos mais `/reload-plugins`.
- O comando `/claude-security` e o menu de trabalhos, o modo automático, o escaneamento de mudanças (`scan my branch`, `scan commit`) e o escaneamento da base inteira, com os esforços `low`, `medium` e `high`.
- Os arquivos do relatório (`CLAUDE-SECURITY-RESULTS.md`, `.jsonl`, `.sarif`, carimbo de revisão) e o fluxo de patches com os 3 selos de revisão e a regra de nunca aplicar automaticamente.

A estrutura do passo a passo (instalação em poucos minutos, modo automático, mudanças antes da base inteira, patches lidos um a um, hábito antes da produção) vem do guia de origem, "Claude Security — o passo a passo", de Edu Cavalcanti, lido no navegador a partir da DM dele. O texto completo do guia fica num Google Doc cuja leitura por página só alcançou o título nesta execução, então esta skill não reproduz o texto do guia nem inventa os passos dele — ela abstrai a estrutura do resumo do navegador e confirma cada comando na documentação oficial. Se você tiver o texto completo do guia, confira os passos contra esta skill e atualize a seção "Instalação" e o fluxo de escaneamentos.

## Fontes

- Guia de Edu Cavalcanti (@eduardocavalcanti): "Claude Security — o passo a passo" — https://docs.google.com/document/d/1D19bj21g069IcFVsrZ54mLoYB7P3d3rL-JDQ0fxtNy4/view (lido no navegador a partir da DM; a leitura por página do documento só alcançou o título, por isso a skill usa o resumo do navegador e não reproduz o texto do guia).
- Documentação oficial do Claude Code sobre o plugin Claude Security (Anthropic, code.claude.com/docs/en/claude-security): pré-requisitos, instalação, escaneamentos, relatório, patches e triagem.
