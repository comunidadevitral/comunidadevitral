# Comunidade Vitral — site

Site público da Comunidade Vitral, comunidade cristã presbiteriana independente (IPIB) em São José do Rio Preto (SP), hospedado no Cloudflare Pages a partir deste repositório.

- Site: https://comunidadevitral.com.br/
- Guia do visitante: https://comunidadevitral.com.br/contato
- Instagram: https://www.instagram.com/comunidadevitral/
- Mensagens: https://open.spotify.com/show/1prjsrcxPho9otrP1VUWT4

## Objetivo

Alcançar e conversar com quem está fora da comunidade, inclusive quem não é cristão, convidando para a mesa sem esconder quem somos.

A proposta mantém os valores da casa — **Simples, Missional e Acolhedora** — com foco em discipulado e estilo de vida, mostrando quem a comunidade é e sua base teológica. O equilíbrio buscado é transparência como comunicação: **acolhimento no tom, fidelidade no conteúdo, profundidade a um clique**.

Não abrimos mão de conteúdo de identidade, como visão teológica e Grande Banquete. O corte é de repetição, desordem e linguagem de bastidor. A página pública fala só com o visitante.

## Como a experiência funciona

A home decide a visita. Ela responde, em ordem, às perguntas de quem está fora: posso vir como estou, meus filhos ficam bem, que vida vocês vivem, como começo sem pressão, preciso de uma pausa, em que vocês creem e como chego neste domingo.

As páginas profundas são poucas e enxutas. Cada tema da home aciona a sua página por botão nomeado pelo destino — nunca "saiba mais" genérico:

| Página | Endereço público | Botão na home |
| --- | --- | --- |
| Quem Somos | `/quem-somos` | Conheça a Vitral |
| No Que Cremos | `/no-que-cremos` | No que cremos |
| Crianças & Família | `/criancas-e-familia` | Como cuidamos das crianças |
| Jornada | `/jornada` | Ver a jornada completa |
| Grande Banquete | `/grande-banquete` | Conhecer o Grande Banquete |
| Guia do visitante | `/contato` | Guia do visitante |

Menu curto: Início, Quem somos, Crianças & Família, Jornada, Grande Banquete e Visite-nos em destaque. Retorno garantido por item Início, logo clicável e botão "Voltar para a página inicial" nas páginas profundas.

Os endereços públicos são limpos, sem `#`. As regras em `_redirects` levam cada endereço para a rota interna correspondente enquanto o projeto é um `index.html` único. Numa refatoração futura, cada página pode virar arquivo próprio mantendo os mesmos endereços.

## Identidade e conteúdo

- Simples: menos programas, mais relacionamento; fé que cabe na vida real.
- Missional: mesa aberta para a cidade, não clube fechado para dentro.
- Acolhedora: venha como você está; ninguém precisa fingir para ter lugar.
- Reformada, protestante e presbiteriana, parte da IPIB, com governança compartilhada e Bíblia na NVT.
- Discipulado pela Tríade: Esteja com Jesus, Torne-se como Ele, Faça como Ele fez. Caminho Chegar, Trilha de Novos e Pertencer, nas 5 estações Acolher, Formar, Enraizar e Enviar.
- Grande Banquete como oportunidade de espiritualidade para quem já caminha e para quem visita, podendo ser porta de entrada.
- Crianças e adolescentes são prioridade. A comunidade se refere a **Nossas Crianças**; não usamos o termo "Vitral Kids".
- No texto do site, a liderança aparece apenas como **pastor titular**, sem nome.
- Seção teológica com o título **Cinco "Solas" que sustentam a casa**.

Conteúdo segue a Regra de Ouro v3.2 da comunidade: frases curtas, "você" e "a gente", termo da casa explicado na primeira menção, Bíblia NVT sem citação inventada, nenhum dado sem confirmação e tema sensível com revisão dos pastores e do conselho.

## Dados oficiais

- Encontros aos domingos às 10h; café de acolhida a partir das 9h30.
- Rua Armando Cazari, nº 397, Quadra 9, Lote 7, Residencial e Empresarial Áscolo Martin, CEP 15063-176, São José do Rio Preto (SP).
- WhatsApp: (17) 99619-5302.
- E-mail: contato@comunidadevitral.com.br.

## Design system

Tema claro como padrão, fundo papel quente, mesmo com o aparelho em modo escuro. Escuro só em blocos pontuais de contraste, como Grande Banquete, fechamento e rodapé.

- Degradê oficial de 2 tons: verde-petróleo `#166073` para verde acinzentado `#88AA96`. Nunca o degradê antigo de 4 tons.
- Tokens em `assets/css/tokens.css`.
- Base reutilizável em `assets/css/design-system.css`.
- Documento completo em `docs/design-system-vitral.md`.
- Logo: símbolo sozinho em avatar/favicon, versão horizontal como assinatura, texto branco em fundo escuro e preto em pouco contraste.

## Estrutura do repositório

- `index.html` — home e páginas profundas em rotas internas, versão funcional publicada.
- `assets/css/` — tokens e design system em CSS.
- `assets/` — fotos reais e arquivos visuais, a receber da captura de domingo, sempre com autorização de imagem, especialmente de menores.
- `docs/` — proposta, MDMP, design system, decisão de páginas e análise.
- `docs/operacao-e-publicacao.md` — como atualizar e publicar sem quebrar links, domínio e identidade.
- `_redirects` — endereços limpos das páginas profundas.
- `robots.txt` e `sitemap.xml` — busca e compartilhamento.

## Publicação

Cloudflare Pages conectado a este repositório, branch `main`, sem comando de build e com saída na raiz. Cada push na `main` publica automaticamente.

Domínio principal: `comunidadevitral.com.br`. O endereço com `www` deve estar cadastrado como domínio personalizado do projeto Pages e apontar por CNAME para `comunidadevitral.pages.dev`, com proxy ligado, idealmente redirecionando para o domínio principal.

## Pendências conhecidas

- Fotos reais da mesa, chegada, Nossas Crianças com autorização, liderança e fachada, substituindo ilustrações e faixas dos cards.
- Dados operacionais confirmados para aprofundar as páginas: idades e segurança das crianças, formato da Trilha de Novos, prática e próxima edição do Grande Banquete, pequenos grupos e contribuição.
- URLs e metadados próprios por página numa refatoração sem arquivo único.
- Medição de rota, WhatsApp, guia do visitante, visita real, retorno, entrada na Trilha e interesse no Grande Banquete.

## Regras de trabalho

Nada é publicado ou agendado em rede social sem autorização na versão exata: texto, mídia, conta de destino e horário. Qualquer mudança exige nova confirmação.
