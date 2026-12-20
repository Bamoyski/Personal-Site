# benmoyer.org

A quiet one-page index of projects, from GitHub and from the workbench.

The site is static: plain HTML and CSS, no framework, no build step, no
JavaScript.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The page — intro, project list, footer |
| `assets/css/main.css` | All styling (light and dark, following the system theme) |
| `404.html` | Matching not-found page |
| `favicon.svg` / `avatar.png` | Site icons |
| `og.png` | Social preview image |
| `robots.txt` / `sitemap.xml` | Search engine metadata |
| `_headers` | Security headers for Cloudflare |

The older 3D "tech binder" assets (`assets/js/`, machine photography, plate
tools) are still on disk but no longer referenced by the page.

## Local preview

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Deploy

Pushes to `main` are deployed to <https://benmoyer.org> through Cloudflare.

Cloudflare Pages caches static assets for four hours and ignores
`Cache-Control` for them, so bump the `?v=` query on `main.css` in
`index.html` before deploying a style change.
