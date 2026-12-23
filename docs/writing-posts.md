# Writing a post

## 1. Create the file

Add a file to `_posts/` named:

```
YYYY-MM-DD-short-title.md
```

For example `_posts/2026-12-23-kelly-criterion.md`. The date in the filename sets the post's date and its URL (`/blog/2026/12/23/kelly-criterion/`). Use lowercase words separated by hyphens for the title part.

## 2. Add front matter

Start the file with YAML between `---` lines:

```markdown
---
title: The Kelly Criterion
subtitle: One sentence that appears under the title on the homepage and at the top of the post.
layout: default
date: 2026-12-23
keywords: kelly criterion, betting, portfolio, growth
published: true
---
```

| Field | Required | Notes |
|---|---|---|
| `title` | yes | Post title (shows on homepage and post page) |
| `subtitle` | recommended | Short summary shown under the title |
| `layout` | yes | Use `default` |
| `date` | recommended | `YYYY-MM-DD`; matches the filename |
| `keywords` | optional | Comma-separated, goes into a meta tag |
| `published` | optional | Set `false` to keep the post out of the build while drafting |

## 3. Write the body in Markdown

Everything after the closing `---` is Markdown:

````markdown
This is a paragraph with **bold**, *italic*, and a [link](https://example.com).

## A section heading

- bullet one
- bullet two

1. numbered
2. list

> A blockquote.

Inline code: `git status`.

```python
def hello():
    print("hi")
```
````

## Math

MathJax renders anything between dollar signs in the browser.

Inline math uses single dollars: `$e = mc^2$` → $e = mc^2$.

Display math uses double dollars on their own lines:

```markdown
$$
\mathbb{E}[R] = \sum_i p_i r_i
$$
```

Note: underscores inside math (e.g. `x_i`) are safe; avoid Markdown emphasis around the same characters.

## Images

Put image files in `assets/img/` (create the folder if it doesn't exist) and reference them with `{{ site.baseurl }}`:

```markdown
![Short description]({{ site.baseurl }}/assets/img/my-figure.png)
```

For a figure with a caption, use the theme's figure markup:

```html
<div class='figure'>
    <img src="{{ site.baseurl }}/assets/img/my-figure.png"
         style="width: 60%; display: block; margin: 0 auto;"/>
    <div class='caption'>
        <span class='caption-label'>Figure 1.</span> Caption text explaining the figure.
    </div>
</div>
```

## Drafts

Set `published: false` in the front matter to keep a post out of the published site. Remove the line (or set `true`) when ready to publish and push.

## 4. Publish

Commit and push — see [publishing.md](publishing.md). The post appears on the homepage and at its URL after the Pages build finishes (~30–60 seconds).

## Ready-to-copy template

```markdown
---
title: Post Title
subtitle: One-line summary of the post.
layout: default
date: YYYY-MM-DD
keywords: keyword one, keyword two
published: true
---

Opening paragraph.

## First section

Body text.
```
