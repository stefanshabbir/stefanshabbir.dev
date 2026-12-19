# code.stefanshabbir.dev

Code and data science write-ups. Plain HTML and CSS, no build step.

## Add a write-up

1. Copy `projects/_template.html` to `projects/your-slug.html` and fill it in.
2. Add a card for it in `index.html` and a line in `sitemap.xml`.

Charts: export them from your notebook as PNG or SVG into `images/`. Clear any private data first: this repo is meant to be public.

## Deploy

Cloudflare Pages, preset None, no build command, output directory `/`. Add the custom domain `code.stefanshabbir.dev`.
