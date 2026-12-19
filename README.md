# stefanshabbir.dev

Source for my personal website, [stefanshabbir.dev](https://stefanshabbir.dev).

Plain HTML, CSS and JavaScript. There is no build step.

## Files

- `index.html`: the whole page
- `css/style.css`: design (colours and fonts are variables at the top)
- `js/main.js`: scroll reveal and footer clock
- `_headers`: security and cache headers for Cloudflare Pages
- `robots.txt`, `sitemap.xml`, `og-image.png`: search and social sharing. Add new pages to the sitemap.

## Preview locally

```powershell
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy on Cloudflare Pages

Connect this repo in Cloudflare Pages with framework preset **None**, build command empty, output directory `/`.

## To do

Search `index.html` for `TODO`: the CC2 TMS description, the about paragraph and a public contact email.
