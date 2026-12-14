---
name: editor-video-claude-code
description: "Monta e opera um editor de vídeo no Claude Code a partir de um único arquivo de instruções e uma pasta local: corta pausas e erros, cria animações e efeitos sonoros, gera legenda palavra por palavra e aprende um estilo a partir de 3–5 vídeos de referência, inspirando-se sem copiar. Use quando o usuário quiser editar uma gravação bruta conversando com o agente, personalizar o editor com referências e revisar o resultado antes de exportar."
---

# Editor de Vídeo no Claude Code — arquivo único e estilo por referências

> **Limite da fonte:** esta skill foi construída a partir do método descrito publicamente no reel de @oandrenuneu (André Nunes) e de ferramentas públicas documentadas. O arquivo/pacote completo do criador é pago, fica atrás de comentar “EDIT IA” e **não foi acessado, lido, copiado ou reconstruído**. Não apresente esta skill como o arquivo original nem invente instruções, prompts, preços ou resultados dele. As cinco capacidades abaixo são o desenho descrito no reel; trate qualquer promessa de qualidade, velocidade ou automação total como alegação da fonte até testar no material do usuário.

## Quando usar

- Use quando o usuário quiser transformar o Claude Code em editor de vídeo a partir de **um único arquivo de instruções** — esta `SKILL.md` — conectado a uma pasta local do projeto.
- Use para editar gravação bruta conversando em linguagem natural: cortar pausas, hesitações, erros e repetições; animar títulos e elementos; posicionar efeitos sonoros; legendar palavra por palavra; aplicar um estilo.
- Use quando houver **3–5 vídeos de referência** para extrair um perfil de estilo reutilizável: tipografia da legenda, movimento, ritmo de corte, zooms, som e estrutura.
- Use para talking head, tutorial, aula, review, vlog, entrevista e cortes verticais. Para vídeo longo, trabalhe por capítulos/trechos e valide uma amostra antes do render completo.
- Não use para gerar uma pessoa, voz ou cena do zero. Para analisar o bruto ou o render, combine com `claude_video`; para engenharia reversa detalhada de uma referência, combine com `rea_video`.
- Não prometa “um clique e pronto”: o agente propõe o plano, o usuário aprova as decisões editoriais e revisa a prévia. A revisão humana é obrigatória.

## O que o “arquivo único” significa

O arquivo único é o **manual operacional do editor**, não um programa mágico nem um modelo treinado. Ele guarda as regras, o fluxo, os padrões de qualidade e os comandos que o agente deve seguir. A pasta local guarda o material e os artefatos de cada projeto:

```text
meu-video/
├── raw/                 # gravações originais, somente leitura
├── references/          # 3–5 referências autorizadas e prints
├── assets/              # logo, fontes licenciadas, música, SFX, imagens
├── work/                # transcrição, EDL, proxies, frames, logs
├── style-profile.md     # estilo aprendido e decisões aprovadas
├── edit-plan.md         # plano editorial antes do corte
├── preview/             # prévias versionadas
└── exports/             # arquivos finais aprovados
```

Nunca sobrescreva `raw/`. Toda transformação gera arquivo novo em `work/`, `preview/` ou `exports/`, com versão no nome (`preview-v01.mp4`, `preview-v02.mp4`).

## As cinco capacidades

1. **Animação** — títulos, lower thirds, destaques, zooms, diagramas, setas, contadores e transições gerados em código, sincronizados com a fala.
2. **Efeitos sonoros** — cue sheet por tempo/palavra, efeitos curtos presos ao acontecimento visual, música com ducking e fades nos cortes.
3. **Corte de pausas e erros** — transcrição com timestamps por palavra + detecção de silêncio para propor cortes; decisão semântica antes de remover qualquer trecho.
4. **Legenda palavra por palavra** — blocos curtos, palavra ativa destacada, correção manual de nomes e termos, área segura da plataforma.
5. **Estilo** — perfil explícito aprendido de 3–5 referências e das correções do usuário, salvo em `style-profile.md` para reutilizar sem “treinar” modelo nenhum.

## Intake obrigatório

Antes de instalar qualquer coisa ou renderizar, colete e registre em `edit-plan.md`:

- arquivo(s) bruto(s), duração aproximada e se há câmera/tela/áudio separados;
- objetivo do vídeo, público, plataforma e formato: 9:16, 16:9, 1:1 ou outro;
- duração-alvo e o que não pode ser cortado;
- referências: 3–5 vídeos/prints que o usuário tem direito de usar para análise, indicando o que admira em cada um;
- identidade: logo, cores, fontes e se há licença para embutir/renderizar essas fontes;
- música e efeitos: arquivos próprios ou biblioteca licenciada, com a licença de cada asset;
- legenda: queimada, arquivo separado ou as duas; idioma e nomes próprios que a transcrição costuma errar;
- chamada final/CTA e destino do arquivo;
- privacidade: o material pode sair da máquina para transcrição em nuvem ou deve ficar 100% local?
- permissões: pode instalar ferramentas/skills na máquina? Pode baixar modelo de transcrição?

Se faltar referência, não invente um estilo “parecido com o de fulano”. Use um padrão neutro declarado ou peça as referências. Se faltar direito de uso de música, fonte ou imagem, marque como pendência e não baixe de fonte duvidosa.

## Stack recomendada

### Rota padrão: local e auditável

- **Claude Code** como orquestrador conversacional, aberto na pasta do projeto.
- **FFmpeg/ffprobe** para inspeção, cortes, áudio, loudness, frames de controle e exportação.
- **faster-whisper** para transcrição local com `word_timestamps=True`.
- **HyperFrames** para composição em HTML/CSS/JavaScript, animações, legendas animadas, prévia e render MP4. Requer Node.js 22.19+ e FFmpeg segundo o repositório oficial.
- Arquivos de texto/JSON (`edit-plan.md`, `style-profile.md`, EDL) como memória editável do projeto.

Instalação das skills oficiais do HyperFrames — **só com autorização do usuário**, porque altera o ambiente do agente:

```bash
claude plugin marketplace add heygen-com/hyperframes
claude plugin install hyperframes@hyperframes
```

Alternativa pelo instalador de skills, escolhendo o conjunto **Core Skills** no seletor:

```bash
npx skills add heygen-com/hyperframes
```

Para criar a composição depois que o corte-base estiver aprovado:

```bash
npx hyperframes init work/composicao
cd work/composicao
npx hyperframes preview
npx hyperframes render
```

Confira os comandos na documentação instalada antes de automatizar: o HyperFrames evolui rápido e flags podem mudar.

### Alternativa pronta: video-use

`browser-use/video-use` é uma skill pública para editar com agentes de código: inventaria a pasta, propõe estratégia, corta hesitações e espaços mortos, queima legendas, gera overlays e autoavalia o render. É uma alternativa real ao montar tudo do zero, mas a transcrição padrão usa **ElevenLabs Scribe**, ou seja, exige chave de API, pode custar dinheiro e envia áudio para um serviço externo.

Só ofereça essa rota se o usuário aceitar explicitamente instalação de terceiros, custo e envio do áudio. Nunca peça para colar segredo no chat nem grave chave em arquivo versionado; use variável de ambiente ou o cofre de credenciais do ambiente. Para material sensível, prefira a rota local.

### Alternativa de composição: Remotion

Use Remotion quando o projeto já for React ou quando a tipografia/composição pedir componentes React reutilizáveis. Não é open source nos mesmos termos do HyperFrames: a licença gratuita cobre indivíduos, organizações/equipes de até 3 pessoas, organizações sem fins lucrativos e avaliação; fora disso, exige Company License. Verifique a elegibilidade antes de adotar em empresa/agência. Para o fluxo geral de vídeo por código, veja também a skill de Remotion do repositório, se instalada.

## Aprender o estilo com 3–5 referências

“Aprender” aqui significa **medir, abstrair e registrar**, não treinar um modelo nem clonar um criador.

Para cada referência autorizada, extraia evidências:

- estrutura: gancho nos primeiros segundos, promessa, viradas, CTA e duração;
- ritmo: duração média/mediana dos planos, cortes por minuto, pausas preservadas;
- enquadramento: distância da câmera, zooms, punch-ins, B-roll e tela dividida;
- legenda: fonte aparente, caixa alta/baixa, palavras por bloco, posição, cor da palavra ativa, contorno/sombra;
- animação: tipo de entrada/saída, duração, easing, direção, escala e frequência;
- som: densidade de efeitos, música, ducking, silêncios dramáticos e assinatura final;
- cor e luz: contraste, saturação, temperatura e fundo;
- o que **não** funciona ou não combina com o usuário.

Salve em `style-profile.md` separando:

```markdown
# Perfil de estilo

## Evidências observadas
- ...

## Princípios abstratos aprovados
- ...

## Parâmetros iniciais
- legenda: ...
- corte: preservar respiros de ... ms
- animação: entradas de ... ms, easing ...
- som: ...

## Identidade própria do usuário
- cores/fontes/logo/voz: ...

## Não copiar
- ...
```

### Regra: inspirar, não copiar

- Extraia princípios — ritmo, hierarquia, contraste, função do movimento — e traduza para a identidade do usuário.
- Não copie logo, marca d’água, bordas características, texto, roteiro, música, voz, bordão, layout exato ou sequência reconhecível de outra pessoa.
- Troque deliberadamente os elementos de identidade: paleta, tipografia, posição/forma da legenda, assinatura sonora e estrutura verbal.
- Se a referência for do próprio usuário ou de um cliente com autorização, registrar essa autorização; ainda assim, evite reutilizar asset de terceiro embutido nela.
- Se o pedido for “faz igualzinho ao vídeo X”, recuse a cópia e ofereça uma versão inspirada nos princípios, com identidade própria.
- Não baixe vídeo de referência contornando login, paywall, DRM ou termos da plataforma. Peça o arquivo ou um link público autorizado.

Atualize o perfil com as correções do usuário (“legenda menor”, “menos zoom”, “não corta minha respiração”) somente depois de confirmar que a correção vale para os próximos vídeos, não só para aquele trecho.

## Workflow executável

### 1. Preflight e inventário

Verifique ferramentas sem instalar nada ainda:

```bash
ffmpeg -version
ffprobe -version
node --version
python3 --version
```

Inspecione cada bruto e salve o resultado em `work/`:

```bash
ffprobe -hide_banner -show_format -show_streams -of json raw/video.mp4 > work/video.ffprobe.json
```

Registre duração, resolução, fps, rotação, canais de áudio, sample rate e se há faixa de áudio utilizável. Se o arquivo estiver corrompido, sem áudio ou com rotação errada, pare e reporte antes de editar.

### 2. Transcrever com tempo por palavra

Instale o faster-whisper apenas com autorização e, de preferência, num ambiente virtual do projeto:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install faster-whisper
```

Use o script de `references/pipeline-local.md` para gerar `work/transcript.json` com palavra, início, fim e probabilidade. Escolha o modelo pelo hardware e pela qualidade necessária; em CPU, comece com modelo menor e `compute_type="int8"`; em GPU compatível, avalie `float16`. O primeiro uso pode baixar o modelo — avise antes.

Não use VAD agressivo na transcrição-mestre se ele puder deslocar ou esconder pausas importantes para a decisão de corte. Gere também uma versão legível com timestamps para o usuário corrigir nomes e termos.

### 3. Detectar silêncios e candidatos a corte

Use o FFmpeg como detector, não como juiz:

```bash
ffmpeg -hide_banner -i raw/video.mp4 \
  -af silencedetect=noise=-35dB:d=0.35 \
  -f null - 2> work/silences.log
```

Calibre `noise` pelo ruído de fundo real. Ambiente barulhento pede limiar menos sensível; gravação limpa permite detectar respiros menores. Cruze três sinais antes de propor corte:

1. silêncio medido;
2. palavras/hesitações da transcrição (`ééé`, `tipo`, repetições, frases abandonadas);
3. sentido da frase e continuidade visual.

Preserve respiros curtos e pausas intencionais. Como ponto de partida, deixe handles de aproximadamente 80–150 ms ao redor da fala e fades de áudio de 20–30 ms nos cortes para evitar estalos; ajuste ouvindo a prévia. Nunca remova negação, número, nome ou qualificador só porque a transcrição marcou hesitação.

### 4. Propor o plano e esperar aprovação

Entregue `edit-plan.md` com:

- estrutura proposta e duração estimada;
- lista de cortes com início/fim, motivo e trecho de transcrição;
- trechos duvidosos marcados para decisão humana;
- animações previstas por tempo/palavra;
- cue sheet inicial de som;
- estilo de legenda;
- riscos: áudio ruim, salto visual, frase cortada, asset sem licença.

**Não renderize a versão “final” antes do OK no plano.** Para vídeo longo ou estilo novo, aprove primeiro uma amostra de 30–60 segundos representativa.

### 5. Gerar o corte-base com EDL

Represente os trechos mantidos num JSON versionável. Exemplo de formato em `references/pipeline-local.md`. Gere o corte com FFmpeg reencodando vídeo e áudio; não use corte só por keyframe quando a precisão da palavra importa.

Regras do corte-base:

- original intacto;
- áudio e vídeo cortados nos mesmos intervalos;
- fades curtos nas emendas;
- nenhum trecho removido sem estar na EDL aprovada;
- arquivo intermediário em `work/cut-v01.mp4`;
- log do comando e dos parâmetros salvo junto.

Se houver salto visual desagradável, proponha punch-in, B-roll, tela de apoio ou transição discreta — não esconda erro de conteúdo com efeito.

### 6. Legenda palavra por palavra

A partir da transcrição corrigida e já remapeada para o tempo do corte:

- agrupe em blocos curtos, em geral 2–5 palavras, quebrando por frase e respiração;
- destaque a palavra ativa sem mudar o tamanho do bloco a cada palavra;
- mantenha contraste, contorno/sombra e margem da área segura da plataforma;
- não cubra rosto, produto, legenda da interface ou informação essencial;
- corrija nomes próprios, siglas, números e termos técnicos manualmente;
- exporte também `.srt` ou `.vtt` quando a plataforma pedir legenda separada.

Timestamp automático não é verdade absoluta: confira sincronia no começo, no meio, no fim e depois de cada corte grande.

### 7. Animação com função

Cada animação precisa responder: o que ela ajuda a entender ou sentir? Evite enfeite contínuo.

- título/gancho: entra rápido, sai antes de competir com a fala;
- palavra-chave: destaque sincronizado com a palavra, sem piscar a tela inteira;
- lista/diagrama: constrói por etapas conforme a narração;
- zoom: aproxima para ênfase ou para disfarçar emenda, com movimento suave;
- transição: curta e consistente com o perfil de estilo;
- CTA: uma ação só, tempo suficiente para ler.

Na rota HyperFrames, implemente a composição em HTML/CSS/JavaScript e use a prévia para revisar. Na rota Remotion, implemente em React somente após conferir a licença. Para comerciais/motion mais autorais, combine com `comerciais_motion_3d`; para direção de câmera e linguagem de filme, combine com `cinematic_skills`.

### 8. Som: efeitos, música e mixagem

Monte uma cue sheet:

| Tempo | Palavra/evento | Som | Função | Ganho inicial |
|---:|---|---|---|---:|
| 00:03.20 | entra o título | whoosh curto | marcar virada | baixo |

Regras:

- voz sempre na frente; música e efeitos abaixo dela;
- efeito preso ao acontecimento visual, não jogado aleatoriamente;
- um som por objeto/material quando fizer sentido;
- ducking da música sob a fala, sem bombeamento audível;
- fades nos cortes e no fim;
- confira em fone e no alto-falante do celular;
- só use música/SFX com licença compatível com o uso comercial pretendido.

Para desenho sonoro de comercial e montagem de Reels, combine com `som_e_reels_motion`. Não baixe trilha “grátis” sem registrar origem e licença em `assets/licenses.md`.

### 9. Prévia, autoavaliação e revisão humana

Antes de mostrar a prévia, faça a checagem técnica:

- duração e formato conferem com o pedido;
- nenhum trecho aprovado sumiu;
- cortes sem estalo, palavra comida ou salto inexplicável;
- legenda sincronizada e legível no celular;
- animação não cobre rosto/produto nem atrasa a fala;
- música não mascara consoantes;
- início prende sem prometer o que o vídeo não entrega;
- fim/CTA completo;
- arquivo abre e toca do começo ao fim.

Extraia frames nos cortes e nos momentos de animação para inspeção. Se `claude_video` estiver disponível, peça uma revisão do render com timestamps; trate o relatório como segunda opinião, não como aprovação.

Entregue a prévia versionada e peça ajustes **com minutagem**, todos de uma vez quando possível:

> “Em 00:12 mantém a pausa; em 00:27 a legenda cobre meu rosto; em 00:41 troca o zoom por corte seco; baixa a música no trecho final.”

Aplique, gere nova versão e compare. Não sobrescreva a prévia que o usuário comentou.

### 10. Exportar

Só exporte como final depois da aprovação da prévia. Presets iniciais, ajustáveis ao destino:

- vertical: 1080×1920;
- horizontal: 1920×1080;
- quadrado: 1080×1080;
- H.264, `yuv420p`, AAC e `faststart` para MP4 web/social.

Exemplo de reencode final a partir de uma prévia aprovada, sem upscale inventado:

```bash
ffmpeg -i preview/preview-v03.mp4 \
  -c:v libx264 -pix_fmt yuv420p -profile:v high -level 4.1 \
  -c:a aac -b:a 192k -movflags +faststart \
  exports/video-final.mp4
```

Se a fonte for menor que o preset, não amplie só para bater número; entregue na resolução real ou avise o custo de qualidade. Guarde junto do final: EDL, transcrição corrigida, perfil de estilo, licenças dos assets e comandos/parâmetros usados.

## Conversa de edição: exemplos de pedidos

- “Monta meu editor nesta pasta. Vou colocar o bruto em `raw/` e cinco referências em `references/`. Primeiro aprende o estilo e me mostra o perfil, sem renderizar.”
- “Edita `raw/aula.mp4` para Reels de até 50 segundos: corta pausas e repetições, legenda palavra por palavra, zoom discreto nas viradas e CTA no fim. Me mostra o plano antes.”
- “Usa as referências só pelo ritmo e pela legenda. Troca cor, fonte e assinatura para a minha identidade; não copia layout nem música.”
- “Na prévia v02: mantém a respiração em 00:18, tira o efeito de 00:31, sobe a legenda em 00:44 e deixa o final 1 segundo mais longo.”

## Falhas comuns e limites

- **Transcrição erra nome/termo:** corrija o glossário e regenere a legenda; não “conserte” só no render.
- **Corte comeu o começo da palavra:** aumente o handle e refaça a EDL; confira waveform e ouvido.
- **Silêncio detectado é respiração importante:** o detector mede volume, não intenção. Decisão editorial manda.
- **Referência tem estilo incompatível com o material:** declare o conflito e adapte princípios, não force cópia.
- **Animação atrasa o render:** simplifique camadas, reduza resolução da prévia e renderize final só após aprovação.
- **Música/SFX sem licença clara:** substitua o asset ou deixe sem; não publique assumindo risco pelo usuário.
- **Material sensível:** rota local, sem upload para transcrição/edição em nuvem sem consentimento explícito.
- **Ferramenta mudou:** confira `--help`/documentação da versão instalada antes de repetir comando antigo.

## Skills relacionadas

- `video_editor_method` — método Antigravity + HyperFrames do Lazarotto, com revisão visual e produção em escala.
- `claude_video` — assistir bruto/referência/render e responder com timestamps.
- `rea_video` — engenharia reversa plano a plano de como um vídeo foi feito.
- `cinematic_skills` — direção, linguagem de câmera e still-to-film.
- `comerciais_motion_3d` — comerciais em motion 3D por código.
- `som_e_reels_motion` — desenho de som, mixagem e montagem de Reels.

## Fontes e licenças

Detalhes e URLs em `references/fontes-e-licencas.md`. Resumo verificado em 2026-12-14:

- HyperFrames (`heygen-com/hyperframes`): Apache-2.0; requer Node.js 22.19+ e FFmpeg na rota CLI/skills.
- faster-whisper (`SYSTRAN/faster-whisper`): MIT; Python 3.9+; suporta timestamps por palavra. Confira também a licença do modelo escolhido.
- FFmpeg: em geral LGPL-2.1+; partes opcionais e bibliotecas externas podem tornar um binário GPL ou não redistribuível. Usar o binário para editar não dispensa conferir a licença se for redistribuir software.
- video-use (`browser-use/video-use`): MIT, mas a transcrição padrão depende de ElevenLabs Scribe, serviço externo sujeito a termos e custo.
- Remotion: licença própria; gratuita para indivíduos, equipes/organizações de até 3 pessoas, sem fins lucrativos e avaliação; demais casos exigem Company License.
- Reel de @oandrenuneu: apenas o método público descrito foi usado como inspiração estrutural. O pacote pago não foi acessado e nenhum conteúdo dele foi copiado.
