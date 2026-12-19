# stefanshabbir.dev

My website. Plain HTML, CSS and JavaScript, with no build step. Everything served is in `main/`.

| Folder | Address |
|---|---|
| `main/` | stefanshabbir.dev |
| `main/studio/` | stefanshabbir.dev/studio (video and photography) |
| `main/code/` | stefanshabbir.dev/code (code and data write-ups) |

All pages share `main/css/style.css` and `main/js/main.js`; `studio` and `code` adjust colours in their own `css/theme.css`.

## Add work

- **Video:** upload to YouTube or Vimeo, then paste the embed line shown in the comment in `main/studio/index.html`.
- **Photo:** put a web-sized copy (about 1600px wide) in `main/studio/photos/`. Remove location data first: this repo is public.
- **Write-up:** copy `main/code/projects/_template.html`, add a card in `main/code/index.html` and a line in `main/sitemap.xml`. Remove the template's `noindex` line.

## Preview

```powershell
python -m http.server 8000 --directory main
```

## Deploy

Cloudflare deploys on every push to `main`, with root directory `main`.
