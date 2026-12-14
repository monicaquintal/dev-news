# Dev News

Agregador leve de notícias de tecnologia: desenvolvimento, segurança da informação e tecnologia em geral. É um site estático (PWA) feito para abrir rápido no celular e ser instalado na tela inicial.

## Recursos

- Lista de notícias em cards com **foto, título e resumo** de algumas linhas.
- **Card clicável**: abre a notícia original em nova aba, no navegador.
- **Subtítulo em português** abaixo do título das notícias em inglês (tradução offline).
- Botão de filtros (ao lado da busca) com **período** (24 h, 3 dias, 7 dias ou tudo) e **assuntos** (IA, Vulnerabilidades, Ataques e vazamentos, Privacidade, Cloud e DevOps, Código e open source, Celulares e apps, Hardware e chips, Games, Mercado e negócios). Dá para marcar mais de um assunto.
- **Ler mais tarde:** o marcador no canto da foto guarda a notícia, e a aba "Ler mais tarde" (com contador) lista as salvas. Cada item guarda uma cópia do card, então continua lá mesmo depois de sair do site (que só mantém os últimos 10 dias). Os dados ficam apenas no navegador do aparelho, sem sincronizar entre celular e computador; use **Exportar** e **Importar** (na própria aba) para levar a lista de um aparelho a outro ou fazer cópia de segurança. Limite de 300 itens.
- Filtros por categoria (Dev, IA, Segurança, Tecnologia e **Baixada Santista**) e idioma (PT, EN), e busca por texto.
- Tema claro ou escuro automático, conforme o celular.
- Notícias já abertas ficam esmaecidas.
- Funciona offline com a última lista carregada.
- Sem framework e sem servidor: HTML, CSS e JavaScript puros, hospedados de graça no GitHub Pages.

## Fontes

| Categoria | Fontes |
|---|---|
| Tecnologia (Brasil) | Tecnoblog, Canaltech, Olhar Digital, TechTudo, g1 Tecnologia\*, UOL Tilt\*, Convergência Digital, Mobile Time, Startups.com.br, Manual do Usuário, Núcleo Jornalismo, Meio Bit, Showmetech |
| Segurança | CERT.br, CISO Advisor, Minuto da Segurança, BleepingComputer, Krebs on Security, The Hacker News, Dark Reading, Schneier on Security, CISA Alerts, Project Zero, SecurityWeek, The Record, SANS ISC, Troy Hunt |
| Desenvolvimento | iMasters, Diolinux, Hacker News, Lobsters, InfoQ, GitHub Blog, DEV Community, Pragmatic Engineer, Simon Willison, LWN, Cloudflare Blog, Stack Overflow Blog, Martin Fowler, Rust Blog, Changelog |
| IA | Hugging Face Blog, OpenAI News, Google AI, Import AI |
| Tecnologia (EN) | Ars Technica, The Verge, TechCrunch, The Register, MIT Technology Review, 404 Media, Rest of World, Wired, Engadget |

**Baixada Santista** (aba própria, em laranja): g1 Santos e Região, Santa Portal, Jornal da Orla, Diário do Litoral, BS9, Costa Norte, Boqnews, Juicy Santos, Prefeitura de Santos, Prefeitura de Guarujá, Porto de Santos (APS) e quatro buscas do Google Notícias (tecnologia na Baixada; inovação em Santos, Guarujá, Praia Grande e São Vicente; inovação em Cubatão, Bertioga, Itanhaém, Mongaguá e Peruíbe; e instituições e eventos da região, como Parque Tecnológico de Santos, PG Tech, Porto Hack, Startup Day, Unisanta, UniSantos, Unimes, Fatec e IFSP), que cobrem A Tribuna, THMais, Portogente e outros. Só entram notícias com termo de tecnologia no **título** (hacker, ciber, inovação, startup, IA, internet...). Diário do Litoral, BS9, Costa Norte e as buscas do Google Notícias também publicam notícias nacionais, por isso exigem ainda o nome de uma cidade da região no título. A Tribuna bloqueia leitores automáticos e aparece apenas via Google Notícias. As notícias do Google Notícias não trazem foto nem resumo.

Os veículos locais publicam dezenas de notícias por dia, e uma manchete de tecnologia sai do feed em um ou dois dias. Por isso as notícias regionais ficam guardadas em `.cache/regional.json` entre uma coleta e outra e continuam no site mesmo depois de sumirem do feed. Como a região produz pouca notícia de tecnologia, e muitas giram em torno de eventos, a seção da Baixada usa uma janela de 30 dias (`REGIONAL_MAX_AGE_DAYS`), contra 10 dias das outras.

\* Fontes generalistas: passam por um filtro de palavras-chave para manter só o que é de tecnologia.

## Como funciona

```
sources.json ──> scripts/fetch.mjs ──> public/news.json ──> public/ (site)
                       │
                       └─> scripts/translate.py (títulos EN -> PT)
```

1. `scripts/fetch.mjs` lê os feeds RSS/Atom de `sources.json`, em paralelo. Uma fonte fora do ar não derruba as outras.
2. Normaliza cada item (título, link, fonte, categoria, data, resumo e imagem), remove duplicados e mantém as 300 mais recentes dos últimos 10 dias, garantindo as 3 mais recentes de cada fonte para que quem publica pouco não seja engolido pelo volume dos outros. A seção da Baixada Santista tem cota própria de 40 notícias.
3. O resumo vem do feed, sem HTML e cortado em cerca de 280 caracteres. Quando o feed não traz resumo (como no Hacker News), o coletor lê a descrição da página da notícia (`og:description`). Notícias do Google Notícias seguem sem resumo, porque o endereço delas é um redirecionamento.
4. A imagem vem do feed. Quando falta, o coletor tenta o `og:image` da página da notícia. Só a URL é guardada; a imagem carrega sob demanda no celular. A leitura das páginas é limitada a 80 por coleta (`OG_LIMIT`).
5. `scripts/translate.py` traduz os títulos **e os resumos** em inglês com o modelo offline Argos (via `ctranslate2`, sem torch), frase a frase. O card mostra o resumo em português para essas notícias. As traduções ficam em cache em `.cache/`, então cada coleta traduz só o que é novo.
6. O resultado vai para `public/news.json`, que o site lê.

## Estrutura

```
sources.json              lista de feeds (editar aqui para mudar as fontes)
filters.json              termos bloqueados (propagandas e ofertas)
scripts/fetch.mjs         coletor de feeds
scripts/translate.py      tradução EN -> PT offline
public/
  index.html, app.js, style.css    site
  sw.js, manifest.webmanifest      PWA (offline e instalação)
  icon.svg, icon-*.png, apple-touch-icon.png   logo e ícones (gerados por scripts/make-icons.py)
  news.json                        gerado, não vai para o git
.github/workflows/update.yml       atualiza e publica a cada 30 minutos
```

## Requisitos

- Node.js 18 ou superior (testado no 24).
- Python 3.9 ou superior, só para a tradução. Sem ele o site funciona, apenas sem os subtítulos.

## Uso local

Instale as dependências de tradução (uma vez):

```bash
pip install --target .pydeps ctranslate2 sentencepiece
```

Gere as notícias e sirva o site:

```bash
node scripts/fetch.mjs
python3 -m http.server 8080 -d public
```

Abra `http://localhost:8080`. No celular, use o IP do computador na mesma rede Wi-Fi.
Na primeira tradução, o modelo (cerca de 64 MB) é baixado automaticamente para `.cache/`.

Se mudar o código do site e a versão antiga continuar aparecendo, force a atualização com Ctrl+Shift+R (o service worker guarda arquivos em cache) ou aumente o número da versão em `public/sw.js`.

## Publicar no GitHub Pages

1. Crie um repositório **público** no GitHub (o Pages gratuito exige isso) e envie o código na branch `main`:

   ```bash
   git init -b main
   git add . && git commit -m "Primeira versão do Dev News"
   git remote add origin git@github.com:SEU-USUARIO/dev-news.git
   git push -u origin main
   ```

2. Em **Settings > Pages**, escolha **GitHub Actions** em "Source".
3. O push dispara o workflow `.github/workflows/update.yml`. Acompanhe na aba **Actions**. O site fica em `https://SEU-USUARIO.github.io/dev-news/`.
4. No celular, abra o link e use **Adicionar à tela inicial**.

O workflow roda a cada 30 minutos, gera o `news.json` e publica o site. A primeira execução demora mais (instala as dependências e baixa o modelo); as seguintes usam o cache.

Observações:

- O GitHub desativa workflows agendados depois de 60 dias sem atividade no repositório. Se as notícias pararem de atualizar, reative o workflow na aba Actions ou faça um commit.
- O agendamento do GitHub não tem garantia: em horários de carga ele atrasa ou descarta execuções. Com o `cron` a cada 2 horas, rodavam só 1 a 3 por dia, com intervalos de até 24 horas. Por isso o agendamento é a cada 30 minutos: mesmo com descartes, sobram mais execuções. Para um horário garantido, um serviço externo pode disparar o workflow pela API (`workflow_dispatch`).

## Personalização

**Adicionar ou remover fontes:** edite `sources.json`. Cada fonte tem:

```json
{ "name": "Tecnoblog", "url": "https://tecnoblog.net/feed/", "category": "geral", "lang": "pt" }
```

- `category`: `dev`, `ia`, `seguranca`, `geral` (aparece como "Tecnologia" no site) ou `baixada`.
- `lang`: `pt` ou `en`. Só os títulos em `en` são traduzidos.
- `filter` (opcional): expressão regular; só entram itens cujo título ou resumo combinem. Use `"filterOn": "title"` para olhar só o título. Também aceita um padrão nomeado de `filters.json`, como `"@tech"`.
- `region` (opcional): expressão regular (ou `"@regiao"`) que o título também precisa ter. Um padrão nomeado pode ter um par `<nome>Case`, testado diferenciando maiúsculas: `patterns.regiaoCase` aceita "Santos" só como cidade ("em Santos", "Porto de Santos", "Santos (SP)"), e não como sobrenome ("Silvio Santos").
- `exclude` (opcional): descarta itens cujo título combine. Aceita padrão nomeado: as fontes generalistas (Tecnoblog, Canaltech, Olhar Digital, TechTudo, Showmetech, Meio Bit, The Verge, Engadget, Wired, Ars Technica) usam `"@games"` para cortar a cobertura de jogos (lançamentos, análises, listas). Jogos em fontes de dev e segurança continuam, porque costumam tratar de infraestrutura ou ataques.
- `googleNews` (opcional): marque `true` para feeds do Google Notícias (o veículo vem do próprio feed).

Para ampliar a seção regional (outras cidades, outros assuntos), edite `patterns.regiao`, `patterns.regiaoCase` e `patterns.tech` em `filters.json`, ou adicione uma busca do Google Notícias em `sources.json`.

**Bloquear assuntos indesejados (propagandas, ofertas e futebol):** edite `filters.json`. São listas de expressões regulares (sem diferenciar maiúsculas de minúsculas):

- `blockTitle`: se o **título** combinar, a notícia é descartada (ex.: `mercado ?livre`, `black friday`, `% off`, `cupom`).
- `blockUrl`: se o **endereço** combinar, a notícia é descartada (ex.: `/ofertas/`).

Por padrão ficam de fora lojas e promoções (Mercado Livre, Magalu, Shopee, Prime Day, Black Friday, 11.11), descontos, cupons e guias de compra ("Melhor TV em 2026: 8 modelos para comprar"). Também ficam de fora notícias de futebol (campeonatos, "onde assistir", escalações, clubes e jogadores famosos). Para bloquear outro assunto, acrescente uma linha com as palavras-chave a `blockTitle`. Como o filtro olha só o título, uma notícia séria que cite uma loja (por exemplo, um vazamento no Mercado Livre) também seria bloqueada: para liberar, remova o termo da lista. A coleta mostra quantos itens foram bloqueados.

**Assuntos:** a lista fica em `topics` no `filters.json`. Cada assunto tem `id`, `label` (nome no site), `re` (palavras-chave, sem diferenciar maiúsculas) e, opcionalmente, `reCase` (para siglas que diferenciam maiúsculas, como `IA`, `AWS` e `GPU`). O coletor marca cada notícia com os assuntos cujas palavras aparecem no título ou no resumo; uma notícia pode ter vários. Para criar um assunto novo, basta acrescentar um item à lista. Notícias sem nenhuma palavra-chave ficam sem assunto e só aparecem quando nenhum assunto está marcado. O período só alcança os últimos 10 dias (`MAX_AGE_DAYS`).

**Ajustes do coletor:** no topo de `scripts/fetch.mjs`, `MAX_ITEMS` (total de notícias), `PER_SOURCE` (por fonte) e `MAX_AGE_DAYS` (idade máxima).

**Frequência:** troque o `cron` em `.github/workflows/update.yml`.

## Limitações

- A tradução usa um modelo pequeno e offline: é boa para entender o assunto, mas pode errar nomes e expressões técnicas.
- Alguns feeds não trazem imagem ou resumo (o Hacker News, por exemplo, só traz o título); nesses casos o card mostra um bloco colorido com a inicial da fonte, ou só o título.
- O site não copia o conteúdo das notícias: mostra apenas título, trecho e link para o original.
