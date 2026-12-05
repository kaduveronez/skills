# Comandos da ferramenta

Fonte: projeto Minha Nota Fiscal, de João Lucas (@jltardim), em https://github.com/jltardim/minha-nota-fiscal. A ferramenta é `node ferramentas/nfse.mjs`, na pasta clonada em `~/minha-nota-fiscal`.

## Comandos

- `verificar` — confere o cadastro, o certificado e se a cidade aceita o Emissor Nacional.

- `previa <pedido.json>` — monta a nota, confere com o modelo oficial e mostra o resumo, sem enviar.

- `emitir <id> --confirmo` — envia ao governo, só depois do OK, e gera o PDF.

- `consultar <id>` — pergunta ao governo como a nota está.

- `pdf <id>` — refaz o PDF da nota.

- `listar` — mostra todas as notas e a situação de cada uma.

- `cancelar <id> --motivo "<texto>" --codigo 1|2|9 --confirmo` — cancela, só com OK. Código 1 para erro na emissão, 2 para serviço não prestado e 9 para outros.

- `cnpj <cnpj>` — consulta pública dos dados da empresa.

- `cidade <nome> <UF>` — acha o código IBGE da cidade.

- `servico <palavras>` — acha o código do serviço.

- `cep <cep>` — acha o código IBGE da cidade pelo CEP.

- `certificado` — confere o CNPJ e a validade do certificado.

- `guardar-senha` — abre a janela do sistema para guardar a senha do certificado no cofre do computador.

## Pedido de nota

- Grave em `notas/pedidos/<nome>.json` com serviço (apelido cadastrado), descrição, valor, competência e tomador.

- O tomador tem documento, nome e e-mail opcional, com endereço opcional.

- Sem competência, vale o dia de hoje. `municipioPrestacao` só quando o serviço foi prestado em outra cidade.

## Erros e casos de borda

- Cidade não aderente no ambiente de testes: o ambiente não tem todas as cidades e pode recusar com E0039 o que a produção aceita.

- E0039 com empresa do Simples: proponha uma nota real de R$ 1,00 em produção para a própria pessoa, cancelada logo depois, só com OK explícito para os dois passos.

- BLOQUEIO: a empresa está fora do Simples e a cidade não aceita o Emissor Nacional. A nota tem que sair pelo sistema da prefeitura.

- ATENÇÃO (ME/EPP em cidade marcada como não aderente): na produção, a ME/EPP do Simples emite pelo nacional mesmo assim, por causa da Resolução CGSN 189/2026.

- Inscrição municipal vazia por padrão. Só preencha se o governo recusar com o erro E0116.

- Nunca emita a mesma nota em dois lugares. A ferramenta não enxerga notas feitas no portal ou pelo contador.
