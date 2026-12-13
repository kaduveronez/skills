---
name: unlimited-svg
description: "Redesenha qualquer imagem como um SVG estruturado e editável, localmente, com o modelo multimodal Unlimited-SVG da Baidu (ERNIE): instalação e inferência com Transformers e vLLM, preparo da imagem em canvas 2048×2048 e temperatura por tipo de imagem, a partir do modelo no Hugging Face."
---

# Qualquer Imagem vira SVG — Unlimited-SVG da Baidu

## Quando usar

- Use esta skill quando o usuário pedir para transformar uma imagem (foto, ilustração, logotipo, diagrama, desenho) num SVG estruturado e editável.
- Use esta skill quando o usuário pedir para vetorizar uma imagem localmente, sem depender de API paga de fronteira.
- Use esta skill quando o usuário pedir para gerar SVG a partir de imagem com controle de fidelidade: geometria exata para CAD e diagramas, ou traços mais soltos para fotos e cenas naturais.
- Não use esta skill quando o objetivo for apenas redimensionar ou converter raster para raster (PNG, JPG) — ela redesenha a imagem como vetor, não converte formato.
- Não use esta skill sem GPU NVIDIA com suporte a BF16 e Linux x86-64 — o modelo roda localmente e exige esse hardware.

## O que o modelo faz

O Unlimited-SVG, da equipe multimodal ERNIE da Baidu, é um modelo multimodal de imagem-para-texto que redesenha qualquer imagem como um SVG estruturado e editável. Ele foi lançado em 01/12/2026 e está no Hugging Face como `baidu/Unlimited-SVG`, licença MIT, com demonstração no Hugging Face Spaces.

O problema que ele resolve: gerar o SVG completo de uma imagem complexa passa fácil de 10 mil tokens — um regime em que modelos grandes ficam lentos e caros. Ele ataca o gargalo dos dois lados:

- **Na entrada:** o codificador DeepEncoder comprime uma imagem inteira de 2048×2048 em apenas 1024 tokens visuais, preservando detalhes finos como texto pequeno, traços finos e coordenadas espaciais exatas.
- **Na decodificação:** a arquitetura mixture-of-experts (MoE) ativa apenas cerca de 0,5B de parâmetros por token, sobre um total de ~3,3B de parâmetros em BF16. Com prefixo visual pequeno e computação esparsa, ele sustenta geração longa em tempo real, bem além de 10 mil tokens, num modelo compacto que roda localmente — em vez de depender de APIs pesadas de fronteira.

## Requisitos

- Linux x86-64.
- Python 3.12, gerenciado com `uv`.
- GPU NVIDIA compatível com BF16, com driver instalado.
- Conexão na primeira execução para baixar os pesos do Hugging Face (cerca de 6,7 GB; depois ficam no cache local e as execuções seguintes reutilizam).
- O modelo usa código personalizado (`trust_remote_code=True`) — rode apenas o código oficial do repositório `baidu/Unlimited-SVG`.

## Preparação da imagem de entrada

Antes de inferir, a imagem passa por um preparo fixo — não pule esta etapa, porque o modelo espera exatamente este formato:

1. Corrija a orientação pelos metadados EXIF.
2. Componha a transparência sobre branco: pixels transparentes viram branco, para não ficarem pretos.
3. Ajuste a imagem para um canvas de 2048×2048 com `ImageOps.pad`, redimensionando o lado maior para 2048 pixels e preservando a proporção, sem recorte (tiling) e com fundo cinza.
4. O prompt de inferência é `<image> SVG:` e a saída é um arquivo SVG validado como XML, com até 30 mil tokens.

Depois de gerar, extraia o trecho entre `<svg` e `</svg>` da saída bruta, valide como XML e só então salve como `.svg`. Se não houver um SVG completo na saída, trate como geração incompleta e regenere — não salve um arquivo parcial.

## Temperatura por tipo de imagem

A geração padrão é determinística (gulosa): `do_sample=False` no Transformers e `temperature=0` no vLLM. Ajuste a temperatura conforme o tipo de imagem:

- **CAD, diagramas, gráficos e qualquer imagem que precise de detalhe exato:** temperatura baixa, de `0` a `0,3`, para preservar geometria e texto com precisão.
- **Cenas naturais e fotos:** temperatura mais alta, de `0,5` a `0,8`, para evitar repetições em loop e incentivar traços mais variados.

Para amostrar com Transformers, passe `do_sample=True` e uma `temperature`; com vLLM, defina `temperature` na requisição.

## Inferência com Transformers

Instale as dependências:

```bash
uv venv .venv-svg-hf --python 3.12
uv pip install --python .venv-svg-hf/bin/python \
  torch==2.6.0 torchvision==0.21.0 transformers==4.46.3 tokenizers==0.20.3 \
  safetensors==0.8.0 pillow==13.0.0 einops==0.8.2 addict==2.4.0 \
  easydict==1.14 accelerate==1.16.0 requests==2.34.2 \
  huggingface_hub==0.36.0
```

O fluxo de inferência, com o script de referência da página do modelo (`infer_hf.py`, no Hugging Face):

1. Baixe o modelo com `snapshot_download("baidu/Unlimited-SVG")` e carregue com `AutoModel.from_pretrained` em `torch.bfloat16`, com `trust_remote_code=True`.
2. Prepare a imagem como descrito acima (EXIF, transparência sobre branco, canvas 2048×2048).
3. Chame `model.infer` com o prompt `<image> SVG:`, `base_size=2048`, `image_size=2048`, `crop_mode=False` e `max_new_tokens=30000`.
4. Extraia o `<svg>...</svg>` da saída, valide como XML e salve em `output.svg`.

Rode com:

```bash
CUDA_VISIBLE_DEVICES=0 .venv-svg-hf/bin/python infer_hf.py /caminho/para/imagem.png
```

## Inferência com vLLM

Instale as dependências:

```bash
uv venv .venv-svg-vllm --python 3.12
uv pip install --python .venv-svg-vllm/bin/python \
  vllm==0.33.0 torch==2.14.0 nvidia-cudnn-cu13==9.24.0.43 \
  openai==3.60.0 pillow==13.0.0
```

Antes de subir o servidor, configure o processador de imagem do vLLM para 2048×2048 sem recorte, editando `vllm/transformers_utils/processors/deepseek_ocr.py` na instalação: `BASE_SIZE = 2048`, `IMAGE_SIZE = 2048`, `CROP_MODE = False`.

Suba o servidor num terminal:

```bash
VLLM_CUDNN_LIB="$PWD/.venv-svg-vllm/lib/python3.12/site-packages/nvidia/cudnn/lib"
LD_LIBRARY_PATH="$VLLM_CUDNN_LIB${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}" \
  CUDA_VISIBLE_DEVICES=0 VLLM_USE_V2_MODEL_RUNNER=0 TRITON_ALLOW_NON_CONSTEXPR_GLOBALS=1 \
  .venv-svg-vllm/bin/vllm serve baidu/Unlimited-SVG \
  --served-model-name Unlimited-SVG --trust-remote-code \
  --no-enable-prefix-caching --mm-processor-cache-gb 0 \
  --limit-mm-per-prompt '{"image":1}' --max-model-len 32768 --max-num-seqs 1 \
  --gpu-memory-utilization 0.8 \
  --compilation-config '{"cudagraph_mode":"FULL_DECODE_ONLY","cudagraph_capture_sizes":[1,2,4,8]}' \
  --host 127.0.0.1 --port 10000
```

Num segundo terminal, rode o cliente de referência da página do modelo (`infer_vllm.py`): ele prepara a imagem no mesmo canvas 2048×2048, envia para a API compatível com OpenAI em `http://127.0.0.1:10000/v1` com o modelo `Unlimited-SVG`, prompt `<image> SVG:`, `temperature=0`, `top_p=1`, `max_tokens=30000`, extrai o SVG da resposta, valida como XML e salva em `output-vllm.svg`.

```bash
.venv-svg-vllm/bin/python infer_vllm.py /caminho/para/imagem.png
```

## Limites

- Exige GPU NVIDIA com BF16 e Linux x86-64; não roda em CPU nem em Mac.
- A primeira execução baixa ~6,7 GB de pesos; sem conexão nessa hora, não há como rodar.
- Gerações longas (até 30 mil tokens) levam tempo mesmo com a arquitetura esparsa — para imagens muito complexas, espere uma geração demorada.
- O SVG gerado é uma releitura da imagem pelo modelo, não uma cópia exata: texto pequeno e geometria podem sair com pequenas diferenças — confira o resultado antes de usar em produção, e use temperatura baixa quando a fidelidade for crítica.
- O modelo usa código personalizado do repositório oficial; não carregue pesos de fontes não verificadas com `trust_remote_code=True`.

## Fonte

Modelo Unlimited-SVG, da equipe multimodal ERNIE da Baidu — https://huggingface.co/baidu/Unlimited-SVG (licença MIT). Citação: "Unlimited SVG Works: Trace On — Projection of Visual Worlds into SVG-Anything", Baidu ERNIE, Multimodal Team, 2026. Demonstração no Hugging Face Spaces; a página do modelo lista 18 Spaces usando o modelo.
