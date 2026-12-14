# Fontes, licenças e ressalvas

Verificação feita em 2026-12-14 a partir das fontes públicas abaixo. Licença de ferramenta não licencia automaticamente música, fonte, imagem, vídeo de referência ou modelo de IA usado no projeto.

## Fonte do método

- Reel de @oandrenuneu (André Nunes), conforme descrição recebida na curadoria: editor no Claude Code a partir de um único arquivo, pasta local conectada, cinco capacidades (animação, efeitos sonoros, corte de pausas/erros, legenda palavra por palavra e estilo), personalização com 3–5 referências e edição por conversa.
- O arquivo/pacote completo é produto pago atrás de comentar “EDIT IA”. **Não foi acessado.** Nada dele foi copiado, adaptado ou inventado. Esta skill é uma síntese original do método público descrito, combinada com ferramentas públicas.
- Não afirmar que esta skill reproduz o arquivo do criador, seus prompts, sua qualidade ou seus resultados.

## Ferramentas públicas pesquisadas

### HyperFrames

- Repositório: https://github.com/heygen-com/hyperframes
- Licença do repositório: Apache-2.0.
- Uso nesta skill: skills oficiais para agentes, composição HTML/CSS/JavaScript, prévia e render MP4.
- Comandos conferidos no README oficial: `npx skills add heygen-com/hyperframes`, `npx hyperframes skills update`, `claude plugin marketplace add heygen-com/hyperframes`, `claude plugin install hyperframes@hyperframes`, `npx hyperframes init`, `npx hyperframes preview`, `npx hyperframes render`.
- Requisitos citados no README: Node.js 22.19+ e FFmpeg.
- Ressalva: serviços hospedados, créditos, modelos e assets da HeyGen podem ter termos/custos próprios; a licença Apache-2.0 do framework não cobre automaticamente esses serviços nem assets de terceiros.

### faster-whisper

- Repositório: https://github.com/SYSTRAN/faster-whisper
- Licença: MIT.
- Uso nesta skill: transcrição local com `word_timestamps=True`.
- Requisitos citados: Python 3.9 ou maior; instalação por `pip install faster-whisper`; GPU NVIDIA exige bibliotecas CUDA/cuDNN compatíveis.
- Ressalva: confira a licença e os termos do modelo/checkpoint escolhido e o custo de download/armazenamento. Timestamp por palavra é estimativa do modelo e precisa de conferência.

### FFmpeg

- Licença e considerações: https://ffmpeg.org/legal.html
- Resumo: FFmpeg é em geral LGPL-2.1+, mas partes opcionais e bibliotecas externas podem mudar a licença do binário, inclusive para GPL ou não redistribuível em combinações nonfree.
- Uso nesta skill: inspeção com ffprobe, `silencedetect`, cortes, fades, loudness, frames e exportação.
- Ressalva: para uso interno de edição, o ponto crítico costuma ser não redistribuir binário sem cumprir a licença aplicável. Isto não é aconselhamento jurídico.

### video-use

- Repositório: https://github.com/browser-use/video-use
- Licença: MIT.
- Uso nesta skill: alternativa pronta pesquisada, não rota padrão.
- Capacidades descritas no README: cortar hesitações/espaços mortos, legendas queimadas, overlays por HyperFrames/Remotion/Manim/PIL, autoavaliação do render e memória de sessão.
- Ressalva central: a transcrição padrão usa ElevenLabs Scribe e pede chave de API. Isso envolve custo potencial, termos do serviço e envio de áudio para fora da máquina. Só usar com consentimento explícito e sem expor segredo.

### Remotion

- Licença: https://www.remotion.dev/docs/license/faq
- Uso nesta skill: alternativa de composição em React.
- Resumo oficial: Free License para indivíduos (uso pessoal ou comercial), organização/equipe de até 3 pessoas, organizações sem fins lucrativos e avaliação ainda não comercial. Fora dessas hipóteses, Company License.
- Ressalva: não chamar Remotion de open source sem qualificar; verificar elegibilidade e termos vigentes antes de uso em empresa/agência ou automação.

## Assets e referências

- Vídeo de referência serve para análise de princípios. Não reutilize trechos, música, voz, logo, marca d’água, layout exato ou texto sem direito/autorização.
- Música, efeitos sonoros, fontes, fotos, vídeos de banco e ícones precisam de licença compatível com o uso pretendido, inclusive comercial e redes sociais.
- Registre origem e licença em `assets/licenses.md` no projeto do usuário.
- Se a licença estiver ambígua, substitua o asset ou deixe a pendência explícita para decisão do usuário.
