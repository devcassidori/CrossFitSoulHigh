<div align="center">

<img src="assets/og.png" alt="CrossFit SoulHigh" width="720" />

# CrossFit SoulHigh — Landing Page

**Site oficial do CrossFit SoulHigh, o mais novo afiliado CrossFit da Zona Norte de São Paulo.**

[![Site no ar](https://img.shields.io/badge/site-crossfitsoulhigh.vercel.app-2ea8ff?style=for-the-badge)](https://crossfitsoulhigh.vercel.app/)
[![Instagram](https://img.shields.io/badge/instagram-@crossfitsoulhigh-0b0d11?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/crossfitsoulhigh/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Sem dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-26d07c?style=flat-square)
![Vercel](https://img.shields.io/badge/deploy-Vercel-000?style=flat-square&logo=vercel&logoColor=white)

</div>

---

## Sumário

- [Sobre o projeto](#sobre-o-projeto)
- [Prints](#prints)
- [Seções da página](#seções-da-página)
- [Funcionalidades](#funcionalidades)
- [Tecnologias](#tecnologias)
- [Estrutura de pastas](#estrutura-de-pastas)
- [Como rodar localmente](#como-rodar-localmente)
- [Deploy na Vercel](#deploy-na-vercel)
- [Como editar o conteúdo](#como-editar-o-conteúdo)
- [SEO e compartilhamento](#seo-e-compartilhamento)
- [Acessibilidade e desempenho](#acessibilidade-e-desempenho)
- [Créditos](#créditos)

---

## Sobre o projeto

Landing page de uma página só para o box **CrossFit SoulHigh**, em Santa Teresinha (Zona Norte de São Paulo), comandado pelo owner e head coach **Diego Abranches** ([@diegoabranches](https://www.instagram.com/diegoabranches/)).

O objetivo da página é levar o visitante a **agendar uma aula experimental pelo WhatsApp**. Todos os botões de ação abrem uma conversa com o box já com uma mensagem pronta.

| Informação | Valor |
| --- | --- |
| Endereço | Rua Itaici, 415 — Santa Teresinha, São Paulo/SP — CEP 02460-030 |
| WhatsApp | (11) 94525-2141 |
| Instagram | [@crossfitsoulhigh](https://www.instagram.com/crossfitsoulhigh/) |
| Funcionamento | Seg–Sex 06h–21h · Sáb 08h–10h · Dom 08h–09h |
| Apps de benefício | Wellhub (Gympass) e TotalPass |
| Estrutura | Vestiário, armários, estacionamento e Wi‑Fi |

> Os horários foram obtidos na página do box no TotalPass. A grade das turmas muda ao longo do dia, por isso a página orienta o visitante a confirmar pelo WhatsApp.

---

## Prints

### Desktop (1440 × 900)

**Hero** — vídeo de fundo em preto e branco, chamada principal e selos.

![Hero desktop](docs/screenshots/desktop-hero.webp)

**Selos** — emblema de afiliado CrossFit prateado com efeito metal, Wellhub e TotalPass disponíveis e adesivo redondo plastificado da 1ª aula com a ponta descolando.

![Selos desktop](docs/screenshots/desktop-selos.webp)

**O Box** — card do Diego Abranches e diferenciais do box.

![O Box desktop](docs/screenshots/desktop-box.webp)

**O Treino** — grade de cards com foto para cada modalidade.

![O Treino desktop](docs/screenshots/desktop-treino.webp)

**Aula experimental** — 3 passos e botão pulsante para agendar.

![Aula experimental desktop](docs/screenshots/desktop-aula-experimental.webp)

**Horários e endereço** — tabela de funcionamento com destaque do dia atual e mapa.

![Horários desktop](docs/screenshots/desktop-horarios.webp)

**Contato e rodapé**

![Contato desktop](docs/screenshots/desktop-contato.webp)

![Rodapé desktop](docs/screenshots/desktop-rodape.webp)

### Mobile (390 × 844)

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/mobile-hero.webp" width="240" alt="Hero mobile" /><br /><sub>Hero</sub></td>
    <td align="center"><img src="docs/screenshots/mobile-selos.webp" width="240" alt="Selos mobile" /><br /><sub>Selos</sub></td>
    <td align="center"><img src="docs/screenshots/mobile-box.webp" width="240" alt="O Box mobile" /><br /><sub>O Box</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/mobile-treino.webp" width="240" alt="O Treino mobile" /><br /><sub>O Treino</sub></td>
    <td align="center"><img src="docs/screenshots/mobile-horarios.webp" width="240" alt="Horários mobile" /><br /><sub>Horários</sub></td>
    <td></td>
  </tr>
</table>

---

## Seções da página

| # | Seção | Âncora | O que mostra |
| --- | --- | --- | --- |
| 1 | **Hero** | `#conteudo` | Vídeos de treino em sequência com transição suave, título "Treine com a alma lá em cima.", botões de agendar e conhecer o box, e a faixa de selos. |
| 2 | **Faixas** | — | Duas faixas inclinadas rolando com as modalidades e os valores do box. |
| 3 | **O Box** | `#box` | Card com a foto do Diego Abranches (owner e head coach) e quatro diferenciais: afiliado CrossFit, coach em toda aula, Wellhub e TotalPass, estrutura completa. |
| 4 | **O Treino** | `#treino` | Grade de cards com foto: CrossFit, LPO, Ginástica, Condicionamento, Iniciantes e Comunidade. |
| 5 | **Aula experimental** | `#comecar-passos` | Três passos (Chame, Agende, Treine) e o botão pulsante "Garantir minha aula experimental". |
| 6 | **Horários e endereço** | `#visite` | Tabela de funcionamento com o dia de hoje destacado, apps aceitos e mapa do Google com tema escuro. |
| 7 | **Contato** | `#contato` | Cards de WhatsApp, Instagram do box, Instagram do coach e endereço (com botão de copiar). |
| 8 | **Rodapé** | — | Navegação, redes, contato, botão de palavras-chave de SEO e crédito do desenvolvedor. |

---

## Funcionalidades

**Conversão**
- Todos os botões com a classe `.js-cta` abrem o WhatsApp do box com uma mensagem pronta.
- Botão pulsante na seção de aula experimental.
- Botão fixo "Agendar aula experimental" no celular, que some enquanto o botão principal está visível para não aparecerem dois iguais.
- Adesivo "1ª aula" clicável no hero.

**Visual e interação**
- Tema escuro único, com azul `#2ea8ff` como cor de destaque.
- Hero com playlist de vídeos, transição entre eles e efeito de parallax.
- Emblema "CrossFit Affiliate" prateado com efeito metal: aço escovado, letras cromadas, barra polida e reflexo de luz animado.
- Adesivo redondo da 1ª aula, com efeito plastificado e a ponta levantada que "respira" e descola mais ao passar o mouse.
- Selo "Disponível" com ponto verde pulsando para Wellhub e TotalPass.
- Animações de entrada ao rolar a página, botões magnéticos, cards com inclinação 3D e cursor customizado no desktop.
- Menu com destaque da seção atual e menu em tela cheia no celular.
- Barra de progresso de leitura no topo.

**Informação útil**
- Tabela de horários que destaca automaticamente o dia de hoje.
- Mapa embutido e links "Como chegar" que abrem o Google Maps.
- Botão para copiar o endereço com aviso de confirmação.

**Responsivo**
- Layout pensado para celular, tablet e desktop. Testado em 320, 375, 390, 768 e 1440 px, sem rolagem lateral.
- Os selos do hero ficam sempre em uma linha e se ajustam ao espaço disponível usando *container queries*.

---

## Tecnologias

- **HTML5** semântico, em um único `index.html`.
- **CSS3** puro: variáveis, `clamp()`, *container queries*, `@property`, `backdrop-filter`, `clip-path` e animações com `@keyframes`.
- **JavaScript** puro (sem frameworks): `IntersectionObserver`, `requestAnimationFrame` e Clipboard API.
- **Google Fonts**: Anton (títulos), Inter (texto) e Saira Stencil One (logotipo).
- **Hospedagem**: Vercel, como site estático.

Não há etapa de build nem `npm install`: basta servir os arquivos.

---

## Estrutura de pastas

```
.
├── index.html            # página completa (HTML + CSS + JS)
├── site.webmanifest      # manifesto PWA (nome, cores e ícone)
├── assets/
│   ├── favicon.svg       # ícone da aba
│   ├── og.png            # imagem de compartilhamento (1200 × 630)
│   ├── diego-abranches.webp
│   ├── wellhub.svg       # logo oficial Wellhub
│   └── totalpass.svg     # logo oficial TotalPass
├── docs/
│   └── screenshots/      # prints usados neste README
└── README.md
```

---

## Como rodar localmente

Clone o repositório:

```bash
git clone https://github.com/devcassidori/CrossFitSoulHigh.git
cd CrossFitSoulHigh
```

Sirva a pasta com qualquer servidor estático. Algumas opções:

```bash
# Python
python -m http.server 5180

# Node
npx serve .
```

Depois abra `http://localhost:5180` no navegador.

> Abrir o `index.html` direto pelo explorador de arquivos também funciona, mas o mapa e alguns recursos do navegador se comportam melhor com um servidor local.

---

## Deploy na Vercel

1. Em [vercel.com/new](https://vercel.com/new), importe o repositório `devcassidori/CrossFitSoulHigh`.
2. Em **Framework Preset**, escolha **Other**. Deixe build command e output directory vazios.
3. Clique em **Deploy**. O site vai para `https://crossfitsoulhigh.vercel.app/`.

A cada `git push` na branch `main`, a Vercel publica a nova versão sozinha.

> Se o domínio mudar, atualize os endereços de `og:url`, `og:image`, `twitter:image` e `canonical` no `<head>` do `index.html`.

---

## Como editar o conteúdo

Tudo fica no `index.html`. Os pontos mais comuns:

| O que mudar | Onde |
| --- | --- |
| **Número do WhatsApp e mensagem** | Constante `CTA_URL` no `<script>` do final da página. O número vai no formato `55` + DDD + número, sem espaços. |
| **Endereço do botão "Como chegar"** | Constante `MAP_URL`, logo abaixo de `CTA_URL`. |
| **Mapa embutido** | `<iframe>` dentro da seção `#visite`. |
| **Horários** | Linhas da tabela na seção `#visite`. Cada linha tem um atributo `data-days` que o script usa para destacar o dia de hoje. |
| **Textos e títulos** | Direto no HTML de cada seção (`#box`, `#treino`, `#comecar-passos`, `#visite`, `#contato`). |
| **Fotos dos cards de treino** | Tags `<img>` dentro de `.tile .media` na seção `#treino`. O enquadramento é ajustado com `object-position`. |
| **Foto do coach** | Arquivo `assets/diego-abranches.webp`, em proporção 4:5. |
| **Cores** | Variáveis `--brand`, `--brand-2` e `--brand-deep` no início do CSS. |
| **Dados para o Google** | Bloco `<script type="application/ld+json">` no `<head>`, do tipo `ExerciseGym`. |

---

## SEO e compartilhamento

- Título e descrição otimizados para a busca local ("afiliado CrossFit", "Santa Teresinha", "Zona Norte").
- **Dados estruturados** `ExerciseGym` com endereço, telefone, horários e redes sociais, para aparecer melhor no Google e no Maps.
- **Open Graph e Twitter Card** com a imagem `assets/og.png` (1200 × 630), usada na prévia do link no WhatsApp, Instagram, Facebook, LinkedIn e X.
- URL canônica `https://crossfitsoulhigh.vercel.app/`.
- Manifesto PWA e `theme-color` para a barra do navegador no celular.
- Botão "SEO" no rodapé que abre a lista de palavras-chave da página.

Para atualizar a prévia de um link que já foi compartilhado, use o [Sharing Debugger do Facebook](https://developers.facebook.com/tools/debug/). No WhatsApp, acrescentar `?v=2` ao link força uma prévia nova.

---

## Acessibilidade e desempenho

- Idioma `pt-BR`, hierarquia de títulos, `aria-label` nos botões de ícone e textos alternativos nas imagens.
- Link "Pular para o conteúdo" para quem navega pelo teclado.
- Respeita a preferência **"reduzir movimento"** do sistema e desliga as animações mais intensas.
- Imagens abaixo da dobra com `loading="lazy"` e dimensões declaradas para evitar saltos de layout.
- Foto do coach em WebP. Logos em SVG.
- Zero dependências de JavaScript e nenhuma etapa de build.

---

## Créditos

- **Vídeos e fotos de treino:** [Mixkit](https://mixkit.co/), sob a licença gratuita do Mixkit.
- **Logos Wellhub e TotalPass:** arquivos oficiais das marcas, usados apenas para indicar que o box aceita esses benefícios. As marcas pertencem aos seus donos.
- **CrossFit®** é marca registrada da CrossFit, LLC. O emblema da página é uma releitura visual para indicar a afiliação do box.
- **Foto do coach:** Diego Abranches.
- **Base do projeto:** adaptado do modelo [MRFcrossfit](https://github.com/devcassidori/MRFcrossfit).

---

<div align="center">

Desenvolvido por <a href="https://cassidori.dev" target="_blank">cassidori.dev</a>

© 2026 CrossFit SoulHigh. Todos os direitos reservados.

</div>
