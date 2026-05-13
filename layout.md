# Layout - Landing Impactum

> Especificação técnica de direção de arte. Cada seção tem arquétipo, constraints, conteúdo, layout, tipografia, cores, animações, interatividade e responsividade detalhados em valores exatos.

---

## Sistema Base (vale para toda a página)

### Tipografia
- **Heading principal:** Hanken Grotesk (300, 400, 500, 700, 900). Google Fonts.
- **Italic editorial:** Fraunces (italic 300, 400, 500). Variable, `font-variation-settings: "opsz" 144`.
- **Body:** Hanken Grotesk 400, 17px base, line-height 1.55.
- **Tracking padrão:** kickers `0.28em uppercase`; navegação `0.06em lowercase`; números/labels `0.16em uppercase`.

### Paleta
- `--ink: #0a0a0a` — preto base
- `--ink-2: #111111` — preto elevado
- `--graphite: #181818` — grafite
- `--smoke: #232323` — fumaça
- `--concrete: #2e2c2a` — concreto quente
- `--steel: #3a3835` — aço quente
- `--dust: #5a5751` — poeira (texto cinza)
- `--paper: #E8E3D0` — off-white papiro (marca)
- `--paper-bright: #F2EEDC` — papiro mais vivo (hover)
- `--paper-dim: rgba(232,227,208,0.66)` — texto secundário
- `--paper-muted: rgba(232,227,208,0.34)` — texto terciário
- `--paper-line: rgba(232,227,208,0.12)` — divisórias
- `--paper-line-strong: rgba(232,227,208,0.22)` — bordas
- `--white: #FFFFFF` — neon/spotlight

### Grid e espaçamentos
- Container: `max-width: 1240px; margin: 0 auto;`
- Padding lateral global: `clamp(24px, 5vw, 80px)`
- Padding vertical de seção: `clamp(64px, 9vw, 140px)`
- Gap interno padrão: 24, 32, 48, 80, 120 (escala fibonacci-ish)
- Border radius: 6px (chips), 14px (cards), 999px (pills)

### Overlays globais (já em produção)
- **Spotlight** que segue o cursor — `radial-gradient(520px circle, paper@0.08, transparent 65%)`, `mix-blend-mode: screen`, z-index 4
- **Grain** — SVG fractal noise animado em steps(6) 1.6s, opacity 0.07, `mix-blend-mode: overlay`
- **Neon tubular** — duas linhas horizontais fixed top/bottom, flicker random 7s
- **Background gradients** — duplo radial steel+smoke aplicado no body

### Easing padrão
- Hover suave: `cubic-bezier(0.4, 0, 0.2, 1)` 300ms
- Entrada cinematográfica: `cubic-bezier(0.16, 1, 0.3, 1)` 800ms
- Scroll-reveal: `cubic-bezier(0.65, 0, 0.35, 1)` 700ms

---

## Seção 1: Hero (JÁ IMPLEMENTADA)

### Arquétipo e Constraints
- **Arquétipo:** Hero Dominante + Spotlight
- **Constraints:** Headline >150px (Tipografia), Mixed Fonts (Tipografia), Mixed Weights 300+900, Selective Color, Film Grain (Efeito Especial), Mouse Spotlight (Interação), Breathe Loop (Movimento)

### Conteúdo
- Kicker: `Produtora audiovisual · Belo Horizonte / RMBH`
- H1: `Imagem que impacta.<br><em>Marca que vende.</em>`
- Sub: parágrafo único de 60 palavras
- CTAs: `Pedir orçamento` (primário) + `Ver portfólio` (ghost)
- Card meta: `120+`, `40+`, `10 dias` com labels uppercase

### Tipografia
- H1: Hanken 900 / `clamp(56px, 11.4vw, 184px)` / line 0.9 / tracking -0.045em
- H1 em: Fraunces italic 400, opsz 144, tracking -0.025em, `::after` bolinha 0.18em
- Sub: Hanken 400 / `clamp(15px, 1.05vw, 17px)` / 1.55 / paper-dim

### Animações
- Símbolo ⊙ — `breathe 7s ease-in-out infinite` (scale 1.0→1.035, opacity 0.055→0.09)
- Mouse spotlight — radial gradient atualizado via rAF no pointermove
- CTAs primary — `transform: translate(x,y)` magnético com fator 0.15

---

## Seção 2: Manifesto (JÁ IMPLEMENTADA)

### Arquétipo e Constraints
- **Arquétipo:** Editorial + Type Hero
- **Constraints:** Mixed Type (Sans + Italic), Mixed Weights, Concrete Background (cor), Pull Quote (estrutura especial), Glassmorphism sutil no quote

### Conteúdo
- Label: `⊙ manifesto impactum`
- H2: `Viemos para evocar. / Deixamos marcas. / Não criamos vídeos, / criamos impacto.`
- Body: 3 parágrafos curtos (texto do manual da marca)
- Link: `Conhecer o que produzimos →`

### Background
- `linear-gradient(180deg, graphite 0%, smoke 50%, graphite 100%)`
- Radial overlay steel `rgba(58,56,53,0.38)` no top-left
- Borda superior `1px paper-line-strong` com fade lateral

---

## Seção 3: Problema (Custos Invisíveis)

### Arquétipo e Constraints
- **Arquétipo:** Scroll Storytelling + Progressive Reveal
- **Constraints:** Scroll Triggered (Movimento), Sticky Element (Layout), Mixed Weights (Tipografia), Counter (Movimento), Selective Color
- **Justificativa:** Cada dor é uma "cena" que aparece conforme o usuário rola. O título fica sticky à esquerda enquanto os bullets desfilam à direita — efeito documentary/jornalístico.

### Conteúdo (da copy)
- **Eyebrow:** `01 / O custo invisível`
- **Título sticky:** `O preço de uma imagem amadora não está na nota fiscal.`
- **Sub fixo:** `Está nas oportunidades que passam, em silêncio:`
- **Cenas (6 dores):**
  1. `Imóvel de alto padrão parado no anúncio porque o vídeo não transmite o valor real do espaço`
  2. `Pitch comercial perdido porque o vídeo institucional fez o cliente duvidar do tamanho da operação`
  3. `Tráfego pago caro porque o criativo não segura o dedo do usuário nos 3 primeiros segundos`
  4. `Lançamento de infoproduto travado porque a VSL parece amadora ao lado do concorrente`
  5. `Expert com conteúdo melhor sendo passado para trás por quem grava melhor`
  6. `Marca menor que a sua aparecendo maior — só porque investiu na câmera certa`

### Layout
- Section: `padding: clamp(120px, 18vh, 200px) var(--pad)`
- Background: continua ink com sutil radial smoke top-right
- Grid 2 colunas desktop: `grid-template-columns: 0.9fr 1.1fr; gap: clamp(60px, 8vw, 140px);`
- Coluna esquerda: `position: sticky; top: 18vh; align-self: start; height: max-content;`
- Coluna direita: lista vertical de 6 dores, cada uma com 56vh mínimo de respiro (cria fluxo de scroll cinemático)

### Tipografia
- Eyebrow: Hanken 500 / 12px / tracking 0.32em uppercase / paper-muted
- Título sticky: Hanken 700 / `clamp(36px, 4.4vw, 64px)` / line 1.05 / tracking -0.03em / paper
- Sub fixo: Hanken 400 / `clamp(15px, 1.1vw, 18px)` / paper-dim / max-width 380px
- Cada dor — numerador: Fraunces italic 300 / 14px / paper-muted / opsz 144
- Cada dor — texto: Hanken 400 / `clamp(22px, 2.4vw, 32px)` / line 1.3 / paper / tracking -0.015em
  - Palavras-chave destacadas em Hanken 700: "imóvel de alto padrão parado", "vídeo institucional fez o cliente duvidar", "criativo não segura o dedo", "VSL parece amadora", "expert com conteúdo melhor sendo passado para trás", "investiu na câmera certa"

### Cores
- Background da seção: var(--ink) com radial `rgba(35,35,35,0.4)` top-right
- Linha divisória horizontal entre cada dor: `1px solid paper-line` com `width: 60px` à esquerda

### Elementos Visuais
- **Indicador de scroll progressivo** sticky junto à coluna esquerda: barra vertical 2px width, `height: 200px`, fill paper que cresce conforme `scroll-progress` (CSS animation-timeline: view())
- **Pequeno "tick" ⊙** ao lado do número de cada dor — SVG 12px, opacity 0.5 normal, 1.0 quando a dor é a "ativa" no viewport
- **Pull quote opcional** entre a dor #3 e #4: frase em Fraunces italic gigante (clamp 40-80px) — `"A diferença está no primeiro segundo."` — sai do grid à esquerda, sangrando margem

### Animações
- Cada dor: `opacity 0→1, translateY(40px→0)` ao entrar 30% no viewport — 700ms `cubic-bezier(0.16, 1, 0.3, 1)` com `IntersectionObserver`
- Stagger: o numerador entra primeiro (delay 0), o texto entra com delay 120ms
- ⊙ ao lado do número: quando a dor é ativa, `scale 1→1.15` + cor steel → paper, 400ms
- Barra de progresso sticky: `animation-timeline: scroll(root)` ou `view()` — fill grow de 0 a 100%
- Sticky título: fica fixo até o último item sair do viewport, depois libera (`position: sticky` natural)

### Interatividade
- Hover sobre cada dor: o texto ganha `letter-spacing: -0.01em → 0` em 400ms (leve abertura) e a barra horizontal de 60px estende para 120px
- Click no número da dor: rola até o próximo item (anchor + smooth scroll opcional)

### Responsividade
- `< 960px`: grid colapsa para 1 coluna. Título perde sticky e fica no topo. Cada dor ocupa apenas o necessário (sem 56vh forçado), reduzindo para 32px de gap entre elas. Numerador vai inline com o texto.
- `< 540px`: título reduz para clamp(28-40px). Texto da dor reduz para clamp(18-22px).

---

## Seção 4: Solução (Como trabalhamos)

### Arquétipo e Constraints
- **Arquétipo:** Split Assimétrico (60/40)
- **Constraints:** Asymmetric Padding (Layout), Variable Type (Tipografia — peso varia no hover dos itens), Glassmorphism sutil no painel direito, Mouse Tilt 3D (Interação), Concrete Color Block (Cor)
- **Justificativa:** Quebra do scroll vertical anterior — agora o usuário encontra um split horizontal denso com 4 pilares. À esquerda manifesto-explicação, à direita lista numerada com hover-tilt.

### Conteúdo
- Eyebrow esquerda: `02 / O método`
- Título: `Vídeo profissional feito para um <em>objetivo claro.</em>`
- Body esquerda: `Cada projeto começa com uma pergunta: o que esse vídeo precisa fazer acontecer? Reunião comercial fechada, imóvel visitado, criativo com retenção, autoridade construída. A partir daí, montamos o roteiro, o conceito visual e a captação.`
- 4 pilares direita:
  1. **Estética cinematográfica** — `Câmera profissional, iluminação, color grading e som limpo. A imagem comunica seriedade antes da primeira fala.`
  2. **Estratégia antes da câmera** — `Briefing, roteiro e referência visual aprovados por você antes de qualquer gravação.`
  3. **Direção autoral** — `Conceito construído para a sua marca. Sem template, sem cópia do concorrente.`
  4. **Prazo cumprido** — `O cronograma combinado em contrato é o que entra no seu calendário.`

### Layout
- Section: `padding: var(--pad-y) var(--pad)`
- Background: `linear-gradient(180deg, var(--graphite) 0%, var(--ink-2) 70%, var(--ink) 100%)` (continuação suave do manifesto)
- Grid: `grid-template-columns: minmax(0, 0.85fr) minmax(0, 1.15fr); gap: clamp(60px, 8vw, 140px); align-items: start;`
- Coluna esquerda: `padding-top: 40px; max-width: 460px;`
- Coluna direita: lista vertical sem bullets, gap 0 entre itens, divisória interna `1px paper-line`
- Cada pilar item: `padding: 32px 0 32px 24px; position: relative; cursor: default;`

### Tipografia
- Eyebrow: Hanken 500 / 12px / 0.32em uppercase / paper-muted
- Título h2: Hanken 700 / `clamp(40px, 5.2vw, 80px)` / 0.98 / -0.04em / paper
- Título h2 em: Fraunces italic 400 opsz 144 / mesmo size / paper / `display: inline-block`
- Body esquerda: Hanken 400 / 17px / 1.6 / paper-dim
- Pilar — número: Fraunces italic 300 opsz 144 / `clamp(28px, 3vw, 40px)` / paper-muted / posicionado absoluto à esquerda
- Pilar — título: Hanken 700 / `clamp(22px, 2vw, 28px)` / -0.02em / paper
- Pilar — descrição: Hanken 400 / 16px / 1.55 / paper-dim / max-width 520px

### Cores
- Background da coluna direita: bloco translúcido `rgba(24,24,24,0.4)` com `backdrop-filter: blur(12px)`, `border: 1px solid paper-line`, `border-radius: 14px`, `padding: 16px 32px`
- Divisória entre pilares: `1px solid paper-line`, primeira e última sem divisória
- Hover do pilar: background `rgba(232,227,208,0.025)`, número torna-se paper

### Elementos Visuais
- **Bloco decorativo concreto** atrás da coluna direita: SVG ou pseudo-elemento `position: absolute; right: -8%; top: 20%; width: 320px; height: 320px;` — círculo concêntrico ⊙ em outline 1px paper-line-strong, rotacionado lentamente (rotate-loop 80s)
- **Indicador "scroll para próxima"** discreto no bottom da seção: pequeno ⊙ pulsante com `↓` em Fraunces italic

### Animações
- Entrada da seção: título h2 — `clip-path: inset(0 100% 0 0) → inset(0 0 0 0)` 1200ms `cubic-bezier(0.7, 0, 0.3, 1)`, trigger no IntersectionObserver 30% (text-reveal cinematográfico)
- Pilares: stagger entrada — fade-up 600ms, delay incremental 100ms entre cada
- ⊙ decorativo: `rotate 360deg / 80s linear infinite`
- Linha divisória de cada pilar: `transform: scaleX(0) → scaleX(1)`, transform-origin left, 600ms ease-out, stagger 100ms

### Interatividade
- **Mouse tilt** no painel da direita: `transform: rotateY(calc(var(--mx) * 0.5deg)) rotateX(calc(var(--my) * -0.5deg))` — atualizado via JS no pointermove, `perspective: 1200px` no container pai
- Hover em cada pilar:
  - Background gradient horizontal `linear-gradient(90deg, rgba(232,227,208,0.04), transparent)`, 400ms
  - Número: `color steel → paper`, `font-style italic → italic` (já é italic), `transform: translateX(-4px)`
  - Título e descrição: `letter-spacing -0.02em → -0.015em` (leve abertura)
- Cursor sobre pilares: `cursor: default` mas com leve mouse-tilt no card individual

### Responsividade
- `< 960px`: grid colapsa, coluna direita sem glass background, divisórias mantidas. Bloco concreto decorativo escondido.
- `< 540px`: número do pilar vai inline acima do título (não absolute). Título pilar reduz para 20px.

---

## Seção 5: Serviços (4 Verticais)

### Arquétipo e Constraints
- **Arquétipo:** Bento Box (NÃO 4 cards iguais)
- **Constraints:** Asymmetric Grid (Layout), Image Duotone (Mídia — placeholder ou foto institucional), Hover Reveal (Interação), Off-Grid Element, Mixed Type (Sans + Italic), Bleed Right (Layout)
- **Justificativa:** 4 verticais distintas precisam de hierarquia, não de paridade. Bento permite que "Institucional" e "Imobiliário" ganhem mais peso visual, enquanto "Social Media" e "Creators" ocupem cards laterais. Cada card revela bullet points no hover.

### Conteúdo
- Eyebrow: `03 / Serviços`
- Título: `O que a Impactum produz.`
- Sub: `Quatro frentes de produção audiovisual. Um padrão de execução.`

**Bento 4 células:**

**Célula A (grande, top-left, ~58% width):**
- Categoria: `Institucional`
- Tagline: `Empresas e corporativo`
- Headline: `Sua marca no nível em que ela já opera.`
- Bullets (revelam no hover):
  - Manifesto e vídeo de apresentação da empresa
  - Cases, depoimentos e provas de autoridade
  - Cobertura cinematográfica de eventos corporativos
  - Treinamentos, onboarding e comunicação interna premium

**Célula B (média, top-right, ~42% width, altura igual a A):**
- Categoria: `Imobiliário`
- Tagline: `Imóveis de alto padrão`
- Headline: `Cada metro quadrado em outra dimensão.`
- Bullets:
  - Tour cinematográfico de imóveis de alto padrão
  - Vídeo de lançamento de empreendimento
  - Vídeo de produto premium para e-commerce e catálogo
  - Captação com gimbal e movimentação cinematográfica em ambientes

**Célula C (média, bottom-left, ~42% width):**
- Categoria: `Social & Tráfego`
- Tagline: `Performance e conteúdo recorrente`
- Headline: `Criativo que para o dedo no primeiro segundo.`
- Bullets:
  - Criativos performáticos para Meta, TikTok e Google Ads
  - Reels e Shorts no padrão visual da marca
  - Pacotes mensais de conteúdo recorrente
  - UGC profissional e criativos direct-response

**Célula D (grande, bottom-right, ~58% width):**
- Categoria: `Creators & Experts`
- Tagline: `Infoprodutos e autoridade pessoal`
- Headline: `Sua expertise na frequência que ela merece.`
- Bullets:
  - Produção de VSL para lançamentos e perpétuos
  - Vídeo-aulas e gravação de curso em estúdio ou locação cinematográfica
  - Personal branding em vídeo para autoridade no Instagram e YouTube
  - Captação de evento próprio (workshop, mentoria, live)
  - Pacote "Day of Content": uma diária, dezenas de cortes prontos

### Layout
- Section: `padding: var(--pad-y) var(--pad); background: var(--ink);`
- Header (eyebrow + título + sub): `margin-bottom: 80px;`
- Bento Grid:
  ```
  grid-template-columns: 1.4fr 1fr;
  grid-template-rows: 1fr 1fr;
  gap: 16px;
  grid-template-areas:
    "a b"
    "c d";
  ```
  - Célula D na verdade trocada para `1fr 1.4fr` no row 2 (gera a inversão visual: A grande topo-esq, D grande bottom-dir)
- Altura mínima por célula: `min-height: clamp(420px, 50vh, 560px)`
- Cada célula: `padding: 40px; border-radius: 14px; position: relative; overflow: hidden; border: 1px solid paper-line;`
- Background de cada célula varia (ver Cores)

### Tipografia
- Eyebrow seção: Hanken 500 / 12px / 0.32em uppercase / paper-muted
- Título h2 seção: Hanken 700 / `clamp(40px, 5vw, 76px)` / 0.98 / -0.04em / paper
- Sub seção: Fraunces italic 300 opsz 144 / `clamp(17px, 1.4vw, 22px)` / 1.4 / paper-dim
- Cada célula — categoria: Hanken 500 / 12px / 0.28em uppercase / paper-muted
- Cada célula — tagline: Fraunces italic 400 / 14px / paper-dim
- Cada célula — headline: Hanken 700 / `clamp(28px, 2.6vw, 40px)` / 1.0 / -0.025em / paper
- Cada célula — bullets: Hanken 400 / 15px / 1.5 / paper-dim

### Cores (por célula)
- Célula A (Institucional): `background: linear-gradient(160deg, var(--graphite) 0%, var(--smoke) 100%)`
- Célula B (Imobiliário): `background: linear-gradient(200deg, var(--smoke) 0%, var(--concrete) 100%)`
- Célula C (Social): `background: linear-gradient(140deg, var(--concrete) 0%, var(--graphite) 100%)`
- Célula D (Creators): `background: linear-gradient(220deg, var(--smoke) 0%, var(--steel) 60%, var(--graphite) 100%)`
- Bordas: `1px solid paper-line` → `paper-line-strong` no hover

### Elementos Visuais
- **Símbolo ⊙ decorativo em cada célula** — SVG outline 1px paper@0.15, posicionado fora do grid (`position: absolute; bottom: -30%; right: -10%; width: 60%`), gira lentamente 60s linear infinite
- **Categoria com prefixo numeração:** `01 ⊙` / `02 ⊙` / `03 ⊙` / `04 ⊙` antes do nome, em paper-muted
- **Linha decorativa diagonal** atravessando cada célula: `position: absolute; top: 50%; left: 0; width: 100%; height: 1px; background: paper-line; transform: rotate(-12deg); transform-origin: 0 50%;` — desaparece no hover
- Footer da célula: ícone `→` em paper que aparece bottom-right no hover

### Animações
- Entrada da seção: header fade-up, depois as 4 células com stagger 150ms cada
- Cada célula entra com `clip-path: inset(100% 0 0 0) → inset(0 0 0 0)` 1000ms ease-out (revela "subindo cortina")
- Símbolo ⊙ decorativo: rotate-loop 60s linear infinite, ease none
- Linha diagonal: subtle pulse de opacity 0.4→0.6→0.4, 6s ease-in-out infinite

### Interatividade — Hover Reveal (crítico)
Estado **normal** de cada célula:
- Apenas categoria + tagline + headline visíveis
- Bullets em `opacity: 0; transform: translateY(20px); max-height: 0;`
- Background mais escuro

Estado **hover** de cada célula:
- Background gradient brightens (+15% em luminosidade)
- Headline `letter-spacing: -0.025em → -0.018em`
- Bullets revelam com stagger 60ms cada:
  - `opacity 1; transform: translateY(0); max-height: auto;`
  - Cada bullet ganha marcador `⊙` pequeno (8px) à esquerda
- Símbolo ⊙ decorativo aumenta `width: 60% → 70%`, opacity 0.15 → 0.25
- Linha diagonal desaparece `opacity → 0`
- Borda: `paper-line → paper-line-strong`
- Ícone `→` aparece bottom-right
- Cursor: `default` mas com indicação visual clara
- Transition global: 600ms `cubic-bezier(0.16, 1, 0.3, 1)`

### Responsividade
- `< 1080px`: grid se transforma em 2 colunas, 2 linhas iguais (todas 1fr)
- `< 760px`: stack vertical, todas as células 1 coluna full-width, altura natural
- Mobile: bullets sempre visíveis (sem hover reveal, mobile não tem hover state)

---

## Seção 6: Como Funciona (4 Movimentos)

### Arquétipo e Constraints
- **Arquétipo:** Scroll Cinemático + Sticky Element
- **Constraints:** Scroll Progress (Movimento), Scroll Triggered, Fixed Element, Counter Animation, Path Animation (linha conecta os passos), Mixed Type
- **Justificativa:** Diferente da seção 3 (que era 6 dores discretas em scroll), aqui temos 4 cenas de produção que se conectam — perfeito para um sticky lateral mostrando "qual passo estamos" enquanto o conteúdo central rola. Funciona como timeline de filme.

### Conteúdo
- Eyebrow: `04 / Como trabalhamos`
- Título: `Do briefing ao impacto, em quatro movimentos.`
- Passos:

**Movimento 01 — Imersão estratégica**
- `Sessão de descoberta de 30 minutos para entender marca, público e o efeito que o vídeo precisa provocar. Sai com conceito alinhado — e sem custo.`
- Microcopy: `30 minutos · gratuito · sem compromisso`

**Movimento 02 — Pré-produção e direção**
- `Roteiro, conceito visual, paleta, storyboard e cronograma aprovados por você antes de qualquer câmera ligar.`
- Microcopy: `Aprovação em até 5 dias úteis`

**Movimento 03 — Captação cinema**
- `Equipe completa, equipamento profissional e direção em campo. Em qualquer ponto de Belo Horizonte e Região Metropolitana.`
- Microcopy: `Diária(s) agendadas conforme cronograma`

**Movimento 04 — Pós-produção e entrega**
- `Edição, color grading, sound design, trilha e legenda. Duas rodadas de ajuste inclusas. Entrega em até 10 dias úteis, prontos para publicar em qualquer formato.`
- Microcopy: `10 dias úteis · versões 16:9 e 9:16 inclusas`

### Layout
- Section: `padding: var(--pad-y) var(--pad); background: linear-gradient(180deg, var(--ink) 0%, var(--graphite) 100%);`
- Header centralizado: `max-width: 800px; margin: 0 auto 100px;`
- Grid principal: `grid-template-columns: 280px 1fr; gap: clamp(60px, 8vw, 140px);`
- Coluna esquerda — **sticky timeline**: `position: sticky; top: 25vh; align-self: start; height: max-content;`
- Coluna direita — passos longos: cada passo ocupa `min-height: 60vh` para forçar a sensação de cena
- Linha vertical conectora entre os passos à direita: `1px width, background paper-line, position absolute, left -32px`

### Tipografia
- Eyebrow: Hanken 500 / 12px / 0.32em uppercase / paper-muted
- Título h2: Hanken 700 / `clamp(40px, 5vw, 72px)` / 1.0 / -0.04em / paper / centralizado
- Sticky timeline — label: `Movimento` em Fraunces italic 300 / 14px / paper-muted
- Sticky timeline — numerador: Hanken 900 / 80px / line 1.0 / -0.06em / paper (HUGE)
- Passo — número (à esquerda do conteúdo): Hanken 900 / `clamp(64px, 8vw, 140px)` / 0.95 / -0.06em / paper (outline-only ou steel quando inativo, paper quando ativo)
- Passo — título: Hanken 700 / `clamp(32px, 3.6vw, 56px)` / 1.05 / -0.035em / paper
- Passo — descrição: Hanken 400 / `clamp(17px, 1.3vw, 19px)` / 1.6 / paper-dim / max-width 580px
- Passo — microcopy: Hanken 500 / 13px / 0.16em uppercase / paper-muted

### Cores
- Background gradient ink → graphite
- Número do passo no estado **inativo**: `color: transparent; -webkit-text-stroke: 1px var(--steel);` (outline-only)
- Número do passo no estado **ativo** (em viewport center): `color: var(--paper); -webkit-text-stroke: 0;` (preenche)
- Linha conectora: paper-line; nos pontos de cada passo um ⊙ pequeno paper-muted que vira paper quando ativo

### Elementos Visuais
- **Sticky counter à esquerda**: o numerador gigante 01/02/03/04 muda conforme o usuário rola (não é o mesmo número fixo). Cross-fade entre números 500ms.
- **Texto de movimento** na sticky: pequena descrição de uma linha do movimento atual em Fraunces italic, atualiza junto com o número
- **Barra de progresso** ao lado do número sticky: 2px width, altura 200px, fill paper que cresce conforme `scroll-progress`
- **⊙ flutuante** que segue o scroll: pequeno marker que desce verticalmente colado na linha conectora à direita, pulsando em cada checkpoint

### Animações
- Cada passo: entrada `fade-up 800ms cubic-bezier(0.16, 1, 0.3, 1)` quando 25% visível
- Número outline do passo → preenchido: trigger quando o passo entra no viewport center (50% do viewport). Transição: `text-fill-color transparent → paper` em 600ms via `color` (preferível usar `background-clip: text` para gradient ou trocar `-webkit-text-stroke` para 0)
- Sticky counter: crossfade entre números — número anterior `opacity 1 → 0` e `translateY(0 → -20px)`, novo número `opacity 0 → 1` e `translateY(20px → 0)`, ambos 500ms
- ⊙ flutuante: position controlado por `scroll-progress` via CSS `animation-timeline: scroll(root)` ou IntersectionObserver
- Pulse no checkpoint quando ⊙ flutuante chega: `scale 1 → 1.5 → 1` 600ms ease-out

### Interatividade
- Click no número sticky: rola até aquele passo (anchor scroll suave)
- Hover sobre cada passo individual: linha conectora à esquerda ganha brilho `paper-line → paper`, 300ms
- Cursor sobre os números outline: revela cor temporariamente

### Responsividade
- `< 960px`: sticky timeline desaparece. Cada passo passa a mostrar o número grande inline, fora do flow. Min-height reduzido para 40vh. Linha conectora à esquerda passa a ser vertical contínua simples.
- `< 540px`: número do passo reduz para 56px. Título passo reduz para clamp(24-32px).

---

## Seção 7: Atendimento Regional (Mapa Tipográfico)

### Arquétipo e Constraints
- **Arquétipo:** Type as Image + Editorial
- **Constraints:** Variable Type (Tipografia), Mixed Weights, Headline >150px (Tipografia), Type as Image (Tipografia), Hover Color (Interação), Container Wide (Layout)
- **Justificativa:** A copy é majoritariamente nomes de cidades — tratar como mapa tipográfico (cidades em escalas diferentes formando composição) é mais surpreendente que um mapa SVG ou lista de bullets. Replica a estética de cartaz tipográfico editorial.

### Conteúdo
- Eyebrow: `05 / Onde atendemos`
- Headline: `Atendimento direto em <em>Belo Horizonte</em> e <em>Região Metropolitana.</em>`
- Microcopy: `Operação local. Resposta rápida. Equipe no seu endereço.`
- Cidades (peso/destaque variando por importância e por jogo visual):
  - **Hierarquia 1 (gigantes):** `Belo Horizonte`, `Contagem`, `Nova Lima`, `Betim`
  - **Hierarquia 2 (médias):** `Sabará`, `Santa Luzia`, `Lagoa Santa`
  - **Hierarquia 3 (pequenas):** `Vespasiano`, `Ribeirão das Neves`, `Ibirité`, `Brumadinho`, `Caeté`
- Footer: `Outras cidades de Minas Gerais: orçamento sob consulta.`

### Layout
- Section: `padding: var(--pad-y) var(--pad); background: var(--ink); position: relative; overflow: hidden;`
- Container: full-width `max-width: none`, padding apenas lateral
- Header (eyebrow + headline + microcopy): margem inferior 100px, max-width 1100px centralizado
- **Bloco tipográfico das cidades:** `display: flex; flex-wrap: wrap; align-items: baseline; gap: 8px 28px; max-width: 1400px; margin: 0 auto;`
- Cada cidade é um `<span>` inline-flex (não bullet list)
- O fluxo das cidades simula um mapa concreto-tipográfico

### Tipografia
- Eyebrow: Hanken 500 / 12px / 0.32em uppercase / paper-muted
- Headline h2: Hanken 700 / `clamp(40px, 5.2vw, 80px)` / 1.0 / -0.04em / paper
- Headline em: Fraunces italic 400 opsz 144 / mesmo size / paper
- Microcopy: Fraunces italic 300 / `clamp(17px, 1.4vw, 22px)` / 1.4 / paper-dim
- Cidade H1 (gigantes): Hanken 900 / `clamp(56px, 9vw, 160px)` / line 0.9 / -0.05em / paper
- Cidade H2 (médias): Hanken 400 / `clamp(32px, 5vw, 80px)` / line 1.0 / -0.03em / paper-dim
- Cidade H3 (pequenas): Fraunces italic 300 / `clamp(20px, 3vw, 44px)` / 1.1 / paper-muted
- Footer text: Hanken 400 / 15px / paper-muted

### Cores
- Background: ink + radial sutil concreto top-right
- Cidades H1: paper (sólido)
- Cidades H2: paper-dim (66% opacity)
- Cidades H3: paper-muted (34% opacity), italic
- Separadores: pontos `·` em paper-line entre cidades quando necessário

### Elementos Visuais
- **Bullet ⊙ inline antes de cada cidade H1** (gigante): SVG 16px outline 2px paper, alinhado à baseline
- **Símbolo ⊙ gigante decorativo** no canto: `position: absolute; bottom: -20%; left: -10%; width: 60vw; height: 60vw; opacity: 0.04;` outline-only, rotaciona lento 100s
- **Quebra de linha controlada:** após "Belo Horizonte" forçar `<br>` para a cidade-mãe ficar em linha solo. Demais cidades fluem em flex-wrap.
- **Marca d'água do estado** no fundo: texto "MINAS GERAIS" gigante em outline (text-stroke), opacity 0.06, posicionado bottom-center sangrando margem

### Animações
- Entrada do bloco: cada cidade aparece com `clip-path: inset(0 100% 0 0) → inset(0 0 0 0)` em stagger 40ms entre elas (efeito text-reveal por palavra), 700ms cubic-bezier(0.7, 0, 0.3, 1)
- ⊙ inline antes de cada cidade H1: scale 0 → 1 com delay match à cidade, 400ms ease-out
- Marca d'água "MINAS GERAIS": parallax sutil, move com scroll a 0.3x velocidade
- Símbolo decorativo: rotate-loop 100s linear infinite

### Interatividade
- Hover em qualquer cidade: muda para paper sólido + Fraunces italic 400 (ganha personalidade), 300ms ease
- Click em uma cidade: pode abrir modal com testemunho/case daquela cidade (futuro — placeholder)
- Cursor sobre o bloco: cursor custom transformado em ⊙ pequeno

### Responsividade
- `< 760px`: hierarquia tipográfica achata levemente — H1 reduz para `clamp(40-72px)`, H2 reduz proporcional. Marca d'água "MINAS GERAIS" some.
- `< 540px`: bloco de cidades vira coluna única, gap 12px vertical, todas em peso intermediário (sem H1/H2/H3 visual).

---

## Seção 8: Prova Social (Depoimentos + Números)

### Arquétipo e Constraints
- **Arquétipo:** Editorial Magazine + Type Hero
- **Constraints:** Mixed Type, Variable Weights, Pull Quote (Estrutura), Drag Horizontal (Interação — carousel de depoimentos), Counter Animation (números), Asymmetric Padding
- **Justificativa:** Depoimentos como pull-quotes editoriais (não cards com foto circular). Números em escala gigante separados em coluna lateral. Layout de revista premium.

### Conteúdo
- Eyebrow: `06 / Prova social`
- Título: `Quem já produziu com a Impactum.`

**Depoimento 1 — Diretor de marketing B2B**
> "Antes da Impactum, nosso vídeo institucional era um PDF falando. Hoje ele abre toda reunião comercial e o cliente entra na conversa já convencido de que estamos no nível dele."
- — [Nome do cliente], Diretor de Marketing

**Depoimento 2 — Imobiliária em Nova Lima**
> "Imóvel parado há cinco meses. Refilmamos com a Impactum. Vendeu em três semanas. O comprador assistiu ao vídeo três vezes antes de marcar a visita."
- — [Nome do cliente], Imobiliária em Nova Lima

**Depoimento 3 — Gestor de tráfego pago**
> "Troquei criativo de celular por criativo da Impactum. CPL caiu 38% na primeira semana. A diferença está no primeiro segundo — quem não para de rolar, não converte."
- — [Nome do cliente], Gestor de Tráfego

**Depoimento 4 — Expert/Infoprodutora**
> "Lançamento anterior: VSL gravada em casa, faturamento ok. Lançamento com a Impactum: mesma oferta, mesmo tráfego, faturamento dobrou. A audiência não comprou só o método — comprou a confiança que a imagem entregou."
- — [Nome do cliente], Expert / Infoprodutora

**Coluna lateral — Números:**
- `+120` vídeos entregues
- `+40` marcas atendidas em BH e RMBH
- `9,7` de NPS médio pós-entrega

### Layout
- Section: `padding: var(--pad-y) var(--pad); background: var(--graphite);`
- Header: max-width 1100px, margin-bottom 100px
- Grid principal: `grid-template-columns: 1.5fr 0.7fr; gap: clamp(60px, 8vw, 120px);`
- Coluna esquerda: depoimentos verticais empilhados, cada um ocupando largura completa da coluna
- Coluna direita (números): `position: sticky; top: 25vh; align-self: start;` — números em escala vertical
- Cada depoimento: `padding: 60px 0; border-bottom: 1px solid paper-line;`

### Tipografia
- Eyebrow: Hanken 500 / 12px / 0.32em uppercase / paper-muted
- Título h2: Hanken 700 / `clamp(40px, 5.2vw, 76px)` / 1.0 / -0.04em / paper
- Aspas ❝ decorativas: Fraunces italic 500 opsz 144 / `clamp(80px, 10vw, 180px)` / paper-muted / posicionada absoluta top-left de cada depoimento
- Depoimento texto: Fraunces italic 400 opsz 144 / `clamp(24px, 2.6vw, 38px)` / 1.35 / -0.015em / paper
- Atribuição: Hanken 500 / 14px / 0.06em uppercase / paper-dim / com prefixo "—"
- Coluna números — label "Em números": Hanken 500 / 12px / 0.32em uppercase / paper-muted
- Coluna números — valor: Hanken 900 / `clamp(64px, 8vw, 120px)` / 0.92 / -0.05em / paper
- Coluna números — descrição: Hanken 400 / 14px / 1.4 / paper-dim
- Símbolo `+`: Fraunces italic 300 / `0.5em` (em relação ao número) / paper-muted

### Cores
- Background: graphite uniforme com sutil radial steel top-center
- Aspas ❝: paper-muted (low opacity, decorativas)
- Depoimento texto: paper sólido
- Linha divisória entre depoimentos: paper-line

### Elementos Visuais
- **Aspas tipográficas** ❝ em escala gigante no topo de cada depoimento (não confundir com aspas de citação no texto)
- **Indicador "play"** opcional ao lado de cada depoimento: pequeno ⊙ com triângulo (≡ play icon) — sugere "ver depoimento em vídeo"
- **Bloco de números** vertical com cada número separado por `1px paper-line` horizontal
- **Linha vertical decorativa** entre as duas colunas: `1px width, 80% height, background paper-line`

### Animações
- Cada depoimento: entrada `clip-path inset(0 0 100% 0) → inset(0 0 0 0)` 1000ms, trigger 25% viewport (revela "subindo")
- Aspas ❝: aparecem `opacity 0 → 0.5` + `scale 0.8 → 1` com delay 200ms relativo ao depoimento, 800ms ease-out
- Atribuição: fade-up delay 300ms relativo ao texto, 500ms
- **Counter animation nos números:**
  - `+120` conta de 0 → 120 em 2000ms ease-out, trigger ao entrar 50% viewport
  - `+40` conta de 0 → 40 em 1600ms
  - `9,7` interpola float 0 → 9.7 em 1800ms
- Sticky números: permanecem fixos enquanto os depoimentos rolam à esquerda

### Interatividade
- Hover sobre cada depoimento:
  - Background sutil `rgba(232,227,208,0.02)` (highlight)
  - Aspas ❝ ganham opacity 0.5 → 0.8
  - Cursor: `cursor: pointer` (sugere click para ler caso completo)
- Click em um depoimento: abre modal com texto completo + foto/vídeo (futuro)
- Hover sobre um número: ele recebe scale 1 → 1.05 com 300ms, paper-dim → paper na descrição

### Responsividade
- `< 960px`: grid colapsa, números vão para o topo (não-sticky), em linha horizontal 3 colunas
- `< 540px`: depoimentos perdem aspas ❝ gigantes (substituídos por aspas inline ""), texto reduz para clamp(20-26px)

---

## Seção 9: Por que Impactum (Objeções)

### Arquétipo e Constraints
- **Arquétipo:** Card Stack + Layered
- **Constraints:** Floating Cards (Camadas), Hover Lift (Interação), Mouse Tilt 3D (Interação), Diagonal Section (Layout), Mixed Type, Selective Color
- **Justificativa:** Diferente do Bento da seção 5 — aqui usamos cards empilhados com leve sobreposição e parallax 3D no mouse-move. Quebra de ritmo cinético antes do FAQ.

### Conteúdo
- Eyebrow: `07 / Por que contratar`
- Título: `Por que contratar a Impactum.`
- Sub: `Quatro motivos práticos para tirar a câmera da mão de quem ainda usa celular.`

**Objeção 1:**
- Título: `Direção autoral`
- Body: `Seu vídeo não vai parecer com o do concorrente. Cada projeto é conceito novo, não preset reciclado.`

**Objeção 2:**
- Título: `Equipamento cinema, não improviso`
- Body: `Câmeras profissionais, ópticas dedicadas, áudio lapela e boom, gimbal e iluminação completa.`

**Objeção 3:**
- Título: `Operação local de verdade`
- Body: `Atendimento presencial em toda RMBH. Reunião de briefing em até 48 horas. Resposta no WhatsApp no mesmo dia útil.`

**Objeção 4:**
- Título: `Compromisso com prazo`
- Body: `O que combinamos no contrato é o que entra no seu calendário. Sem desculpa, sem atraso.`

### Layout
- Section: `padding: var(--pad-y) var(--pad); background: linear-gradient(180deg, var(--graphite) 0%, var(--ink) 100%);`
- Header centralizado, margin-bottom 80px
- Cards container: `display: grid; grid-template-columns: repeat(4, 1fr); gap: 24px; max-width: 1400px; margin: 0 auto; perspective: 1400px;`
- Cada card: `padding: 48px 32px; border-radius: 14px; border: 1px solid paper-line; background: linear-gradient(160deg, smoke, graphite); aspect-ratio: 0.78;` (cards verticais)
- Cards têm offset Y aleatório para criar "stack" desorganizado:
  - Card 1: `transform: translateY(0);`
  - Card 2: `transform: translateY(-24px);`
  - Card 3: `transform: translateY(12px);`
  - Card 4: `transform: translateY(-36px);`

### Tipografia
- Eyebrow: Hanken 500 / 12px / 0.32em uppercase / paper-muted
- Título h2: Hanken 700 / `clamp(40px, 5vw, 72px)` / 0.98 / -0.04em / paper / centralizado
- Sub: Fraunces italic 300 / `clamp(17px, 1.4vw, 22px)` / 1.4 / paper-dim / centralizado / max-width 580px
- Card — número (decorativo no canto): Hanken 900 / 72px / -0.06em / paper-line-strong (low contrast)
- Card — título: Hanken 700 / 24px / 1.2 / -0.02em / paper
- Card — body: Hanken 400 / 15px / 1.55 / paper-dim

### Cores
- Background gradient graphite → ink
- Card background: linear-gradient(160deg, smoke 0%, graphite 100%)
- Card hover background: linear-gradient(160deg, concrete 0%, smoke 100%) (leve brilho)
- Card border: paper-line → paper-line-strong no hover
- Número decorativo no canto: paper-line-strong → paper-dim no hover

### Elementos Visuais
- **Número grande decorativo** no canto top-right de cada card: `01`, `02`, `03`, `04` em Hanken 900 / 72px, opacity 0.15, sem contar como informação
- **⊙ pequeno** no canto bottom-left de cada card: SVG 14px outline paper-line, vira sólido no hover
- **Sombra base** em cada card: `box-shadow: 0 24px 60px rgba(0,0,0,0.4), 0 4px 12px rgba(0,0,0,0.2);`

### Animações
- Entrada da seção: cards entram com stagger 120ms, cada um `opacity 0 → 1` + `translateY(60px) → 0` + scale 0.95 → 1, 900ms cubic-bezier(0.16, 1, 0.3, 1)
- Cards permanecem com o offset Y aleatório (stack visual) após entrada
- ⊙ pequeno bottom-left: pulse loop 4s ease-in-out infinite, scale 1 → 1.1 → 1

### Interatividade — Mouse Tilt 3D + Hover Lift
- **Mouse-move sobre o container**: cada card aplica `transform: rotateX(...) rotateY(...) translateZ(...)` baseado na posição relativa do mouse. Fator de tilt: 6deg max. Atualizado via rAF.
- **Hover individual** sobre um card:
  - `transform: translateY(-12px) translateZ(40px) scale(1.02)` (sobre o tilt base)
  - `box-shadow: 0 40px 100px rgba(0,0,0,0.6), 0 8px 24px rgba(232,227,208,0.08)`
  - Background ganha brilho
  - Número decorativo: paper-line-strong → paper-dim
  - Borda: paper-line → paper-line-strong
  - ⊙ bottom-left: outline → sólido paper
  - Transition: 500ms cubic-bezier(0.16, 1, 0.3, 1)
- **Cursor**: custom cursor neste card — pequeno ⊙ paper que segue o mouse

### Responsividade
- `< 1080px`: grid 2 colunas, todos com translateY 0 (sem stack offset)
- `< 540px`: stack vertical 1 coluna, cards sem aspect-ratio forçado, height natural

---

## Seção 10: FAQ (Reveal Editorial)

### Arquétipo e Constraints
- **Arquétipo:** Reveal on Demand + Editorial
- **Constraints:** Accordion customizado (Estrutura — mas reinventado), Drawer-style Reveal, Mixed Type, Asymmetric Padding, Selective Color, Stagger Animation
- **Justificativa:** FAQ tradicional com `<details>` é genérico — aqui faço um FAQ editorial onde clicar revela a resposta com clip-path animado e a pergunta ativa fica em escala maior que as inativas. Funciona como índice de revista.

### Conteúdo
- Eyebrow: `08 / Perguntas frequentes`
- Título: `FAQ`
- Sub: `As respostas para as perguntas que chegam pelo WhatsApp toda semana.`

**Perguntas:**

**Q1:** `Quanto custa um projeto com a Impactum?`
**A1:** `Depende do escopo — duração, diárias, complexidade de pós-produção. No briefing estratégico (gratuito) fechamos escopo e investimento antes de qualquer compromisso. Trabalhamos com projetos pontuais e contratos recorrentes para social media.`

**Q2:** `Em quanto tempo recebo a entrega final?`
**A2:** `Até 10 dias úteis após a captação. Em projetos urgentes, oferecemos entrega expressa em 5 dias úteis.`

**Q3:** `Vocês atendem fora de Belo Horizonte?`
**A3:** `Sim. Toda a Região Metropolitana entra sem custo adicional de deslocamento. Demais cidades de Minas: orçamento personalizado.`

**Q4:** `Quantas alterações estão inclusas?`
**A4:** `Duas rodadas de ajustes em todos os pacotes. Raramente são necessárias mais — porque o roteiro é alinhado antes da captação.`

**Q5:** `A entrega serve para Reels, Shorts e TikTok?`
**A5:** `Sim. Toda entrega inclui versão horizontal (16:9) e vertical (9:16) sem custo adicional, prontas para publicar.`

**Q6:** `Como funciona o pagamento?`
**A6:** `50% no fechamento do contrato e 50% na entrega. Para pacotes mensais de social media, valor único recorrente.`

### Layout
- Section: `padding: var(--pad-y) var(--pad); background: var(--ink);`
- Container: `max-width: 1100px; margin: 0 auto;`
- Header: margin-bottom 80px, max-width 700px (não centralizado — left-aligned)
- Lista de perguntas: cada pergunta em `<details>` customizado ou estrutura HTML manual com state via JS
- Cada item: `padding: 32px 0; border-bottom: 1px solid paper-line;`
- Primeira pergunta começa **aberta** por default

### Tipografia
- Eyebrow: Hanken 500 / 12px / 0.32em uppercase / paper-muted
- Título h2: Hanken 700 / `clamp(56px, 8vw, 120px)` / 0.95 / -0.05em / paper (HUGE — FAQ vira tipo cartaz)
- Sub: Fraunces italic 300 / `clamp(17px, 1.4vw, 22px)` / 1.4 / paper-dim
- Numerador da pergunta (à esquerda): Fraunces italic 300 / 14px / paper-muted (`Q1`, `Q2`...)
- Pergunta — **estado fechado**: Hanken 500 / `clamp(20px, 1.8vw, 26px)` / 1.3 / -0.02em / paper-dim
- Pergunta — **estado ativo/aberto**: Hanken 700 / `clamp(28px, 2.6vw, 40px)` / 1.2 / -0.025em / paper
- Resposta: Hanken 400 / `clamp(16px, 1.2vw, 18px)` / 1.6 / paper-dim / max-width 720px
- "Ainda com dúvida?" CTA bottom: Fraunces italic 400 / 17px / paper

### Cores
- Background: ink
- Pergunta fechada: paper-dim
- Pergunta aberta: paper sólido
- Resposta: paper-dim
- Linha divisória: paper-line

### Elementos Visuais
- **Indicador de estado** à direita de cada pergunta: ícone `+` em SVG 24px, vira `−` quando aberto, paper-muted → paper
- **Indicador animado** à esquerda (paralelo ao numerador): linha vertical 2px width, 40px height, paper-line, vira paper quando aberto + cresce para 60px height
- **CTA no fim da seção:**
  - Texto: `Ainda com dúvida? Manda no WhatsApp.`
  - Link com seta animada

### Animações
- Abertura/fechamento de cada pergunta:
  - Texto da pergunta: `font-size 20px → 28px` + `font-weight 500 → 700` + `color paper-dim → paper`, 500ms cubic-bezier(0.16, 1, 0.3, 1)
  - Resposta: `max-height 0 → auto` + `opacity 0 → 1` + `transform translateY(-10px) → translateY(0)`, 600ms ease-out
  - Ícone `+` → `−`: rotate -45deg (visual `×` mais elegante), 400ms
  - Linha vertical à esquerda: `height 40px → 60px` + `background paper-line → paper`, 400ms
- Entrada inicial da seção: cada pergunta com fade-up stagger 80ms

### Interatividade
- Click em qualquer pergunta fechada: abre essa, fecha qualquer outra que estiver aberta (apenas 1 aberta por vez)
- Hover sobre pergunta fechada: color paper-dim → paper, 300ms
- Hover sobre pergunta aberta: nenhum efeito (já está em destaque)
- Foco com teclado (acessibilidade): outline 2px paper, offset 4px

### Responsividade
- `< 760px`: pergunta fechada reduz para 18px, aberta reduz para clamp(22-28px). Numerador `Q1` vai inline com a pergunta.
- `< 540px`: padding 24px 0 em cada item.

---

## Seção 11: CTA Final

### Arquétipo e Constraints
- **Arquétipo:** Type Hero + Glassmorphism
- **Constraints:** Headline >150px, Headline Full Width (Tipografia), Glassmorphism (Efeito Especial), Mouse Spotlight (Interação reforçada), Particle System (Efeito) opcional, Selective Color, Fixed Element (decorativo flutuante)
- **Justificativa:** Espelha o hero (mesma força tipográfica) mas com mais peso emocional/conclusivo. Glass card com formulário/CTA flutuando sobre tipografia gigante.

### Conteúdo
- Eyebrow: `09 / Próximo passo`
- Headline gigante: `Vamos conversar sobre <em>o seu projeto.</em>`
- Sub: `30 minutos de briefing. Você sai da conversa com conceito, prazo e orçamento. Sem compromisso.`
- CTA box (glass card):
  - Microcopy: `Resposta em até 1 dia útil.`
  - CTA primário: `Pedir orçamento →`
  - CTA secundário: `Falar no WhatsApp`
  - Linha decorativa abaixo dos CTAs
  - Footer pequeno: `Atendimento direto · BH e RMBH · WhatsApp · E-mail · Instagram`

### Layout
- Section: `padding: clamp(140px, 18vh, 240px) var(--pad); background: var(--ink); position: relative; overflow: hidden; min-height: 100vh; display: flex; flex-direction: column; justify-content: center;`
- Headline ocupa quase 100% da largura, alinhada à esquerda, "rasga" a tela
- CTA box centralizado horizontalmente, posicionado absoluto sobre a parte inferior direita da headline com z-index alto

### Tipografia
- Eyebrow: Hanken 500 / 12px / 0.32em uppercase / paper-muted
- Headline gigante: Hanken 900 / `clamp(72px, 14vw, 240px)` / 0.85 / -0.055em / paper
- Headline em: Fraunces italic 400 opsz 144 / mesmo size / paper / com bolinha `::after` 0.16em paper
- Sub: Hanken 400 / `clamp(17px, 1.4vw, 21px)` / 1.5 / paper-dim / max-width 540px / margin-top 32px
- CTA box — microcopy: Fraunces italic 300 / 14px / paper-dim
- CTA box — botões: Hanken 500 / 16px (mesmo padrão dos outros)
- Footer pequeno: Hanken 400 / 12px / 0.06em / paper-muted

### Cores
- Background: ink + radial spotlight sutil center
- Headline: paper sólido
- CTA box: `background: rgba(24,24,24,0.55); backdrop-filter: blur(20px); border: 1px solid paper-line-strong; border-radius: 14px; padding: 32px 40px;`
- Glow ambient atrás do CTA box: `box-shadow: 0 60px 120px rgba(0,0,0,0.6), 0 0 80px rgba(232,227,208,0.08);`

### Elementos Visuais
- **Símbolo ⊙ gigante** atrás da headline: 100vh height, opacity 0.05, breathing (mesma anim do hero)
- **Tubos de neon** voltam aqui também — top e bottom da seção, mesma config do global mas com `position: absolute` (limitado à seção)
- **Particle/grain** intensificado nesta seção (`opacity: 0.09` em vez de 0.07)
- **Linha decorativa diagonal** atravessando a seção: paper-line, opacity 0.15

### Animações
- Headline entra com `clip-path: inset(100% 0 0 0) → inset(0 0 0 0)` 1400ms cubic-bezier(0.7, 0, 0.3, 1) ao entrar 30% viewport (revela vertical, "subindo")
- Sub: fade-up delay 600ms relativo à headline
- CTA box: scale 0.9 → 1 + opacity 0 → 1, delay 800ms, 700ms cubic-bezier(0.16, 1, 0.3, 1)
- Símbolo ⊙: continua breathing infinito

### Interatividade
- **Mouse spotlight reforçado** nesta seção: `radial-gradient(800px circle, paper@0.12, transparent 70%)` (maior e mais intenso que o global)
- CTA primário (Pedir orçamento): magnetic effect (mesmo padrão do hero) + glow no hover `box-shadow: 0 0 40px paper@0.3`
- WhatsApp ghost: underline animado
- Hover sobre a headline: leve brilho `text-shadow: 0 0 40px paper@0.2`, 600ms

### Responsividade
- `< 960px`: CTA box vira inline abaixo da headline (não absolute). Headline reduz para clamp(56-100px).
- `< 540px`: padding lateral menor, headline 56-72px.

---

## Seção 12: Footer

### Arquétipo e Constraints
- **Arquétipo:** Editorial Minimal
- **Constraints:** Type Hero secundário (Tipografia — logo gigante repetido), Asymmetric Padding (Layout), Mixed Type, Hover Underline
- **Justificativa:** Em vez de footer denso com colunas de links, replicamos o gesto do hero — logo gigante + linha + informações essenciais. Menos é mais.

### Conteúdo
- **Tagline:** `Impactum — produção audiovisual de impacto para marcas que vivem de imagem.`
- **Logo gigante:** `impactum⊙` em escala muito grande (assinatura final)
- **Linha de áreas:** `BH · Contagem · Nova Lima · Betim · Sabará · Santa Luzia · Lagoa Santa · RMBH`
- **Contatos** (3 colunas pequenas):
  - WhatsApp: `(31) XXXXX-XXXX`
  - E-mail: `contato@impactum.tv`
  - Instagram: `@impactum`
- **Linha legal:**
  - `© 2026 Impactum. Todos os direitos reservados.`
  - `CNPJ XX.XXX.XXX/0001-XX` (placeholder)
  - `Belo Horizonte, MG · Brasil`

### Layout
- Footer: `padding: 100px var(--pad) 40px; background: var(--ink); border-top: 1px solid paper-line;`
- Container: `max-width: 1240px; margin: 0 auto;`
- Estrutura:
  - Tagline no topo, max-width 500px
  - Logo gigante no centro/baixo (signature)
  - Linha de áreas atendidas
  - Grid de contatos: 3 colunas, gap 32px
  - Linha legal bottom: 3 colunas flex space-between

### Tipografia
- Tagline: Fraunces italic 300 opsz 144 / `clamp(18px, 1.6vw, 24px)` / 1.4 / paper-dim / margin-bottom 80px
- Logo gigante: Hanken (300 + 900 mixed weights) / `clamp(80px, 18vw, 280px)` / 0.9 / -0.05em / paper
- Logo ⊙: SVG inline, vai junto da tipografia mesmo padrão do hero
- Áreas atendidas: Hanken 400 / 14px / 0.06em / paper-muted
- Contato — label: Hanken 500 / 12px / 0.28em uppercase / paper-muted
- Contato — valor: Hanken 500 / 15px / paper / com hover underline
- Linha legal: Hanken 400 / 12px / paper-muted

### Cores
- Background: ink
- Logo: paper
- Texto secundário: paper-muted / paper-dim
- Divisória: paper-line

### Elementos Visuais
- **Logo gigante "impactum⊙"** centrado horizontalmente, com mix de pesos visual (impa light + ctum black, igual ao logo oficial)
- **Linha horizontal fina** sob o logo
- **⊙ pequeno** ao lado do nome do CNPJ (assinatura visual sutil)

### Animações
- Logo gigante: entrada com clip-path reveal subindo, 1200ms
- Sem animações contínuas (footer é estático e sóbrio)

### Interatividade
- Hover em cada contato: underline animado (scaleX 0 → 1 transform-origin left) 400ms
- Hover no logo: nada (assinatura, não é clicável)

### Responsividade
- `< 760px`: contatos em coluna única, logo reduz proporcionalmente, linha legal vira coluna empilhada
- `< 540px`: logo 60-100px, áreas atendidas viram lista vertical curta

---

## Elementos transversais (toda a página)

### Popup de Orçamento (JÁ IMPLEMENTADO)

- **Trigger:** todos os CTAs marcados com `data-orcamento` (nav__cta "Orçamento", "Pedir orçamento" do hero, "Pedir orçamento" do CTA final, link "Contato" do menu, qualquer outro link de orçamento na página)
- **Elemento:** `<dialog>` nativo HTML5 com `showModal()` (acessibilidade nativa + foco preso + ESC fecha)
- **Layout:** card centralizado, max-width 540px, padding 44px lateral 40px
- **Background:** `radial-gradient` steel topo + `linear-gradient` graphite→ink-2, border paper-line-strong, border-radius 18px
- **Backdrop:** `rgba(5,5,5,0.72)` + `backdrop-filter: blur(8px)`
- **Cabeçalho:** símbolo ⊙ pequeno (26px) + kicker "Briefing gratuito · 30 minutos" + título "Vamos conversar sobre *o seu projeto.*" (italic Fraunces opsz 24) + sub
- **Campos:**
  - Nome (text, required, autocomplete name)
  - Telefone (tel, required, inputmode tel, autocomplete tel)
  - Inputs com background `rgba(10,10,10,0.4)`, border paper-line, border-radius 10px, focus glow paper
- **Submit:** mesmo `.btn--primary` da página, full-width, label "Continuar no WhatsApp →"
- **Microcopy legal:** "Ao enviar, você concorda em ser contatado pela Impactum no WhatsApp informado."
- **Comportamento:**
  - Click em qualquer trigger → `dialog.showModal()` + foco no input nome (delay 200ms)
  - Click no `×` ou no backdrop → fecha modal
  - Submit → constrói URL `https://wa.me/553195921542?text=...` com mensagem pré-preenchida `Olá, Impactum! Meu nome é {nome} ({telefone}). Quero um orçamento para um projeto de vídeo.`
  - Abre em nova aba (`_blank noopener`), fecha modal, reseta form
- **Número WhatsApp:** `+55 31 9592-1542` (constante `WHATSAPP_NUMBER = '553195921542'` no JS)
- **Animações:**
  - Entrada: `opacity 0→1` + `translateY(20px → 0)` + `scale(0.96 → 1)`, 500ms cubic-bezier(0.16, 1, 0.3, 1)
  - Backdrop: fade-in 400ms
  - Botão close: rotate 90deg no hover
- **Acessibilidade:** `aria-labelledby` no dialog, label semântico nos campos, foco visível, fecha com ESC

### Header navegação (JÁ IMPLEMENTADO)
- Fixed top, padding 22px lateral
- Logo à esquerda + nav links centro + CTA orçamento direita
- Comportamento de scroll:
  - **Estado normal** (topo): transparente, blend padrão
  - **Estado scrolled** (após 80px): adiciona `background: rgba(10,10,10,0.7)` + `backdrop-filter: blur(16px)` + `border-bottom: 1px solid paper-line`, 400ms transition
- Mobile (`< 960px`): nav links desaparecem, vira ícone de menu hamburger que abre drawer lateral

### Cursor custom global (opcional/futuro)
- Em desktop: substituir cursor por SVG ⊙ paper, 12px, com leve trail (cursor trail)
- Em hover sobre elementos clicáveis: ⊙ aumenta para 24px e ganha outline
- Em hover sobre texto/links: ⊙ vira `|` (caret style)

### Smooth scroll
- `html { scroll-behavior: smooth; }` (já em produção)
- Considerar GSAP ScrollSmoother em fase posterior para inertia profissional (Locomotive-style)

### Scroll progress global
- Barra horizontal 2px no topo da viewport, posicionada acima do header (z-index ainda maior), fill paper que cresce conforme `scroll-progress` da página

### Loading inicial
- Tela preta com símbolo ⊙ pulsando centralizado + texto "impactum" em Hanken 300, fade-out após 600ms quando assets carregam (apenas no first paint)

---

## Elementos encantadores (sutis)

1. **⊙ recorrente** — o símbolo aparece em 11 contextos diferentes na página (logo, hero bg, manifesto label, cidades H1, FAQ items, CTA box, footer, etc.) como leitmotiv visual
2. **Numeração editorial 01/02/03** — cada seção é nomeada como edição de revista, em Fraunces italic
3. **Aspas tipográficas gigantes** ❝ nos depoimentos — assinatura premium editorial
4. **Outline-only text** nos números de Como Funciona — só preenche quando você "chega" naquele movimento, criando senso de progresso
5. **Neon flicker** aleatório nos tubos top/bottom — referência direta ao manual, lembra cinema/concreto industrial
6. **Grain animado em steps(6)** — imita o granulado de película de filme, não é suavidade gratuita
7. **Mouse spotlight** que segue o cursor — lente da câmera virada para o usuário
8. **Counter animations** nos números (+120, +40, 9,7) — recompensa visual quando o usuário chega
9. **Magnetic CTA** no botão "Pedir orçamento" — leve atração ao mouse, premiação para microinteração
10. **Mouse tilt 3D** nos cards de objeções — profundidade física na superfície chapada da tela
11. **Logo gigante no footer** — assinatura, não decoração, ecoa o gesto editorial do manual
12. **Mapa tipográfico** das cidades — substitui mapa SVG por escala/peso tipográfico, mais surpreendente
13. **"MINAS GERAIS" marca d'água** em outline sangrando margem — easter egg geográfico

---

## Mapa de arquétipos por seção (variedade obrigatória)

| Seção | Arquétipo | Constraints principais |
|---|---|---|
| 1. Hero | Hero Dominante + Spotlight | Headline >150px, Mixed Fonts, Mouse Spotlight, Breathe Loop |
| 2. Manifesto | Editorial + Type Hero | Mixed Type, Pull Quote, Concrete BG |
| 3. Problema | Scroll Storytelling + Sticky | Scroll Triggered, Sticky Element, Counter |
| 4. Solução | Split Assimétrico | Mouse Tilt 3D, Glassmorphism, Asymmetric Padding |
| 5. Serviços | Bento Box | Hover Reveal, Image Duotone, Off-Grid |
| 6. Como Funciona | Scroll Cinemático + Sticky | Scroll Progress, Path Animation, Counter |
| 7. Atendimento | Type as Image + Editorial | Variable Type, Mixed Weights, Marca d'água |
| 8. Prova Social | Editorial Magazine | Pull Quote, Counter, Drag Carousel |
| 9. Objeções | Card Stack + Layered | Floating Cards, Mouse Tilt 3D, Hover Lift |
| 10. FAQ | Reveal on Demand + Editorial | Drawer-style, Mixed Type, Stagger |
| 11. CTA Final | Type Hero + Glassmorphism | Headline >150px, Glassmorphism, Mouse Spotlight |
| 12. Footer | Editorial Minimal | Type Hero secundário, Asymmetric Padding |

Nenhum arquétipo se repete em sequência. Sticky Element é reutilizado em 3, 6, 8 (mas com contextos visuais distintos: dores discretas, timeline de passos, depoimentos com números laterais). Glassmorphism aparece em 4 e 11 (sutil em ambos, propósitos diferentes).
