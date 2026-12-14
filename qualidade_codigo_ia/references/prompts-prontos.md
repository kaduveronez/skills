# Prompts prontos — qualidade de código gerado por IA

Prompts originais em português, montados a partir dos critérios públicos do Ponytail (DietrichGebert/ponytail, MIT) e da revisão termo-nuclear do Pstack (Lauren Tan; open-pstack, MIT). Use quando as skills originais não estiverem instaladas.

## 1. Revisão termo-nuclear do diff (pré-PR)

```
Faça uma auditoria dura de qualidade de código das mudanças desta branch
contra a branch base, sem mudar comportamento. Não colete notas de
limpeza: procure reestruturações ("code judo") que preservam o
comportamento e deixam a implementação dramaticamente menor, mais
direta e mais fácil de raciocinar.

Critérios inegociáveis:
- Ambição estrutural: se dá para deletar complexidade em vez de
  rearranjar, proponha deletar. Ramos, helpers, modos e camadas que
  podem desaparecer inteiros são o alvo principal.
- Arquivo que cruza 1.000 linhas neste PR sem motivo muito forte:
  sinalize e proponha a extração.
- Condicional ad-hoc ou caso especial espalhado em fluxo alheio é
  problema de design: proponha a abstração/módulo certo.
- "Funciona" não aprova: se a estrutura pode ficar mais limpa com o
  mesmo comportamento, exija a versão limpa.
- Desconfie de abstração fina, wrapper identidade, helper pass-through
  e mecanismo genérico escondendo forma de dados simples.
- Tipos e fronteiras: opcionalidade, any/unknown e cast em excesso
  pedem contrato explícito; fallback silencioso pede fronteira clara.
- Lógica na camada canônica, reusando helpers que já existem.

Saída: achados ordenados por severidade — (1) regressões estruturais,
(2) simplificações dramáticas perdidas, (3) crescimento de espaguete —
cada um com arquivo:linha, o problema em uma frase e a simplificação
proposta. Não aprove só porque o comportamento parece certo.
```

## 2. Passe da escada (Ponytail) em código já escrito

```
Revise este diff como o dev sênior mais preguiçoso da sala: o melhor
código é o que nunca foi escrito. Para cada bloco novo, responda na
ordem e pare na primeira opção que funciona por completo:
1. Precisava existir? O que ninguém pediu pode sair?
2. Já existia no codebase (helper, componente, padrão)?
3. Biblioteca padrão ou recurso da plataforma resolvia?
4. Dependência já instalada resolvia? Dependência nova entrou por
   poucas linhas?
5. Cabe em uma linha legível de relance?
6. É o mínimo que funciona — ou tem abstração, wrapper, opção ou
   config "para depois"?

Nunca proponha cortar validação em fronteira de confiança, tratamento
de erro que evita perda de dados, segurança ou acessibilidade.
Termine com uma ou duas linhas: o que você pularia e qual risco sobra.
```

## 3. Segunda passada do loop (depois de aplicar a primeira)

```
A primeira passada de simplificação já foi aplicada. Revise o diff de
novo procurando só o que a nova forma do código revelou: simplificações
que não eram visíveis antes da limpeza. Se não houver simplificação
estrutural nova — só nitpick de estilo — diga isso explicitamente e
pare; não invente achado para justificar a passada.
```
