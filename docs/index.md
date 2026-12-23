# Guia Prático de SEO Técnico & GEO/AEO no Brasil (2026)

Checklist aberto de engenharia de busca tradicional (**Google / Bing**) e otimização para motores generativos (**ChatGPT Search, Gemini, Perplexity e Microsoft Copilot**), baseado em medições reais de produção em uma rede de 18 portais e sites comerciais brasileiros.

> Mantido pela equipe técnica de SEO & IA da **[NYX Marketing (Brasília-DF)](https://nyxmarketing.com.br/seo-brasilia/)**.

---

## 1. Fundamentos Técnicos Obrigatórios (SEO + Crawlers de IA)

- [ ] **`HTTP 200` com TTFB < 500 ms** e Core Web Vitals móveis (`LCP <= 2,5s`, `CLS < 0,10`, `INP < 200ms`).
- [ ] **`robots.txt` explícito** liberando `Googlebot`, `Bingbot`, `OAI-SearchBot`, `PerplexityBot` e `Claude-SearchBot` (evitar bloqueios acidentais de WAF/CDN).
- [ ] **Diretiva `Content-Signal`** (`Content-Signal: search=yes, ai-input=yes, ai-train=yes`) e cabeçalho HTTP RFC 8288 `Link` apontando para `/llms.txt` e `/sitemap.xml`.
- [ ] **Negociação de conteúdo `Accept: text/markdown`** servindo versão limpa em Markdown para agentes de IA sem alterar o HTML dos navegadores.
- [ ] **Sitemaps limpos e segmentados** (`/sitemap.xml` + `/sitemap-news.xml` para veículos de notícias), sem URLs `noindex`, arquivos vazios ou páginas rasas.

---

## 2. Descoberta Instantânea (IndexNow + WebSub)

- [ ] **IndexNow item a item** (`api.indexnow.org/indexnow`) com arquivo `<chave>.txt` na raiz em `HTTP 200`. **Nunca** disparar centenas de URLs antigas em lote (*batch mode* gera alerta no Bing Webmaster Tools).
- [ ] **WebSub (`pubsubhubbub.appspot.com`)** no RSS (`/feed.xml`) com `xmlns:media` e `<media:content>` (imagens `>= 1200px` + `max-image-preview:large`) para Google Discover.

---

## 3. Dados Estruturados (`Schema.org`) & E-E-A-T

- [ ] `Organization` / `LocalBusiness` com `sameAs` consistente (LinkedIn, Clutch, oHub, GitHub, Bing Places, Google Business Profile) e `GeoCoordinates` em negócios locais.
- [ ] `Article` / `BlogPosting` / `NewsArticle` com:
  - `author` do tipo **`Person`** (não apenas `Organization`) com link para página de autor (`@id`).
  - `datePublished` e `dateModified` em **ISO 8601 completo com fuso** (ex.: `2026-12-19T12:00:00-03:00`).
  - `publisher.logo` (`ImageObject`) e `image` com dimensões explícitas.
- [ ] **`/llms.txt`** (resumo estruturado do site, serviços, provas e URLs canônicas para LLMs) + **`/.well-known/mcp/server-card.json`** (SEP-1649) para descoberta por agentes.

---

## 4. Linkable Assets & Autoridade Externa (Exemplos Reais em Produção)

1. **Ferramentas interativas gratuitas** que respondem uma dor específica e geram links naturais:
   - Exemplo real: [Calculadora "Meu PC roda GTA 6?" (`capitalgamer.com.br/gta-6/meu-pc-roda/`)](https://capitalgamer.com.br/gta-6/meu-pc-roda/) — estimativa de FPS, gargalo CPU/GPU e DLSS/FSR em PT-BR.
2. **Estudos e bibliotecas abertas sem paywall:**
   - Exemplo real: [Guia aberto sobre Aceleracionismo e e/acc (`aceleracionismo.org`)](https://aceleracionismo.org/blog/o-que-e-aceleracionismo/) com 44 autores, 35 livros e comparador interativo.
3. **Páginas de prova e metodologia transparente:**
   - [Cases de SEO, Tráfego Pago e GEO da NYX Marketing](https://nyxmarketing.com.br/cases/)
   - [Marketing com Inteligência Artificial em Brasília](https://nyxmarketing.com.br/marketing-com-inteligencia-artificial-brasilia/)
4. **Guias locais estruturados e utilitários gratuitos no navegador:**
   - [Gastronomia BSB](https://gastronomiabsb.com.br/) e sua [metodologia de avaliação independente](https://gastronomiabsb.com.br/criterios/) (fichas técnicas e guias por região administrativa no DF).
   - [Central de Serviços do SouBrasília](https://soubrasilia.com/servicos/), [Mapa do Lago Corumbá IV](https://lagocorumba.com/mapa/), [Agenda do Qual a Boa em Brasília](https://qualaboaembrasilia.com.br/agenda/) e [Agenda do Brasília Indica](https://brasiliaindica.com/agenda/).
   - [Criação de sites rápidos em Brasília](https://nyxmarketing.com.br/criacao-de-sites-brasilia/) e [catálogo de ferramentas gratuitas no navegador](https://nyxmarketing.com.br/ferramentas-gratis/).

---

## Licença

MIT — livre para estudo, adaptação e uso em projetos próprios.
