---
name: apresentacoes-pptx
description: "Cria, lê, edita e audita apresentações .pptx/.potx: decks estruturados com pptxgenjs, edição de templates por XML e QA obrigatório de conteúdo, arquivo e visual, a partir da skill pptx da Anthropic."
---

# Apresentações em PowerPoint (.pptx)

## Quando usar

- Use esta skill **sempre que um arquivo .pptx ou .potx estiver envolvido de qualquer forma** — como entrada, saída ou os dois.
- Use esta skill para criar decks, pitch decks e apresentações; ler, extrair ou analisar o texto de um .pptx; editar ou atualizar uma apresentação existente; combinar ou dividir arquivos; e trabalhar com templates (.potx), layouts, notas do apresentador ou comentários.
- Ative quando o usuário mencionar "deck", "slides", "apresentação" ou um nome de arquivo .pptx/.potx, independente do que ele vai fazer com o conteúdo depois.

## Um .pptx é um ZIP de XMLs — escolha a abordagem pela tarefa

| Tarefa | Abordagem |
|---|---|
| **Criar** um deck novo | Escreva um script `pptxgenjs` (veja as pegadinhas abaixo) e monte como deck estruturado, salvo se o usuário pedir algo rápido e descartável |
| **Editar** um deck existente ou construir a partir de um template | Descompacte → edite `ppt/slides/slideN.xml` → compacte de novo |
| **Ler** o conteúdo | `python scripts/slide_text.py deck.pptx` (um bloco por slide); grade visual com `python scripts/thumbnail.py deck.pptx` |

## Scripts da skill original

Caminhos relativos ao diretório da skill original. Todo o resto é Python, `node` ou shell puro.

| Script | O que faz |
|---|---|
| `scripts/slide_text.py deck.pptx` | Título, texto, tabelas, dados de gráficos, alt text de imagens e notas de cada slide, em markdown. Lê .potx também |
| `scripts/thumbnail.py deck.pptx [prefix]` | Grade rotulada de todos os slides, para escolher os layouts do template. Sempre passe o prefixo com o nome do deck — o padrão `thumbnails` sobrescreve a grade de outro deck no mesmo diretório |
| `scripts/add_slide.py unpacked/ slide2.xml [--after slideN.xml]` | Duplica um slide (ou um layout) com toda a contabilidade do pacote. Aceita .pptx direto com `-o out.pptx` |
| `scripts/clean.py unpacked/` | Apaga slides, mídias e relações sem referência. Rode depois que a lista de slides estiver final |
| `scripts/apply_theme.js` | Aplica as cores e o nome do tema no deck, para decks estruturados (módulo Node ou CLI) |
| `scripts/office/validate.py deck.pptx [--original src.pptx]` | Checagens de schema, relações, content-type, gráficos e slides; cada falha diz como corrigir. Passe `--original` para decks derivados de template |
| `scripts/office/soffice.py --headless --convert-to pdf deck.pptx` | Wrapper do LibreOffice — o `soffice` puro trava neste sandbox |

## Criar com pptxgenjs — as pegadinhas

O `pptxgenjs` já vem pré-instalado — não rode `npm install` antes; escreva o script e faça `require('pptxgenjs')` direto. Só instale se o require falhar.

- **Defina `pres.layout` antes de adicionar slides.** O canvas padrão é `LAYOUT_16x9` = 10" × 5,625" (não 13,3" de largura). Coordenadas além da borda são escritas, não cortadas — a forma só não aparece no slide.
- **Cores hex: nunca `#`, nunca 8 dígitos.** `color: "FF0000"`. `"#FF0000"` e alfa embutido no hex corrompem o arquivo. Para translucidez: `transparency: 0-100` em preenchimentos e imagens, `opacity: 0.0-1.0` em sombras — cada um é ignorado no outro.
- **O pptxgenjs muta os objetos de opções no lugar** (converte valores para EMU no primeiro uso). Nunca compartilhe um objeto de sombra ou opções entre dois `add*` — crie um objeto novo a cada chamada.
- **O `offset` da sombra precisa ser ≥ 0** — negativo corrompe o arquivo. Para sombra para cima, use `angle: 270` com offset positivo.
- **`letterSpacing` é ignorado em silêncio** — a opção real é `charSpacing`.
- **Listas:** `bullet: true` em cada item, nunca um `•` literal (renderiza bala dupla). `breakLine: true` em todos os itens menos o último. Espaço entre itens com `paraSpaceAfter`, não `lineSpacing`.
- **Um `new pptxgen()` por arquivo de saída** — nunca reutilize a instância.
- **`rectRadius` só funciona em `ROUNDED_RECTANGLE`**, não em `RECTANGLE`.
- **Preenchimento em gradiente não é suportado** — use uma imagem de gradiente como fundo.
- **Todo `addText` sem `placeholder` precisa de `isTextBox: true`** — sem isso, leitores de tela anunciam o texto como "gráfico" em vez de caixa de texto.
- **Caixas de texto têm padding interno** — defina `margin: 0` quando o texto precisa alinhar com uma forma, linha ou ícone.
- **Notas do apresentador vão em `slide.addNotes("...")`** (texto puro, uma vez por slide), nunca numa caixa de texto no slide.
- **Mantenha os gráficos nativos:** use `addChart()` para tudo que o PowerPoint charta nativamente. Só os tipos sem forma nativa (Sankey, rede, corda) entram como imagem.
- **Gráficos padrão saem pelados** — sem título, sem rótulos e com paleta datada. Defina `showTitle` + `title`, `showValue: true` + `dataLabelPosition`, `chartColors: [...]` da sua paleta e acalme o quadro.
- **Em barra ou coluna empilhada, `dataLabelPosition` precisa ser `ctr`, `inEnd` ou `inBase`** — `outEnd` corrompe o arquivo.
- **Depois de `writeFile()`, rode `python scripts/office/validate.py deck.pptx`** — ele aponta muitas das falhas que o PowerPoint recusa ou conserta, e diz como corrigir cada uma. Corrija no gerador, não editando o XML empacotado à mão.
- **Nunca reordene os filhos de `<p:presentation>`** — o pptxgenjs escreve os elementos numa ordem que o PowerPoint lê bem; mexer nela deixa o deck impossível de abrir.
- **Ícones:** renderize `react-icons` para SVG, rasterize com `sharp` em ≥256 px e insira com `addImage({ data: "image/png;base64," + buf.toString("base64") })` — o prefixo é obrigatório.
- **`defineSlideMaster()` cria um *layout*, não um master** — um `slideLayoutN.xml` por chamada, sob um único master que você não muda. Chame-os de layouts ao falar com o usuário.
- **`pres.company` e o `title` de um `defineSlideMaster()` são escritos no XML sem escape** — um `&` ali deixa o arquivo impossível de parsear. Escreva `&amp;` nesses dois lugares.

### Decks estruturados

Um deck construído sobre tema, layouts, placeholders e seções pode ser reestilizado num lugar só e editado no PowerPoint sem briga. Monte todo deck novo assim, salvo se o usuário pedir algo rápido e descartável.

1. **Tema primeiro:** `THEME` com nome, fontes de título e corpo e cores (`dk1`, `lt1`, `dk2`, `lt2`, `accent1` … `accent6`, `hlink`, `folHlink`), em hex.
2. **Use `pres.SchemeColor` para toda cor** — as cores do tema seguem uma mudança de tema depois; hex fixo, não.
3. **Seções:** `pres.addSection({ title })` antes do primeiro slide da seção, e `sectionTitle` em cada `addSlide`.
4. **Um layout por quadro de slide** (`defineSlideMaster()`): título, divisor de seção, só título, gráfico + comentário, tabela; variantes claras e escuras se o design alternar. Textos de rodapé, logo e número do slide vão no layout, nunca no slide.
5. **Preencha por nome:** `addSlide({ masterName, sectionTitle })` e depois `addText("…", { placeholder: "title" })` sem posição, tamanho ou cor — as opções do placeholder vencem. Um `placeholder` ou `masterName` com erro de digitação falha em silêncio (uma caixa perdida em 0,0).
6. **Escreva e depois aplique o tema:** `await pres.writeFile({ fileName: "deck.pptx" })` e depois `await applyTheme("deck.pptx", THEME)` — o pptxgenjs não escreve as cores do tema sozinho.

## Editar decks e templates existentes

- Escolha os layouts primeiro: `python scripts/thumbnail.py template.pptx template-thumbs` escreve a grade rotulada de todos os slides. Use-a com o `slide_text.py` para mapear cada seção de conteúdo a um slide do template — e varie os layouts, não coloque tudo no mesmo slide de título e bullets.
- Faça todo o trabalho estrutural (adicionar, apagar, reordenar) **antes** de editar o conteúdo dos slides.
- Nunca copie um arquivo de slide à mão — o `add_slide.py` faz todos os registros necessários. Duplicar um slide depois de editar clona o conteúdo editado; e o `clean.py` apaga qualquer slide fora da lista final, incluindo um que você acabou de escrever.
- `.ppt` legado precisa ser convertido primeiro: `python scripts/office/soffice.py --headless --convert-to pptx file.ppt`. Templates `.potx` descompactam e compactam igual — mantenha a extensão `.potx` na saída.
- Para reutilizar um ícone ou imagem do template, duplique um slide ou layout que já o contenha.
- Se o template mostra 4 membros de equipe e você tem 3, apague o grupo inteiro do 4º (imagem + caixas de texto), não só o texto — e confira visuais órfãos no QA.
- Um `<a:p>` por item de lista — nunca concatene itens num parágrafo só. Deixe os bullets herdarem do layout; só adicione `<a:buChar>`, `<a:buAutoNum>` ou `<a:buNone>` para sobrescrever — nunca um `•` literal no texto.

## Conteúdo e fluxo do deck

- **Uma mensagem por slide.** Um deck vai tema por tema, mensagem por mensagem.
- **Uma estrutura comum é a pirâmide:** a mensagem principal na frente, um resumo executivo que antecipa as seções, as seções, e a conclusão — geralmente com próximos passos.
- **Ajuste a estrutura ao tamanho do deck:** um deck curto pode não precisar de introdução e conclusão; um longo pode precisar de divisores entre tópicos.
- **Construa para o objetivo do deck:** uma decisão, um consenso, uma celebração, resolver um desacordo ou abrir uma discussão.
- **Construa para o uso:** um deck ao vivo leva narração e discussão; um pré-read precisa carregar a narrativa inteira sozinho. Um executivo numa reunião ao vivo precisa de poucas palavras e slides bem visuais.
- **Dimensione o deck ao vivo para a fala:** cerca de 1,5 a 2 minutos por slide, com tempo para perguntas.

## Ideias de design — não crie slides chatos

- **Escolha uma paleta ousada e informada pelo conteúdo:** a paleta precisa parecer desenhada para ESTE tema. Se trocar as cores por outro tema e continuar "funcionando", a escolha não foi específica o bastante.
- **Dominância sobre igualdade:** uma cor domina (60–70% do peso visual), com 1–2 tons de apoio e um acento afiado. Nunca dê peso igual a todas as cores.
- **Contraste claro/escuro:** fundos escuros para título e conclusão, claros para conteúdo (estrutura "sanduíche") — ou escuro o tempo todo para um ar premium.
- **Comprometa-se com um motivo visual:** escolha UM elemento distintivo e repita — molduras de imagem arredondadas, ícones em círculos coloridos. Leve-o por todo o deck.
- **Todo slide precisa de um elemento visual** — imagem, gráfico, ícone ou forma. Slides só de texto são esquecíveis.
- **Tipografia:** títulos 36–44 pt em negrito, cabeçalhos de seção 20–24 pt, corpo 14–16 pt, legendas 10–12 pt. Fontes seguras (fiéis no QA e no Office): Arial, Calibri, Cambria, Times New Roman, Courier New, Bookman Old Style, Century Schoolbook. Nunca use Aptos como padrão.
- **Espaçamento:** margens mínimas de 0,5", 0,3–0,5" entre blocos, com respiro — não preencha tudo.

### Evite (erros comuns)

- Não repita o mesmo layout — varie colunas, cards e grades entre os slides.
- Não termine o título do slide com ponto.
- Não centralize o corpo do texto — alinhe parágrafos à esquerda; centralize só títulos.
- Não use pouco contraste de tamanho — títulos precisam de 36 pt+ para se destacar do corpo de 14–16 pt.
- Não use azul como padrão — escolha cores que reflitam o tema.
- **NUNCA use linhas de acento sob títulos** — são marca registrada de slides gerados por IA; use espaço em branco ou cor de fundo.
- **NUNCA adicione barras de cor decorativas ou faixas de acento** — barras de cabeçalho/rodapé, faixas laterais, listras na borda de um card. Para destacar um card, use um tom de fundo sutil, sombra ou ícone — não uma faixa.
- Não use fundo creme/bege como padrão — quando nada for especificado, use branco (`FFFFFF`) ou a paleta da marca.
- Não entregue texto que transborda a forma — se não couber, reduza a fonte, divida em slides ou amplie o recipiente. Não encolha abaixo do piso da tabela (corpo 14 pt, legendas 10 pt): nesse ponto, corte palavras ou divida o slide.

## QA (obrigatório)

Seu primeiro render geralmente tem alguns problemas reais — sobreposição, overflow, desalinhamento. Ache e corrija, re-renderize só os slides mudados e pare.

- **QA de conteúdo:** `python scripts/slide_text.py output.pptx` — confira conteúdo faltando, erros de digitação e ordem. Em templates, procure texto de placeholder restante (`lorem`, `TODO`, `[insert`).
- **QA de arquivo:** `python scripts/office/validate.py output.pptx` (ou com `--original src.pptx` para decks de template). Um "pass" não é prova de arquivo válido — o validate não pega tudo que o PowerPoint conserta.
- **QA visual:** converta os slides em imagens (`soffice.py --headless --convert-to pdf output.pptx` e `pdftoppm -jpeg -r 150 output.pdf slide`) e inspecione cada uma: texto cortado ou transbordando (o defeito mais comum — confira primeiro), sobreposições, contraste baixo, margens menores que 0,5", títulos em alturas diferentes entre slides do mesmo tipo e conteúdo de placeholder restante.

## Dependências

`pptxgenjs` (npm, pré-instalado) · `python-pptx`, `Pillow`, `defusedxml`, `lxml` (pip) · LibreOffice (`soffice`, via `scripts/office/soffice.py`) · `pdftoppm` (Poppler).

## Skills relacionadas

- `design_canvas` — arte visual estática em PNG e PDF a partir de uma filosofia de design.

## Fonte

Skill `pptx` de `anthropics/skills` — https://github.com/anthropics/skills/tree/main/skills/pptx (licença Apache 2.0, arquivo LICENSE.txt no repositório). Esta skill é uma síntese da SKILL.md original; os scripts (`scripts/`) estão no repositório fonte e são parte do método.
