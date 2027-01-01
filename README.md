# dlemo.pages.dev

Static redirect site that forwards all traffic from `dlemo.pages.dev` to [`https://dlemo-kun.pages.dev`](https://dlemo-kun.pages.dev), preserving the full path, query strings, and fragments (`#hash`).

## Repository structure

```text
.
├── _redirects   # HTTP 301 redirect rule for Cloudflare Pages
├── index.html   # Client-side redirect fallback for the root (/)
└── 404.html     # Client-side redirect fallback for any subpath
```

## How it works

| File | Purpose |
| --- | --- |
| `dist/_redirects` | Contains `/* https://dlemo-kun.pages.dev/:splat 301`. On Cloudflare Pages, this rule is evaluated before static assets and responds with a permanent HTTP `301` preserving the path (`:splat`) and query strings. |
| `dist/index.html` | Browser-side fallback (`meta refresh`, `canonical`, and `window.location.replace`) in case the site is served on a host that does not process `_redirects`. |
| `dist/404.html` | Same client-side fallback as `index.html`, designed to catch any missing subpath outside Cloudflare Pages. |

### Redirect examples

- `https://dlemo.pages.dev/` → `https://dlemo-kun.pages.dev/`
- `https://dlemo.pages.dev/cv` → `https://dlemo-kun.pages.dev/cv`
- `https://dlemo.pages.dev/assets/icon.png` → `https://dlemo-kun.pages.dev/assets/icon.png`