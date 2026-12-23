# Operação e publicação do site

Guia curto para atualizar o site da Comunidade Vitral sem quebrar links,
identidade ou confiança. A proposta completa está no `README.md` da raiz.

## Como o site está montado

- Repositório: `comunidadevitral/comunidadevitral`, branch `main`.
- Hospedagem: Cloudflare Pages conectado ao GitHub, sem comando de build,
  saída na raiz. Cada push na `main` publica automaticamente.
- Domínio principal: `comunidadevitral.com.br`.
- Home em `index.html`. Páginas profundas como arquivos próprios:
  `quem-somos/`, `no-que-cremos/`, `criancas-e-familia/`, `jornada/`,
  `grande-banquete/`, `contato/` e `guia-do-visitante/`.
- Tokens e design system em `assets/css/`. Documentos de proposta em
  `docs/`. Busca em `robots.txt` e `sitemap.xml`.

## Regras de link — não quebrar

1. URL pública sempre limpa, sem `#`: `/contato`, `/grande-banquete`,
   `/jornada` etc. Nunca `#/contato`.
2. Página profunda é arquivo próprio. Nunca usar reescrita no Cloudflare
   levando página profunda para `index.html` ou para a home: foi isso que
   fez `/contato` cair na página inicial.
3. Link da bio do Instagram salvo limpo, sem UTM:
   `https://comunidadevitral.com.br/contato`, título
   "Primeira vez? Guia do visitante". O Instagram acrescenta
   `utm_source`, `utm_medium`, `utm_content` e `fbclid` ao clicar; a
   página limpa esses parâmetros e mantém `/contato`. Não salvar UTM no
   link sem aprovação.
4. Botão sempre nomeado pelo destino: Conheça a Vitral, No que cremos,
   Como cuidamos das crianças, Ver a jornada completa, Conhecer o Grande
   Banquete, Guia do visitante. Nunca "saiba mais" genérico.
5. Retorno sempre garantido: item Início no menu, logo clicável e botão
   "Voltar para a página inicial" nas páginas profundas.

## Domínio e Cloudflare

- Domínio principal cadastrado como domínio personalizado do projeto
  Pages, apontando para `comunidadevitral.pages.dev`, com proxy ligado.
- O endereço com `www` também precisa estar cadastrado como domínio
  personalizado do projeto Pages e apontar por CNAME para
  `comunidadevitral.pages.dev`, com proxy ligado. Só criar o registro no
  DNS não basta: o Pages precisa reconhecer o nome.
- Ideal: redirecionar `www` para o domínio principal, para o endereço
  oficial ficar único.
- Não mexer nos registros de e-mail e serviços existentes sem conferir:
  MX, TXT e subdomínios como `cadastro` e `panorama`.

## Antes de publicar qualquer mudança

1. Conteúdo segue a Regra de Ouro v3.2: acolhimento no tom, fidelidade no
   conteúdo, Bíblia NVT sem citação inventada, termo da casa explicado.
2. Nunca inventar dado: horário, endereço, data, preço, idade atendida,
   processo de segurança ou regra de participação.
3. Tema sensível central: revisão dos pastores e do conselho antes de
   publicar.
4. Identidade: tema claro como padrão, degradê oficial de 2 tons
   verde-petróleo para verde acinzentado, símbolo sozinho em avatar,
   horizontal como assinatura. Nunca o degradê antigo de 4 tons.
5. Linguagem da casa: **Nossas Crianças**, nunca "Vitral Kids"; liderança
   apenas como **pastor titular**, sem nome; título
   **Cinco "Solas" que sustentam a casa**.
6. Nada em rede social sem autorização na versão exata: texto, mídia,
   conta de destino e horário. Qualquer mudança exige nova confirmação.

## Depois de cada push — conferir no ar

1. Home abre em `https://comunidadevitral.com.br/`.
2. Cada página profunda abre no seu endereço limpo e não cai na home:
   `/quem-somos`, `/no-que-cremos`, `/criancas-e-familia`, `/jornada`,
   `/grande-banquete`, `/contato`.
3. Clicar no link da bio do Instagram pousa no Guia do visitante, com
   endereço limpo.
4. Menu, botões nomeados, cards e rodapé levam ao destino certo, e o
   retorno para a página inicial funciona.
5. Celular: sem rolagem lateral, botões tocáveis, barra de ação sem cobrir
   o fechamento.

## Fotos e dados pendentes

Fotos reais substituem ilustrações e faixas dos cards, sempre com
autorização de imagem, especialmente de menores:

- Mesa e café de acolhida, chegada e porta, encontro de domingo.
- Nossas Crianças e famílias, com autorização.
- Liderança, fachada e entrada, cidade e serviço.
- Uma imagem para cada card de página profunda.

Dados a confirmar antes de aprofundar as páginas, sem inventar:

- Duração do encontro, estacionamento, transporte e acessibilidade.
- Idades atendidas, segurança e manhã de Nossas Crianças.
- Formato, frequência e próxima turma da Trilha de Novos.
- Datas, custo, local e regras publicáveis do Grande Banquete.
- Dias, bairros e como entrar num pequeno grupo, sem expor endereço de
  membros.
- Canal oficial de contribuição e história/equipe para Quem Somos.

## Evolução prevista

- URLs e metadados próprios por página, sem depender de arquivo único.
- Medição de rota, WhatsApp, guia do visitante, visita real, retorno,
  entrada na Trilha e interesse no Grande Banquete.
