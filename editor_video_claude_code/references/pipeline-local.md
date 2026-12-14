# Pipeline local — scripts e formatos

Use estes trechos como ponto de partida dentro da pasta do projeto. Eles não substituem a revisão do plano nem a audição da prévia.

## Transcrição com faster-whisper

Salve como `work/transcrever.py` no projeto do usuário:

```python
#!/usr/bin/env python3
import argparse
import json
from pathlib import Path

from faster_whisper import WhisperModel


def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument("input")
    parser.add_argument("output")
    parser.add_argument("--model", default="small")
    parser.add_argument("--device", default="cpu")
    parser.add_argument("--compute-type", default="int8")
    parser.add_argument("--language", default="pt")
    args = parser.parse_args()

    model = WhisperModel(
        args.model,
        device=args.device,
        compute_type=args.compute_type,
    )
    segments, info = model.transcribe(
        args.input,
        language=args.language or None,
        beam_size=5,
        word_timestamps=True,
        vad_filter=False,
    )

    result = {
        "language": info.language,
        "language_probability": info.language_probability,
        "segments": [],
        "words": [],
    }
    for segment in segments:  # segments é um gerador: iterar executa a transcrição
        result["segments"].append(
            {
                "start": segment.start,
                "end": segment.end,
                "text": segment.text.strip(),
            }
        )
        for word in segment.words or []:
            result["words"].append(
                {
                    "start": word.start,
                    "end": word.end,
                    "word": word.word.strip(),
                    "probability": word.probability,
                }
            )

    Path(args.output).write_text(
        json.dumps(result, ensure_ascii=False, indent=2),
        encoding="utf-8",
    )


if __name__ == "__main__":
    main()
```

Exemplo em CPU:

```bash
.venv/bin/python work/transcrever.py raw/video.mp4 work/transcript.json \
  --model small --device cpu --compute-type int8 --language pt
```

Notas:

- O primeiro uso de um modelo pode baixar arquivos; avise e peça autorização.
- Em GPU NVIDIA compatível, avalie `--device cuda --compute-type float16` e um modelo maior. Confira os requisitos de CUDA/cuDNN da versão instalada.
- `vad_filter=False` preserva a leitura das pausas para a decisão editorial. Se ativar VAD, compare os timestamps antes de cortar.
- Corrija nomes e termos no JSON ou numa camada de glossário antes de gerar a legenda.

## Detecção de silêncios

```bash
ffmpeg -hide_banner -i raw/video.mp4 \
  -af silencedetect=noise=-35dB:d=0.35 \
  -f null - 2> work/silences.log
```

- `noise`: tolerância de volume; calibre pelo ruído de fundo.
- `d`: duração mínima do silêncio para registrar.
- O log é evidência para a EDL, não uma ordem automática de corte.

## EDL mínima

```json
{
  "source": "raw/video.mp4",
  "version": 1,
  "keep": [
    {
      "start": 0.420,
      "end": 8.910,
      "reason": "gancho completo, sem a hesitação inicial",
      "transcript": "texto correspondente ao trecho"
    },
    {
      "start": 9.480,
      "end": 21.300,
      "reason": "remove repetição entre 8.910 e 9.480",
      "transcript": "texto correspondente ao trecho"
    }
  ],
  "removed": [
    {
      "start": 8.910,
      "end": 9.480,
      "reason": "pausa longa + frase repetida",
      "approved": true
    }
  ]
}
```

Valide antes de renderizar:

- intervalos crescentes, sem sobreposição e dentro da duração da fonte;
- nenhum corte no meio de palavra sem justificativa;
- handles de respiração preservados;
- soma dos trechos próxima da duração-alvo;
- toda remoção relevante com motivo e aprovação.

## Corte-base com FFmpeg

O agente deve gerar o `filter_complex` a partir da EDL aprovada. Exemplo com dois trechos:

```bash
ffmpeg -i raw/video.mp4 -filter_complex \
"[0:v]trim=start=0.420:end=8.910,setpts=PTS-STARTPTS[v0];\
[0:a]atrim=start=0.420:end=8.910,asetpts=PTS-STARTPTS,afade=t=in:st=0:d=0.03,afade=t=out:st=8.460:d=0.03[a0];\
[0:v]trim=start=9.480:end=21.300,setpts=PTS-STARTPTS[v1];\
[0:a]atrim=start=9.480:end=21.300,asetpts=PTS-STARTPTS,afade=t=in:st=0:d=0.03,afade=t=out:st=11.790:d=0.03[a1];\
[v0][a0][v1][a1]concat=n=2:v=1:a=1[v][a]" \
-map "[v]" -map "[a]" -c:v libx264 -pix_fmt yuv420p -c:a aac -b:a 192k \
work/cut-v01.mp4
```

O `st` do fade-out é a duração do trecho menos a duração do fade. Para muitos trechos, gere o comando por script e salve o comando final em `work/` para auditoria. Reencode é o caminho seguro para precisão de palavra; cópia de stream corta por keyframe e pode deslocar o ponto desejado.

## Remapear legenda após o corte

Para cada palavra mantida:

1. encontre o intervalo da EDL que contém o início da palavra;
2. novo início = soma das durações dos trechos anteriores + (início original − início do trecho);
3. aplique o mesmo deslocamento ao fim;
4. descarte palavras removidas e sinalize palavras cortadas parcialmente para revisão.

Depois agrupe em blocos de legenda por frase/respiração. Não confie só no agrupamento automático.

## Checagens rápidas

Frames nos cortes e animações:

```bash
ffmpeg -hide_banner -i preview/preview-v01.mp4 \
  -vf "fps=1,scale=270:-1,tile=6x6" -frames:v 1 work/contact-sheet.jpg
```

Loudness integrado aproximado para comparar versões:

```bash
ffmpeg -hide_banner -i preview/preview-v01.mp4 \
  -af loudnorm=I=-14:TP=-1.5:LRA=11:print_format=json \
  -f null -
```

O alvo de loudness depende da plataforma e do tipo de vídeo; não trate `-14 LUFS` como regra universal. Compare voz, música e efeitos ouvindo no celular.

## Exportação final

```bash
ffmpeg -i preview/preview-v03.mp4 \
  -c:v libx264 -pix_fmt yuv420p -profile:v high -level 4.1 \
  -c:a aac -b:a 192k -movflags +faststart \
  exports/video-final.mp4
```

Não faça upscale só para atingir preset. Se precisar redimensionar/recortar, decida enquadramento com o usuário e confira rosto, produto e área segura da legenda.
