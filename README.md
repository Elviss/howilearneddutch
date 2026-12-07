# How I learned Dutch

Blog pessoal de Elvis Silva sobre aprender holandês. Reúne, em português, relatos da jornada e anotações de estudo, como a formação dos plurais.

O site é gerado com Jekyll e Liquid. Os posts são escritos em Markdown, e as dependências são gerenciadas pelo Bundler com a gem `github-pages`.

## Rodar localmente

Com Ruby e Bundler instalados, execute na raiz do projeto:

```sh
bundle install
bundle exec jekyll serve
```

Abra `http://localhost:4000` no navegador. Para incluir os rascunhos na prévia, execute `bundle exec jekyll serve --drafts`.

## Criar uma publicação

Crie um arquivo em [`_posts/`](_posts) com o nome no formato `AAAA-MM-DD-titulo.md`. Use a data de publicação no nome e inclua o seguinte cabeçalho antes do texto:

```markdown
---
layout: posts
title: "Meu novo post"
author: Elvis Silva
excerpt_separator: "<!--more-->"
---

Este parágrafo aparece no resumo do post.

<!--more-->

Continue o texto aqui.
```

A home mostra até cinco publicações recentes. O [arquivo do blog](blog.html) lista todos os posts publicados, do mais recente ao mais antigo. Guarde textos em andamento em [`_drafts/`](_drafts).

## Estrutura do projeto

| Caminho | Conteúdo |
| --- | --- |
| [`index.md`](index.md) | Entrada da página inicial |
| [`blog.html`](blog.html) | Arquivo de publicações |
| [`_layouts/`](_layouts) | Layouts da home, dos posts e estrutura compartilhada |
| [`_includes/post-list.html`](_includes/post-list.html) | Lista de posts usada pela home e pelo arquivo |
| [`assets/css/site.css`](assets/css/site.css) | Estilos compartilhados |
| [`_config.yml`](_config.yml) | Configurações do Jekyll |

## Gerar o site

Execute `bundle exec jekyll build` para gerar os arquivos estáticos no diretório `_site/`. Para publicar pelo GitHub Pages, selecione a branch e a pasta raiz do repositório como origem nas configurações de Pages.
