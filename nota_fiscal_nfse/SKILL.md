---
name: nota-fiscal-nfse
description: "Emite nota fiscal de serviço (NFS-e) pelo Sistema Nacional (Emissor Nacional) direto na API oficial do governo, com o certificado digital A1 da empresa e aprovação antes de cada envio."
---

# Nota Fiscal de Serviço (NFS-e) pelo Emissor Nacional

## Quando usar

- Use esta skill quando o usuário pedir para configurar a emissão de notas fiscais de serviço da empresa dele.

- Use esta skill quando o usuário pedir para emitir uma nota, como "faz a nota do cliente X" ou "emite a nota de consultoria de novembro".

- Use esta skill quando o usuário pedir para consultar uma nota, baixar o PDF ou cancelar uma nota.

- Use esta skill quando chegar um pedido de nota por e-mail e o usuário pedir para ver se tem pedido.

- Não use esta skill para empresa fora do Simples Nacional, ISS retido, cliente no exterior, obra, evento ou substituição de nota.

## O que você precisa

- Use o repositório Minha Nota Fiscal, de João Lucas, em https://github.com/jltardim/minha-nota-fiscal, com a ferramenta pronta em `ferramentas/nfse.mjs`.

- Use o Claude Code ou o Codex, com Node.js 20 ou mais recente.

- Peça o certificado digital A1 da empresa (e-CNPJ, arquivo `.pfx` ou `.p12`) e a senha dele.

- Peça uma nota antiga do Emissor Nacional para tirar dela o código do serviço e o NBS.

- Confirme com o contador a alíquota aproximada do Simples, o regime e o código do serviço.

## Regras que nunca mudam

- Nada é emitido sem o OK explícito da pessoa no resumo da prévia. "Pode", "ok", "aprovado" e "emite" valem.

- Nunca peça a senha do certificado no chat. Ela entra por uma janela do próprio sistema e fica no cofre do computador.

- Nunca abra, copie para fora, envie ou faça commit de `certificado/`, `empresa.json` ou `notas/`.

- Nunca invente dado fiscal: valor, alíquota, código de serviço, regime, CNPJ ou endereço. Se não souber, pergunte.

- Comece sempre no ambiente de testes. Produção só quando a pessoa pedir, depois de uma nota de teste dar certo.

- Não altere a ferramenta para fazer uma nota passar. Se o governo recusar, mostre o erro e a dica.

## Configuração (uma vez)

- Confira o Node com `node --version` e clone o repositório em `~/minha-nota-fiscal`, fora da Mesa, de pastas sincronizadas e de nuvem.

- Peça o CNPJ, consulte os dados públicos e preencha razão social e município. A cidade do emitente é sempre a do endereço do CNPJ.

- Pergunte o regime: MEI, Simples Nacional (ME/EPP) ou fora do Simples. Fora do Simples, esta versão ainda não emite.

- Pergunte o que a empresa vende e cadastre cada serviço com apelido, código de 6 dígitos, NBS de 9 dígitos e descrição padrão.

- Peça para colocar o `.pfx` em `certificado/` com o nome `empresa.pfx` e guarde a senha pela janela do sistema.

- Grave o `empresa.json` com ambiente de testes e série 1, rode `verificar` e confira se a cidade aceita o Emissor Nacional.

- Faça uma nota de teste de valor pequeno para a própria pessoa e mostre o PDF antes de ligar a produção.

- Leia o detalhe completo em references/comandos.md.

## Emitir uma nota

- Junte os dados: cliente, serviço, descrição, valor, dia do serviço e cidade onde o serviço foi prestado.

- Pergunte só o que faltar e pergunte antes se a nota já não foi emitida por outro caminho, porque a ferramenta não enxerga notas feitas fora dela.

- Grave o pedido em `notas/pedidos/<nome>.json` e rode a prévia.

- Mostre o resumo inteiro como saiu e pergunte se confere e se pode emitir.

- Só com o OK, emita. Depois passe o número da NFS-e e o caminho do PDF.

- Se o governo recusar, mostre o erro e a dica, corrija só o que a dica pede e faça uma nova prévia.

- Se o governo não responder, espere alguns minutos e emita de novo, sem emitir pelo portal enquanto isso.

## Consultar, PDF e cancelar

- Liste as notas e a situação de cada uma quando o usuário pedir.

- Consulte uma nota pelo número e refaça o PDF quando o usuário pedir.

- Cancele só com o OK explícito, com motivo de 15 a 255 letras e o código certo. O prazo para cancelar depende da prefeitura.

- Lembre que o documento fiscal é o XML e que o PDF é gerado a partir dele, com QR code para a consulta pública.

## Pedidos que chegam por e-mail

- Procure e-mails recentes com pedido de nota e extraia os dados de cada um.

- Faça a prévia de cada um e mostre os resumos.

- Espere o OK de cada um antes de emitir. A rotina só prepara e cada emissão depende do OK da pessoa.

## O que esta skill não faz

- Não emite para empresa fora do Simples Nacional, porque a nota já exige IBS/CBS.

- Não trata ISS retido pelo cliente, deduções, descontos e tributos federais destacados.

- Não atende cliente no exterior, obra, evento e substituição de nota.

- Nesses casos, a nota sai pelo portal do Emissor Nacional.

## Fonte

- Projeto Minha Nota Fiscal, de João Lucas (@jltardim), em https://github.com/jltardim/minha-nota-fiscal, com a skill original em `.agents/skills/nota-fiscal` e `.claude/skills/nota-fiscal`.

- Esta skill é uma adaptação daquele projeto para o formato deste repositório, em português e com o mesmo fluxo de aprovação.

- A responsabilidade pelas notas é de quem as emite. Confirme a configuração fiscal com o contador.

## Conectores disponíveis

- Use `muse.connector_search` para encontrar outros conectores e `muse.skill_search` para encontrar skills relacionadas.

- Se nada aqui servir, procure na web uma API ou um servidor MCP mantido e configure com [Conectores Personalizados e MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), ou crie um conector personalizado.

## Sites

- [Minha Nota Fiscal](https://github.com/jltardim/minha-nota-fiscal) para o repositório com a ferramenta, a skill original e o prompt inicial.

- [Emissor Nacional](https://www.nfse.gov.br/EmissorNacional) para emitir pelo portal quando esta skill não atender.

- [Documentação técnica do gov.br](https://www.gov.br/nfse/pt-br/biblioteca/documentacao-tecnica/documentacao-atual) para a documentação oficial do Sistema Nacional NFS-e.
