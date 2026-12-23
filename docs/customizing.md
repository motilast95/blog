# Customizing the site

Quick map of where each part of the site is defined.

## Site title, description, author

In `index.html` (homepage `<head>`):

```html
<title>Marc Last</title>
<meta name='description' content='Marc Last — research blog.'>
<meta name='keywords' content='...'>
<meta name='author' content='Marc Last'>
```

And in `_layouts/default.html` for post pages (`<meta name='author'>`, description uses the post subtitle).

## Intro / quote on the homepage

In `index.html`, inside `<div id='intro'>`:

```html
<div class='quote'>
    <p>I learned very early the difference between knowing the name of something and knowing something.</p>
    <a href='https://en.wikiquote.org/wiki/Richard_Feynman' target='_blank'>Richard Feynman</a>
</div>
```

Replace the text/link, or delete the whole quote block.

## Navigation bar

`_includes/nav.html`:

```html
<div class='nav'>
    <ul class='wrap'>
        <li><a href="{{ '/' | relative_url }}">Home</a></li>
        <li><a href="{{ '/feed.xml' | relative_url }}">RSS</a></li>
    </ul>
</div>
```

Add a line for a new page, e.g. `<li><a href="{{ '/about' | relative_url }}">About</a></li>`.

## Styling

- `css/blog.css` — the main theme: content width (`.wrap { max-width: 700px }`), fonts, article typography, the homepage post list, navigation, figure styling.
- `css/markdown.css` — styles for rendered Markdown (code blocks, tables, etc.).
- `css/trac.css` — supporting styles used by the theme's markup.

Colors are mostly `rgba(0, 0, 0, ...)` blacks/greys with links inheriting text color. Change values directly in `css/blog.css`; commit and push to see them live.

## Adding a standalone page (e.g. About)

Create `about.md` in the repo root:

```markdown
---
title: About
layout: default
---

Write the page here in Markdown.
```

It will be built at `/blog/about/` (add a nav link for it). If you don't want the "Published" byline on that page, copy `_layouts/default.html` to a new layout with the byline removed and reference it with `layout: about`.

## Permalinks and URLs

`_config.yml`:

```yaml
baseurl: "/blog"
permalink: /:year/:month/:day/:title/
```

- `baseurl` is `/blog` because the site lives at `motilast95.github.io/blog/`. If you later move to a custom domain (or a `motilast95.github.io` user site), set `baseurl` to `""` and `url` to your domain.
- `permalink` controls post URLs. Alternatives: `/:year/:month/:title/` or `/:title/`.

## MathJax

`_includes/mathjax.html` configures and loads MathJax v3 from jsDelivr:

```html
<script>
  window.MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']],
      displayMath: [['$$', '$$'], ['\\[', '\\]']]
    }
  };
</script>
<script async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
```

To use KaTeX instead, swap these script/link tags.

## Plugins

`_config.yml` lists `jekyll-feed` and `jekyll-sitemap` — both supported by GitHub Pages. Only use plugins from the [GitHub Pages allowed list](https://pages.github.com/versions/); anything else fails the build.

## Checking the build

Push, wait ~30–60 s, then open https://motilast95.github.io/blog/. For errors, see the **Actions** tab on GitHub → latest "pages build and deployment" run. To inspect programmatically:

```powershell
gh api repos/motilast95/blog/pages/builds/latest --jq '{status, error: .error.message, commit}'
```
