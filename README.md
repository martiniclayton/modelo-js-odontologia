# Modelo — JS Odontologia (Unidade II · Balneário São Francisco)

Modelo de site de clínica odontológica em **um único arquivo HTML autocontido**
(`index.html`, ~1,6 MB), clone reestruturado do modelo da NC Odontologia
(repo `martiniclayton/lumina-dental-design`, com o PR #5 mergeado), adaptado
para a estrutura semântica e as cores do site da Dra. Jéssica Soares
(https://www.jsodontologia.com.br/balneario).

**Isto é um modelo de validação.** Nada foi publicado, nenhum repositório foi
criado e nenhum push foi feito. O próximo passo, se o Clayton aprovar, é a
versão em React no mesmo fluxo da NC.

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

1. **Navbar fixa** — branca com blur (o hero é claro); links Início,
   A especialista, Tratamentos, Resultados, Como funciona, Depoimentos,
   Dúvidas, Dra. Jéssica, Localização; botão "Agendar consulta"
   (WhatsApp); menu hambúrguer no mobile.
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
   Dentária, com os textos literais do site dela.
5. **Especialista** — foto dela ao lado da cadeira, texto literal da seção
   "Especialista em Implantodontia e Clínica Geral" e os 4 checks literais
   (Atendimento Humanizado, Tratamentos qualificados, Qualidade de vida,
   Saúde bucal).
6. **Tratamentos** — os 8 tratamentos dela em carrossel (setas + dots, no
   modelo do carrossel da NC), **sem filtros** (não há divisão clara entre
   as áreas) e **só com o nome + CTA "Agendar avaliação"** — o site dela
   não traz descrições individuais e nenhuma foi inventada. Cards: Implantes,
   Enxerto Ósseo, Próteses Dentárias, Ortodontia Fixa, Clínico Geral,
   Alinhadores Invisíveis (Invisalign), Facetas em Resina, Tratamento de
   Canal.
7. **Antes e depois** — os 6 casos reais dela, em grade, cada foto já é o
   par antes/depois lado a lado (como no site dela). Abaixo, o aviso literal:
   "Imagens de pacientes reais, publicadas com autorização. Os resultados
   podem variar de pessoa para pessoa." Não há comparador arrastável aqui
   porque cada foto do site dela já contém o par antes/depois.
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
13. **Agendamento** — faixa com botão "Agendar pelo WhatsApp", telefone e
    "Horários: a confirmar com a clínica"; abaixo, formulário curto (Nome,
    Telefone, "Como podemos ajudar?") que abre o WhatsApp com a mensagem
    pré-preenchida da clínica.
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
  (mensagem pré-preenchida literal dela; todos os 18 links `wa.me` do
  arquivo usam esse número e essa mensagem).
- **Números 95% / 99%:** do site dela, com a fonte citada ("Perfil de
  Empresa do Google").
- **Fotos reais** (baixadas do site dela em 09/12/2026, otimizadas e
  embutidas em base64 — JPEG qualidade 82, máx. 1600px):
  - `hero` — Dra. Jéssica em pé no consultório (hero).
  - `cadeira` — Dra. Jéssica sentada ao lado da cadeira (Especialista e
    cards 02 e 08).
  - `consultorio` — consultório (Você merece e cards 01 e 06).
  - `retrato` — retrato da Dra. Jéssica (Você merece e card 04).
  - `bio` — Dra. Jéssica no consultório (bio e card 05).
  - `caso1`–`caso6` — os 6 casos reais de antes/depois (grade de
    resultados). A foto do caso 1 traz a marca "1/2" do post original no
    Instagram; foi mantida sem alteração por ser a foto real do caso.
- **Nenhuma foto ilustrativa foi usada.** Todas as fotos são reais, do
  site dela.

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
  carrosséis com setas no desktop e dots.
- O que veio do modelo NC e o que mudou: navbar, carrossel de tratamentos,
  carrossel de depoimentos, animação de entrada, formulário de WhatsApp e
  tipografia sem serifa foram mantidos; o hero com vídeo virou hero dividido
  com foto (o site dela não tem vídeo); a paleta dourada virou
  azul-acinzentada; o comparador arrastável de antes/depois virou grade de
  pares reais. FAQ e "Como funciona" não existem no site dela — foram
  incluídos na v2 como estrutura do modelo (passos genéricos e respostas só
  com dados verificados).

## Ressalvas conhecidas

- **Fotos dos cards de tratamento:** a clínica só tem 5 fotos próprias
  fora os casos de antes/depois, e são 8 tratamentos — 3 fotos se repetem
  (consultório nos cards 01 e 06, hero nos cards 03 e 07, cadeira nos cards
  02 e 08), como o modelo da NC já fazia. O ideal é pedir à clínica uma
  foto por tratamento.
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
- **Fotos por tratamento** (ver ressalva acima).

## Como o formulário funciona

O formulário de agendamento **não envia nada sozinho**. Ao clicar em
"Enviar pelo WhatsApp", o navegador abre
`wa.me/5511956021384` com a mensagem pré-preenchida:

> Olá! Vim pelo site e quero agendar uma consulta na Unidade II -
> Balneário São Francisco. Meu nome é [nome]. Meu telefone é [telefone].
> [mensagem]

Nome e telefone são obrigatórios (o foco volta ao campo vazio se faltar um
deles); "Como podemos ajudar?" é opcional. Nada é enviado sem a
confirmação da pessoa no WhatsApp.

## Arquivos

- `index.html` — o modelo completo (único arquivo; fotos em base64; só o
  Google Fonts e o iframe do mapa são externos).
- `template.html` — o HTML com placeholders `__IMG_*__` (edite aqui).
- `build.py` — injeta as fotos em base64 no template e gera o
  `index.html` (regerar com `python3 build.py` após trocar alguma foto).
- `assets/` — fotos otimizadas (`.jpg`) + base64 (`.b64`).
- `assets-raw/` — fotos originais baixadas do site dela (`.webp`).
- `README.md` — este documento.
