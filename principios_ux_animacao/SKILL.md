---
name: principios-ux-animacao
description: "Constrói ou revisa interfaces com 58 princípios de UX e animação em 3 partes (motion de UI, princípios de UI e mais princípios de UI), cada um com tempos, easings e medidas para aplicar direto, a partir das skills de Ken (kenisbuilding.com/resources)."
---

# Princípios de UX e Animação — 58 regras com números

> Fonte: "58 principles of UX & animation", de Ken (@bendoescareer), em https://kenisbuilding.com/resources — 3 skills para Claude Code (`ux-motion`, `ui-principles` e `ui-principles-3`), sintetizadas aqui em português. Licença não informada na página de origem. O reel "19 Principles of UX & Animation (In under 20 seconds)" destaca 19 destes 58 princípios — veja o mapa no fim.

## Quando usar

- Use esta skill quando for construir ou revisar qualquer interface que se move ou que as pessoas clicam, arrastam, digitam ou esperam: animações, transições, hover e press, menus, modais, toasts, arrastar e soltar, formulários, carrosséis, telas de espera e fluxos de exclusão.
- Use esta skill antes de escrever o código de animação: cada princípio traz um número para aplicar direto (duração, easing, tamanho ou limite).
- A maioria das telas precisa de quatro ou cinco princípios, não dos 58. Escolha os que cabem no momento.

## Como usar

- **Ao construir:** aplique as regras em silêncio e mencione as decisões importantes em uma linha cada.
- **Ao revisar:** liste cada problema com o princípio que ele quebra, onde acontece e a correção.
- **Regra geral para todo movimento:** respeite `prefers-reduced-motion` — troque movimento por fade rápido ou por nenhum movimento.

## Parte 1 — Motion de UI: 20 princípios

### 1. Squash and stretch (achatar e esticar)

Achatar num eixo e esticar no outro no impacto dá peso ao movimento. Use escala de ~1,1 num eixo e 0,9 no outro, mantendo a área, em 80 a 150 ms. Vale para elementos físicos e lúdicos (toggle, botão de curtir, card arrastável). Nunca achate texto, números ou dados.

### 2. Anticipation (antecipação)

Um pequeno movimento no sentido contrário antes da ação principal, como agachar antes de pular: o botão de enviar recua antes de voar, o card afunda antes de ser jogado fora. O preparo dura 60 a 200 ms e percorre cerca de 5 a 25% do movimento principal. Reserve para lançamentos e movimentos grandes; um botão comum não precisa.

### 3. Stagger (cascata)

Traga listas em cascata, um item após o outro, em vez de tudo de uma vez: 30 a 60 ms entre itens, com a cascata inteira em até ~300 ms. Depois dos 6 a 8 primeiros itens, mostre o resto junto, para listas longas não fazerem ninguém esperar.

### 4. Follow through (continuidade)

As partes continuam se movendo depois que o corpo principal para, e então assentam. Deixe os filhos atrasarem o pai em 20 a 60 ms, ou use um spring com leve overshoot (damping por volta de 0,7 a 0,85). Bom para folhas, cards com avatar e qualquer coisa com partes soltas.

### 5. Slow in, slow out (acelerar e desacelerar)

Nada na vida real se move em velocidade constante. Entrada: ease-out (`cubic-bezier(0.16, 1, 0.3, 1)`). Saída: ease-in (`cubic-bezier(0.7, 0, 0.84, 0)`). Deslocamento de um ponto a outro na tela: ease-in-out (`cubic-bezier(0.65, 0, 0.35, 1)`). Linear só para spinners, barras de progresso e letreiros.

### 6. Moving in arcs (trajetos em arco)

O que viaja na diagonal deve curvar: anime x e y com easings diferentes e o caminho se curva sozinho. Diagonais retas parecem mecânicas. Movimentos curtos, abaixo de ~40 px, podem ficar retos.

### 7. Secondary action (ação secundária)

Um movimento pequeno que apoia o principal: o coração preenche enquanto o contador sobe, o check se desenha enquanto o botão fica verde. Acontece junto ou logo depois, sempre menor e mais discreto que a ação principal. Se competir por atenção, corte.

### 8. Snappy timing (tempo ágil)

A duração define a sensação. Micro-feedback como hover e pressão: 100 a 150 ms. Transições comuns de UI: 150 a 300 ms. Painéis grandes e telas cheias: até ~400 ms. Acima de 500 ms parece lento, salvo um momento único como o onboarding.

### 9. Exaggerated feedback (feedback exagerado)

Passe do real para o momento marcar: um like pode estourar a 1,2x antes de assentar; uma senha errada pode balançar 3 vezes em ~300 ms. Curto, e só nos momentos que importam. Se tudo for exagerado, nada se destaca.

### 10. Solid drawing in 3D (volume em 3D)

Dê profundidade ao que é plano: sombras em camadas, um destaque de luz nas bordas superiores e pequenas inclinações de perspectiva (rotateX ou rotateY até ~10 a 15 graus, com `perspective` por volta de 800 a 1200 px). Cards que inclinam na direção do cursor e botões que afundam na página usam este princípio.

### 11. Origin awareness (consciência de origem)

As coisas devem crescer a partir do que foi clicado: ajuste o `transform-origin` no gatilho — dropdown cresce do botão, popover da âncora, modal do card que o abriu. Escalar a partir do centro da tela quebra a ligação entre causa e efeito.

### 12. Fitts's law (lei de Fitts)

Alvos maiores e mais próximos são mais rápidos de acertar. Área de toque mínima de 44×44 pt (Apple) ou 48×48 dp (Material), mesmo quando o ícone visível é menor — aumente a área de acerto, não o ícone. Coloque as ações frequentes perto de onde o ponteiro ou o polegar já está. No desktop, bordas e cantos da tela são os alvos mais fáceis de todos.

### 13. Rubber banding (efeito elástico)

Quando alguém arrasta além da borda, estique em vez de bater num muro: o conteúdo se move por uma fração decrescente do arrasto e volta com spring ao soltar. Um muro rígido parece quebrado; a resistência avisa que se chegou ao fim.

### 14. Hick's law (lei de Hick)

Mais opções significam decisões mais lentas. Corte opções, agrupe o resto e esconda o avançado atrás de "Mais" ou de um segundo passo. Quando uma opção é a certa para a maioria, marque-a como recomendada.

### 15. Von Restorff (efeito Von Restorff)

O que destoa é lembrado. Dê à ação principal ou ao plano recomendado uma cor, um tamanho ou um tratamento diferente de tudo ao redor. Só uma coisa por tela recebe o destaque — dois itens destacados se anulam.

### 16. Doherty threshold (limiar de Doherty)

Responda em até 400 ms ou parece lento, e mostre algum feedback em até 100 ms. Se o trabalho real demora, atualize a UI na hora (atualizações otimistas), mostre um skeleton ou mostre progresso. Nunca deixe um clique sem resposta visível.

### 17. Interruptible motion (movimento interrompível)

Deixe o usuário mudar de ideia no meio da animação: anime a partir do valor atual, não do começo, e nunca bloqueie a entrada enquanto algo se move. Transições CSS e springs retomam o movimento suavemente; animações keyframe recomeçam do início, então evite-as em qualquer coisa que o usuário possa reverter, como menus, gavetas e toggles.

### 18. Fast closing (fechamento rápido)

Feche mais rápido do que abre. Ao abrir, o movimento mostra de onde veio; ao fechar, o usuário já terminou, então saia do caminho. Faça as saídas com metade a um terço da entrada: abrir em 250 ms com ease-out, fechar em 100 a 150 ms com ease-in.

### 19. Peak-end rule (regra do pico e do fim)

As pessoas julgam uma experiência pelo melhor ou pior momento e pelo fim. Dê ao fim de um fluxo um momento de verdade: um check que se desenha, uma animação curta de sucesso ou um resumo claro. Encontre também o passo mais frustrante e corrija-o primeiro, porque é dele que as pessoas lembram.

### 20. Frequency of use (frequência de uso)

Quanto mais algo é usado, menos ele deve animar. Uma paleta de comandos aberta 50 vezes por dia deve aparecer quase na hora, sem floreio. Onboarding, primeiro sucesso e celebrações raras podem gastar mais tempo e mais movimento. Respeite sempre o `prefers-reduced-motion`.

### Checklist rápido — parte 1

- Toda animação tem um motivo (feedback, orientação ou ênfase)?
- As durações estão dentro das faixas acima, e o fechamento é mais rápido que a abertura?
- Todo popover, menu e modal cresce a partir do gatilho?
- O usuário pode interromper ou reverter tudo o que se move?
- A UI responde em até 100 ms a cada clique e toque?
- Continua funcionando com `prefers-reduced-motion` ligado?

## Parte 2 — Princípios de UI: 19 princípios

### 21. Visual stability (estabilidade visual)

Não deixe nada pular enquanto o usuário mira. Reserve o espaço para o que carrega tarde (imagens, banners, anúncios, embeds) com largura e altura fixas, `aspect-ratio` ou `min-height`, e coloque o conteúdo nesse espaço quando ele chegar. Nunca insira conteúdo acima do que o usuário está prestes a tocar. Anime com `transform` e `opacity`, pois mudar `top`, `height` ou `margin` empurra o layout. O Google considera um Cumulative Layout Shift de até 0,1 bom e acima de 0,25 ruim.

### 22. Shared element transition (transição de elemento compartilhado)

A coisa tocada deve crescer até a próxima tela. Mova os limites e o raio de canto do card até o lugar dele na página nova, de modo que exista uma só cópia da imagem o caminho todo. Reenquadre a imagem a cada frame com `object-fit: cover` para ela nunca esticar. Um zoom de tela cheia pode durar 400 a 500 ms com um ease-out forte (`cubic-bezier(0.32, 0.72, 0, 1)`). Fechar reverte o movimento de volta ao mesmo card. Use a View Transitions API (`view-transition-name`), o `layoutId` do Motion ou a transição de zoom do iOS 18. Com `prefers-reduced-motion`, faça crossfade.

### 23. Chunking (agrupamento)

Quebre números longos em grupos. Números de cartão vão em 4 4 4 4 (Amex é 4 6 5), telefones seguem o formato local e códigos vão em grupos de 3 ou 4. Insira os espaços automaticamente ao digitar, sem mover o que já foi digitado, mantenha o cursor onde deve estar, aceite números colados com ou sem espaços e remova os espaços antes de validar. Use `font-variant-numeric: tabular-nums` para os dígitos se alinharem.

### 24. Direct manipulation (manipulação direta)

O que você arrasta fica debaixo do dedo. Enquanto o ponteiro está pressionado, mova o elemento exatamente pela variação do ponteiro a cada frame, 1 para 1, sem easing, spring ou interpolação no meio. Mantenha o ponto agarrado sob o ponteiro, em vez de centralizar o elemento nele. Use pointer events com `setPointerCapture` e mova com `transform`. Springs e inércia só começam depois de soltar, a partir da velocidade de soltura. Todo arrastar precisa de uma alternativa por toque único ou teclado (WCAG 2.2, 2.5.7).

### 25. User control and freedom (controle e liberdade do usuário)

Não pergunte "tem certeza?" para o que pode ser desfeito. Faça a ação na hora e mostre um Desfazer num snackbar, com uma ação e tempo de 4 a 10 segundos (Material). Mantenha a exclusão real pendente até o snackbar sumir, para o Desfazer funcionar de verdade. Guarde os diálogos de confirmação para o que não pode ser desfeito, como excluir uma conta ou enviar dinheiro, e nomeie a ação no botão ("Excluir 3 arquivos") em vez de "OK". As pessoas clicam sem ler confirmações que veem o tempo todo.

### 26. Odometer effect (efeito odômetro)

Quando um número muda diante dos olhos, role os dígitos para mostrar a direção da mudança. Dê a cada dígito sua própria coluna de largura fixa com `overflow: hidden`, use figuras tabulares para nada tremer e role só os dígitos que mudaram: para cima quando o valor sobe, para baixo quando cai. Cerca de 300 ms por dígito com leve overshoot de spring, começando pelo dígito da direita com ~30 ms de intervalo. Pule o efeito em tabelas que atualizam sem parar, e troque o número direto com `prefers-reduced-motion`.

### 27. Menu aim (mira de menu)

Quando o cursor corta na diagonal da linha do menu para o submenu, ele cruza outras linhas. Não troque o submenu enquanto o cursor estiver dentro do triângulo entre a ponta e os cantos próximos do submenu. Se o cursor parar ou sair do triângulo, troque após um curto atraso (o menu-aim de Ben Kamens usa 300 ms). O `safePolygon` do Floating UI resolve isso para menus de hover. No toque não há hover: o submenu abre com toque.

### 28. Skeleton screens (telas esqueleto)

Com a página inteira carregando, mostre o formato dela em vez de um spinner. Desenhe o skeleton com os mesmos tamanhos do layout real, para nada se mover quando o conteúdo chegar, e faça o conteúdo entrar nos espaços exatos em ~160 ms com ease-out. Passe uma faixa de brilho por todas as formas de uma vez, linear, da esquerda para a direita. Seguindo Nielsen Norman: abaixo de ~1 segundo não mostre nada; skeleton para a página inteira e spinner para um módulo pequeno até ~10 segundos; barra de progresso além disso. Sem brilho com `prefers-reduced-motion`.

### 29. Elevation (elevação)

O que você pega deve se levantar da página. Ao agarrar, escale para ~1,03 a 1,06 (acima de 1,08 já parece zoom), incline 2 a 4 graus e cresça a sombra para algo profundo (ex.: `0 24px 40px rgba(0,0,0,.6)`), num spring que assenta em ~150 ms. Mostre o espaço ou o placeholder onde o item vai cair. Ao soltar, reverta e deslize para o lugar em ~160 ms. Em interfaces escuras a sombra mal aparece: clareie também a superfície levantada.

### 30. Scrim (véu)

Escureça tudo atrás de um modal para só haver um lugar para olhar. O Material usa preto a 32% de opacidade; interfaces escuras precisam de mais, por volta de 60 a 75%, porque a página escura mal muda com 32%. Faça o scrim entrar junto com o diálogo (~200 ms) e sair mais rápido. Clicar no scrim pode fechar um diálogo que não guarda trabalho não salvo. Trave a rolagem da página atrás. Não coloque scrim atrás de menus, popovers ou toasts, pois eles não bloqueiam a página.

### 31. Shape morphing (metamorfose de forma)

O próprio botão vira o spinner e depois o check. Ao pressionar, suma o rótulo, encolha a largura até a altura do botão e o raio até metade da altura, virando um círculo (~200 ms ease-in-out), com o spinner dentro. Ao terminar, volte à largura total com leve overshoot, desenhe o check com `stroke-dashoffset` em ~180 ms ease-out e traga o novo rótulo. Mantenha o centro fixo o tempo todo. Enquanto estiver ocupado, bloqueie envio duplo e marque `aria-busy`. Se o trabalho terminar em menos de ~1 segundo, pule o spinner e vá direto ao check.

### 32. Illusion of completeness (ilusão de completude)

Se uma fileira termina exatamente na borda da tela, as pessoas acham que acabou. Dimensione os itens para o último ficar cortado, com cerca de metade dele visível (3,5 cards em vez de 3). Não coloque um fade por cima — a borda cortada é o sinal. O mesmo vale na vertical: se uma seção termina bem no fold, as pessoas param de rolar. Trave as fileiras no início dos itens com `scroll-snap-type: x mandatory` e `scroll-snap-align: start`.

### 33. Inline validation (validação em linha)

Marque cada regra no momento em que ela for cumprida, em vez de esperar o envio. Mostre as regras de antemão (8+ caracteres, um número, um símbolo) e marque cada uma com um pequeno pop de spring (0,6 → 1,15 → 1 em ~260 ms). Nunca mostre vermelho enquanto a pessoa ainda digita num campo pela primeira vez. Verifique erros ao sair do campo e depois ao vivo, para o erro sumir assim que for corrigido. Mostre as mensagens em espaço já reservado, nunca apague o que foi digitado e ligue a mensagem ao campo com `aria-describedby`.

### 34. Inertial scrolling (rolagem inercial)

Ao dar um flick, o conteúdo deve continuar deslizando e desacelerar até parar. Ao soltar, mantenha a velocidade medida nos últimos 50 a 100 ms do movimento e decaia exponencialmente, mais rápido no instante da soltura, sem ease-in. As scroll views da Apple perdem velocidade a 0,998 por ms (normal) ou 0,99 por ms (rápido). Para saber onde vai parar, a fórmula da Apple é `velocidade / 1000 × taxa / (1 − taxa)`, com velocidade em pontos por segundo. Os padrões do Motion são power 0,8 e timeConstant 700. A rolagem nativa já faz isso — só construa para superfícies próprias como mapas, canvas e carrosséis, e some rubber banding nas bordas.

### 35. Change blindness (cegueira de mudança)

As pessoas não veem mudanças que acontecem longe de onde estão olhando, como o contador do carrinho no canto. Leve o olho até lá: voe uma cópia pequena do item do botão até o carrinho (~400 ms, acelerando no caminho, encolhendo até ~0,4) e dê um pop no alvo (1 → 1,16 e volta em ~200 ms). Um pop basta. Se não der para mover o olho, coloque o feedback onde a pessoa tocou. Anuncie a mudança com uma região `aria-live` para leitores de tela.

### 36. Progressive disclosure (revelação progressiva)

Mostre o que a maioria precisa e esconda o resto atrás de "Avançado". Escolha os poucos ajustes que a maioria muda (3 básicos na frente funciona bem) e coloque o resto numa linha que diz o que tem e quantos ("Avançado · mais 11"). Os padrões devem estar certos para a maioria. Limite a dois níveis, pois a Nielsen Norman observou que designs com mais de dois níveis costumam deixar as pessoas perdidas. Nunca esconda algo que as pessoas usam toda vez.

### 37. Common fate (destino comum)

O que se move junto parece pertencer junto. Ao arrastar uma seleção de três itens, mova todos pelo mesmo caminho, na mesma velocidade, no mesmo frame, mantendo o layout, sem stagger e sem atraso entre eles. O que não faz parte do grupo fica parado. Stagger é para listas entrando, nunca para o que o usuário move como um só.

### 38. Visibility of system status (visibilidade do status do sistema)

Se algo demora, mostre o quanto andou. Os limites de Nielsen: 0,1 segundo parece instantâneo, 1 segundo mantém o fluxo e 10 segundos é o máximo que as pessoas mantêm o foco. Um spinner vale por alguns segundos; além de ~10 segundos, mostre barra de progresso com porcentagem, quantidade feita e estimativa ("faltam ~5 s") e deixe cancelar. Arredonde a estimativa e atualize o texto em passos, não a cada frame. O progresso nunca anda para trás, e o progresso que acelera perto do fim parece mais curto (Harrison et al., 2007).

### 39. Toast stacking (empilhamento de toasts)

Com toasts se acumulando, empilhe-os atrás do mais novo para não cobrirem a página. Seguindo os padrões do Sonner: no máximo 3 visíveis, o mais novo na frente, cada anterior 14 px acima e 5% menor por passo, com o texto escondido. Expanda a pilha no hover com intervalos de 14 px e pause os temporizadores enquanto estiver aberta. Toasts duram ~4 segundos, têm 356 px de largura e usam `aria-live="polite"`. Nunca os coloque sobre a ação principal.

### Checklist rápido — parte 2

- Nada se move ou pula depois do primeiro carregamento da página?
- Todo arrastar fica 1 para 1 sob o ponteiro e tem alternativa por toque ou teclado?
- As pessoas podem desfazer em vez de confirmar, e todo diálogo nomeia a ação?
- Toda espera maior que ~10 segundos mostra progresso real?
- Os erros de formulário aparecem ao sair do campo, nunca enquanto a pessoa digita?
- Toda mudança que as pessoas precisam notar acontece onde elas estão olhando?
- Continua funcionando com `prefers-reduced-motion` ligado?

## Parte 3 — Princípios de UI: 19 princípios

### 40. Scroll snap (encaixe de rolagem)

Um carrossel com flick deve sempre pousar num card inteiro. Coloque `scroll-snap-type: x mandatory` no trilho e `scroll-snap-align: start` (ou `center`) em cada card. Some `scroll-snap-stop: always` quando cada card é um passo que não deve ser pulado, como fotos de um post. Mova o contador e as bolinhas exatamente um por card. Para conteúdo vertical maior que a tela, use `proximity` em vez de `mandatory`, ou partes dele podem ficar inalcançáveis.

### 41. Jakob's law (lei de Jakob)

As pessoas passam a maior parte do tempo em outros apps, então esperam que o seu funcione do mesmo jeito. Coloque as coisas onde todo mundo coloca: logo no canto superior esquerdo ligando para a home, busca no topo, carrinho e conta no canto superior direito, configurações no menu do próprio app, voltar no canto superior esquerdo no iOS. Só quebre uma convenção quando o ganho for grande, e ensine o novo lugar na primeira vez.

### 42. Object constancy (constância de objeto)

Quando uma lista ordena, filtra ou reordena, deslize cada item do lugar antigo para o novo. Nunca deixe as linhas teletransportarem. Use FLIP: meça as posições antigas, aplique a nova ordem, desloque cada item de volta com `transform` e anime o deslocamento até zero em 250 a 400 ms com ease-out. A prop `layout` do Motion faz isso. Mantenha as chaves dos itens estáveis para o mesmo elemento se mover. Com `prefers-reduced-motion`, faça crossfade.

### 43. Labor illusion (ilusão de esforço)

Mostre o trabalho enquanto as pessoas esperam e a espera parece valer a pena. No estudo de Buell e Norton (Harvard, 2011), as pessoas avaliaram um serviço melhor quando viam o trabalho acontecendo, mesmo quando demorava mais. Nomeie cada passo real conforme ele acontece ("Consultando United", "Consultando Air Canada"), cerca de um por segundo, e preencha os resultados à medida que chegam. Mostre só o trabalho que está realmente acontecendo e nunca adicione atraso ao que já é rápido.

### 44. Poka-yoke (à prova de erro)

Torne os grandes erros difíceis de cometer. Para o que não pode ser desfeito, como excluir um repositório ou uma conta, peça para digitar o nome e mantenha o botão desativado até bater exatamente (o GitHub faz isso). Nomeie a ação no botão ("Excluir pixel-garden"). Para o resto, previna erros com restrições em vez de avisos: desative opções inviáveis, use o tipo certo de campo e limite o que o campo aceita. Se a ação pode ser desfeita, pule a checagem e ofereça Desfazer.

### 45. Hover delay (atraso de hover)

O primeiro tooltip deve esperar; os seguintes devem abrir na hora enquanto a pessoa passa o cursor. Espere ~500 a 700 ms antes do primeiro (o Radix usa 700 ms por padrão, o VS Code 500 ms) e abra os tooltips vizinhos sem atraso enquanto o cursor se mover entre eles em até ~300 ms (`skipDelayDuration` do Radix). Feche ao sair imediatamente. Nunca coloque nada essencial só num tooltip, pois telas de toque não têm hover.

### 46. Goal gradient (gradiente de objetivo)

As pessoas aceleram quando chegam perto do objetivo, então dê uma vantagem inicial. No estudo do cartão de café de Kivetz, Urminsky e Zheng (2006), um cartão de 12 carimbos com 2 já preenchidos foi completado mais rápido que um de 10 começando vazio. Em checklists de configuração, conte os passos já feitos (conta criada, e-mail verificado) para a barra começar parcialmente cheia. Mostre a porcentagem e os passos restantes, e coloque a tarefa mais curta por fazer em seguida.

### 47. Spatial model (modelo espacial)

Telas têm lugares. Avançar desliza a tela nova a partir da direita; voltar desliza para a direita. Folhas e modais sobem de baixo e descem de volta. Use o push e o pop nativos da plataforma (~350 ms no iOS) e o gesto de voltar pela borda esquerda. Trocar de aba não é atravessar espaço, então não deslize. Mantenha as direções iguais no app inteiro e espelhe para idiomas da direita para a esquerda.

### 48. Tesler's law (lei de Tesler)

Toda tarefa tem uma complexidade que não dá para eliminar; a questão é quem carrega, o app ou a pessoa (Larry Tesler). Passe para o app: preencha cidade e estado pelo CEP assim que o quinto dígito for digitado, detecte a bandeira do cartão pelos primeiros dígitos, use o país padrão do idioma e aceite endereços colados. Deixe sempre a pessoa corrigir o que foi preenchido.

### 49. Sticky headers (cabeçalhos fixos)

Prenda o título da seção no topo para a pessoa sempre saber onde está numa lista longa. Use `position: sticky; top: 0` em cada cabeçalho de seção, de modo que o próximo empurre o atual para fora, como os Contatos do iOS. Dê fundo sólido aos cabeçalhos presos para as linhas não aparecerem através e mantenha-os curtos no celular. Some a faixa de índice à direita quando a lista for alfabética e maior que algumas telas.

### 50. Feedforward (pré-visualização)

Mostre o resultado antes de confirmar. A Pré-visualização do Word reaplica o estilo no texto selecionado ao passar o cursor por cada fonte e só aplica ao clicar. Zonas de soltar devem destacar enquanto algo é arrastado sobre elas, controles deslizantes mostram o valor ao vivo e botões dizem o que vai acontecer ("Excluir 3 arquivos", não "OK"). Desfaça a prévia assim que o ponteiro sair.

### 51. Fling (arremesso)

Um flick rápido fecha uma folha mesmo que ela mal tenha se movido. Feche por distância ou por velocidade, o que vier primeiro: além de ~25% da altura da folha, ou solta para baixo a mais de ~0,4 px por ms (padrões do Vaul). Senão, volte com spring. Continue o fechamento a partir da velocidade de soltura para não travar. Mantenha um botão visível de fechar, pois nem todo mundo desliza.

### 52. Spinner delay (atraso do spinner)

Carregamentos rápidos não devem piscar um spinner. Espere ~300 ms antes de mostrá-lo (o `Spinner` do Primer do GitHub com `delay="short"`), para que o mais rápido apenas apareça. Depois que o spinner aparece, mantenha-o por pelo menos ~500 ms para não piscar. Mantenha o conteúdo antigo no lugar enquanto o novo carrega, em vez de deixar a tela em branco.

### 53. Common region (região comum)

O que está dentro da mesma caixa é lido como um grupo (Palmer, 1992). Dê a cada plano, card ou grupo de configurações seu próprio fundo ou borda, com o espaçamento dentro da caixa maior que o intervalo entre caixas. Use um nível de caixas, dois no máximo — caixa dentro de caixa dentro de caixa deixa de significar algo.

### 54. Recognition (reconhecimento)

Mostre as opções em vez de obrigar a lembrar (sexta heurística de Nielsen). Coloque escolhas frequentes e recentes ao alcance, como a fileira de reações frequentes do Slack acima do menu. Prefira menus visíveis, autocompletar e buscas recentes a comandos digitados e códigos. Atalhos e comandos digitados são um caminho mais rápido para especialistas, nunca o único.

### 55. Signifiers (sinalizadores)

Dê uma pista para a pessoa saber o que é possível (Don Norman): alças de arrastar em folhas, chevrons em linhas que abrem, último card cortado numa fileira que rola. Quando um toque erra um gesto, responda com uma pista em vez de nada: do iOS 5.1 ao iOS 7, tocar na câmera da tela de bloqueio fazia a tela subir e quicar, mostrando que ela desliza para cima. Pistas pequenas e curtas (~300 a 500 ms), nunca bloqueando a tela.

### 56. Proximity (proximidade)

Mantenha o relacionado perto e afaste o resto. O espaço dentro de um grupo deve ser no máximo metade do espaço entre grupos (ex.: 4 a 8 px dentro de um resultado, 24 a 32 px entre resultados). Um rótulo fica mais perto do próprio campo que do campo acima. O Google não desenha linhas entre resultados: só o espaçamento mostra onde cada um termina.

### 57. Postel's law (lei de Postel)

Seja liberal no que aceita e rigoroso no que envia. Aceite telefones como "613.555 0199", "(613) 555-0199" ou "+1 613 555 0199", remova tudo exceto os dígitos e mostre de volta num formato limpo. Aceite datas como "amanhã 17h" ou "próxima sex". Rejeite só quando o sentido estiver errado, nunca por espaços, traços, pontos ou maiúsculas. Guarde um formato normalizado.

### 58. Aesthetic-usability (usabilidade estética)

Interfaces bonitas parecem mais fáceis de usar, mesmo funcionando igual (Kurosu e Kashimura, 1995). Capriche nas ações mais usadas: o coração de curtir do Twitter de 2015 inchava e explodia, onde a estrela antiga só ficava amarela. A beleza também esconde problemas: em testes de usabilidade, observe o que as pessoas fazem, não só o que dizem.

### Checklist rápido — parte 3

- Todo swipe pousa num card inteiro, e toda lista reordena deslizando?
- As coisas principais estão onde os outros apps colocam?
- O que não pode ser desfeito exige o nome digitado antes?
- Carregamentos rápidos pulam o spinner, e os lentos nomeiam o trabalho?
- O app preenche o que pode e aceita a entrada como for digitada?
- As pessoas veem o resultado antes de confirmar?
- Continua funcionando com `prefers-reduced-motion` ligado?

## Os 19 princípios do reel

O reel "19 Principles of UX & Animation" destaca 19 destes 58. Onde encontrar cada um:

| Termo do reel | Princípio |
|---|---|
| Rolling numbers | 26. Odometer effect |
| Staggering | 3. Stagger |
| Exaggeration | 9. Exaggerated feedback |
| Shared element transition | 22. Shared element transition |
| Origin awareness | 11. Origin awareness |
| Morph | 31. Shape morphing |
| Scroll snap | 40. Scroll snap |
| Squash and stretch | 1. Squash and stretch |
| Rubber banding | 13. Rubber banding |
| Labour illusion | 43. Labor illusion |
| Doherty threshold | 16. Doherty threshold |
| Anticipation | 2. Anticipation |
| Skeleton screens | 28. Skeleton screens |
| Fitts's law | 12. Fitts's law |
| Von Restorff effect | 15. Von Restorff |
| Change blindness | 35. Change blindness |
| Interruptible motion | 17. Interruptible motion |
| Peak-end rule | 19. Peak-end rule |
| Fling | 51. Fling |

## Referências cruzadas

- `motion_design` — os princípios universais de motion (3 pilares, 12 princípios da Disney adaptados para UI, tabelas de duração e easing): use-a para pensar a identidade de motion antes de aplicar os números desta skill. Os princípios 1 a 10 da parte 1 são a versão aplicada e numerada daqueles 12.
- `ui_ux_pro_max` — 141 diretrizes de design de UI/UX com banco de dados pesquisável: use-a para decisões de design system, tipografia, cor e layout; use esta skill para as regras de movimento e comportamento com números.
- `web_design_guidelines` — ~90 regras de design web da Vercel: complementa a revisão visual.
- `storyboard_comercial` — storyboard de motion em quadros revisáveis antes de animar.

## Instalação original (Claude Code)

Na fonte, as 3 partes são 3 skills separadas para o Claude Code: salve cada SKILL.md em `~/.claude/skills/ux-motion/SKILL.md`, `~/.claude/skills/ui-principles/SKILL.md` e `~/.claude/skills/ui-principles-3/SKILL.md`, e abra uma nova sessão. Nesta skill, as 3 partes estão reunidas num só catálogo numerado de 1 a 58.

## Ressalvas

- A página de origem não informa licença para o conteúdo; esta skill é uma síntese própria em português, não uma cópia do texto original.
- Os números (durações, easings, tamanhos e limites) são os da fonte; confira no seu projeto quando a plataforma tiver padrões próprios (ex.: Material, Apple HIG).
- Os estudos citados (Buell e Norton 2011, Kivetz, Urminsky e Zheng 2006, Harrison et al. 2007, Kurosu e Kashimura 1995, Palmer 1992) são os citados pela fonte; não foram verificados nos artigos originais.
