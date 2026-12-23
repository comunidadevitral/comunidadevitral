# Design System Vitral — proposta coerente com a identidade nova

Base: PDF de atualização do logo enviado pelo Isma. Símbolo mantido;
degradê de apenas 2 tons, verde-petróleo para verde acinzentado; texto
VITRAL menor e preto mais fechado; assinatura "IGREJA EM PESSOAS" menor e
alinhada; versão horizontal para espaços menores; branco para fundo
escuro; preto para pouco contraste. Cores amostradas do símbolo novo:
verde-petróleo próximo de #166073 e verde acinzentado próximo de #88AA96.
Os tons abaixo derivam deles com contraste medido.

Conceito: cacos coloridos unidos, luz passando pelas imperfeições, mesa
posta. Tradução visual: base calma verde-petróleo e off-white quente;
acento de luz âmbar usado com parcimônia; geometria de vitral em divisores,
máscaras e detalhes, nunca como fundo ruidoso atrás de texto.

## Tokens de cor

- --vitral-950: #0B2E38 — texto forte e fundos profundos
- --vitral-900: #0E4A5A — primária escura, hero e rodapé
- --vitral-700: #166073 — primária da marca, links e botões
- --vitral-500: #4E7E7A — apoio, ícones e gráficos
- --vitral-300: #88AA96 — verde acinzentado do degradê, detalhes
- --vitral-100: #DCE9DF — superfícies suaves e selos
- --vitral-50: #EAF1EC — fundo sálvia claro
- --paper: #F7F3EA — fundo quente principal
- --surface: #FFFFFF — cards
- --ink: #0B2E38 — texto principal
- --ink-2: #33565F — texto secundário
- --luz-500: #E9B44C — acento de luz, só detalhe e destaque pontual
- --luz-700: #8A5A12 — texto/ícone âmbar quando precisar contraste
- --terra-700: #7A3B2E — acento humano raro, nunca erro/alerta sozinho
- --line: #D8E2DC — bordas

Contraste verificado: branco sobre #0E4A5A 9.79; branco sobre #166073
7.11; #0B2E38 sobre #F7F3EA 12.97; #33565F sobre #F7F3EA 7.19;
#0E4A5A sobre #EAF1EC 8.52; #0B2E38 sobre #E9B44C 7.59. Regra dura:
nenhum botão verde sobre fundo verde; em fundo escuro, botão branco/creme
com texto #0E4A5A ou âmbar com texto #0B2E38.

Degradê oficial: linear-gradient(135deg, #166073, #88AA96). Usar em
símbolo, fio divisor, número de estação e detalhe de card. Não usar atrás
de parágrafo nem como fundo de página inteira.

## Tipografia

O PDF indica nova fonte do logotipo, sem nomear família para o site.
Proposta: títulos em Fraunces, calor editorial e humano, pesos 600/700;
texto e interface em Inter, pesos 400/500/600/700. Se a equipe preferir
sans total, trocar Fraunces por Sora 700 mantendo a escala.

Escala: display clamp(2.75rem, 6vw, 5rem); H1 clamp(2.25rem, 4.5vw,
3.75rem); H2 clamp(1.75rem, 3vw, 2.5rem); H3 1.25rem; corpo 1.0625rem a
1.125rem, linha 1.65; pequeno 0.9375rem; eyebrow 0.8125rem, caixa-alta,
letter-spacing 0.12em, peso 700, cor #0E4A5A sobre claro ou #DCE9DF sobre
escuro. Medida de leitura máxima de 68ch.

## Logo e marca

- Header: versão horizontal, símbolo + VITRAL + IGREJA EM PESSOAS, altura
  entre 36 e 44px, área de respiro igual à altura do símbolo.
- Hero: não repetir logo grande em card vazio. Foto real de mesa/pessoas
  com assinatura horizontal pequena sobre faixa ou canto.
- Fundo escuro: versão branca. Pouco contraste: versão preta.
- Avatar/favicon: só símbolo.
- Endosso IPI: legível, mínimo 28px de altura, no rodapé junto a texto
  "Comunidade da Igreja Presbiteriana Independente do Brasil".
- Nunca degradê antigo de 4 tons, nunca distorcer, nunca sombra no logo.

## Layout e componentes

- Container máximo 1200px, margens laterais 24px mobile e 40px desktop.
- Espaçamento em escala de 4: 4, 8, 12, 16, 24, 32, 48, 64, 96.
- Raio: card 20px, botão 999px ou 14px consistente, imagem 24px.
- Botão primário claro: fundo #166073, texto branco, altura mínima 52px,
  padding lateral 24px, foco visível de 3px #E9B44C com offset.
- Botão primário escuro: fundo #F7F3EA, texto #0E4A5A.
- Botão secundário: transparente, borda 1.5px da cor do texto.
- Card: branco, borda #D8E2DC, sombra quase nenhuma; título, texto e ação
  com hierarquia clara. Grade sem órfão: 2x2, 3 colunas completas ou card
  de CTA preenchendo.
- Eyebrow, selo de horário e número de estação como componentes únicos.
- Acordeão FAQ com alvo mínimo de 52px, ícone consistente e aria-expanded.
- Tabela só quando comparar; no mobile vira cards empilhados com rótulo.
- Divisor vitral: fio de 3px em degradê oficial ou segmentos coloridos
  discretos entre seções, sem competir com o texto.

## Fotografia

Foto real acima de arte genérica: mesa, café, chegada, encontro, crianças
com autorização, fachada e entrada. Luz natural, pessoas em conversa, sem
pose de palco. Proporções: hero 4:3 ou 16:10, cards 4:3, retratos 4:5.
Alt descritivo sempre; imagem decorativa com alt vazio.

## Voz aplicada ao design

Frases curtas, "você" e "a gente", convite sem pressão. CTA nomeia ação e
destino: "Quero visitar este domingo", "Conversar no WhatsApp",
"Conhecer a Trilha de Novos". Nada de "clique aqui" ou "saiba mais" solto.
Bíblia na NVT, referência no formato (Mt 11.28-30, NVT), sem aspas
literais sem certeza.

## Acessibilidade e responsivo

WCAG AA mínimo: texto normal 4.5:1, texto grande e ícones essenciais 3:1.
Foco visível em tudo, ordem de tabulação lógica, menu mobile com alvo de
48px, sem rolagem horizontal, H1 sem empurrar CTA para fora da primeira
tela mobile. Testar 360, 768, 1024 e 1440px, teclado e zoom de 200%.
