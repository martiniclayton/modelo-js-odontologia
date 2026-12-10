# Modelo — JS Odontologia (Unidade II · Balneário São Francisco)

Modelo de site de clínica odontológica em **HTML autocontido**
(`index.html`, ~1,5 MB, fotos em base64) + o vídeo do sub-hero
(`media/implante.mp4`, referenciado por caminho relativo), clone
reestruturado do modelo da NC Odontologia
(repo `martiniclayton/lumina-dental-design`, com o PR #5 mergeado), adaptado
para a estrutura semântica e as cores do site da Dra. Jéssica Soares
(https://www.jsodontologia.com.br/balneario).

**Isto é um modelo de validação.** Nada foi publicado, nenhum repositório foi
criado e nenhum push foi feito. O próximo passo, se o Clayton aprovar, é a
versão em React no mesmo fluxo da NC.

## Versão 7.3 — Modelo da Kamila nos 3 cards principais (09/12/2026)

Pedido do Clayton: replicar o modelo do post do Instagram do Stúdio
Kamila Coelho (https://www.instagram.com/p/DfGMfpNgyZ-/ — capa "Conheça
meus serviços", verificada no navegador em 09/12/2026) nos 3 cards
principais (Implantodontia, Reabilitação Oral, Prótese Dentária).
Correção de escopo durante o trabalho: a primeira ideia era criar uma
nova seção "Conheça nossos tratamentos" antes de Tratamentos — a seção
chegou a ser criada localmente, mas o Clayton corrigiu: sem seção nova,
o estilo da Kamila vai para os 3 cards. A seção foi removida por
completo (0 ocorrências de "edcard" no template) e a ordem das seções
voltou a ser a da v7.2.

**O que mudou nos 3 cards** — estrutura mantida (3:4, raio 20px, sem
sombra, gap 20px, mesmas 3 fotos, mesmos textos literais, mesmo botão
branco em pílula "Agende sua consulta →") com a composição do card da
Kamila:
1. **Título no topo, gigante, em caixa baixa** — saiu de baixo e foi
   para o terço superior esquerdo, em sem serifa extrabold, caixa
   baixa, entrelinhas apertadas, empilhado em 2 linhas onde o nome tem
   duas palavras — "reabilitação / oral" e "prótese / dentária", com a
   última palavra maior (1.35em, como "serviços" na referência);
   "implantodontia" (uma palavra só) numa linha só. O tamanho escala
   com a largura do card (`container-type: inline-size` + `8.5cqw`,
   entre 1.35rem e 2.375rem) para "implantodontia" caber numa linha em
   qualquer largura, inclusive nos cards estreitos de ~271px.
2. **Subtítulo pequeno abaixo do título** — sem serifa pequena, caixa
   alta, tracking largo, branco, com fragmentos LITERAIS das descrições
   verificadas do site dela: Implantodontia — "FUNÇÃO, ESTÉTICA E
   CONFIANÇA"; Reabilitação Oral — "ESTÉTICA E FUNCIONALIDADE"; Prótese
   Dentária — "NATURALIDADE, HARMONIA E CONFORTO".
3. **Monograma "JS" no canto superior direito** — pequeno, branco,
   discreto, com o mesmo fundo escuro em pílula do monograma do hero
   (para legibilidade sobre a foto), equivalente ao monograma "KC" do
   post da Kamila.
4. **Embaixo continua igual** — a descrição literal de cada card
   (~15px, branca 88%) e o botão branco em pílula. Só o gradiente
   mudou: além do terço final (descrição/botão), escurece também o topo
   do card (para o título e o subtítulo), mantendo a foto nítida no
   meio. Sem selo, preço ou elemento extra.

**Cores** — texto branco sobre a foto; nenhuma cor nova. O rosa-choque
(~#E0216B) e o rose gold do logo da Kamila NÃO foram usados — são da
identidade dela, não da JS. Tipografia continua sem serifa em todo o
site.

## Versão 7.2 — Refinamento: layout, cards e espaçamentos harmonizados (09/12/2026)

Pedido do Clayton ("refactor"): padronizar o layout, os cards e os
espaçamentos para o site ficar harmonioso. 5 itens, sem reordenar, remover
ou criar seções; tipografia continua sem serifa.

1. **Hero no mobile: foto e nome primeiro, colados no NAV** — só no
   mobile: o padding superior do hero caiu de 152px para 88px (nav fixa
   de 76px + 12px de respiro), o gap entre foto e texto caiu de 56px
   para 20px, e os espaçamentos internos do bloco de texto foram
   apertados (eyebrow 12px, subtítulo 20px, parágrafo 16px, CTAs 24px,
   redes 24px). A foto já vinha primeiro (order:-1) e continua: nav →
   foto → nome, com o mínimo de respiro. No desktop não mudou nada
   (padding 168px, gap 80px).
2. **Nome da doutora como no site dela, com "Dra."** — o H1 gigante do
   hero passou a ser "Dra. Jéssica / Soares" (duas linhas, sem serifa,
   sem itálico, mesmo tamanho/hierarquia). Nada mais mudou por causa
   disso: a marca do nav continua "Jéssica Soares" e o monograma da
   foto continua "JS".
3. **Tags dos serviços como no site da Clínica Aura: marquee
   automático** — a fileira estática de chips do hero foi substituída
   por uma faixa de rolagem horizontal automática e suave na base da
   seção do hero (largura total, borda superior sutil), com os 8
   tratamentos reais dela em caixa alta com tracking, separados por
   "•": Implantes · Enxerto Ósseo · Próteses Dentárias · Ortodontia
   Fixa · Clínico Geral · Alinhadores Invisíveis · Facetas em Resina ·
   Tratamento de Canal. Implementação: animação CSS lenta (48s, linear,
   infinita) com o conteúdo duplicado para o loop ser contínuo e sem
   emenda; pausa no hover; respeita `prefers-reduced-motion`; sem
   barra de rolagem visível e sem rolagem horizontal da página. O
   indicador "SCROLL" subiu para 84px da base para não sobrepor a
   faixa.
4. **Sub-hero: só vídeo em destaque, título e descrição embaixo** —
   o sub-hero deixou de ser um "hero com CTA": removidos o botão
   "Agende sua consulta", o link "Conheça os tratamentos →", o eyebrow
   "IMPLANTODONTIA" e o gradiente escuro sobre o vídeo. Nova estrutura:
   o vídeo em cima, em fluxo normal, largura total e alto (60svh no
   mobile, 76svh no desktop, mínimo 340/520px), e abaixo dele, no
   fluxo normal, apenas o título "Implantes que devolvem função,
   estética e confiança ao seu sorriso" e a breve descrição que já
   existia, centralizados no estilo dos demais títulos de seção
   (`.section-head.center`, sem eyebrow). O botão de pausar/retomar do
   vídeo foi mantido (é controle do vídeo, não CTA), agora ancorado ao
   vídeo. Efeito colateral: o site passa de 23 para 22 links wa.me,
   todos da JS — o link removido era o CTA do sub-hero.
5. **Cards principais mais altos** — os 3 cards de introdução passaram
   de 4:5 para **3:4** (mais altos, mais harmoniosos), mantendo todo o
   resto: raio 20px, sem sombra, foto 100% full-bleed, gradiente com a
   mesma forma, título branco, descrição e botão branco em pílula. As
   3 fotos e os 3 textos literais não mudaram.

## Versão 7.1 — Correção de 2 defeitos visuais (09/12/2026)

Conferência visual da v7 aprovou o hero e o resto do site, mas encontrou 2 defeitos, corrigidos aqui. Nada mais mudou.

1. **Depoimentos: nome invisível (causa encontrada e corrigida)** — a regra
   genérica do rodapé do site, `footer{background:var(--ink);padding:72px 0 40px}`,
   era um seletor de elemento e atingia também o `<footer>` dentro de cada
   card de depoimento: o rodapé do card virava um grande retângulo escuro,
   o nome (`color:var(--ink)`, escuro) sumia sobre o fundo escuro e o
   "Avaliação no Google" (`color:var(--muted)`) ficava com contraste
   baixíssimo. Correção: todas as regras do rodapé do site passaram a usar
   a classe `.site-footer` (9 ocorrências) e o `<footer>` do rodapé ganhou
   `class="site-footer"`; os rodapés dos cards agora são regidos só por
   `.testi-card footer` (flex, sem fundo escuro): círculo com as iniciais
   totalmente visível dentro do card, nome legível em `--ink` e "Avaliação
   no Google" em `--muted`, ambos sobre o fundo branco do card. Os 5
   depoimentos e seus textos literais não foram alterados.
2. **Monograma "JS" do hero com contraste baixo** — o "JS" branco ficava
   sobre o armário branco/claro do consultório. Correção: ganhou fundo
   escuro semi-transparente em pílula (`rgba(28,40,48,.55)` + blur, mesmo
   padrão dos selos de antes/depois), mantendo posição e tamanho. O selo
   "Agenda aberta" não foi tocado. A marca d'água "Sorriso" cortada na
   borda da primeira dobra é intencional (fiel ao template) e não foi tocada.

## Versão 7 — Hero na estrutura Mara Vesper (Base44), demais seções adaptadas (09/12/2026)

Pedido do Clayton: transformar o modelo na estrutura do hero do template
"Mara Vesper" (https://base44.com/templates/websites/view/master-ugc-portfolio-template),
mantendo as nossas seções. O hero é a prioridade; o resto, adaptado à
linguagem do template.

**Correção de escopo do Clayton: NADA de tipografia serifada.** O foco é
só a estrutura. Não foi carregada Playfair Display nem Fraunces, e nenhuma
fonte serifada foi introduzida: H1 do hero, H2 e marca d'água continuam em
sem serifa (Inter / Inter Tight), com os tamanhos da v6. Verificado: 0
ocorrências de Playfair/Fraunces; todas as ocorrências de "serif" no CSS
são dentro de "sans-serif" (família genérica).

1. **Hero novo, estrutura Mara Vesper** — primeira dobra inteira
   (`min-height:100svh` no desktop), fundo creme `#F8F6F1`, conteúdo
   centralizado com muito respiro, não full-bleed. Coluna esquerda (~60%):
   eyebrow "IMPLANTODONTIA · BALNEÁRIO SÃO FRANCISCO — SP" → H1 gigante
   em duas linhas "Jéssica / Soares" (Inter Tight 700,
   `clamp(2.9rem, 6.5vw, 5rem)`, sem itálico) → subtítulo
   "IMPLANTODONTISTA + CLÍNICA GERAL" (caixa alta, tracking largo) →
   parágrafo com o slogan literal dela ("Especialista em devolver mais do
   que dentes: autoestima e qualidade de vida.") → 5 chips com contorno
   fino (Implantes · Prótese Dentária · Reabilitação Oral · Ortodontia
   Fixa · Alinhadores Invisíveis) → dois botões em pílula lado a lado
   (primário preto "Agende sua consulta" → wa.me dela; secundário com
   contorno "Ver tratamentos" → #tratamentos) → links de texto com seta
   diagonal "Instagram ↗" e "Facebook ↗". Coluna direita (~40%): a mesma
   foto real do hero dela, 4:5, raio **32px**, sombra suave, flutuando
   sobre o creme, com pílula branca "AGENDA ABERTA" no canto inferior
   esquerdo e monograma branco "JS" no inferior direito. Marca d'água
   gigante "Sorriso" ao fundo (Inter Tight 700, tom sobre tom,
   `rgba(28,40,48,.05)`, parcialmente cortada) e indicador "SCROLL" ao
   centro na base da dobra. No mobile, a foto vem primeiro (order:-1),
   depois eyebrow, título, subtítulo, parágrafo, chips e botões.
2. **"AGENDA ABERTA"** é o selo de disponibilidade do template, elemento
   de design — não uma afirmação de horários da clínica (horários seguem
   "a confirmar com a clínica").
3. **Navbar** — marca "Jéssica Soares" à esquerda, os mesmos 6 links ao
   centro, botão preto em pílula "Agendar consulta" à direita (wa.me
   dela); fundo creme translúcido; breakpoint de 1280px mantido (nav
   corrigida na v3).
4. **Faixa de confiança logo abaixo do hero**, como a faixa de prova
   social do template: rótulo pequeno em caixa alta + valor, mesmos 4
   itens verificados (CRO-SP 144552 · Avaliações 5 estrelas no Google ·
   6 casos reais de antes e depois · 95% de pacientes satisfeitos).
5. **Demais seções adaptadas sem reestruturar** — mesma ordem, mesmos
   conteúdos, textos literais, fotos reais, 8 descrições de tratamento e
   os 3 intro cards estilo Aura intactos (não mexidos). Fundos alternando
   branco e creme #F8F6F1: hero creme, faixa creme, intro branco,
   Especialista branco, Tratamentos creme, Antes e depois branco, Como
   funciona creme, Você merece branco, Depoimentos creme, FAQ branco, Bio
   creme, Agendamento branco, Localização creme. Azul-acinzentado pálido
   mantido como acento sutil (bordas, números, estrelas). Botões
   primários em pílula (`.btn` com `border-radius:999px`). Sub-hero com
   vídeo inalterado. Arquivo final: **1.528.254 bytes**.

## Versão 6.1 — Contraste do eyebrow do sub-hero (09/12/2026)

Ajuste único, após a conferência visual da v6: no sub-hero com vídeo, o
eyebrow "IMPLANTODONTIA" perdia contraste em alguns quadros da animação —
quando a coroa clara do implante passava atrás dele, o texto ficava apagado
(mais visível no mobile). Causa: a cor era `--blue-light` (`#d9e4e9`, quase
branca) sem nenhuma sombra, sobre o vídeo claro. Correção: eyebrow agora
branco puro (`#fff`, mesmo tamanho 0,75rem, mesma posição) com
`text-shadow: 0 1px 8px rgba(0,0,0,.55), 0 0 2px rgba(0,0,0,.4)` — contraste
garantido em qualquer quadro, sem mudar o layout, sem escurecer o vídeo e
sem tocar nos demais textos do sub-hero. Arquivo final: **1.526.554 bytes**.
(O `index.html` em disco estava desatualizado com os bytes da v5; a
regeneração desta versão o trouxe para o template v6 + o ajuste.)

## Versão 6 — Fontes menores, sub-hero com ênfase no vídeo, descrições nos tratamentos e intro cards no visual da Aura (09/12/2026)

Pedido do Clayton: fontes grandes demais, sub-hero com mais ênfase no vídeo,
descrições nos cards de tratamento e os 3 cards de introdução refeitos no
visual da Clínica Aura. Mudanças:

1. **Fontes menores no site todo** — escala tipográfica reduzida mantendo a
   hierarquia: H1 2,1rem → **1,6rem** (mobile) e 3,1rem → **2,35rem**
   (desktop, −24%); H2 1,9rem → **1,45rem** e 2,6rem → **1,95rem** (−25%);
   corpo explicitado em **1rem (16px)**; lead/subtítulo 1,0625rem → 1rem;
   botões .9375rem → .875rem (padding 15px 28px → 13px 24px); títulos de
   cards 1,25rem → 1,125rem; stat-num 3rem → 2,25rem; step-num 2,25rem →
   1,75rem; FAQ, bio-role e trust-strip 1,0625rem → 1rem; rodapé e menu
   mobile ajustados na mesma proporção. Nenhum texto foi alterado.
2. **Sub-hero com ênfase no vídeo** — seção `id="implantodontia"` mais
   alta (min-height 520px mobile / **680px** desktop) para o vídeo dominar;
   conteúdo ancorado na **parte de baixo** (`align-items:flex-end`,
   padding inferior 96px mobile / 110px desktop); textos menores —
   eyebrow 0,75rem, H2 **1,5rem** (antes 2rem/2,75rem), descrição 0,95rem,
   botão CTA menor (12px 22px); gradiente mais leve no geral (o vídeo
   aparece mais) e mais escuro só na parte de baixo, onde fica o texto
   (vertical: 16% no topo → 86% na base; no mobile, 30% → 90%). Vídeo,
   poster, botão de pausar/retomar, textos e CTAs inalterados.
3. **Descrições nos cards de tratamento** — grade 4×2 mantida, sem foto e
   sem carrossel; cada um dos 8 cards ganhou uma linha de descrição entre
   o nome e o CTA, com altura mínima reservada (`min-height:2.9em`) para
   manter alturas uniformes. Textos: 1. Implantes — "Devolve função,
   estética e confiança ao sorriso."; 2. Enxerto Ósseo — "Prepara a base
   óssea para receber o implante com segurança."; 3. Próteses Dentárias —
   "Naturalidade, harmonia e conforto para sorrir, falar e se alimentar.";
   4. Ortodontia Fixa — "Alinha os dentes e corrige a mordida com aparelho
   fixo."; 5. Clínico Geral — "Cuidados preventivos e tratamentos de rotina
   para a saúde bucal."; 6. Alinhadores Invisíveis (Invisalign) —
   "Alinhamento discreto e removível, sem aparelho fixo."; 7. Facetas em
   Resina — "Corrige a forma e a cor dos dentes com naturalidade.";
   8. Tratamento de Canal — "Trata o interior do dente para aliviar a dor
   e preservá-lo."
4. **⚠️ DESCRIÇÕES A VALIDAR COM A CLÍNICA:** os itens 1 e 3 são
   paráfrases de textos do próprio site dela (card de Implantodontia e
   card de Prótese Dentária); os itens 2, 4, 5, 6, 7 e 8 são **textos de
   apoio redigidos para o modelo** e estão **A VALIDAR COM A CLÍNICA**
   antes de apresentar como definitivos — o site dela não traz descrições
   desses tratamentos.
5. **Intro cards refeitos no visual da Aura** (medidas reais da Aura
   medidas em 09/12/2026 no site https://clinica-aura-git.netlify.app,
   desktop 1920px: card ~365×456px, proporção 4:5, radius ~20px, sem
   sombra, gap 20px, 3 colunas; gradiente transparente até ~55%,
   escurecendo de 60–65% e bem escuro nos últimos ~25%; título branco
   ~22–24px peso 500–600; descrição ~14–15px branca 85–90%; botão pílula
   branco ~44–48px de altura). Aplicado: proporção **4:5**, border-radius
   **20px**, **sem sombra e sem efeito de hover**, gap 20px, 3 colunas;
   gradiente com a mesma forma da Aura mas no tom slate da paleta da JS
   (`rgba(28,40,48,.96)` na base → transparente a 58%); título branco
   1,375rem (22px) peso 600; descrição .9375rem (15px) branca a 88% de
   opacidade, line-height 1,55; bloco de texto no terço inferior (padding
   28px lateral, 24px inferior); CTA trocado de link de texto por **botão
   pílula branco** com texto escuro "Agende sua consulta →" (padding 12px
   20px, ~44px de altura, fonte .875rem). Mesmas 3 fotos enviadas pelo
   Clayton e mesmos textos literais.
6. **Decisão registrada — sem pílula de categoria:** a Aura usa a pílula
   no topo (FACIAL/CORPORAL) porque tem filtro por categoria; aqui não há
   categorias para rotular, então a pílula não foi incluída.
7. **Nada mais mudou.** Verificações: parser HTML sem erros, 0
   placeholders restantes, R$ 0, lilac/purple/gold/dourado 0, "5,0 no
   Google" 0, links wa.me todos da JS, 8 descrições de tratamento com os
   textos exatos, 3 botões pílula branca nos intro cards.

## Versão 5 — Sub-hero com vídeo de Implantodontia (09/12/2026)

Pedido do Clayton: como a Dra. Jéssica é implantodontista, dar mais foco a
Implantodontia com uma seção sub-hero com vídeo logo abaixo do hero.
Mudanças:

1. **Sub-hero com vídeo** — nova seção `id="implantodontia"` imediatamente
   abaixo do hero, antes da faixa de confiança: full-width, min-height
   480px (mobile) / 600px (desktop), vídeo `media/implante.mp4` de fundo
   (autoplay, muted, loop, playsinline, preload auto) com poster em base64
   (frame de 7,4s, implante já montado, conferido visualmente), overlay
   escuro em slate da paleta da JS (mais forte à esquerda e no mobile) e
   conteúdo à esquerda em branco: eyebrow "Implantodontia", H2 "Implantes
   que devolvem função, estética e confiança ao seu sorriso", descrição
   breve com as palavras verificadas dela, CTA "Agende sua consulta"
   (WhatsApp) e link "Conheça os tratamentos →" (#tratamentos). Botão
   discreto de pausar/retomar no canto inferior direito (como o hero da
   Clínica Aura) e pausa automática para quem prefere movimento reduzido
   (`prefers-reduced-motion`). Os links `wa.me` passaram de 22 para **23**
   (1 CTA novo).
2. **Vídeo referenciado, não embutido** — `media/implante.mp4` (H.264
   1280×720, 8s, 2,3 MB, sem reencodar) é referenciado por caminho
   relativo no `<video>`; o `build.py` não o processa (só os placeholders
   `__IMG_*__`; novo placeholder `__IMG_POSTER_IMPLANTE__` para o poster).
   O upload do mp4 para o repositório usa outro caminho (o push de texto
   não aceita binário). Arquivo final: **1.525.685 bytes**.
3. **PROCEDÊNCIA — ATENÇÃO:** o vídeo foi enviado pelo Clayton e **NÃO
   veio do site da clínica**. A origem dele está **a confirmar com a
   clínica** antes de apresentá-lo como material dela. O site não afirma
   que o vídeo é da clínica.
4. **Nada mais mudou.** Verificações: parser HTML sem erros, 0
   placeholders restantes, `data:video` 0, R$ 0, lilac/purple/gold/
   dourado 0, "5,0 no Google" 0, 23 links wa.me todos da JS, seção na
   ordem certa (logo após o hero), vídeo reproduzível (ffprobe ok).

## Versão 4 — 3 cards de introdução no estilo da Clínica Aura (09/12/2026)

Pedido do Clayton: os 3 cards de introdução ficarem iguais aos cards de
tratamento da Clínica Aura (foto em 100% do card, gradiente escuro embaixo,
textos em branco). Mudanças:

1. **Estilo Aura nos 3 cards:** foto full-bleed ocupando 100% do card
   (`position:absolute; inset:0; object-fit:cover`), gradiente escuro na
   parte inferior em slate da paleta da JS (`rgba(28,40,48,.94)` → transparente,
   sem preto puro chapado) e, sobre o gradiente, em branco: título, texto
   literal (inalterado) e CTA discreto **"Agende sua consulta →"** para o
   wa.me da JS. Proporção uniforme **4/5** nos 3 cards (desktop e mobile),
   grade de 3 colunas no desktop e 1 coluna no mobile (inalterada). O
   recorte 4/5 central foi conferido numa prévia das 3 fotos: rosto e
   procedimento/mão com a prótese continuam visíveis acima da zona de
   texto. Os links `wa.me` passaram de 19 para **22** (3 CTAs novos).
2. **Imagens novas, enviadas pelo Clayton** (09/12/2026) — substituem
   `cadeira`/`consultorio`/`retrato` nos cards de introdução (essas 3 fotos
   reais continuam em outras seções). Mapeamento — Implantodontia →
   `intro-implantodontia` (close de procedimento com isolamento absoluto,
   original vertical 2730×4095); Reabilitação Oral →
   `intro-reabilitacao-oral` (paciente sorrindo em atendimento, original
   vertical 2730×4095); Prótese Dentária → `intro-protese-dentaria` (mãos
   com luva segurando modelo de prótese superior, original horizontal
   4096×2731). Otimizadas com PIL (JPEG qualidade 82, largura máx. 1200px
   — dentro do teto de 1600px do projeto; os cards exibem ~430px de largura)
   e embutidas em base64 via `build.py` (3 novos placeholders
   `__IMG_INTRO_*__`). Arquivo final: **1.486.997 bytes**.
3. **PROCEDÊNCIA — ATENÇÃO:** as 3 imagens novas foram enviadas pelo
   Clayton e **NÃO vieram do site da clínica**. A origem delas (se são
   fotos da clínica ou de banco de imagem) está **a confirmar com a
   clínica** antes de apresentá-las como fotos dela. O site não afirma em
   nenhum lugar que são fotos da clínica; os textos alternativos descrevem
   só o que aparece em cada foto.
4. **Nada mais mudou.** Diff do template contra a v3 mostra só o CSS dos
   cards de introdução e as 3 linhas de CTA novas. Verificações: parser
   HTML sem erros, 0 placeholders restantes, R$ 0, lilac/purple/gold/
   dourado 0, "5,0 no Google" 0, 22 links wa.me todos da JS, textos
   literais dos 3 cards intactos.

## Versão 3 — correções pós-revisão do Clayton (09/12/2026)

1. **Nav corrigida:** a navbar tinha 9 links e estourava entre 1024 e
   ~1400px. Agora são **6 links** (Início, Tratamentos, Resultados, Como
   funciona, Depoimentos, Localização) e o breakpoint do menu desktop subiu
   para **1280px** (abaixo disso aparece o burger com o menu mobile, com os
   mesmos 6 links + CTA; ao clicar num link o menu fecha). Cálculo: a
   1280px o conteúdo disponível é 1184px e o conjunto
   logo (~140px) + links (~446px) + gaps (5×28px) + CTA (~164px) + gaps
   internos (~48px) soma ~938px — folga de ~246px. As seções A especialista,
   Dúvidas e Dra. Jéssica continuam na página (e no rodapé), só saíram do
   nav.
2. **3 cards de introdução com foto** (estavam secos): cada card agora tem
   uma foto real no topo, proporção uniforme **4/3** (`object-fit: cover`).
   Mapeamento — Implantodontia → `cadeira` (Dra. sentada ao lado da
   cadeira); Reabilitação Oral → `consultorio` (Dra. em pé no consultório);
   Prótese Dentária → `retrato` (Dra. sorrindo com o tablet mostrando um
   sorriso; `object-position: center 18%` para manter o rosto no recorte
   4/3, pois a foto original é vertical). Títulos e textos literais
   inalterados. Os cards de introdução não tinham CTA na v2 — nenhum foi
   adicionado.
3. **Tratamentos em grade, sem foto e sem carrossel:** todas as fotos dos
   8 cards foram removidas; o card agora é só número + nome + CTA "Agende
   sua consulta" (WhatsApp). Grade fixa: **4 colunas no desktop, 2 no
   tablet, 1 no mobile**. Setas, dots e o carrossel de tratamentos foram
   removidos (o JS de carrossel é genérico e continua servindo só os
   Depoimentos). Cards continuam só com o nome — sem descrições inventadas.
4. **Antes e depois no modelo NC, com fotos padronizadas:** as 6 fotos
   tinham proporções diferentes (quadradas e verticais) e a grade ficava
   desigual. Agora todos os painéis têm o mesmo **aspect-ratio 1/1**
   (`object-fit: cover`, centro) — a proporção que menos corta: as 4 fotos
   quadradas não perdem nada e as 2 verticais (casos 3 e 4) perdem só o
   topo/base, mantendo os rostos inteiros (conferido visualmente). Rótulos
   "Antes" e "Depois" sobrepostos nas metades esquerda/direita e o selo
   "Caso N" sobreposto embaixo, como no modelo NC. Aviso literal mantido e
   CTA "Agendar avaliação" (WhatsApp) abaixo da grade. Não há comparador
   arrastável porque cada foto do site dela já é o par antes/depois lado a
   lado numa só imagem.
5. **Agendamento com um único CTA:** o formulário (Nome/Telefone/mensagem)
   foi removido por inteiro — HTML, CSS e JS — junto com o segundo caminho
   para o WhatsApp. Ficou só o botão **"Agende sua consulta"** (wa.me com a
   mensagem pré-preenchida). Telefone e "Horários: a confirmar com a
   clínica" mantidos.
6. **Nada mudou** em hero (slogan como H1), faixa de confiança,
   Especialista, Como funciona, Você merece, Depoimentos, FAQ, bio,
   Localização, rodapé, cores, tipografia e textos literais. O arquivo
   ficou menor: **1.187.066 bytes** (v2: 1.618.874) porque as 8 fotos
   repetidas dos cards de tratamento saíram do HTML.

## Versão 2 — melhorias de conversão (09/12/2026, aprovadas pelo Clayton)

1. **Hero:** o H1 passou a ser o slogan literal dela — "Especialista em
   devolver mais do que dentes: autoestima e qualidade de vida." O título
   antigo virou texto de apoio abaixo do eyebrow. Subtítulo, foto e CTAs
   inalterados.
2. **Faixa de confiança** logo abaixo do hero: CRO-SP 144552 · Avaliações
   5 estrelas no Google · 6 casos reais de antes e depois · 95% de
   pacientes satisfeitos. **Sem nota agregada** ("5,0 no Google" não existe
   no site dela — só avaliações individuais de 5 estrelas).
3. **Antes e depois subiu** para logo depois de Tratamentos.
4. **Como funciona** (seção nova): 3 passos genéricos — Avaliação
   individualizada, Planejamento personalizado, Tratamento e acompanhamento
   — com CTA para o WhatsApp. Nenhuma afirmação sobre protocolos,
   anestesia, duração ou valores.
5. **Dúvidas frequentes / FAQ** (seção nova): 6 perguntas em acordeão
   (agendamento, endereço, tratamentos, valores, casos reais, unidade de
   Diadema). Respostas só com dados verificados ou encaminhamento honesto
   para a avaliação/WhatsApp.
6. **Navbar, menu mobile e rodapé** atualizados para a nova ordem, com
   links para Como funciona e Dúvidas.
7. **Nada mudou** em cores, tipografia, cards de tratamento (só nome +
   CTA), depoimentos, casos, bio, WhatsApp, mapa e rodapé. Nada de e-mail,
   horários, preços, convênios, anos de experiência ou formação inventados.

## O que é

Página da **JS Clínica Odontológica II** (Av. das Garoupas, 47 - Andar 2 -
Balneário São Francisco, São Paulo - SP, CEP 04473-100), com os dados reais
do site dela. Nada foi inventado: sem preços, sem descrições de tratamento
criadas, sem e-mail, sem horários, sem formação/anos de experiência. O que
não existe no site dela está marcado como **"a confirmar com a clínica"** ou
fora do site.

## Estrutura (nesta ordem — a ordem semântica DELA, com o NOSSO layout)

1. **Navbar fixa** — branca com blur (o hero é claro); **6 links**
   (Início, Tratamentos, Resultados, Como funciona, Depoimentos,
   Localização) com menu desktop a partir de 1280px; botão "Agendar
   consulta" (WhatsApp); menu hambúrguer abaixo de 1280px com os mesmos
   links + CTA.
2. **Hero dividido, sem vídeo** — texto à esquerda, foto real dela à direita.
   H1 é o slogan literal dela ("Especialista em devolver mais do que
   dentes: autoestima e qualidade de vida."); o título antigo ("Dra.
   Jéssica Soares — Implantodontista e Clínica Geral no Balneário São
   Francisco — São Paulo/SP") virou texto de apoio; subtítulo literal;
   CTAs "Agende sua consulta" (WhatsApp com mensagem pré-preenchida) e
   "Saiba mais" (âncora); selo "CRO-SP 144552" sobre a foto.
3. **Sub-hero com vídeo de Implantodontia (v5)** — logo abaixo do hero,
   antes da faixa de confiança: seção full-width (min-height 480px no
   mobile / 600px no desktop) com o vídeo `media/implante.mp4` de fundo
   (autoplay, muted, loop, playsinline, poster em base64 do implante já
   montado), overlay escuro em slate para legibilidade e, à esquerda em
   branco: eyebrow "Implantodontia", H2 "Implantes que devolvem função,
   estética e confiança ao seu sorriso", descrição breve com as palavras
   verificadas dela, CTA "Agende sua consulta" (WhatsApp) e link
   "Conheça os tratamentos →" (#tratamentos). Botão discreto de
   pausar/retomar o vídeo no canto inferior direito (como o hero da
   Clínica Aura) e pausa automática para quem prefere movimento reduzido
   (`prefers-reduced-motion`). O vídeo é referenciado por caminho
   relativo — **não é embutido em base64 no index.html** (é binário; o
   upload para o repositório usa outro caminho).
4. **Faixa de confiança** — faixa fina com 4 itens verificados: CRO-SP
   144552, Avaliações 5 estrelas no Google, 6 casos reais de antes e
   depois, 95% de pacientes satisfeitos. Sem nota agregada.
5. **3 cards de introdução** — Implantodontia, Reabilitação Oral e Prótese
   Dentária, com os textos literais do site dela, no **estilo dos cards de
   tratamento da Clínica Aura (v4)**: foto em 100% do card, gradiente escuro
   embaixo e título + texto + CTA "Agende sua consulta" em branco sobre o
   gradiente. Proporção uniforme **4/5**. As fotos são as enviadas pelo
   Clayton (ver procedência abaixo) — `intro-implantodontia`,
   `intro-reabilitacao-oral` e `intro-protese-dentaria`, respectivamente.
6. **Especialista** — foto dela ao lado da cadeira, texto literal da seção
   "Especialista em Implantodontia e Clínica Geral" e os 4 checks literais
   (Atendimento Humanizado, Tratamentos qualificados, Qualidade de vida,
   Saúde bucal).
7. **Tratamentos** — os 8 tratamentos dela em **grade fixa (4 colunas no
   desktop, 2 no tablet, 1 no mobile), sem foto e sem carrossel** (v3),
   **só com o nome + CTA "Agende sua consulta"** — o site dela não traz
   descrições individuais e nenhuma foi inventada. Cards: Implantes,
   Enxerto Ósseo, Próteses Dentárias, Ortodontia Fixa, Clínico Geral,
   Alinhadores Invisíveis (Invisalign), Facetas em Resina, Tratamento de
   Canal.
8. **Antes e depois** — os 6 casos reais dela em grade de 3 colunas, cada
   foto já é o par antes/depois lado a lado (como no site dela), todos os
   painéis com o **mesmo aspect-ratio 1/1** e rótulos "Antes"/"Depois" e o
   selo "Caso N" sobrepostos à foto (v3, linguagem do modelo NC). Abaixo, o
   aviso literal: "Imagens de pacientes reais, publicadas com autorização.
   Os resultados podem variar de pessoa para pessoa." e o CTA "Agendar
   avaliação". Não há comparador arrastável aqui porque cada foto do site
   dela já contém o par antes/depois.
9. **Como funciona** — seção nova (v2): 3 passos — 01 Avaliação
   individualizada, 02 Planejamento personalizado, 03 Tratamento e
   acompanhamento — no modelo dos 3 passos da NC, com CTA "Agende sua
   consulta" para o WhatsApp.
10. **Você merece o melhor atendimento** — texto literal, números "95%
   Pacientes satisfeitos" e "99% Recomendam os nossos serviços" com a fonte
   "Fonte: Perfil de Empresa do Google", e as duas fotos do consultório e
   do retrato dela.
11. **Depoimentos** — os 5 depoimentos literais do Google em carrossel
    (Alini Oliveira Franco, Beatriz Albuquerque, Aline Veloso, Patrick Costa
    De Oliveira, Flávia Aline Gomes Coimbra), cada um com 5 estrelas e
    "Avaliação no Google".
12. **Dúvidas frequentes (FAQ)** — seção nova (v2): 6 perguntas em
    acordeão (agendamento, endereço, tratamentos, valores, casos reais e
    unidade de Diadema); respostas só com dados verificados ou
    encaminhamento para a avaliação/WhatsApp.
13. **Dra. Jéssica Soares** — foto dela no consultório, bio literal em dois
    parágrafos, "CRO: 144552/SP" e as especialidades mencionadas no site
    (Protesista, Reabilitação Oral, Odontologia Estética, Harmonização
    Facial, Cirurgia Oral Menor).
14. **Agendamento** — faixa com um único botão "Agende sua consulta"
    (WhatsApp com a mensagem pré-preenchida), telefone e "Horários: a
    confirmar com a clínica". O formulário foi removido na v3 (CTA
    redundante).
15. **Localização** — endereço, WhatsApp, Instagram, Facebook, "Horários: a
    confirmar com a clínica", botões "Como chegar" (link curto do Google
    Maps dela) e "Abrir no Google Maps", e o **mapa do Google embutido
    (iframe real do site dela)**.
16. **Rodapé** — logo, navegação, contato completo, menção à Unidade I -
    Diadema (Av. Fábio Eduardo Ramos Esquivel, 489 - Sala 04 - Centro,
    Diadema - SP, CEP 09920-575, WhatsApp (11) 93013-1332) e a linha literal
    "Dra. Jéssica Soares - Implantodontista e Clínica Geral - CRO:
    144552/SP © 2026 Todos os Direitos Reservados."

## De onde veio cada dado

- **Textos do hero, cards, Especialista, "Você merece", bio e rodapé:**
  literais do site https://www.jsodontologia.com.br/balneario (copiados sem
  reescrever). Os depoimentos são os textos literais das avaliações no
  Google, com os nomes das avaliadoras.
- **Endereço, WhatsApp, Instagram, Facebook e mapa:** do site dela.
  WhatsApp: (11) 95602-1384 →
  `wa.me/5511956021384?text=Olá!%20Vim%20pelo%20site%20e%20quero%20agendar%20uma%20consulta%20na%20Unidade%20II%20-%20Balneário%20São%20Francisco`
  (mensagem pré-preenchida literal dela; todos os 23 links `wa.me` do
  arquivo usam esse número e essa mensagem).
- **Números 95% / 99%:** do site dela, com a fonte citada ("Perfil de
  Empresa do Google").
- **Fotos reais do site dela** (baixadas em 09/12/2026, otimizadas e
  embutidas em base64 — JPEG qualidade 82, máx. 1600px):
  - `hero` — Dra. Jéssica em pé no consultório (hero).
  - `cadeira` — Dra. Jéssica sentada ao lado da cadeira (Especialista).
  - `consultorio` — consultório (Você merece).
  - `retrato` — retrato da Dra. Jéssica (Você merece).
  - `bio` — Dra. Jéssica no consultório (bio).
  - `caso1`–`caso6` — os 6 casos reais de antes/depois (grade de
    resultados). A foto do caso 1 traz a marca "1/2" do post original no
    Instagram; foi mantida sem alteração por ser a foto real do caso.
- **Fotos dos 3 cards de introdução — PROCEDÊNCIA A CONFIRMAR:** enviadas
  pelo Clayton em 09/12/2026 (arquivos `Implantodontia.jpg`,
  `Reabilita__o_Oral.jpg`, `Pr_tese_Dent_ria.jpg` em
  `workspace/user/media_library/image/`), otimizadas (JPEG qualidade 82,
  largura máx. 1200px) e embutidas em base64 como `intro-implantodontia`,
  `intro-reabilitacao-oral` e `intro-protese-dentaria`. **Não vieram do
  site da clínica** — a origem delas (fotos da clínica ou banco de imagem)
  está a confirmar com a clínica antes de apresentá-las como fotos dela.
  O site não afirma que são fotos da clínica.
- **Vídeo do sub-hero (Implantodontia) — PROCEDÊNCIA A CONFIRMAR:**
  enviado pelo Clayton em 09/12/2026 (arquivo
  `97207f497290c7be63e4ed8a5fdde54e89ec531e2491b98640f75150f57a4a8d.mp4`
  em `workspace/user/media_library/video/97/`), copiado para
  `media/implante.mp4` sem reencodar (H.264 1280×720, 8s, 2,3 MB) e
  referenciado por caminho relativo no HTML. **Não veio do site da
  clínica** — a origem dele está a confirmar com a clínica antes de
  apresentá-lo como material dela. O site não afirma que o vídeo é da
  clínica. O poster é um frame do próprio vídeo (7,4s, implante já
  montado), otimizado em JPEG q82 e embutido em base64.
- **Nenhuma outra foto ilustrativa foi usada.** Todas as demais fotos são
  reais, do site dela. Todos os 23 links `wa.me` do arquivo usam o número
  e a mensagem pré-preenchida dela.

## Identidade visual (paleta DELA, linguagem do NOSSO modelo)

- Cores: branco `#ffffff`, offwhite `#f4f7f8`, ink slate `#1c2830`, texto
  `#22303a`, secundário `#5c6e78`, azul-acinzentado `#7e9aa8`, azul profundo
  `#5f7a88`, azul suave `#adc5cf`, azul claro `#d9e4e9`, wash `#eef3f5`,
  borda `#dfe7ea`. O azul-cinza entra só em faixas suaves e detalhes, como
  no site dela — **nada de bloco de cor forte, nada de dourado, nada de
  roxo/lilás**. Os CTAs de WhatsApp seguem o estilo escuro do modelo NC
  (fundo slate escuro, hover azul profundo). **Sem botão verde de
  WhatsApp.**
- Fontes (Google Fonts, única dependência externa além do mapa): títulos
  "Inter Tight" 600 (sem serifa, bold, como no site dela), textos "Inter".
  H1 2,1rem → 3,1rem; H2 1,9rem → 2,6rem. Eyebrow 0,6875rem, caixa alta,
  tracking 0,16em, azul profundo.
- Layout do modelo NC: container máx. 1400px, seções com padding 64px
  (mobile) / 96px (desktop), raio quase reto (2px), botões 8px, animação de
  entrada (fade + subida suave, 0,9s), seta que desliza 4px no hover,
  carrossel de depoimentos com setas no desktop e dots.
- O que veio do modelo NC e o que mudou: navbar, carrossel de depoimentos,
  animação de entrada e tipografia sem serifa foram mantidos; o hero com
  vídeo virou hero dividido com foto (o site dela não tem vídeo); a paleta
  dourada virou azul-acinzentada; o comparador arrastável de antes/depois
  virou grade de pares reais com rótulos sobrepostos; o carrossel de
  tratamentos virou grade sem foto na v3; o formulário de WhatsApp foi
  removido na v3 (CTA redundante); os 3 cards de introdução ganharam o
  estilo full-bleed da Clínica Aura na v4 (foto 100% + gradiente + texto
  branco), com imagens enviadas pelo Clayton. FAQ e "Como funciona" não existem no
  site dela — foram incluídos na v2 como estrutura do modelo (passos
  genéricos e respostas só com dados verificados).

## Ressalvas conhecidas

- **Fotos repetidas:** a clínica só tem 5 fotos próprias fora os casos
  de antes/depois. Desde a v4 os cards de introdução usam as imagens
  enviadas pelo Clayton, então `cadeira`, `consultorio` e `retrato`
  aparecem uma vez cada (Especialista e Você merece) e `bio`/`hero` uma
  vez cada. O ideal continua sendo pedir fotos próprias à clínica se
  alguma seção precisar de imagem exclusiva.
- **Procedência das imagens dos cards de introdução (v4):** enviadas pelo
  Clayton, **não vieram do site da clínica** — confirmar com a clínica se
  são fotos dela ou de banco de imagem antes de apresentá-las como fotos
  da clínica.
- **Depoimento da Aline Veloso** diz "doutora Jéssica Oliveira" — é o
  texto literal da avaliação no Google, mantido sem correção.

## O que falta confirmar com a clínica

- **E-mail** (não existe no site dela — não exibido).
- **Horários de funcionamento** (não existem no site — "a confirmar com a
  clínica" no agendamento e na localização).
- **Instituição e ano de formação** e **anos de experiência** (não existem
  no site — não exibidos; a bio não inventa nada disso).
- **Preços** (não existem no site — nenhum "R$" no arquivo; valores só na
  avaliação).
- **Convênios** (não existem no site — não exibidos).
- **Fotos por tratamento:** os cards não usam mais fotos (v3), então
  não há pendência aqui — mas fotos exclusivas por seção continuam sendo
  um pedido válido à clínica (ver ressalva acima).

## Arquivos

- `index.html` — o modelo completo (fotos e poster em base64; o vídeo do
  sub-hero é referenciado por caminho relativo `media/implante.mp4` e
  **não** é embutido no HTML; só o Google Fonts e o iframe do mapa são
  externos).
- `template.html` — o HTML com placeholders `__IMG_*__` (edite aqui).
- `build.py` — injeta as fotos em base64 no template e gera o
  `index.html` (regerar com `python3 build.py` após trocar alguma foto).
- `assets/` — fotos otimizadas (`.jpg`) + base64 (`.b64`).
- `media/` — `implante.mp4` (vídeo do sub-hero, enviado pelo Clayton —
  ver procedência acima; referenciado por caminho relativo, fora do
  push de arquivos de texto).
- `assets-raw/` — fotos originais baixadas do site dela (`.webp`).
- `README.md` — este documento.
