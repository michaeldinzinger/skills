# Agent mode: switch, markdown twins, llms.txt

Use when the project has an API, an MCP server, a dataset or any interface that agents will call, or when the site should be easy for LLMs to read. A static project page without anything to call usually needs only `llms.txt` and the twins, not the switch.

The idea: every human page has a **markdown twin** with the same facts in plain text. Agents get the twin by URL, by content negotiation or from `llms.txt`. People can see what agents see through a small **Human / Agent switch** at the bottom of each page. The switch pattern follows saberzerhoudi.com.

## Contents

1. Markdown twins and what goes in them
2. Content negotiation and headers
3. llms.txt
4. Both views in one HTML document
5. The switch: markup, CSS, JS
6. The agent view: markup, CSS, rendering

## 1. Markdown twins

One twin per page: `/` → `/index.md`, `/about` → `/about.md`, `/api` → `/api.md`. Serve them as `text/markdown; charset=utf-8`.

Shape of a twin:

```markdown
# <Project>

> <One-paragraph summary: what it is, what it does, who runs it. This line is also the HTML meta description.>

Human page: [<Page name>](<absolute URL of the HTML page>)
Other pages: [API](<base>/api.md), [About](<base>/about.md)

## <Section>

<Plain sentences, endpoints, commands. Code goes in as bare lines, no fences needed.>
```

Rules:

- Build the twin and the HTML page from the same data (the same numbers, the same limits), so they never drift. The simplest way: one Python function per page returns the markdown; the HTML template gets the same values.
- Take the HTML `<meta name="description">` from the twin's first `> ` line.
- Links are absolute when the public base URL is known (from an environment variable), else relative.
- Facts only: what it does, how to call it, limits, licences, how to cite. Leave out layout text ("Click here", "See the chart").

## 2. Negotiation and headers

The HTML route also answers with the twin when the client prefers markdown:

```python
def wants_markdown(accept: str) -> bool:
    """True if Accept prefers text/markdown to text/html (q-values; ties go to HTML)."""
    best = {"text/markdown": -1.0, "text/html": -1.0}
    for part in (accept or "").split(","):
        bits = [b.strip() for b in part.split(";")]
        kind = bits[0].lower()
        q = 1.0
        for b in bits[1:]:
            if b.lower().startswith("q="):
                try:
                    q = float(b[2:])
                except ValueError:
                    q = 0.0
        if kind in best:
            best[kind] = max(best[kind], q)
        elif kind in ("text/*", "*/*"):
            best["text/html"] = max(best["text/html"], q * 0.999)  # wildcards: HTML is the default
    return best["text/markdown"] > 0 and best["text/markdown"] > best["text/html"]
```

Headers on every HTML page and every twin:

| Response | Headers |
|---|---|
| HTML page | `content-type: text/html; charset=utf-8`, `cache-control: public, max-age=300`, `vary: Accept`, `link: </about.md>; rel="alternate"; type="text/markdown"` |
| Twin (`/x.md` or negotiated) | `content-type: text/markdown; charset=utf-8`, `cache-control: public, max-age=300`, `vary: Accept` |
| `/llms.txt` | `content-type: text/plain; charset=utf-8`, `cache-control: public, max-age=300` |

In `<head>`: `<link rel="alternate" type="text/markdown" href="/about.md" title="Markdown for agents">`.

Test: `curl -sH 'Accept: text/markdown' <base>/about` returns markdown; `curl -sH 'Accept: text/html,*/*' <base>/about` returns HTML; a browser gets HTML.

## 3. llms.txt

`/llms.txt` follows the llmstxt.org shape: H1, a `> ` summary, then sections of link lists. Link to the twins, never to HTML pages.

```markdown
# <Project>

> <What it does, in one or two sentences. Who runs it. Access terms, e.g. "No account, no token; budgets per client apply.">

## Pages (markdown)

- [Home](<base>/index.md): what the service does, how to call it in short
- [API](<base>/api.md): endpoints, parameters, events, limits
- [About](<base>/about.md): method, numbers, data and code links

## <Interface, e.g. REST>

- [GET /api/v1/<x>](<base>/api/v1/<x>): ?q=&k=, <what comes back>
```

Add `## MCP`, `## Data` or `## Paper` sections when the project has them. Keep the file under about 30 lines.

## 4. Both views in one HTML document

The server renders both views into every page. `<html data-view="human">` (or `"agent"` when the URL has `?view=agent`) decides which one shows; the switch flips the attribute without a reload. So the agent view works without JavaScript (by URL), and the switch is instant with it.

```html
<html lang="en" data-view="$view">
…
$header                          <!-- shared by both views; on a dark-hero page give the agent view its own plain header with class agent-only -->
<main class="human-only">…</main>
<main class="agent-only">…agent block, section 6…</main>
<footer class="ftr">…</footer>
<div class="vs" id="vs">…switch…</div>
```

```css
[data-view="agent"] .human-only{display:none!important}
[data-view="human"] .agent-only{display:none!important}
[data-view="agent"] .waves{display:none}
[data-view="agent"] body{background:var(--surface)}
```

Choose `?view=agent` (a query parameter on the same path), not separate `/agent/...` paths: one URL per page, shared links keep their view, caches key on the full URL.

## 5. The switch

A pill fixed at the bottom centre with a sliding thumb. It hides itself after a short time and leaves a small handle (30 × 10 px) that brings it back.

```html
<div class="vs" id="vs">
  <nav aria-label="View"><span class="thumb" aria-hidden="true"></span><a data-view="human" href="/about" aria-current="page">Human</a><a data-view="agent" href="/about?view=agent">Agent</a></nav>
  <button class="handle" type="button" aria-label="Show the human/agent switch"></button>
</div>
```

The server sets `aria-current="page"` on the link of the current view.

```css
.vs{position:fixed;bottom:0;left:50%;transform:translateX(-50%);padding:0 1.5rem calc(1.5rem + env(safe-area-inset-bottom));z-index:50}
.vs nav{position:relative;display:grid;grid-template-columns:1fr 1fr;border-radius:9999px;background:var(--switch-bg);padding:3px;
  box-shadow:inset 0 1px 0 rgba(255,255,255,.08),0 8px 24px rgba(15,23,42,.22);transition:transform .45s cubic-bezier(.32,.72,0,1),opacity .3s ease}
.vs .thumb{position:absolute;top:3px;bottom:3px;left:3px;width:calc(50% - 3px);border-radius:9999px;background:var(--switch-thumb);
  transition:transform .3s cubic-bezier(.32,.72,0,1)}
[data-view="agent"] .vs .thumb{transform:translateX(100%)}
.vs nav a{position:relative;display:grid;place-items:center;height:1.75rem;padding:0 1rem;font-size:10px;font-weight:700;text-transform:uppercase;
  letter-spacing:1px;color:color-mix(in srgb,var(--switch-thumb) 55%,transparent);transition:color .3s ease;white-space:nowrap}
.vs nav a:hover{text-decoration:none;color:var(--switch-thumb)}
.vs nav a[aria-current="page"]{color:var(--switch-on)}
.vs .handle{position:absolute;left:50%;bottom:calc(.75rem + env(safe-area-inset-bottom));transform:translateX(-50%);width:30px;height:10px;border-radius:9999px;
  background:var(--switch-bg);opacity:0;transition:opacity .3s ease;border:0;padding:0;cursor:pointer;overflow:hidden}
.vs .handle::after{content:"";position:absolute;top:2px;bottom:2px;left:2px;width:12px;border-radius:9999px;background:var(--switch-thumb);transition:transform .3s cubic-bezier(.32,.72,0,1)}
[data-view="agent"] .vs .handle::after{transform:translateX(14px)}
.vs.hide nav{transform:translateY(calc(100% + 2rem));opacity:0;pointer-events:none}
.vs.hide .handle{opacity:1}
```

The tokens `--switch-bg`, `--switch-thumb`, `--switch-on` are in [tokens.md](tokens.md). Add `.vs nav,.vs .thumb,.vs .handle::after` to the reduced-motion rule. The footer's bottom padding (6rem) keeps the switch from covering the last line.

JS (inside the site's one IIFE; `root = document.documentElement`, `params = new URLSearchParams(location.search)`):

```js
function hrefFor(view) {
  var p = new URLSearchParams(location.search);
  if (view === "agent") p.set("view", "agent"); else p.delete("view");
  var s = p.toString();
  return location.pathname + (s ? "?" + s : "") + location.hash;
}
function updateSwitchLinks() {
  var view = root.getAttribute("data-view");
  document.querySelectorAll(".vs nav a").forEach(function (a) {
    a.setAttribute("href", hrefFor(a.dataset.view));
    if (a.dataset.view === view) a.setAttribute("aria-current", "page"); else a.removeAttribute("aria-current");
  });
}
function setView(view) {
  root.setAttribute("data-view", view);
  history.replaceState(null, "", hrefFor(view));
  updateSwitchLinks();
}
function initSwitch() {
  var wrap = document.getElementById("vs");
  if (!wrap) return;
  var timer = null;
  var still = params.get("still") === "1";          // ?still=1 keeps it visible (screenshots, demos)
  function show() { clearTimeout(timer); wrap.classList.remove("hide"); }
  function later(ms) {
    clearTimeout(timer);
    if (still) return;
    timer = setTimeout(function () { wrap.classList.add("hide"); }, ms);
  }
  wrap.querySelectorAll("nav a").forEach(function (a) {
    a.addEventListener("click", function (e) { e.preventDefault(); setView(a.dataset.view); later(3000); });
  });
  // Auto-hide: 2500 ms after load, 700 ms after the pointer leaves, 1500 ms after focus leaves.
  wrap.addEventListener("mouseenter", show);
  wrap.addEventListener("mouseleave", function () { later(700); });
  wrap.addEventListener("focusin", show);
  wrap.addEventListener("focusout", function () { later(1500); });
  wrap.querySelector(".handle").addEventListener("click", function () { show(); later(3000); });
  updateSwitchLinks();
  later(2500);
}
```

Any other code that rewrites the URL (for example the demo writing `/?q=…`) keeps `view=agent` when the agent view is on and calls `updateSwitchLinks()` afterwards.

## 6. The agent view

The agent view shows the page's twin as monospace text with two small touches: headings bold, link targets grey. A top bar links the raw `.md` and offers "Copy page".

```html
<main class="agent-only"><div class="agent-wrap">
  <div class="agent-bar"><a href="/about.md">/about.md</a><button type="button" data-copy="agent-page" data-status="copy-st">Copy page</button><span id="copy-st" aria-live="polite"></span></div>
  <div id="agent-page"><pre id="agent-md">…markdown_pre(twin)…</pre></div>
</div></main>
```

```css
.agent-wrap{max-width:72ch;margin:0 auto;padding:1.5rem 1rem 7rem;font-family:var(--mono);font-size:13px;line-height:1.5;color:var(--text-primary)}
.agent-bar{display:flex;justify-content:flex-end;gap:1rem;align-items:center;margin-bottom:1rem;font-size:12px}
.agent-bar a,.agent-bar button{color:var(--text-secondary);background:none;border:0;font:inherit;cursor:pointer;padding:0;text-decoration:underline;text-underline-offset:3px}
#agent-md{white-space:pre-wrap;overflow-wrap:anywhere;margin:0;font:inherit}
#agent-md .h{font-weight:600}
#agent-md .u{color:var(--text-muted)}
```

Server-side rendering of the twin into the `<pre>` (escape first, then add the two spans):

```python
_MD_LINK = re.compile(r"\]\(([^)\s]+)\)")

def markdown_pre(md: str) -> str:
    """Markdown text as <pre> content: headings bold, link targets grey, nothing else."""
    out = []
    for line in md.split("\n"):
        h = html.escape(line, quote=False)
        if re.match(r"#{1,6} ", line):
            out.append(f'<span class="h">{h}</span>')
            continue
        out.append(_MD_LINK.sub(r'](<span class="u">\1</span>)', h))
    return "\n".join(out)
```

"Copy page" uses the shared copy handler ([components.md](components.md) section 10): it copies the `textContent` of `#agent-page`, so the clipboard gets plain markdown. On a page with a live demo, the agent view also mirrors the raw stream ([live-demo.md](live-demo.md) section 5).
