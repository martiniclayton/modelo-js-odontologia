# Modelo — JS Odontologia (Unidade II · Balneário São Francisco)

Modelo de site de clínica odontológica em **um único arquivo HTML autocontido**
(`index.html`, ~1,5 MB), clone reestruturado do modelo da NC Odontologia
(repo `martiniclayton/lumina-dental-design`, com o PR #5 mergeado), adaptado
para a estrutura semântica e as cores do site da Dra. Jéssica Soares
(https://www.jsodontologia.com.br/balneario).

**Isto é um modelo de validação.** Nada foi publicado, nenhum repositório foi
criado e nenhum push foi feito. O próximo passo, se o Clayton aprovar, é a
versão em React no mesmo fluxo da NC.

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
3. **Faixa de confiança** — faixa fina com 4 itens verificados: CRO-SP
   144552, Avaliações 5 estrelas no Google, 6 casos reais de antes e
   depois, 95% de pacientes satisfeitos. Sem nota agregada.
4. **3 cards de introdução** — Implantodontia, Reabilitação Oral e Prótese
   Dentária, com os textos literais do site dela, no **estilo dos cards de
   tratamento da Clínica Aura (v4)**: foto em 100% do card, gradiente escuro
   embaixo e título + texto + CTA "Agende sua consulta" em branco sobre o
   gradiente. Proporção uniforme **4/5**. As fotos são as enviadas pelo
   Clayton (ver procedência abaixo) — `intro-implantodontia`,
   `intro-reabilitacao-oral` e `intro-protese-dentaria`, respectivamente.
5. **Especialista** — foto dela ao lado da cadeira, texto literal da seção
   "Especialista em Implantodontia e Clínica Geral" e os 4 checks literais
   (Atendimento Humanizado, Tratamentos qualificados, Qualidade de vida,
   Saúde bucal).
6. **Tratamentos** — os 8 tratamentos dela em **grade fixa (4 colunas no
   desktop, 2 no tablet, 1 no mobile), sem foto e sem carrossel** (v3),
   **só com o nome + CTA "Agende sua consulta"** — o site dela não traz
   descrições individuais e nenhuma foi inventada. Cards: Implantes,
   Enxerto Ósseo, Próteses Dentárias, Ortodontia Fixa, Clínico Geral,
   Alinhadores Invisíveis (Invisalign), Facetas em Resina, Tratamento de
   Canal.
7. **Antes e depois** — os 6 casos reais dela em grade de 3 colunas, cada
   foto já é o par antes/depois lado a lado (como no site dela), todos os
   painéis com o **mesmo aspect-ratio 1/1** e rótulos "Antes"/"Depois" e o
   selo "Caso N" sobrepostos à foto (v3, linguagem do modelo NC). Abaixo, o
   aviso literal: "Imagens de pacientes reais, publicadas com autorização.
   Os resultados podem variar de pessoa para pessoa." e o CTA "Agendar
   avaliação". Não há comparador arrastável aqui porque cada foto do site
   dela já contém o par antes/depois.
8. **Como funciona** — seção nova (v2): 3 passos — 01 Avaliação
   individualizada, 02 Planejamento personalizado, 03 Tratamento e
   acompanhamento — no modelo dos 3 passos da NC, com CTA "Agende sua
   consulta" para o WhatsApp.
9. **Você merece o melhor atendimento** — texto literal, números "95%
   Pacientes satisfeitos" e "99% Recomendam os nossos serviços" com a fonte
   "Fonte: Perfil de Empresa do Google", e as duas fotos do consultório e
   do retrato dela.
10. **Depoimentos** — os 5 depoimentos literais do Google em carrossel
    (Alini Oliveira Franco, Beatriz Albuquerque, Aline Veloso, Patrick Costa
    De Oliveira, Flávia Aline Gomes Coimbra), cada um com 5 estrelas e
    "Avaliação no Google".
11. **Dúvidas frequentes (FAQ)** — seção nova (v2): 6 perguntas em
    acordeão (agendamento, endereço, tratamentos, valores, casos reais e
    unidade de Diadema); respostas só com dados verificados ou
    encaminhamento para a avaliação/WhatsApp.
12. **Dra. Jéssica Soares** — foto dela no consultório, bio literal em dois
    parágrafos, "CRO: 144552/SP" e as especialidades mencionadas no site
    (Protesista, Reabilitação Oral, Odontologia Estética, Harmonização
    Facial, Cirurgia Oral Menor).
13. **Agendamento** — faixa com um único botão "Agende sua consulta"
    (WhatsApp com a mensagem pré-preenchida), telefone e "Horários: a
    confirmar com a clínica". O formulário foi removido na v3 (CTA
    redundante).
14. **Localização** — endereço, WhatsApp, Instagram, Facebook, "Horários: a
    confirmar com a clínica", botões "Como chegar" (link curto do Google
    Maps dela) e "Abrir no Google Maps", e o **mapa do Google embutido
    (iframe real do site dela)**.
15. **Rodapé** — logo, navegação, contato completo, menção à Unidade I -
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
  (mensagem pré-preenchida literal dela; todos os 22 links `wa.me` do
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
- **Nenhuma outra foto ilustrativa foi usada.** Todas as demais fotos são
  reais, do site dela. Todos os 22 links `wa.me` do arquivo usam o número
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

- `index.html` — o modelo completo (único arquivo; fotos em base64; só o
  Google Fonts e o iframe do mapa são externos).
- `template.html` — o HTML com placeholders `__IMG_*__` (edite aqui).
- `build.py` — injeta as fotos em base64 no template e gera o
  `index.html` (regerar com `python3 build.py` após trocar alguma foto).
- `assets/` — fotos otimizadas (`.jpg`) + base64 (`.b64`).
- `assets-raw/` — fotos originais baixadas do site dela (`.webp`).
- `README.md` — este documento.
