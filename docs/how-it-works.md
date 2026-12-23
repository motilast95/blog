# How the blog works

This is a **static site** built by [Jekyll](https://jekyllrb.com/) and hosted on **GitHub Pages**. There is no database and no server-side programming: GitHub turns the files in the repo into plain HTML/CSS and serves them.

## The pipeline

```
Files in this repo (Markdown + Liquid templates + CSS)
        |
        |  git push to main
        v
GitHub Pages runs Jekyll (automatic)
        |  Markdown -> HTML
        |  Liquid loops/variables/includes filled in
        |  layout wrapped around the content
        v
Static HTML + CSS + feed.xml + sitemap.xml
        |
        v
https://motilast95.github.io/blog/
```

Every push to `main` triggers a build. If a build fails, the site keeps serving the last good build (check the repo's Actions tab for the error).

## Repository map

| Path | What it is |
|---|---|
| `_config.yml` | Jekyll settings: `baseurl`, permalink pattern, plugins |
| `index.html` | Homepage: Liquid loop over `site.posts` that lists all posts |
| `_layouts/default.html` | HTML shell for a post: `<head>`, title/subtitle/date byline, then `{{ content }}` |
| `_includes/nav.html` | Top navigation bar, injected via `{% include nav.html %}` |
| `_includes/mathjax.html` | Loads MathJax v3 from a CDN for typesetting math |
| `_posts/*.md` | Blog posts: YAML front matter + Markdown body |
| `css/blog.css` | Main stylesheet (layout, typography, post list) |
| `css/markdown.css`, `css/trac.css` | Supporting styles for rendered Markdown (code, tables, etc.) |
| `assets/img/` | Images used in posts (create when needed) |
| `docs/` | These guides |
| `README.md` | Repo landing page, links here |

Not in the repo: `_site/` — the generated HTML. GitHub creates it during the build; never edit or commit it.

## How a post page is built

Take `_posts/2026-12-22-intro.md`:

```markdown
---
title: Starting My Research Blog
subtitle: A minimal, clean theme...
layout: default
date: 2026-12-22
---

Welcome!
```

1. The YAML between the `---` markers is **front matter**. Jekyll reads it as variables: `page.title`, `page.subtitle`, `page.date`, `page.layout`, `page.keywords`.
2. The Markdown below it is converted to HTML by kramdown (the Markdown engine used by GitHub Pages). Syntax highlighting uses Rouge.
3. The result is placed into `{{ content }}` inside `_layouts/default.html` (chosen by `layout: default`).
4. Inside the layout, `{{ page.title }}`, `{{ page.subtitle }}`, and `{{ page.date | date: '%d %B %Y' }}` are filled in.

Liquid basics used here:

- `{{ value | filter }}` outputs a value (e.g. `{{ page.date | date: '%d %B %Y' }}`)
- `{% for post in site.posts %} ... {% endfor %}` loops
- `{% include nav.html %}` inserts a file from `_includes/`
- `{{ '/css/blog.css' | relative_url }}` prepends `/blog` to a path

## How the homepage is built

`index.html` loops over every file in `_posts/`, newest first, and prints each post's `title`, `url`, `date`, and `subtitle`:

```html
{% for post in site.posts %}
  <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
  <p>{{ post.date | date_to_long_string }}</p>
  <p>{{ post.subtitle }}</p>
{% endfor %}
```

Adding a file to `_posts/` is all it takes for it to show up on the homepage.

## URLs

- `baseurl: "/blog"` in `_config.yml` because this is a GitHub Pages **project site** served at `motilast95.github.io/blog/`.
- `permalink: /:year/:month/:day/:title/` turns `_posts/2026-12-22-intro.md` into `/2026/12/22/intro/`; with `baseurl` the full URL is `https://motilast95.github.io/blog/2026/12/22/intro/`.
- Templates use `relative_url` (or `site.baseurl`) so links and CSS keep working under `/blog/`. If you write raw links in posts, include `/blog/` yourself or use `{{ site.baseurl }}/...`.

## Plugins

Listed in `_config.yml` (both are supported by GitHub Pages):

- `jekyll-feed` → generates `/blog/feed.xml`
- `jekyll-sitemap` → generates `/blog/sitemap.xml`

The original theme also used jekyll-katex and jekyll-scholar, which GitHub Pages does not support; math is instead rendered in the browser by MathJax (`_includes/mathjax.html`), and there is no bibliography plugin.

## Local preview (optional)

You do **not** need Jekyll installed to publish — GitHub builds the site for you. For previewing before pushing, either:

- Use a Markdown preview in your editor (VS Code: `Ctrl+Shift+V`), or
- Install Ruby + Jekyll and run `bundle exec jekyll serve` in the repo (needs a `Gemfile`; not set up by default).

MathJax always runs in the visitor's browser, so math preview needs a browser (the live site or a local Jekyll server).
