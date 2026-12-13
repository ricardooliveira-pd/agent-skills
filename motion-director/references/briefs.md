# Briefs de direção

Preencher antes de gerar. Campo vazio = perguntar ao Ricardo ou propor default explícito, nunca inventar em silêncio.

## Vídeo (Higgsfield ou híbrido) — shot list

| # | Duração | Plano | Ângulo | Movimento | Lente/óptica | Ação | Luz | Áudio |
|---|---|---|---|---|---|---|---|---|
| 1 | 4s | medium shot | eye-level | slow push in | 85mm, shallow DoF | … | golden hour | ambience: … |

Cabeçalho do projeto (uma vez):
- **Objetivo / onde publica:** (Reels, site, evento…) → define aspect ratio, fps, duração
- **Gancho (0–3s):**
- **Estilo + cor:** (ex: product commercial, warm palette) — checar board de Inspiration
- **Continuidade:** imagem de referência do personagem/produto? start/end frame?
- **Negativo:** substantivos (text, watermark, extra fingers…)
- **Áudio:** nativo ligado/desligado (trilha vem depois?)

Montagem do prompt (inglês, um movimento por plano):
`[plano + ângulo] of [assunto concreto] [ação] in [cena, hora, clima]. [movimento], [lente]. [luz], [estilo + cor], [tempo]. Audio: … Negative: …`

## Animação em código (Remotion / GSAP / CSS / SVG / Lottie)

| Elemento | Gatilho | De → para | Duração | Easing | Stagger | Repetição |
|---|---|---|---|---|---|---|
| título (palavras) | load | y+12px, opacity 0 → 0, 1 | 500ms | ease-out | 80ms | 1x |

- **Coreografia:** ordem de entrada (ex: título → subtítulo → CTA → imagem)
- **Reduced-motion:** fallback (aparecer sem deslocamento)
- **Tipografia:** escala usada (ratio) e fonte da marca
- **Saída:** página web, MP4 (Remotion/huashu-design), GIF, Lottie JSON

## Prompt para o Opus (rotas de código que viram vídeo)

Formato em blocos, validado nos melhores prompts do prompt-motion.com (2026-10-20). Escrever em inglês, com números.

```
<inputs>     o que pedir ao Ricardo (marca, fotos, trilha ~120 BPM, cor de destaque) + defaults se ele pular
<direction>  conceito em 1 linha · formato (1920x1080 / 1440x1440 / 1080x1920, 60fps) · paleta (≤3 cores + P&B)
             · 1 fonte (+1 de apoio) · linguagem de câmera · regra de continuidade ("cada cena nasce da anterior")
             Banned: lista explícita (ver abaixo)
<structure>  BPM e nº de compassos · uma linha por ato (gancho → técnicas → clímax → título final) · loop?
<build>      HTML único com seek(t) · molas fechadas · render Playwright + motion blur · 1 quadro por batida antes do render
<gotchas>    as armadilhas que se aplicam (codigo-opus.md §13)
<start>      "mostre o conceito + storyboard batida a batida antes de codar" (ou: "construa sem perguntar")
```

### Tempo musical (estrutura em compassos, não em segundos)
- 120 BPM = 1 batida a cada 0,5s; 1 compasso = 4 batidas = 2s. 15s ≈ 7,5 compassos.
- Regra de ritmo: **algo acontece em toda batida**; nenhuma pausa maior que 0,5–1s.
- Desenho padrão: compasso 1 = gancho · 1 técnica por compasso · penúltimo = momento mais forte · meio compasso final = título e quadro igual ao primeiro (loop).
- Trilha real: extrair o grid de batidas (numpy/librosa), começar num tempo forte, cair o clímax no *drop*.
- Sem trilha: gerar em código com Web Audio `OfflineAudioContext` (bumbo por batida, *riser* antes do clímax, *hit* em cada troca de cena) → WAV → mux.

### Banned (vícios que entregam "feito por IA")
Explosão de partículas · glow em tudo · lens flare · tremida de câmera · RGB split · crossfade/blur-in como transição
· gradiente genérico · easing com quique · pausa > 0,5s · objeto girando devagar como ideia principal · cara de template.
Incluir sempre no `<direction>`; remover um item só se o Ricardo pedir o efeito.
