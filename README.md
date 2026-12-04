# yigagilbert.github.io

Personal site for Gilbert Yiga - machine learning engineer, Kampala.

Static, hand-written, no build step and no runtime dependencies.
Served by GitHub Pages from `main`.

```
index.html          home - hero, about, selected work, experience, skills, contact
research.html       research interests, current work, applied research
publications.html   peer-reviewed publications
css/style.css       hand-written stylesheet, design tokens at the top
js/main.js          progressive enhancement only; the pages work without it
img/                one photo, in WebP with a JPEG fallback
```

The three pages share the same header, footer and stylesheet. There is no build
step, so the header markup is duplicated in each file - change all three together.

## Local preview

```bash
python3 -m http.server 4173
```

Then open http://localhost:4173.

## Editing

Colours, spacing and type scale are CSS custom properties in the `:root` block
at the top of `css/style.css`. Dark mode overrides sit directly beneath it.
