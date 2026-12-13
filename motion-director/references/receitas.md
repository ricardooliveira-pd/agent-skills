# Receitas de motion (tipos de peça, transições contínuas, estilos)

Síntese própria (2026-10-20) a partir do catálogo prompt-motion.com (235 vídeos feitos com Opus 5.5, com os prompts).
Usar ao montar o `<direction>`/`<structure>` do brief (`briefs.md`) e ao propor opções ao Ricardo.
Guia visual: âncoras `#transicoes` e `#estilo` no "Direção de Movimento".

## 1. Transições contínuas — "plano único, cada cena nasce da anterior"
Regra-mãe: nada corta, nada faz fade. Um objeto da cena atual **vira** a próxima cena.

| Técnica (PT) | Prompt (EN) | Como funciona |
|---|---|---|
| Container que se transforma | single morphing container | O mesmo elemento muda tamanho, raio e cor por vários estados (botão → loader → check → player → toast); o conteúdo troca com blur curto |
| Inundação | flood transition | Uma forma (círculo/pílula) cresce até cobrir a tela e encolhe já como a próxima cena |
| Texto saindo da máscara | mask-line text rise | Texto sobe de trás de uma linha horizontal invisível (overflow hidden), linha por linha |
| Íris | iris / aperture blades | Lâminas fecham sobre um elemento e reabrem revelando outro |
| Sanfona | accordion squeeze | A palavra se comprime para dentro de um ponto/letra, que vira o próximo elemento |
| Borda líquida | stretchy edges (two springs) | Borda da frente em mola rápida, de trás em mola lenta → estica e alcança |
| Objeto-guia | guide object (ball/dot) | Uma bola/ponto viaja entre componentes e dispara cada interação |
| Mundo único | one-world camera | Todos os componentes num só plano; a câmera passeia e dá zoom (estilo Screen Studio), nunca corta |
| Cursor real | cursor-driven | Cursor clica, arrasta, segura; escala junto com o zoom da câmera |
| Pop com mola | spring pop | Ícone nasce de escala 0 com mola de leve overshoot |
| Desenhar | draw-on | Barras/linhas/gráfico se desenham em vez de aparecer |

## 2. Tipos de peça (categorias do catálogo) → receita base
| Tipo | O que funciona | Rota |
|---|---|---|
| Product UI | Cursor real + container que se transforma + câmera em mundo único; Geist, fundo neutro, 1 cor de destaque | HTML + Playwright / Remotion |
| Phone | Tela do app dentro do aparelho; bezel nasce da borda da tela; Dynamic Island que estica | idem |
| Charts | Barras/linhas que se desenham, número que conta, tooltip no hover | HTML/Canvas, Remotion |
| Diagrams / explainer | Um conceito por ato, setas que se desenham; receita/processo passo a passo (ingrediente + medida entrando) | Canvas `draw(t)` (função pura do tempo) |
| Kinetic type | 1 fonte, ≤3 cores, palavra vira forma vira palavra; sync com batida ou com a voz (lyrics) | HTML + seek(t) |
| Shapes | Morph de formas, geometria suíça, ponto que vira sistema | SVG/HTML |
| Particles | Esfera/campo de partículas que forma texto/logo — usar com parcimônia (está no Banned como "explosão") | Canvas/WebGL |
| Characters | Curta sem fala onde o som conta metade da história; pixel art, massinha, teatro de sombras | Canvas/SVG |
| Photos | Fotos pequenas → grandes → várias; pintar elementos por cima da foto; relight dia→golden hour com 2 fotos alinhadas | HTML |
| Music | Tudo no grid de batidas; trilha real analisada ou gerada com Web Audio | qualquer + áudio |
| Code | Terminal/editor como cenário; tipar com tempo fixo por tecla (texto = parte digitada até o instante t) | HTML |

## 3. Estilos visuais nomeáveis (pedir pelo nome)
Risograph (2–3 tintas, grão, registro desalinhado) · Gravura/engraving (hachura sobre fotos) · Suíço (grid, Helvetica/Geist, vermelho+preto)
· Papel/paper-cut (camadas com sombra) · Stop-motion (12fps, leve tremor proposital) · Osciloscópio (linhas verdes de fósforo em fundo preto)
· Pixel art · Massinha/clay · Quadro branco (traço à mão se desenhando) · ASCII (caracteres como pixels, sync com música)
· Editorial bold (tipo grande, light mode, sem bege "artsy") · Keynote Apple (off-white, UI preta, vidro líquido iOS).

## 4. Vitrine de landing page em 3D (para apresentar site de cliente)
Página deitada no "chão" de um estúdio claro (sombra larga e suave, cantos 24px). Uma câmera contínua, ~14,5s, 60fps:
- **0–8s deslize:** câmera baixa (~56° do zênite), olhando para cima da página, recua seção por seção em velocidade constante (ease só no início/fim);
  fotos, chips e depoimento descolam e ficam de pé (30–54°) quando a câmera passa; foco raso (perto derrete).
- **~8–9,3s subida:** zoom-out uniforme até ver a página inteira como uma tira, vista de cima.
- **~9,5–10s mergulho:** desce no hero, que pousa como card sob o título.
- **10–14,5s card final:** título em 2 linhas (frase + cauda em itálico serifada).
Banned: corte, crossfade, parar/acelerar no deslize, câmera girando de lado, zoom in-out, glow, texto sobre a página antes do card final.
Insumos: link da página, nome + logo, frase final em 2 partes, trilha de 15s (opcional). Rota: WebGL2/Three.js + Playwright.

## 5. Template "showreel" (quando o pedido é vago: "mostre do que é capaz")
Um conceito em 1 linha ("tinta vira tipo vira arquitetura") · cada plano nasce do anterior · faixa de técnicas com tempo igual:
tipografia cinética, morph de forma, momento 2D→3D, momento de dado/UI, título final · 120 BPM, 1 técnica por compasso ·
trilha em Web Audio · storyboard batida a batida antes de codar.

## 6. Hairline: figuras isométricas de linha que respondem ao cursor
Skills instaladas em 2026-10-20 (github.com/lucasmarkes/hairline, MIT): `hairline-create` (ideia → figura) e `hairline-adopt` (SVG → figura).
Saída: **um HTML único** (kernel fixo + figura), com botão de play. As 33 figuras prontas estão no pacote npm `@lucasmarkes/hairline` (sem dependências).

**Quando usar (propor ao Ricardo):**
- Empty state: "sem resultados", "nenhum item ainda". A figura desenha a ausência, não uma carinha triste.
- Ilustração de hero ou de feature em produto técnico: SaaS, dev tool, infra, dados, segurança. Exemplos de figuras prontas: terminal, branches, rack, cofre, hub, gráfico.
- Ícone ou logo SVG do cliente que deveria virar objeto interativo (`hairline-adopt`).
- Página com estética monocromática, minimalista e de traço fino, em que um "momento de interação" vale mais que uma animação.

**Quando NÃO usar:**
- Vídeo, Reels ou MP4: a figura responde ao cursor e não tem timeline (rota `html_playwright`/`remotion`).
- Marca colorida, ilustração rica ou foto: a regra do estilo é uma cor de traço só, sem preenchimento colorido nem glow.
- Elementor sem HTML widget. Para WordPress funciona como bloco HTML isolado, mas exige exceção à regra de usar widgets nativos (perguntar antes).
- Animação de entrada de texto/scroll (`gsap_css_web`).

**Como pedir:**
- Pronta: `npm i @lucasmarkes/hairline` → `<Terrain intensity={0.6} />` (React) ou `terrain(el, { play: true })` (vanilla). Tema por 6 variáveis CSS (`--hairline-plate` = cor do fundo da página).
- Nova: `/hairline-create <objeto + o que o cursor faz>`. A skill propõe 2–3 conceitos (objeto · gesto · leitura · paradas do tour), espera a escolha, constrói e verifica.
- De SVG: `/hairline-adopt <arquivo.svg> [gesto]`. Se o SVG for marca de terceiros, avisar.
- A verificação (`look.mjs`) instala o `playwright-core` uma vez em `~/Library/Caches/hairline-look` (precisa de rede).
