# Governança — tabelas e prompts de adaptação

## Tetos (preencha com o usuário antes de ligar o agente)

| Parâmetro | Valor de exemplo (teste) |
| --- | --- |
| Orçamento de teste | 50 (unidades fictícias) |
| Teto por operação | 1 (2% do orçamento) |
| Limite de perda total | 10 (20% do orçamento) |
| Limite de perda por dia | 3 |
| Ciclos ruins antes de trocar de estratégia | 5 |
| Vantagem mínima para agir | Defina como se mede e o número |

Ajuste os números com o usuário. Nunca use valores de exemplo como se fossem recomendação.

## Log de auditoria (uma linha por ação)

| Campo | O que registrar |
| --- | --- |
| Data e hora | Quando a ação aconteceu |
| Ação | O que o agente fez |
| Motivo | Por que agiu (sinal e vantagem medida) |
| Valor | Quanto foi usado, em unidades de teste |
| Resultado | O que aconteceu depois |
| Saldo de teste restante | Quanto sobrou do orçamento |

## Interrupção automática — pare quando

- O limite de perda total for atingido.
- O limite de perda do dia for atingido.
- A mesma ação falhar 3 vezes seguidas.
- O agente tentar uma ação fora da lista permitida.
- O saldo de teste chegar a zero.

## Prompts para adaptar a governança a uma operação de negócio (modo de teste)

Use estes prompts com o usuário para preencher a configuração, um de cada vez:

1. "Liste tudo o que este agente pode fazer sozinho e tudo o que ele nunca faz, sem exceção."
2. "Qual é o orçamento de teste desta operação e qual é o teto máximo de uma única ação?"
3. "Como medimos se vale a pena agir? Qual é a vantagem mínima para o agente entrar?"
4. "Qual é o limite de perda total e o limite de perda por dia que desligam o agente sozinho?"
5. "Se a estratégia atual parar de funcionar, qual é a estratégia reserva? E depois de quantos ciclos ruins trocamos?"
6. "O que precisa aparecer no log de auditoria para você confiar no que o agente fez?"
7. "Existe alguma regra do Brasil ou da plataforma que restringe esta operação para residentes no Brasil? Se sim, como respeitamos isso?"
