# Blog site (Jekyll + just-the-docs)

Course project blog. Code repo: https://github.com/bingyang1132/APPML-project-2026

## Editing pages
Each page is a Markdown file in the repo root (`index.md`, `introduction.md`, `data.md`, `preprocessing.md`, `modeling.md`, `results.md`, `conclusion.md`, `references.md`). Replace each `<!-- TODO: write this section -->` with your content. Keep the front matter (`layout`, `title`, `nav_order`) at the top. Prev/next links at the bottom of each page use `relative_url`, so they work under the baseurl.

## Images
Put figures in `assets/img/`. Reference them with:

```html
<img src="{{ '/assets/img/your-figure.png' | relative_url }}" alt="Description" width="600">
```

## Math
MathJax is loaded on every page (`_includes/head_custom.html`). Inline: `$a^2+b^2=c^2$`. Display:

```
$$
\mathcal{L}(\theta) = -\sum_i \log p_\theta(y_i \mid x_i)
$$
```

A copyable example is commented out in `modeling.md`.

## Preview locally
```
bundle install && bundle exec jekyll serve
```
Then open http://127.0.0.1:4000/AppliedML26ProjectReport/

## Enable GitHub Pages
Repo → Settings → Pages → Source: "Deploy from a branch" → Branch `main`, folder `/ (root)` → Save. Make sure `url` in `_config.yml` has your GitHub username. Site: `https://<username>.github.io/AppliedML26ProjectReport/`.
