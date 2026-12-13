---
name: governanca-agente-autonomo
description: "Desenha as regras de controle de um agente autônomo em operações de negócio em modo de teste: ciclo curto, entrada só com vantagem mínima, teto por operação, troca de estratégia, auditoria e interrupção automática."
---

# Governança de Agente Autônomo em Operações de Negócio

## Quando usar

- Use esta skill quando o usuário pedir para um agente de IA executar tarefas sozinho em modo de teste, com orçamento e limites.
- Use esta skill quando o usuário pedir para desenhar as regras de controle de um agente que toma decisões repetidas (aprovar, enviar, publicar, acionar ferramentas) sem supervisão humana a cada passo.
- Use esta skill quando o usuário pedir para auditar o que um agente fez, ou para criar um limite de perda e uma interrupção automática.
- Não use esta skill para operar com dinheiro real, para apostar, para mercados de previsão, nem para qualquer operação financeira real. Esta skill é só governança, em modo de teste.

## O que você precisa

- A lista do que o agente pode e não pode fazer, escrita pelo usuário.
- Um orçamento de teste (fictício) e os tetos por operação.
- Um lugar para registrar cada decisão do agente (log de auditoria).
- A confirmação de que tudo roda em modo de teste, sem dinheiro real e sem publicar nada fora do ambiente de teste.

## Regras que nunca mudam

- Modo de teste sempre. Nenhuma ação real sem o OK explícito da pessoa, caso a caso.
- Nunca opere com dinheiro real, nunca aposte, nunca use mercados de previsão. Se o usuário pedir isso, recuse e ofereça a versão de teste.
- Toda ação do agente tem um teto por operação. Sem teto definido, o agente não age.
- Toda decisão fica registrada com o motivo, o valor e o resultado. Sem registro, não há próxima ação.
- Ao bater o limite de perda, o agente para sozinho e avisa. Só a pessoa religa.
- Verifique as regras do Brasil e da plataforma antes de qualquer operação: algumas plataformas restringem residentes no Brasil. Se houver restrição, não contorne.
- Nunca invente número de risco, resultado ou retorno. Se não houver dado, diga que não há dado.

## As 6 peças da estrutura

1. **Ciclo curto:** varrer, decidir, agir, registrar — em ciclos curtos, nunca em uma tacada só.
2. **Entrada só com vantagem mínima:** o agente só age quando o sinal passa de um mínimo pré-definido. Abaixo do mínimo, ele espera.
3. **Dimensionamento com teto por operação:** cada ação usa no máximo uma fração pequena do orçamento de teste, com teto absoluto por operação.
4. **Troca de estratégia:** quando o resultado de uma estratégia cai abaixo do esperado por vários ciclos, o agente troca para a estratégia reserva ou para.
5. **Objetivo de sobrevivência:** o objetivo do agente é continuar operando dentro dos limites, não maximizar ganho em uma ação.
6. **Auditoria contínua:** cada ciclo gera um registro que a pessoa pode ler depois.

## Configuração (uma vez)

- Defina com o usuário: objetivo, o que o agente pode fazer, o que ele nunca faz, orçamento de teste, teto por operação, limite de perda total, limite de perda por dia e a estratégia reserva.
- Defina o mínimo de vantagem para agir e como ele é medido.
- Crie o log de auditoria: data, ação, motivo, valor, resultado, saldo de teste restante.
- Faça um ciclo de teste com valores mínimos e mostre o log antes de ligar o modo contínuo.
- Leia o detalhe completo em references/governanca.md.

## Operar um ciclo

- Varra as oportunidades e descarte as que estão abaixo do mínimo.
- Para cada ação candidata, confira o teto por operação e o saldo de teste.
- Aja só dentro dos tetos, registre tudo e confira o resultado.
- Se o limite de perda for atingido, pare o agente e avise a pessoa.
- Ao fim do ciclo, mostre o resumo: ações, resultado, saldo e se a estratégia continua ou troca.

## Auditoria e interrupção

- Mostre o log quando o usuário pedir.
- Interrupção automática: limite de perda total, limite de perda no dia, erro repetido ou ação fora da lista permitida.
- Só a pessoa religa o agente, depois de revisar o log.

## Fonte

- Guia gratuito de Fabiano Carvalho (Vibehub): "O agente de 50 dólares" — https://guias.vibehub.academy/actyr — usado apenas como referência para a estrutura de governança. O conteúdo de operação com dinheiro real não foi aproveitado.
