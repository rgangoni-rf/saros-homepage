# Saros Homepage v3

Site estático publicado no **Cloudflare Pages**.

## Como o site é montado
- `src/index.template.html`: o site inteiro, com marcadores `<!--@blog-...-->` onde entram os artigos, a listagem, os menus e o sitemap do blog.
- `content/blog/<slug>.<idioma>.md`: um arquivo por post e por idioma (en, pt, es, fr), com front matter YAML + corpo em Markdown. O inglês é obrigatório; os outros são opcionais.
- `build.mjs`: junta os dois e escreve `dist/index.html` (copia também `admin/`, `uploads/` e `deck/index.html`).
- `build-site.mjs` + `build_site.py`: pegam o `dist/` e geram `site/`, com uma URL por página (`/about`, `/plans`, `/blog/<slug>`, e o mesmo em `/pt/`, `/es/`, `/fr/`), `404.html` e `sitemap.xml`. Copiam também `site-static/` (favicons, imagens og, guides em PDF, `robots.txt`, `_redirects`) e `admin/`, `uploads/` e `deck/`. É o que vai ao ar.
- `admin/`: CMS (Sveltia) para a agência publicar posts em `/admin/`.

## Idiomas
O build gera `dist/index.html` (inglês) e, para cada idioma que tiver ao menos um post publicado, `dist/pt/`, `dist/es/` ou `dist/fr/`.
Nessas páginas o blog (artigos, listagem, filtros, menus) sai no idioma; o resto do site continua em inglês até ser traduzido.
Traduções em branco são ignoradas. Quando o resto do site estiver traduzido, o seletor de idioma só precisa apontar para `/pt/`, `/es/` e `/fr/`.

Rodar local: `npm install && npm run build:site` (precisa de Python 3) e abrir `site/index.html`. `npm run build` gera só o `dist/`, útil para conferir o conteúdo.

## Publicar um post (agência)
**Endereço do CMS:** https://sarosops.com/admin/

### Entrar
1. Abra o endereço acima e clique em **Entrar com GitHub** (o nome do botão é do CMS; ninguém precisa de conta no GitHub).
2. Na janela que abrir, informe o seu e-mail e digite o código de 6 dígitos que chegar na caixa de entrada.
3. Só entram e-mails liberados no Cloudflare Access. Para incluir ou remover alguém, peça a quem administra o site (ver `auth-worker/README.md`).

### Criar e publicar
1. **Posts do blog → Novo Post**.
2. Preencha **Título**, **Data**, **Tópico**, **Resumo** (10 a 180 caracteres), **Tipo**, **Autor** e o **Texto do artigo**. Use `##` para as seções (viram o sumário). Imagem de capa: 16:9, ideal 1600x900, com a descrição em **Descrição da imagem**.
3. **Idiomas:** o inglês (EN) é obrigatório. PT, ES e FR são opcionais; idioma em branco não é publicado. Use as abas de idioma no topo do editor.
4. Deixe **Rascunho** marcado enquanto estiver escrevendo. Para publicar, **desmarque Rascunho** em cada idioma que deve ir ao ar.
5. **Destaque** só em um post por vez.
6. Clique em **Publicar → Publicar agora**. O CMS faz o commit no GitHub e o Cloudflare publica em cerca de 1 minuto. Confira em `https://sarosops.com/blog/<slug>` (e `/pt/blog/<slug>`, etc.).

### Cuidados
- O endereço do post é o nome do arquivo (slug), definido na criação. Não dá para mudar depois sem quebrar o link.
- Editar um post existente também publica na hora ao salvar (os commits saem em nome do dono do token, não da pessoa).
- Se algo der errado, avise quem administra: dá para desfazer pelo histórico do GitHub (`content/blog/`).
- Login que não abre ou "Acesso negado": confira se o e-mail está na política do Access. "Login não configurado": o token do GitHub do Worker venceu ou falta variável (renovar, validade máxima de 1 ano).

## Editar o site (resto das páginas)
Edite `src/index.template.html`, commit e push na `main`.

## Cloudflare Pages
Build command: `npm run build:site` · Deploy command: `npx wrangler deploy` (publica a pasta `site/`, definida em `wrangler.jsonc`) · Node 22 (arquivo `.node-version`, já incluído) · Python 3 disponível no build (se faltar, definir `PYTHON_VERSION=3.12`).
A pasta `site/` não vai para o git (está no `.gitignore`): ela é gerada no build.

## Ao mudar tópicos ou campos do blog
Mantenha `TOPICS` em `build.mjs`, as opções de `topic` em `admin/config.yml` e os botões de `#blog-filters` em `src/index.template.html` iguais.
