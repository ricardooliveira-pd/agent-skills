# Animação como código (padrões validados com Opus 5.5)

Síntese própria (2026-10-15) a partir de github.com/yihui-dev/awesome-opus5-5-videos (700+ prompts de vídeos
feitos pelo Opus 5.5 como código: Canvas, SVG+GSAP, Three.js/GLSL, Web Audio) e da prática em um projeto de cliente.
Usar nas rotas `gsap_css_web`, `svg`, `canvas_webgl` e `react_motion`.

## 1. O brief é uma partitura, não um adjetivo
- Toda animação vira uma **timeline com números**: duração por elemento (ms), offset, stagger, easing nomeado.
  Ex.: cartão 280ms · título 220ms · meta 160ms · stagger 60ms · `expo.out`.
- "Surpreendente", "elegante" → traduzir em 2–3 opções concretas e mostrá-las rodando (protótipo com
  seletor de variante + botão "repetir"), nunca escolher em silêncio.
- Ritmo também é número: flashes, pulsos e loops têm um padrão de tempo escrito (ex.: `0 · 120 · 900 · 1600 · 1720ms`).

## 2. Determinismo = dá para verificar
- Movimento é função do tempo da timeline (ou do número do quadro), não de `Date.now()`/`Math.random()` soltos.
  Aleatoriedade com semente fixa. Isso permite pausar, buscar um instante (`tl.seek(1.2)`) e fotografar.
- Loop: o quadro final tem que ser idêntico ao inicial (checar a "costura").

## 3. Laço de verificação (obrigatório antes de mostrar ao Ricardo)
1. Expor a timeline (`window.__tl`) no protótipo.
2. No navegador embutido: `__tl.pause(); __tl.seek(t)` em 4–6 instantes-chave → screenshot de cada um.
3. Conferir: overshoot, texto sobreposto, corte de acento, elemento fora do palco, flash/costura.
4. Corrigir só o trecho que falhou (patch), repetir. Não reescrever tudo.

## 4. Stack por tipo de efeito
| Efeito | Técnica |
|---|---|
| Texto por letra/palavra/linha, máscara, scramble | GSAP `SplitText` (todos os plugins GSAP são gratuitos desde a 3.13) |
| Traço SVG se desenhando, pulso correndo na linha | `DrawSVGPlugin` ou `stroke-dasharray/offset`; pulso = segmento curto de dash animado |
| Muitas partículas, linhas generativas, ruído | Canvas 2D (`draw(t)`), DPR limitado a 2 |
| Luz, distorção, líquido, shader | Three.js / GLSL (só se o ganho visual justificar o peso) |
| Em React/Next | `@gsap/react` `useGSAP()` (limpa sozinho), componente client isolado, SSR mostra o estado final |
| Vídeo exportável (MP4) | Remotion ou página HTML gravada (huashu-design) |

## 5. Segurança e acessibilidade de efeitos fortes
- Flash/estrobo: no máx. **3 flashes por segundo** (WCAG 2.3.1) e área limitada; nunca a tela inteira em branco puro.
- `prefers-reduced-motion`: estado final estático (sem flash, sem loop), conteúdo 100% legível.
- Texto animado: o texto real fica no DOM (ou `aria-label`); as letras divididas ficam `aria-hidden`.

## 6. Coreografia: um foco por vez
- Animar tudo junto vira bagunça (feedback de 15/10/2026). Escrever a sequência em **atos**,
  cada um com um protagonista, e só sobrepor o fim de um ato ao começo do próximo (~0,4–0,6s).
- Efeito forte (flash, estrobo) acontece **uma vez**, depois que o elemento assenta; nada de loop chamativo.
- Loop permitido só se for discreto (ex.: máscara percorrendo linhas finas, sem traço extra nem brilho).
- Painel do protótipo: seletor de variante + "repetir" + **barra de tempo** (scrub) para revisar ato por ato.

## 7. Posicionar arte vetorial "como no arquivo original"
- Medir no PSD/AI (camadas, offsets), não estimar no olho. Uma camada pode conter mais de uma cópia do traçado.
- Ajuste por correlação de imagem no canvas ajuda, mas pode cair em máximo local: conferir com sobreposição do raster.
- Provar numericamente o que foi pedido (ex.: "as pontas não aparecem" → calcular todas as pontas fora da tela).

## 8. Portar para React/Next (aprendido em 15/10/2026)
- Servidor renderiza o hero **completo**; o GSAP assume depois. CSS esconde `[data-pend]` só até o `data-ready` (colocado
  depois de `tl.render(0)`, antes do primeiro quadro) e `<noscript>` libera tudo — sem flash de conteúdo nem hero vazio sem JS.
- `gsap.matchMedia()`: ramo `reduce` só marca pronto (estado final estático); ramo `no-preference` monta a timeline.
- SplitText altera DOM do React: criar dentro do contexto (reverte no cleanup) e dar `revert()` ao fim da cena,
  para a quebra de linha voltar a ser responsiva. Depois do revert, `seek` para trás não refaz a máscara (só afeta verificação).
- Em dev, expor a timeline (`window.__heroTl`) para o laço de verificação por screenshot.
- `tailwind-merge`: tamanhos de fonte customizados (`text-display`) precisam de `extendTailwindMerge`, senão `cn()` os trata como cor.
- Remover do código o que o protótipo descartou (parallax, utilitários não usados) e conferir `pnpm build` antes de mostrar.

## 9. Do protótipo ao produto
Protótipo HTML isolado (CDN, um arquivo) → aprovação do Ricardo → port para o componente React do site,
reaproveitando a mesma timeline (mesmos números). Ver `regras-ui-motion.md` para easing/duração/performance.

## 10. Render HTML → MP4 com Playwright (prompt-motion.com, 2026-10-20)
Rota intermediária entre Remotion e huashu-design: protótipo HTML vira vídeo sem pipeline React.
1. Um arquivo HTML no tamanho final. **Todo** estilo é calculado dentro de `window.seek(t)`: sem CSS transition/animation,
   sem `setTimeout`, sem estado carregado entre quadros. Qualquer quadro pode ser renderizado sozinho.
2. Playwright percorre `t = i/fps`, chama `seek(t)` e tira screenshot. 60fps.
3. **Motion blur:** 3–4 subquadros por quadro (`t + k/(fps·n)`), misturados com `ffmpeg -vf tmix=frames=4`. Movimento rápido fica liso.
4. Antes do render completo: 1 quadro por batida → olhar → corrigir o que ficou fora do grid, apertado ou ilegível.
5. Mux do áudio (trilha real ou WAV gerado com `OfflineAudioContext`).
Blur que acompanha velocidade e direção em movimentos rápidos = alternativa ao tmix quando o render é em tempo real.

## 11. Molas sem estado (closed-form)
- Mola = resposta ao degrau em fórmula fechada: `x(t) = alvo − Δ·e^(−ζωt)·(cos(ωd·t) + (ζω/ωd)·sin(ωd·t))`. Pouco overshoot: ζ ≈ 0,7–0,85.
- Valor que muda de alvo várias vezes = **soma de uma mola por mudança**, cada uma começando no seu instante. Continua função pura de `t`.
- Bordas em molas diferentes: a borda da frente usa mola mais rápida que a de trás → o elemento estica no sentido do movimento
  (indicador de aba "líquido", botão do toggle).
- Arrasto: enquanto o cursor segura, o valor vem da posição dele; ao soltar, a mola parte de onde estava.
- Câmera: um `transform` único com posição + zoom interpolado em escala log (`exp(lerp(log z0, log z1, e))`) — zoom parece constante.

## 12. Template 3D em tempo real (Three.js)
- Desenhar primeiro o **plano-assinatura** (o quadro que vira thumbnail) e construir todos os planos em direção a ele.
- Câmera de cinema, não `OrbitControls`: cada plano tem **um** movimento nomeado (dolly, crane, orbit, push-in, rack focus), com ease in/out, sem atravessar geometria.
- Luz key + fill + rim com sombra suave, `PMREMGenerator` + `RoomEnvironment`, fog para profundidade, `MeshPhysicalMaterial` com rugosidade variada, ACES tone mapping. Nada com material default.
- Objetos reagem entre si (o que é atingido se move, o que está perto acende), por mola/física simples, nunca tween linear.
- Modo `?render`: tempo vem do quadro, aleatoriedade com semente → captura Playwright igual ao preview.
- Armadilhas: `shadow.bias` (senão listras de *acne*), near/far apertados (senão flicker), semear todo random.
- Banned 3D: material/luz default, texto flutuando como rótulo, glow em tudo, objeto girando como ideia única, cara de tech demo.

## 13. Armadilhas de produção (somar às do §3)
- `will-change` em elemento que a câmera escala → texto borrado. Não usar.
- Texto que troca dentro de um container que se transforma precisa de entrada e saída **próprias**, senão os dois textos se sobrepõem.
- Loop: o último quadro igual ao primeiro **inclusive posição e velocidade do cursor**, senão o loop engasga.
- Texto não fica borrado em movimento de câmera: renderizar o texto na escala final, não ampliar bitmap.
