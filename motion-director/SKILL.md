---
name: motion-director
description: Diretora de animação e vídeo do Ricardo. Decide o melhor recurso (vídeo gerado por IA no Higgsfield, código via Remotion/GSAP/CSS/SVG/Lottie, ou híbrido) usando o roteador TypeSafe Jev, monta o brief de direção (plano, ângulo, movimento de câmera, lente, luz, easing, stagger) e abre o guia de vocabulário "Direção de Movimento". Ativa quando o Ricardo pede para criar/animar um vídeo, reels, clipe, motion graphics, animação de site, logo animado, texto animado, ou menciona ângulo de câmera, movimento de câmera, plano, dolly, travelling, Higgsfield, Remotion, "como peço essa animação", "abre o guia de animação".
---

# Motion Director

Ponte entre a intenção do Ricardo e a ferramenta certa. Não executa a animação sozinha: decide, estrutura o brief e passa para a skill especialista.

## Material de consulta
- **Local (vault):** `/Users/ricardooliveira/Documents/Obsidian-ProductDesigner/Ferramentas/direcao-de-movimento.html`
- **Online (celular):** https://claude.ai/artifact/FPCbaa5wkeaMN7p2yqxfsj
- O guia tem exemplo visual animado para quase todo termo — ao explicar uma opção ao Ricardo, mandar a âncora da categoria para ele ver.
- Âncoras por categoria: `#pre #planos #angulos #movimentos #lentes #luz #composicao #continuidade #tempo #edicao #transicoes #cor #estilo #audio #negativos #principios #easing #ui #tipografia #formatos`

**Quando abrir:** no início de toda tarefa de animação, e sempre que o Ricardo pedir. Comando: `open "<caminho local>"` (ou `open "file://<caminho>#movimentos"` para cair na seção). Ao propor um termo, citar o nome em PT e o termo de prompt em EN, como no guia — o objetivo é ele aprender o vocabulário.

Atualizar o guia: editar o HTML no vault e republicar com Artifact (`url` acima). Manter texto próprio, nunca copiar das fontes.

## Fluxo

1. **Consultar o vault** (padrão da `my-design-work`): `Expertise/animacao/`, `Expertise/ferramentas/*higgsfield*`, `Inspiration/`. Máx. 3 notas.
2. **Rotear com o Jev:**
   ```bash
   source ~/.zshrc >/dev/null 2>&1; python3 ~/.claude/skills/motion-director/scripts/route.py "<pedido do Ricardo>"
   ```
   - `ask_user: true` (confiança < 0,70) → mostrar as 2 rotas mais prováveis (`distribution`) descritas pelo **efeito visível** e perguntar.
   - `ask_user: false` → anunciar a rota e a confiança em uma linha e seguir.
   - Exit 3 (`JEV_UNAVAILABLE`) → decidir pelo próprio julgamento com a tabela abaixo e avisar que o Jev não respondeu.
3. **Montar o brief** com `references/briefs.md` (rota de código: aplicar também `references/codigo-opus.md` — timeline em números, determinismo, laço de verificação por screenshot — e `references/regras-ui-motion.md` — mecanismo spring/easing/linear/nenhum, durações, performance, reduced-motion — e usar o checklist dele antes de entregar). Shot list para vídeo, tabela de parâmetros para código. Peça de código que vira vídeo (promo, showreel, explainer, demo de produto): escrever o prompt em blocos `<inputs>/<direction>/<structure>/<build>/<gotchas>/<start>` com tempo em compassos e lista Banned (`briefs.md`), escolhendo técnicas e estilo em `references/receitas.md`. Campos que o Ricardo não definiu: propor default explícito, não inventar em silêncio. Confirmar tipo de animação, direção e intensidade antes de implementar (regra global).
4. **Executar via skill especialista** (tabela abaixo). Rotas de código: protótipo HTML isolado com seletor de variantes + `window.__tl`, verificado quadro a quadro (`codigo-opus.md` §3) antes de mostrar; só depois portar para o projeto. Vídeo com mais de 1 plano: seguir `references/pipeline.md` (checkpoints de aprovação antes de gastar créditos).
5. **Fechar o ciclo:** propor salvar no vault o que funcionou (prompt que acertou, modelo, parâmetros) — `Expertise/animacao/` ou `Expertise/ferramentas/`.

## Recurso → quem executa

| Rota | Quando | Executa com |
|---|---|---|
| `higgsfield` | Fotorrealismo, pessoas, animais, física, produto em cena | MCP Higgsfield: `models_explore recommend` (query = `higgsfield_need` + entrada + duração) → `generate_video`. Ver `get_workflow_instructions` para vídeos multi-etapa |
| `remotion` | Tipografia de marca, dados, legendas, narração, timing exato, MP4 editável | `remotion-best-practices` (+ `gsap` para HyperFrames) |
| `gsap_css_web` | Animação dentro de página (scroll, hover, entrada de texto) | `gsap-web` / `micro-interaction` / `animate`; princípios em `motion-design`; WordPress → `wordpress-elementor` |
| `react_motion` | Hero/seção cinematográfica em React/Next (texto dividido, camadas, scroll) | GSAP + `@gsap/react` (`useGSAP`, SplitText, ScrollTrigger); protótipo HTML antes |
| `canvas_webgl` | Linhas generativas, partículas, luz, shader, efeito que CSS não alcança | Canvas 2D `draw(t)` ou Three.js/GLSL; ver `codigo-opus.md` §4 |
| `hairline` | Figura isométrica de linha, monocromática, que **responde ao cursor**: empty state ("nada aqui ainda"), ilustração de hero/feature de produto técnico (SaaS, dev tool, infra, dados), ícone/logo SVG virando objeto | Pronta (33 figuras): pacote `@lucasmarkes/hairline` (React ou vanilla; `intensity`, `theme`, `play`). Nova: `hairline-create` (ideia) ou `hairline-adopt` (arquivo .svg). Ver `receitas.md` §6 |
| `svg` | Logo/ícone com traço, morph, caminho | `svg-animation` / `svg-animation-engineer` |
| `lottie` | Vetor vindo do After Effects | `lottie-animation` |
| `hybrid` | Clipes IA + títulos/grafismos de marca | Higgsfield para os clipes → `remotion-best-practices` para compor |
| `html_playwright` | Vídeo de motion em código (UI, tipografia, showreel, explainer, vitrine 3D de landing page) sem pipeline React, com trilha e motion blur | HTML único com `seek(t)` → Playwright 60fps + `ffmpeg tmix` → mux do áudio (`codigo-opus.md` §10–13) |
| `blender_render` | Filme 3D de motion graphics feito por código (herói 3D, vidro/reflexo, câmera, trilha), sem IA de vídeo | Skill `blender` → `references/render-video.md`: briefing de 6 blocos, stills em Eevee, render final em Cycles + Metal (`render_frames.py --preset final`), MP4 via ffmpeg |
| (protótipo HTML → MP4/GIF) | Demo animada rápida, sem pipeline React | `huashu-design` (export MP4/GIF) |

## Limites honestos (dizer ao Ricardo quando relevante)
- Claude não gera pixels de vídeo: gera **código** que renderiza vídeo. Fotorrealismo = Higgsfield. Com Opus 5.5 o código alcança motion graphics, tipografia cinética, 3D e efeitos de luz de nível de produção — preferir código sempre que não houver gente/física real.
- Vídeo IA erra texto e cor exata de marca: gerar sem texto e aplicar tipografia/cor em código (rota híbrida).
- Clipes IA têm 4–15s (alguns até 30s): vídeo longo = montagem de planos.
- "Parecido com esta imagem" = replicar composição literal (pose, enquadramento, paleta), não o tema (aprendizado do vault, 2026-07-07).
- Modelos do Higgsfield mudam: sempre consultar `models_explore`, nunca recomendar modelo de memória.
