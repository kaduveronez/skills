---
name: sistema-avatar
description: "Implementa um componente de avatar robusto em 6 regras: cadeia de fallback foto→iniciais→ícone, cor determinística derivada do nome, duas iniciais (uma em 16px), pilha de grupo com teto de 4 + contador, presença em anel e escala fechada de 24/32/48px. Use ao criar ou revisar avatares, listas de usuários, comentários, presença online ou grupos de participantes em qualquer interface."
---

# Sistema de Avatar — fallback, cor determinística e presença

> Fonte: reel de @designmotionhq (UX Patterns · Design + Motion) com o sistema de avatar em 6 regras, validado e complementado contra design systems públicos — Radix Avatar (MIT), shadcn/ui Avatar (MIT) e Material Design 3 / MUI Avatar (MIT). Síntese original em português; nenhum texto ou código foi copiado das fontes.

Avatar parece trivial e quebra em produção: a foto não carrega, o nome é composto, o grupo tem 40 pessoas, o status vira um segundo badge competindo com a foto. As 6 regras abaixo fecham essas decisões uma vez, com números, para o componente se comportar igual em toda tela.

## Quando usar

- Use ao criar ou revisar qualquer avatar: lista de usuários, comentários, header, perfil, menções, participantes de um grupo ou sala.
- Use quando houver presença online (online/ausente/ocupado/offline) ou pilha de avatares sobrepostos.
- Use para auditar uma interface existente: cada regra vira um item de checklist com número para conferir.

## As 6 regras

### 1. Cadeia de fallback: foto → iniciais → ícone, nunca quadrado quebrado

O avatar sempre mostra alguma coisa, nesta ordem:

1. **Foto**, se existir e carregar.
2. **Iniciais** do nome, se não houver foto ou ela falhar.
3. **Ícone genérico** de pessoa, se nem nome houver (usuário anônimo, conta excluída, dado ainda carregando sem identidade).

O ícone de imagem quebrada do navegador nunca chega à tela — ele é o padrão do browser para `src` falho, então o `onError` é o caminho principal, não um caso de borda: a maioria dos usuários não tem foto. A caixa tem tamanho fixo desde o primeiro paint (largura = altura = token de tamanho), então a troca foto→iniciais não desloca o layout.

Detalhe de implementação que evita piscada: segure o fallback por ~600 ms enquanto a foto carrega (é o `delayMs={600}` do Radix). Foto que chega rápido nunca mostra as iniciais; conexão lenta mostra iniciais em vez de buraco. Sem foto nenhuma (`src` vazio), as iniciais aparecem na hora, sem espera.

### 2. Cor determinística derivada do nome

Sem foto, o fundo das iniciais tem cor derivada do nome por hash: **mesma pessoa, mesma cor, em toda tela e toda sessão**. Nada de cor aleatória por render (a pessoa "muda de cor" ao rolar a lista) nem cor guardada no banco só para isso.

A forma segura de gerar a cor é o hash escolher dentro de uma **paleta fechada pré-validada** (8–12 cores), não um hue livre de HSL: hues amarelo/verde com texto branco reprovam no contraste. Cada cor da paleta já nasce aprovada com iniciais brancas em **≥ 4.5:1** (WCAG AA para texto). Se gerar por HSL, fixe saturação e luminosidade em faixa escura o bastante (ex.: `hsl(h 55% 38%)`) e teste os hues problemáticos (40–90°) antes de publicar.

A cor é ajuda de reconhecimento, não identificação: duas pessoas vão colidir na mesma cor, e quem não distingue cores não lê nada dela. As iniciais carregam o significado; a cor só acelera o olho.

### 3. Duas iniciais por padrão, uma em tamanho minúsculo

- **Duas iniciais**: primeira letra do primeiro nome + primeira letra do último sobrenome ("Kadu Veronez" → KV). Ignore preposições ("de", "da", "dos") ao escolher o sobrenome.
- **Nome único** (monônimo ou só primeiro nome): uma inicial.
- **16 px** (menção inline, célula densa): uma inicial só — duas letras viram borrão.
- Nunca três iniciais: ilegível em 24 px e nomes não rendem três partes confiáveis.
- Tipografia: fonte das iniciais ≈ **40% do diâmetro** (24 px → 10 px; 32 px → 13 px; 48 px → 19 px), peso 500–600, caixa alta, centralizada nos dois eixos. Remova acento só se a fonte não renderizar bem; "Á" é inicial válida.

### 4. Pilha de grupo: teto de 4 visíveis + contador

Grupo sobreposto mostra **no máximo 4 avatares** e um contador de excedentes no mesmo formato circular: 7 pessoas → 4 avatares + `+3`. O contador é um avatar a mais na pilha (mesmo tamanho, fundo neutro, texto `+N`), não um texto solto ao lado.

- Sobreposição: cada avatar avança ~**2/3 do diâmetro** (margem negativa de 1/3: em 32 px, `margin-left: -11px` a partir do segundo).
- Separação: anel de **2 px na cor da superfície** ao redor de cada avatar, para a sobreposição não virar mancha — o anel acompanha o fundo onde a pilha está (card, header, modal).
- Ordem: quem importa primeiro (você, depois quem está online, depois os demais); o contador fecha a pilha.
- Todos os avatares da pilha têm o mesmo tamanho. Misturar tamanhos numa pilha quebra o ritmo.
- A pilha inteira é um alvo só: clique abre a lista completa de participantes. Tooltip ou `aria-label` resume: "Ana, Bruno, Carla, Diego e mais 3".

### 5. Presença como anel no próprio avatar, sem segundo badge

Status (online, ausente, ocupado, offline) é um **anel colorido ao redor do avatar**, não um ponto/badge separado competindo com a foto e com notificações. Um sinal só, no lugar onde o olho já está.

- Anel de **2 px** (3 px em 48 px), afastado da foto por um respiro de 2 px na cor da superfície (`box-shadow: 0 0 0 2px <superfície>, 0 0 0 4px <cor do status>` ou `outline` + `outline-offset`).
- Cores convencionais: online verde, ausente amarelo/âmbar, ocupado vermelho, offline cinza neutro (ou sem anel — offline é o estado padrão, ausência de sinal também comunica).
- Em 16 px não há anel: não cabe. Presença só a partir de 24 px.

**Ressalva de acessibilidade (WCAG 1.4.1, uso de cor):** anel colorido sozinho não comunica status para quem não distingue as cores nem para leitor de tela. O anel é o sinal visual; o status também vai **em texto**: `aria-label="Ana Souza, online"` no avatar ou um `sr-only` ao lado, e tooltip no hover/foco. Cor reforça, texto informa. Se o produto precisa distinguir ausente de ocupado sem depender de cor, diferencie também por forma do anel (sólido = online, tracejado = ausente) — nunca só pelo matiz.

### 6. Escala fechada de três tamanhos: 24 / 32 / 48 px

Três tamanhos, sem exceção por tela. Tamanho aleatório (28 aqui, 36 ali) quebra o ritmo vertical das listas.

| Token | Tamanho | Uso | Iniciais |
|---|---|---|---|
| `sm` | 24 px | lista densa, linha de tabela, menção inline | 2 (1 se cair para 16 px) |
| `md` | 32 px | padrão: comentários, listas, header | 2 |
| `lg` | 48 px | perfil, card de pessoa, onde a pessoa é o assunto | 2 |

Fora da escala, só dois casos: **16 px** inline no meio do texto (uma inicial, sem presença) e avatar de página de perfil/hero (64–96 px), que é imagem de destaque, não componente de lista. Sirva a foto com **2× o tamanho de exibição** (retina) e nada maior que isso.

Forma: **círculo para pessoas**; quadrado com cantos arredondados (raio ~25% do lado) para organizações, times e workspaces — a forma já diz que tipo de entidade é, antes de ler o nome.

## Tokens

```css
:root {
  --avatar-sm: 24px;
  --avatar-md: 32px;
  --avatar-lg: 48px;
  --avatar-ring: 2px;               /* anel de separação/presença */
  --avatar-surface: #fff;           /* cor do fundo onde o avatar está */
  --avatar-presence-online: #1a9e54;
  --avatar-presence-away: #d97706;
  --avatar-presence-busy: #dc2626;
  --avatar-presence-offline: #9ca3af;
}
```

## Implementação de referência (React)

Código original, sem dependência. Com Radix/shadcn, a mesma lógica mora dentro de `Avatar`/`AvatarImage`/`AvatarFallback` (com `delayMs={600}` no fallback).

```tsx
// Paleta fechada: cada cor já passa 4.5:1 com texto branco.
const PALETTE = [
  "#b3261e", "#7c3aed", "#1d4ed8", "#0f766e",
  "#b45309", "#be185d", "#4338ca", "#15803d",
  "#a21caf", "#0369a1", "#c2410c", "#4d7c0f",
];

function hashName(name: string): number {
  let h = 0;
  for (let i = 0; i < name.length; i++) {
    h = (h * 31 + name.charCodeAt(i)) | 0;
  }
  return Math.abs(h);
}

export function colorForName(name: string): string {
  return PALETTE[hashName(name.trim().toLowerCase()) % PALETTE.length];
}

const PARTICLES = new Set(["de", "da", "do", "das", "dos", "e"]);

export function initials(name: string, size: number): string {
  const parts = name.trim().split(/\s+/).filter(p => !PARTICLES.has(p.toLowerCase()));
  if (parts.length === 0) return "";
  if (size <= 16 || parts.length === 1) return parts[0][0].toUpperCase();
  return (parts[0][0] + parts[parts.length - 1][0]).toUpperCase();
}
```

```tsx
import { useState } from "react";

type Presence = "online" | "away" | "busy" | "offline";

interface AvatarProps {
  name?: string;
  src?: string;
  size?: 16 | 24 | 32 | 48;
  presence?: Presence;
  /** true quando o nome já está impresso ao lado do avatar */
  nameBeside?: boolean;
}

export function Avatar({ name, src, size = 32, presence, nameBeside }: AvatarProps) {
  const [failed, setFailed] = useState(false);
  const showPhoto = Boolean(src) && !failed;
  const letters = name ? initials(name, size) : "";
  const label = name
    ? presence ? `${name}, ${presenceLabel(presence)}` : name
    : "Usuário";
  const ring = presence && size >= 24
    ? `0 0 0 2px var(--avatar-surface), 0 0 0 4px var(--avatar-presence-${presence})`
    : undefined;

  return (
    <span
      role="img"
      aria-label={nameBeside && !presence ? undefined : label}
      aria-hidden={nameBeside && !presence || undefined}
      title={presence ? label : undefined}
      style={{
        width: size, height: size, borderRadius: "50%",
        display: "inline-flex", alignItems: "center", justifyContent: "center",
        flex: "none", overflow: "hidden", boxShadow: ring,
        background: showPhoto ? "transparent" : name ? colorForName(name) : "#e5e7eb",
        color: "#fff", fontSize: Math.round(size * 0.4), fontWeight: 600,
        userSelect: "none",
      }}
    >
      {showPhoto ? (
        <img
          src={src}
          alt=""
          width={size} height={size}
          style={{ width: "100%", height: "100%", objectFit: "cover" }}
          onError={() => setFailed(true)}
        />
      ) : letters ? (
        <span aria-hidden="true">{letters}</span>
      ) : (
        <PersonIcon size={Math.round(size * 0.6)} />
      )}
    </span>
  );
}

function presenceLabel(p: Presence) {
  return { online: "online", away: "ausente", busy: "ocupado", offline: "offline" }[p];
}
```

Pilha de grupo com teto de 4 e contador:

```tsx
export function AvatarStack({ people, size = 32 }: {
  people: { name: string; src?: string }[];
  size?: 24 | 32 | 48;
}) {
  const visible = people.slice(0, 4);
  const extra = people.length - visible.length;
  const overlap = -Math.round(size / 3);
  const names = visible.map(p => p.name).join(", ");
  return (
    <span
      role="img"
      aria-label={extra > 0 ? `${names} e mais ${extra}` : names}
      style={{ display: "inline-flex" }}
    >
      {visible.map((p, i) => (
        <span key={p.name} style={{
          marginLeft: i === 0 ? 0 : overlap,
          borderRadius: "50%",
          boxShadow: "0 0 0 2px var(--avatar-surface)",
          zIndex: visible.length - i,
        }}>
          <Avatar name={p.name} src={p.src} size={size} nameBeside />
        </span>
      ))}
      {extra > 0 && (
        <span aria-hidden="true" style={{
          width: size, height: size, borderRadius: "50%",
          marginLeft: overlap, display: "inline-flex",
          alignItems: "center", justifyContent: "center",
          background: "#f3f4f6", color: "#374151",
          fontSize: Math.round(size * 0.36), fontWeight: 600,
          boxShadow: "0 0 0 2px var(--avatar-surface)",
        }}>
          +{extra}
        </span>
      )}
    </span>
  );
}
```

## Acessibilidade

- **Nome acessível**: o avatar anuncia a pessoa, não as letras. `aria-label="Ana Souza"` (ou `alt="Ana Souza"` na foto), nunca "AS" nem "avatar"/"foto de perfil".
- **Nome ao lado**: se o nome já está impresso junto do avatar (cabeçalho de comentário), o avatar é decorativo — `alt=""`/`aria-hidden` — para o leitor de tela não repetir o nome. Exceção: presença continua precisando de texto (`sr-only` "online").
- **Presença em texto**: status nunca só por cor (WCAG 1.4.1). `aria-label` com o status, tooltip no hover e no foco.
- **Contraste**: iniciais brancas sobre a cor gerada ≥ **4.5:1**. Valide a paleta inteira de uma vez; cor nova só entra aprovada.
- **Interativo**: avatar clicável mora dentro de `<button>` ou `<a>` de verdade, com foco visível e alvo de toque de **44 px** mesmo que o visual seja 24/32 px (padding invisível ao redor).
- **Foto decorativa vs. informativa**: em pilha de grupo, um `aria-label` só resume todo mundo; avatares individuais ficam `aria-hidden` para não virar uma lista de nomes soltos.

## Anti-padrões

- **Quadrado quebrado ou círculo vazio** quando a foto falha — a cadeia de fallback é o componente; sem ela não há avatar.
- **Cor aleatória por render** ou cor salva por usuário sem necessidade: a mesma pessoa muda de cor entre telas e perde o reconhecimento.
- **Hue livre sem trava de contraste**: amarelo/verde claro com inicial branca reprova em 4.5:1.
- **Três iniciais** ou iniciais de nome composto inteiro ("Maria Clara Souza" → MCS): ilegível e inconsistente.
- **Pilha sem teto**: 12 avatares sobrepostos viram uma lagarta; teto de 4 + `+N`.
- **Badge de presença + badge de notificação + anel** ao mesmo tempo: um sinal de status só, no anel; notificação é outro componente, em outro canto, se existir.
- **Status só por cor**, sem texto: reprova WCAG 1.4.1 e some para daltônicos.
- **Tamanho fora da escala** por tela (28, 36, 40 px "só aqui"): quebra o ritmo das listas.
- **Avatar sem nome em lugar nenhum** (só iniciais, sem tooltip/`aria-label`): iniciais são ajuda de reconhecimento, não identificação.
- **Foto gigante servida em 32 px**: sirva 2× o tamanho de exibição, não o upload original.

## Checklist rápido

1. Foto falhou ou não existe → iniciais; sem nome → ícone. Nunca imagem quebrada.
2. Cor sai de hash do nome sobre paleta validada (≥ 4.5:1 com branco); mesma pessoa, mesma cor sempre.
3. Duas iniciais (primeiro + último nome); uma em 16 px ou nome único; fonte ≈ 40% do diâmetro.
4. Pilha: máx. 4 + `+N`, sobreposição de 1/3, anel de 2 px na cor da superfície, um tamanho só.
5. Presença no anel (2 px, a partir de 24 px), sem segundo badge — e status também em texto.
6. Só 24/32/48 px (16 px inline; hero de perfil é exceção fora do componente).

## Skills relacionadas

- `ui_ux_pro_max` — inteligência de design mais ampla (estilos, paletas, diretrizes) quando o avatar faz parte de uma tela nova.
- `web_design_guidelines` — auditoria de interface contra as Web Interface Guidelines, incluindo os itens de acessibilidade citados aqui.
- `principios_ux_animacao` — princípios de UX e animação com números, para transições de presença/pilha e microinterações do avatar.
