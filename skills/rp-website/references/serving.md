# Serving: headers, caching, privacy, Python

How the site is served so that it keeps its promises: no cookies, no tracking, no third-party requests, a strict CSP. Written for a small Python server (Starlette or FastAPI) because research code is usually Python; the same headers apply to any server or a static host that lets you set headers.

## Contents

1. Security headers and CSP
2. What the CSP means for the markup
3. Cookies, logging, privacy
4. Caching and asset hashes
5. Starlette / FastAPI skeleton
6. Templates and escaping

## 1. Security headers

Set these on every response, pages and API alike:

```python
SECURITY_HEADERS = {
    "content-security-policy": ("default-src 'self'; script-src 'self'; img-src 'self'; "
                                "frame-ancestors 'none'; base-uri 'none'"),
    "referrer-policy": "no-referrer",
    "x-content-type-options": "nosniff",
    "x-frame-options": "DENY",
}
```

Put them in one ASGI middleware that also removes any `Set-Cookie` header a library might add:

```python
class Headers:
    def __init__(self, app): self.app = app
    async def __call__(self, scope, receive, send):
        if scope["type"] != "http":
            return await self.app(scope, receive, send)
        async def send_with(message):
            if message["type"] == "http.response.start":
                headers = [(k, v) for k, v in message.get("headers", [])
                           if k.lower() != b"set-cookie"
                           and k.lower().decode("latin-1") not in SECURITY_HEADERS]
                headers += [(k.encode(), v.encode()) for k, v in SECURITY_HEADERS.items()]
                message = {**message, "headers": headers}
            await send(message)
        await self.app(scope, receive, send_with)
```

Check: `curl -sI <base>/ | grep -i -E 'content-security|set-cookie'` shows the CSP and no cookie.

## 2. What the CSP means for the markup

`default-src 'self'` with no `'unsafe-inline'`:

- **No inline `<script>`** and no `onclick=`. All JS lives in one `site.js`, loaded with `defer`, wrapped in an IIFE with `"use strict"`, started on `DOMContentLoaded`.
- **No inline `style=""`** and no `<style>` blocks. Data-driven widths go in SVG attributes (`<rect width="63.6">` in `viewBox="0 0 100 h"`) or fixed classes (`.sk60`). SVG presentation attributes (`fill`, `stroke`, `width`) are not styles and are allowed.
- **No external hosts**: fonts self-hosted under `/static/fonts/`, no CDN, no Google Fonts, no analytics, no embeds (YouTube, Twitter, maps). Images and icons are inline SVG or files under `/static/`. Put a video on the paper's page, or link it.
- `fetch()` to the same origin only (`connect-src` falls back to `'self'`). If the demo must call another origin, add exactly that origin to `connect-src` and say why in a comment.

## 3. Cookies, logging, privacy

- No cookies, no `localStorage` of user input, no fingerprinting. State that is worth sharing goes in the URL (`/?q=…`, `?view=agent`, `?theme=dark`).
- Every fetch from the page uses `credentials: "omit"`.
- The footer says it: "No availability guarantee, no cookies, no tracking."
- Access log: keep route, status, duration and, if needed for budgets, a salted hash of the client; no IP addresses in clear text, and no query texts, which may hold personal data. Rate limits per client can run on the hash in memory.
- Outbound links: `rel="noopener nofollow noreferrer"`; with `referrer-policy: no-referrer` other sites learn nothing about the visit.
- `robots.txt` keeps crawlers away from query URLs and API routes ([pages.md](pages.md) section 5).

## 4. Caching and asset hashes

Link CSS and JS with a short content hash so browsers can cache them forever and still get a new version at once:

```python
def asset_version() -> str:
    """Short content hash of the CSS and JS; pages link ?v=<hash> so caches renew."""
    digest = hashlib.sha256()
    for name in ("site.css", "utilities.css", "site.js"):
        path = STATIC / name
        if path.exists():
            digest.update(path.read_bytes())
    return digest.hexdigest()[:10]

def cache_control(path: str, version: str | None) -> str:
    if path.endswith(".woff2"):
        return "public, max-age=604800"                 # fonts: one week
    if version and version == asset_version():
        return "public, max-age=31536000, immutable"    # hashed CSS/JS: one year
    return "public, max-age=3600"                       # anything else under /static
```

| Response | `cache-control` |
|---|---|
| HTML pages, markdown twins, `llms.txt` | `public, max-age=300` (plus `vary: Accept` on pages and twins) |
| Hashed CSS/JS (`?v=` matches) | `public, max-age=31536000, immutable` |
| Fonts | `public, max-age=604800` |
| Other static files | `public, max-age=3600` |
| Stream and API answers | `no-store` |

Static types: `.css` `text/css; charset=utf-8`, `.js` `text/javascript; charset=utf-8`, `.svg` `image/svg+xml`, `.woff2` `font/woff2`, `.txt` `text/plain; charset=utf-8`. Read static files into memory at start; a research site has a handful.

## 5. Starlette / FastAPI skeleton

```python
from starlette.applications import Starlette
from starlette.responses import Response, PlainTextResponse
from starlette.routing import Route

PAGES = {  # path -> (template, twin, title, nav label)
    "/": ("home.html", "/index.md", "<Project>", "Demo"),
    "/about": ("about.html", "/about.md", "About <Project>", "About"),
    "/api": ("api.html", "/api.md", "<Project> API", "API"),
}

def page_route(path, twin):
    async def page(request):
        if wants_markdown(request.headers.get("accept", "")):
            return markdown(path)
        view = "agent" if request.query_params.get("view") == "agent" else "human"
        return Response(render_html(path, view), media_type="text/html; charset=utf-8", headers={
            "cache-control": "public, max-age=300", "vary": "Accept",
            "link": f'<{twin}>; rel="alternate"; type="text/markdown"'})
    async def twin_page(request):
        return markdown(path)
    return [Route(path, page, methods=["GET", "HEAD"]), Route(twin, twin_page, methods=["GET", "HEAD"])]

routes = [r for p, (_, twin, _, _) in PAGES.items() for r in page_route(p, twin)]
routes += [Route("/llms.txt", llms), Route("/robots.txt", lambda r: PlainTextResponse(ROBOTS_TXT)),
           *static_routes(), Route("/api/v1/stream", stream)]
app = Headers(Starlette(routes=routes))
```

Run with `uvicorn module:app --proxy-headers`. Behind a reverse proxy, turn off response buffering for the stream route. With FastAPI, declare the same routes with `@app.get(...)` and wrap the app in `Headers` the same way. A static host (GitHub Pages, Netlify) works for a site without demo and without negotiation: write the twins as files and set the headers in the host's config if it allows.

Render pages once per (path, view, data version) and keep them in a small dict cache; they only change when the data does.

## 6. Templates and escaping

Templates are plain HTML files with `$name` placeholders (`string.Template`). Every value is HTML-escaped unless the code builds it as markup:

```python
def esc(value) -> str:
    return html.escape("" if value is None else str(value), quote=True)

def fill(name: str, values: dict, raw: dict | None = None) -> str:
    """templates/<name> with values HTML-escaped and raw inserted as markup."""
    text = (TEMPLATES / name).read_text(encoding="utf-8")
    merged = {k: esc(v) for k, v in values.items()}
    merged.update(raw or {})
    return Template(text).substitute(merged)
```

`substitute` (not `safe_substitute`) fails loudly on a missing value. A literal `$` in a template is `$$`. Markup built in Python (bar rows, header, option lists) escapes its own text parts with `esc()` and goes in through `raw`.
