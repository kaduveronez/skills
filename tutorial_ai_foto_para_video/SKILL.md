---
name: tutorial-ai-foto-para-video
description: "Transforma fotos de um trabalho real em um tutorial em vídeo para Reels, com Kling 4.0 no modo de quadro inicial e quadro final, encadeando os clipes como um plano único — no estilo de Suneel Singh Basi."
---

# Tutorial de IA de Foto para Vídeo

## Quando usar

- Use esta skill quando o usuário pedir para transformar fotos de um trabalho real em um vídeo de tutorial para Reels, TikTok ou Shorts.
- Use esta skill quando o usuário pedir um vídeo no estilo de Suneel Singh Basi (@suneelbasi): o trabalho parece se fazer sozinho, a câmera navega pelo ambiente sem cortes e o vídeo inteiro parece um plano só.
- Use esta skill para qualquer ofício ou processo físico — elétrica, encanamento, marcenaria, reforma, cozinha, jardinagem, mecânica — e adapte as etapas ao processo do usuário.
- Não use esta skill quando o usuário pedir um comercial de produto com motion 3D em código — use a skill comerciais_motion_3d. Não use para storyboard de comercial — use storyboard_comercial.

## A ideia em uma frase

- Não filme o trabalho: fotografe o trabalho e deixe a IA animar as fotos.
- Cada foto vira um clipe curto de image-to-video e os clipes são encadeados para o vídeo inteiro parecer um plano único e contínuo.
- O resultado é um tutorial passo a passo que parece mágica — ferramentas se movem sozinhas, fios se instalam, peças entram no lugar — mas que nasce de fotos reais do local.

## Referência

- Estilo abstraído dos reels de Suneel Singh Basi (@suneelbasi, eletricista em Victoria, BC, verificado), criador da Orca Current Electrical.
- Reels de referência: upgrade de quadro elétrico em casa histórica, instalação de exaustor de banheiro parte 1 e parte 2, eletroduto do porão ao sótão em um plano só, troca de tomadas queimadas, upgrade de iluminação de quarto, reinstalação elétrica de banheiro dos anos 1970.
- Método confirmado pelo tutorial gratuito do próprio criador: fotos do local de trabalho, Kling 4.0 no modo Frames (quadro inicial e quadro final), encadeamento de clipes, uma selfie para colocar o criador no vídeo, prompts simples com prompt negativo, e edição de quadros com gerador de imagem quando falta um quadro.
- Reescreva o estilo como skill própria; não copie legendas nem textos dos reels.

## Receba os materiais primeiro

- Nunca comece a gerar clipes antes de receber e validar o material. O vídeo inteiro depende das fotos.
- Peça ao usuário, nesta ordem, o que está em references/checklist-materiais.md e confira cada item antes de continuar.
- Peça fotos em ordem cronológica do processo, uma por etapa, mais uma foto ampla do ambiente e um antes e um depois.
- Peça pelo menos uma foto de cada etapa que vai aparecer no vídeo: se o passo 4 não tem foto, o passo 4 não existe no vídeo até a foto chegar.
- Peça closes de cada etapa: a foto precisa mostrar a peça, a ferramenta e as mãos ou o ponto exato do trabalho, sem desfoque e sem corte no objeto principal.
- Peça que a mesma pessoa apareça com a mesma roupa em todas as fotos em que ela aparece, no mesmo ambiente, com a mesma luz, para a IA não trocar o personagem no meio do vídeo.
- Peça resolução mínima de 1080 x 1920 (vertical 9:16) ou a maior que o celular permitir, sem filtro pesado e sem marca d'água.
- Peça os arquivos nomeados em ordem, por exemplo `01-antes-quadro.jpg`, `02-fios.jpg`, `03-painel.jpg`, e guarde a lista com a ordem.

## Valide o material antes de gerar

- Confira se cada foto abre, se não está borrada e se o objeto principal está inteiro no quadro.
- Confira se a luz e o ambiente são parecidos entre as fotos da mesma cena; se uma foto é de dia e a seguinte é de noite, avise e peça para refazer ou aceite a quebra de continuidade.
- Confira se há pelo menos um quadro inicial e um quadro final por clipe: o quadro inicial é a foto de antes da ação e o quadro final é a foto de depois da ação.
- Quando faltar a foto de uma etapa, faça nesta ordem: primeiro peça a foto ao usuário; se não houver, gere o quadro que falta com um gerador de imagem a partir da foto mais próxima, mantendo o mesmo ambiente, e avise o usuário que aquele quadro foi criado; nunca invente uma etapa que não aconteceu no trabalho real.
- Quando faltar a foto ampla do ambiente, gere o primeiro clipe a partir do close e use a transição de voo para chegar ao ambiente; avise que a abertura foi reconstruída.
- Se o material tiver menos de 4 fotos úteis, não prometa um tutorial completo: proponha um vídeo curto de antes e depois com 2 a 3 clipes.
- Registre o que foi recebido e o que faltou e mostre essa lista ao usuário antes de gerar o primeiro clipe.

## A estrutura do tutorial

- Faça vídeos de 30 a 90 segundos para Reels e adapte a duração ao número de etapas: 5 a 8 etapas cabem bem em 60 segundos.
- Siga sempre a mesma estrutura: gancho, passos numerados, resultado, fechamento com marca.
- Abra com o gancho nos primeiros 2 segundos: mostre o resultado final ou o momento mais surpreendente e diga o que o vídeo vai ensinar em uma frase.
- Mostre um passo por clipe e numere os passos na tela: "Passo 1 — retire a tampa", "Passo 2 — ligue os fios", e assim por diante.
- Mostre o antes e o depois de cada passo no mesmo clipe: o quadro inicial é o antes e o quadro final é o depois.
- Feche com o resultado final em plano amplo, mostre o ambiente pronto e coloque o logo ou o nome do negócio parado no fim.
- Termine com uma chamada clara: comente uma palavra para receber o tutorial, ou chame na DM para orçamento — uma só por vídeo.

## O método quadro inicial e quadro final

- Cada clipe nasce de dois quadros: o quadro inicial e o quadro final.
- Escolha o quadro inicial como a foto do estado antes da ação e o quadro final como a foto do estado depois da ação.
- Escreva um prompt curto por clipe dizendo o que muda entre os dois quadros: o que se move, o que entra no lugar e para onde a câmera vai.
- Mantenha os detalhes compartilhados nos dois quadros: mesma parede, mesma caixa, mesma roupa, mesma luz — o que é igual nos dois quadros é o que ancora a continuidade.
- Escolha a duração do clipe pela quantidade de movimento: 3 a 5 segundos para uma ação simples, 5 a 10 segundos para uma ação com câmera em movimento.
- Use prompt negativo em todos os clipes: sem mãos extras, sem dedos a mais, sem objetos que somem, sem texto torto, sem mudança de roupa, sem mudança de ambiente.
- Gere um clipe por vez e confira antes de gerar o seguinte: um erro no primeiro clipe vira erro em todos os encadeamentos.
- Leia os prompts prontos por cena em references/prompts-por-cena.md.

## Encadeie os clipes como um plano só

- Faça o quadro final de um clipe ser o quadro inicial do clipe seguinte sempre que possível.
- Faça a câmera atravessar o ambiente: do banheiro para o sótão, do porão para o sótão, do quadro para a rua — a navegação contínua é o que dá a sensação de um vídeo só.
- Use transições de movimento para ligar os clipes: a câmera voa pela cidade, atravessa a parede, sobe pela escada ou mergulha no teto.
- Use um efeito marcante com parcimônia, uma vez por vídeo no máximo: um corte estilizado, um objeto que se instala sozinho, uma tampa que bate, um voo pelo ambiente.
- Não corte seco no meio de uma ação: deixe a ação terminar e a câmera sair em 0,6 a 0,9 segundo antes de trocar de cena.
- Monte os clipes no editor em ordem, sem reordenar, e confira a costura assistindo do começo ao fim antes de legendar.

## Coloque o criador no vídeo

- Peça uma selfie do criador no ambiente do trabalho, de frente, com a roupa de trabalho e boa luz.
- Use a selfie como quadro inicial ou final de um clipe para o criador aparecer no vídeo sem ter sido filmado.
- Mantenha a mesma pessoa, a mesma roupa e o mesmo ambiente em todas as aparições; se a roupa mudar, o personagem quebra.
- Use o criador no gancho ou no fechamento, nunca no meio de uma ação técnica que ele não fez na foto.

## Rótulos na tela

- Escreva um rótulo curto por passo, com no máximo 6 palavras, e deixe cada rótulo na tela por pelo menos 1,5 segundo.
- Escreva o número do passo sempre no mesmo lugar da tela, no mesmo tamanho e na mesma cor.
- Use letreiro grande e legível no celular, com contraste sobre o vídeo, e nunca deixe o texto cobrir o objeto principal da cena.
- Marque peças e medidas quando o passo depender delas: nome da peça, tamanho do fio, modelo do equipamento.
- Não coloque texto gerado pela IA dentro da cena: todo texto vai por cima, no editor, depois da montagem.

## Música e ritmo

- Escolha uma música cinematográfica ou energética que caiba no vídeo inteiro e não troque de música no meio.
- Faça o corte dos clipes cair no ritmo da música: um passo por batida forte, sem deixar o clipe arrastar depois que a ação termina.
- Use um som de impacto no efeito marcante e silêncio ou queda de música no antes e depois final.
- Confira os direitos da música antes de publicar: prefira áudio licenciado da biblioteca da plataforma.

## Honestidade e segurança

- Diga no vídeo ou na legenda que o vídeo foi gerado por IA a partir de fotos reais do trabalho.
- Não invente conformidade com normas técnicas: não afirme que o trabalho segue a norma, o código local ou o padrão da concessionária só porque o vídeo parece correto.
- Sinalize questões de segurança quando elas estiverem visíveis no material: trabalho perto de rede energizada, escada de alumínio perto de parte viva, ausência de desligamento, e anote para o usuário revisar antes de publicar.
- Não mostre como instrução um procedimento perigoso sem avisar: se o passo envolve risco, coloque o aviso na tela e na legenda.
- Não invente custo, prazo ou resultado que não esteja no material recebido; se o criador original informa custo por vídeo, trate como dado dele e não como promessa.
- Quando um comentário apontar um problema técnico no vídeo, não apague nem discuta: anote, revise o passo e corrija na próxima versão.

## Apresente o resultado

- Entregue a lista de materiais recebidos e o que faltou, o roteiro com tempo, passo, prompt e rótulo por clipe, e o vídeo montado em 9:16.
- Entregue a legenda do post com gancho, lista de passos e chamada, sem copiar a legenda de nenhum reel de referência.
- Entregue a lista de clipes gerados com o quadro inicial, o quadro final e o prompt de cada um, para o usuário refazer qualquer clipe sem refazer o vídeo inteiro.
- Diga que o vídeo é gerado por IA a partir de fotos reais e que o estilo é inspirado em Suneel Singh Basi (@suneelbasi).

## Conectores disponíveis

- Use `muse.connector_search` para encontrar outros conectores e `muse.skill_search` para encontrar skills relacionadas.
- Se nada aqui servir, procure na web uma API ou um servidor MCP mantido e configure com [Conectores Personalizados e MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), ou crie um conector personalizado.

## Sites

- [Perfil de Suneel Singh Basi no Instagram](https://www.instagram.com/suneelbasi/) para os reels de referência.
- [Tutorial gratuito do criador no YouTube](https://www.youtube.com/watch?v=v9apXv6Hl0Y) para o método completo de quadro inicial e quadro final.

## Alternativas para resultados melhores

- Fotografe cada etapa no trabalho real antes de pensar no vídeo: fotos boas resolvem metade do tutorial.
- Teste o gancho em uma frase e troque o gancho quando ele não disser o resultado em dois segundos.
- Faça um vídeo curto de antes e depois com 2 a 3 clipes antes de tentar um tutorial de 8 passos.
