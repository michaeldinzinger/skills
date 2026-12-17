# Components

Markup and CSS for every building block of the look. Tokens come from [tokens.md](tokens.md). Class names are a suggestion; keep them consistent within one site. Text in the snippets is placeholder: replace every `<...>` with the project's own words.

The CSP forbids inline `style` attributes (see [serving.md](serving.md)). Every data-driven width is therefore an SVG attribute (`<rect width="63.6">` in a `viewBox="0 0 100 h"`) or a fixed class (`.sk60{width:60%}`), never `style="width:…"`.

## Contents

1. Page shell (layout file)
2. Header and nav, logo, favicon
3. Footer and legal line
4. Hero with pill input, buttons, chips, pills, tags, tooltip
5. Cards, notice, panels
6. Stat tiles, big number with meter
7. Bar charts in pure CSS/SVG
8. Step cards and the "how it works" overview
9. Diagrams (inline SVG)
10. Code blocks with copy button, inline code
11. Dark hero with wave (API page), alternating sections, tool cards, endpoint lines, tables, warning box
12. Status badges, skeletons, message box

## 1. Page shell

One layout file wraps every page. The server fills `$title`, `$description`, `$twin` (the markdown twin URL), `$view` (`human` or `agent`), `$v` (asset hash for cache busting), `$body`, `$agent`, `$path`.

```html
<!doctype html>
<html lang="en" data-view="$view">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>$title</title>
<meta name="description" content="$description">
<link rel="alternate" type="text/markdown" href="$twin" title="Markdown for agents">
<link rel="preload" href="/static/fonts/inter-latin-400-normal.woff2" as="font" type="font/woff2" crossorigin>
<link rel="icon" type="image/svg+xml" href="/static/favicon.svg">
<link rel="stylesheet" href="/static/site.css?v=$v">
<link rel="stylesheet" href="/static/utilities.css?v=$v">
<script src="/static/site.js?v=$v" defer></script>
</head>
<body>
<div class="waves" aria-hidden="true">…three wave paths, tokens.md section 4…</div>
$body      <!-- human view: <main class="human-only"> … -->
$agent     <!-- agent view: <main class="agent-only"> …, agent-mode.md -->
<footer class="ftr"><p>…</p></footer>
<div class="vs" id="vs">…human/agent switch, agent-mode.md…</div>
</body>
</html>
```

Without the agent mode, drop `data-view`, `$agent`, the alternate link and the switch.

## 2. Header and nav

Variant "bar": transparent over the waves, logo left, three or four text links right; on phones a `<details>` menu.

```html
<header class="hdr">
  <a class="logo" href="/" aria-label="<Project> home"><svg width="28" height="28" viewBox="0 0 28 28" aria-hidden="true">…mark…</svg><span><First><b><Second></b></span></a>
  <nav class="nav" aria-label="Main">
    <a class="desk" href="/" aria-current="page">Demo</a><a class="desk" href="/about">About</a><a class="desk" href="/api">API</a>
    <details><summary aria-label="Menu"><svg width="20" height="20" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.8" aria-hidden="true"><path stroke-linecap="round" d="M4 6h16M4 12h16M4 18h16"/></svg></summary>
      <div class="menu"><a href="/">Demo</a><a href="/about">About</a><a href="/api">API</a></div></details>
  </nav>
</header>
```

```css
.hdr{position:relative;display:flex;align-items:center;justify-content:space-between;padding:1.25rem 2rem}
@media (min-width:1024px){.hdr{padding:1.25rem 3rem}}
.logo{display:inline-flex;align-items:center;gap:.55rem;color:var(--text-primary);font-weight:600;letter-spacing:-.01em;font-size:1.05rem}
.logo:hover{text-decoration:none}
.logo svg{flex:none}
.logo b{font-weight:600;color:var(--primary-600)}  /* dark: --primary-300 */
.nav{display:flex;align-items:center;gap:.75rem}
@media (min-width:768px){.nav{gap:2rem}}
.nav a{font-size:.875rem;font-weight:500;color:var(--text-secondary)}
.nav a:hover{color:var(--text-primary);text-decoration:none}
.nav a[aria-current="page"]{color:var(--text-primary)}
.nav .desk{display:none}
@media (min-width:640px){.nav .desk{display:inline}.nav details{display:none}}
.nav details{position:relative}
.nav summary{list-style:none;cursor:pointer;display:grid;place-items:center;width:2.25rem;height:2.25rem;border-radius:.5rem;color:var(--text-secondary)}
.nav summary::-webkit-details-marker{display:none}
.nav details[open] .menu{display:flex}
.menu{display:none;position:absolute;right:0;top:2.6rem;flex-direction:column;min-width:10rem;padding:.4rem;background:var(--surface);
  border:1px solid var(--surface-border);border-radius:.75rem;box-shadow:0 4px 12px rgba(0,0,0,.05);z-index:20}
.menu a{padding:.5rem .75rem;border-radius:.5rem}
.menu a:hover{background:var(--surface-secondary)}
```

**Logo**: the wordmark is the project name split in two, the second part in `<b>` (primary-600). The mark is a 28px inline SVG drawn from simple shapes in three tokens: a stroke in `var(--primary-600)`, one small core in `var(--accent-500)`, small dots in `var(--primary-400)`. On the dark API hero the same mark uses `#fff`, `#6dc5b8` and `#b9cde3`. Draw a mark that fits the project (a lens for search, nodes for a graph, a page for a corpus); keep it to stroke width 2.2-2.4 and at most six shapes.

**Favicon**: `static/favicon.svg`, viewBox 32, one or two shapes in `#355f8e`, same motif as the mark. Example (search lens): `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32"><circle cx="13" cy="13" r="8.5" fill="none" stroke="#355f8e" stroke-width="3.5"/><path d="M19.5 19.5 L28 28" stroke="#355f8e" stroke-width="4" stroke-linecap="round"/></svg>`.

## 3. Footer and legal line

The footer is one centred paragraph in small tertiary text: what the service is, who runs it, the promises (no availability guarantee, no cookies, no tracking), then links separated by ` · `.

```html
<footer class="ftr"><p><Project> is a research service of <unit>, <institution>. <one sentence on what it does and its politeness>. No availability guarantee, no cookies, no tracking. <a href="/about">About</a> · <a href="/api">API</a> · <a href="/llms.txt">llms.txt</a></p></footer>
```

```css
.ftr{padding:2rem 1rem 6rem;text-align:center}   /* 6rem bottom: room for the switch */
.ftr p{font-size:.75rem;color:var(--text-tertiary);line-height:1.625;max-width:56rem;margin:0 auto}
.ftr a{color:var(--text-link)}
```

The legal line is the last element of the About page: name of the responsible person, unit, institution, postal address. No e-mail address on the page unless the project owner gives one for that purpose.

```html
<p class="legal"><Name>, <Unit>, <Institution>, <Street>, <Postcode City>, <Country></p>
```
```css
.legal{margin-top:3.5rem;padding-top:1.25rem;border-top:1px solid var(--surface-border);font-size:.8125rem;color:var(--text-secondary)}
```

## 4. Hero, input, buttons, chips

Home hero: a centred `max-w-3xl` column, `min-height:44vh`, h1 + one-line lede + the main control.

```html
<section class="hero flex flex-col items-center justify-center px-4 pt-6 pb-10">
  <div class="w-full max-w-3xl flex flex-col items-center gap-7">
    <div class="text-center">
      <h1 class="m-0 text-3xl md:text-4xl font-bold tracking-tight"><Short promise, 3-6 words></h1>
      <p class="c-sec text-base mt-3 mb-0"><One sentence: what happens when you use it.></p>
    </div>
    <form id="qform" class="w-full flex flex-col items-center gap-5" role="search" action="/" method="get">
      <div class="sbw w-full"><div class="sbi">
        <svg width="20" height="20" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/></svg>
        <label for="q" class="sr-only"><Input label></label>
        <input id="q" name="q" autocomplete="off" maxlength="300" placeholder="<Describe what …>">
        <button class="btn btn-primary go" type="submit"><Verb></button>
      </div></div>
      <div class="flex flex-wrap justify-center gap-2" role="group" aria-label="Options">
        <label class="chip chip-active"><span class="sr-only"><Option></span><select name="k">…</select><svg width="12" height="12" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M6 9l6 6 6-6"/></svg></label>
      </div>
    </form>
    <noscript><p class="notice text-sm c-sec m-0">The live demo needs JavaScript. Without it, use the <a href="/api">API</a>.</p></noscript>
  </div>
</section>
```

```css
.hero{min-height:44vh}
/* pill input with gradient ring */
.sbw{position:relative;border-radius:9999px;padding:3px;background:var(--surface-border);
  box-shadow:0 6px 16px #355f8e0f,0 2px 4px #355f8e0a;transition:transform .2s ease,box-shadow .2s ease;width:100%}
.sbw::before{content:"";position:absolute;inset:0;border-radius:inherit;opacity:0;transition:opacity .2s ease;
  background:linear-gradient(135deg,#355f8e4d,#6dc5b84d)}
.sbw:hover{transform:translateY(-1px)}
.sbw:hover::before{opacity:1}
.sbw:focus-within::before{opacity:1;background:linear-gradient(135deg,#355f8e80,#355f8e)}
.sbw:focus-within{box-shadow:0 6px 16px #355f8e0f,0 2px 4px #355f8e0a,0 0 0 3px #355f8e1a}
.sbw.is-typing{animation:pulse-glow 1.6s ease-in-out infinite}
@keyframes pulse-glow{0%,100%{box-shadow:0 6px 16px #355f8e0f,0 0 0 3px #355f8e1a}50%{box-shadow:0 6px 16px #355f8e1f,0 0 0 6px #6dc5b81f}}
.sbi{position:relative;display:flex;align-items:center;background:var(--surface);border-radius:9999px}
.sbi>svg{flex:none;margin:0 .5rem 0 1rem;color:var(--primary-500)}
.sbi input{flex:1;min-width:0;padding:.75rem 0;font:inherit;font-size:1rem;color:var(--text-primary);background:transparent;border:0;outline:0}
.sbi input::placeholder{color:var(--text-tertiary)}
.sbi .go{margin:.3rem;border-radius:9999px}

.btn{display:inline-flex;align-items:center;gap:.4rem;border-radius:.5rem;padding:.5rem 1rem;font:inherit;font-size:.875rem;font-weight:500;cursor:pointer;border:1px solid transparent;white-space:nowrap}
.btn:hover{text-decoration:none}
.btn-primary{background:var(--btn);color:#fff}
.btn-primary:hover{background:var(--btn-hover)}
.btn-secondary{background:var(--surface);color:var(--text-primary);border-color:var(--surface-border)}
.btn-secondary:hover{background:var(--surface-secondary)}

/* chips: filters, here wrapping a native <select> */
.chip{display:inline-flex;align-items:center;gap:.35rem;border-radius:9999px;border:1px solid var(--surface-border);
  padding:.375rem .75rem;font-size:.875rem;color:var(--text-secondary);background:var(--surface);white-space:nowrap}
.chip-active{border-color:var(--primary-200);background:var(--primary-50);color:var(--primary-700)}
.chip select{appearance:none;-webkit-appearance:none;border:0;background:transparent;font:inherit;color:inherit;padding:0;margin:0;cursor:pointer;max-width:13rem;text-overflow:ellipsis}
.chip select:focus{outline:0}
.chip:focus-within{outline:2px solid var(--primary-500);outline-offset:2px}
.chip svg{flex:none;pointer-events:none}
.chip option{color:var(--text-primary);background:var(--surface)}

/* pills: small read-only labels; tags: amber "new"/"beta" markers */
.pill{display:inline-flex;align-items:center;gap:.35rem;padding:.25rem .625rem;border-radius:9999px;background:var(--card);
  border:1px solid var(--surface-border);font-size:.75rem;color:var(--text-secondary)}
.tag{display:inline-block;padding:.05rem .45rem;border-radius:9999px;font-size:.6875rem;font-weight:500;letter-spacing:.01em;
  background:var(--amber-50);border:1px solid var(--amber-200);color:var(--amber-700);vertical-align:1px}

/* tooltip on hover: <span class="tip" data-tip="score of the ranker">0.912</span> */
.tip{position:relative}
.tip[data-tip]:hover::after{content:attr(data-tip);position:absolute;left:50%;bottom:calc(100% + 6px);transform:translateX(-50%);
  background:#1a2f47;color:#fff;border-radius:6px;font-size:11px;padding:.3rem .5rem;white-space:nowrap;z-index:30}
```

If the project's main control is not a text query (an upload, a choice of example, a "run" button), keep the hero and the pill shape and put the control inside `.sbi`.

## 5. Cards, notice, panels

```css
.card{padding:1.5rem;border-radius:.75rem;background:var(--card);border:1px solid var(--surface-border);
  -webkit-backdrop-filter:blur(4px);backdrop-filter:blur(4px)}
.notice{background:var(--surface);border:1px solid var(--surface-border);border-radius:1rem;box-shadow:0 1px 2px rgba(0,0,0,.05);padding:1.25rem}
@media (min-width:768px){.notice{padding:1.5rem}}
/* two panels side by side inside a card, e.g. "baseline vs. our approach" */
.vs-grid{display:grid;gap:1rem}
@media (min-width:768px){.vs-grid{grid-template-columns:1fr 1fr}}
.panel h3{margin:0 0 .25rem;font-size:.9375rem;font-weight:600}
.panel .lede{margin:0 0 .75rem;font-size:.8125rem;color:var(--text-secondary)}
.src{font-size:.75rem;color:var(--text-tertiary);margin-top:.75rem;line-height:1.6}  /* source / caption line under a figure */
.src code{font-size:.6875rem}
```

Every figure or number block ends with a `.src` line that says what was measured, on what sample, and the main caveat.

## 6. Stat tiles and big number

Stat tiles: two or three cards in a row, each one number and one sentence.

```html
<section class="sec stats" aria-label="Key numbers">
  <div class="card stat"><b>7,941,993</b><span>websites declare … (example)</span></div>
  <div class="card stat"><b>0.669</b><span>nDCG@10 of … on 583 judged needs. (example)</span></div>
</section>
```
```css
.stats{display:grid;gap:1rem}
@media (min-width:768px){.stats{grid-template-columns:repeat(3,1fr)}.stats.stats2{grid-template-columns:repeat(2,1fr)}}
.stat b{display:block;font-size:1.5rem;font-weight:700;letter-spacing:-.02em;color:var(--text-primary);font-variant-numeric:tabular-nums}
.stat span{font-size:.8125rem;color:var(--text-secondary);line-height:1.5}
```

Big number with a meter and confidence interval (the headline result of the project, inside the first card):

```html
<div class="mt-6 pt-5 bd-t grid gap-4 md:grid-cols-[auto_1fr] items-center">
  <div class="big">64%</div>
  <div>
    <p class="m-0 text-sm c-pri font-medium"><what the share means, one sentence></p>
    <div class="meter-wrap mt-3" role="img" aria-label="Mean 0.636, 95% confidence interval 0.559 to 0.714">
      <svg class="meter" viewBox="0 0 100 14" preserveAspectRatio="none" aria-hidden="true">
        <rect class="fill" width="63.6" height="14"/><rect class="ci" x="55.9" width="15.5" height="14"/></svg></div>
    <div class="legend"><span>0%</span><span>mean 63.6%, 95% CI 55.9–71.4%</span><span>100%</span></div>
  </div>
</div>
```
```css
.big{font-size:3rem;font-weight:800;letter-spacing:-.03em;line-height:1;color:var(--primary-600)}  /* dark: --primary-300 */
.meter-wrap{border-radius:9999px;border:1px solid var(--surface-border);overflow:hidden;background:var(--surface-tertiary);line-height:0}
.meter{display:block;width:100%;height:14px}
.meter .fill{fill:var(--primary-500)}
.meter .ci{fill:rgba(255,255,255,.4)}
.legend{display:flex;justify-content:space-between;gap:.5rem;font-size:.75rem;color:var(--text-tertiary);margin-top:.35rem;font-variant-numeric:tabular-nums}
```

## 7. Bar charts

Horizontal bars, one row per item: label, track, value. The track is an SVG with `viewBox="0 0 100 12"` so the bar width is a number from 0 to 100. Highlight the project's own method with `.hi` (darker blue); all other bars are primary-400. The container is `role="img"` with an `aria-label` that lists every value.

```html
<div class="card mt-4">
  <div class="bars" role="img" aria-label="nDCG@10: Ours 0.669, Baseline A 0.503, Baseline B 0.276">
    <div class="bar hi"><span class="lab">Ours</span><span class="track"><svg viewBox="0 0 100 12" preserveAspectRatio="none" aria-hidden="true"><rect width="66.9" height="12"/></svg></span><span class="val">0.669<small>.650–.689</small></span></div>
    <div class="bar"><span class="lab">Baseline A</span><span class="track"><svg viewBox="0 0 100 12" preserveAspectRatio="none" aria-hidden="true"><rect width="50.3" height="12"/></svg></span><span class="val">0.503</span></div>
  </div>
  <p class="src mb-0"><metric> over all <n> <items>, axis from 0 to 1.</p>
</div>
```
```css
.bars{display:grid;gap:.6rem}
.bar{display:grid;grid-template-columns:minmax(0,12rem) minmax(0,1fr) 4.5rem;gap:.75rem;align-items:center;font-size:.8125rem}
@media (max-width:600px){.bar{grid-template-columns:minmax(0,1fr) 4.5rem}.bar .track{grid-column:1/3;order:3}}
.bar .lab{color:var(--text-secondary)}
.bar .track{display:block;height:12px;border-radius:9999px;background:var(--surface-tertiary);overflow:hidden;line-height:0}
.bar .track svg{display:block;width:100%;height:12px}
.bar .track rect{fill:var(--primary-400)}
.bar.hi .track rect{fill:var(--primary-600)}
.bar .val{text-align:right;font-variant-numeric:tabular-nums;color:var(--text-primary);font-weight:500}
.bar .val small{display:block;font-weight:400;font-size:.6875rem;color:var(--text-tertiary)}
```

Funnels (counts over several orders of magnitude) use the same rows with width `100 * log10(n) / log10(n_max)`, and the `.src` line says the scale is logarithmic. Generate the rows on the server from the project's result files; never type numbers into the template.

## 8. Steps and overview

"How it works" on the About page: three numbered cards, each with a short example in mono.

```html
<section class="sec" aria-labelledby="how-h">
  <h2 id="how-h">How it works</h2>
  <p><two sentences></p>
  <div class="steps mt-5">
    <div class="card"><span class="n">1</span><h3><Step></h3><p class="c-sec"><one sentence></p><code><concrete example, <i>{placeholder}</i> in accent></code></div>
    …
  </div>
</section>
```
```css
.sec{margin-top:3.5rem}
.sec h2{font-size:1.25rem;font-weight:600;margin:0 0 .5rem;color:var(--text-primary)}
.sec p{color:var(--text-secondary);line-height:1.7;margin:.5rem 0}
.steps{display:grid;gap:1rem}
@media (min-width:768px){.steps{grid-template-columns:repeat(3,1fr)}}
.steps .n{display:inline-grid;place-items:center;width:1.5rem;height:1.5rem;border-radius:9999px;background:var(--primary-600);color:#fff;font-size:.75rem;font-weight:600}
.steps h3{font-size:.9375rem;margin:.6rem 0 .3rem;font-weight:600}
.steps p{font-size:.8125rem;margin:0}
.steps code{display:block;margin-top:.6rem;font-size:.6875rem;color:var(--text-secondary);overflow-wrap:anywhere}
.steps code i{font-style:normal;color:var(--accent);background:var(--accent-100);border-radius:.25rem;padding:0 .15rem}
```

Home-page overview before the first use of the demo: a horizontal row of step cards with icon tiles and arrows (vertical on phones). The first card is the current step (`.here`).

```html
<section class="ovw max-w-5xl mx-auto px-4 pb-16" aria-labelledby="ovw-h">
  <h2 id="ovw-h" class="ovw-h">How it works</h2>
  <ol class="ovw-steps">
    <li class="ovw-step here" aria-current="step"><span class="ovw-ic" aria-hidden="true"><svg width="22" height="22" …stroke-width="1.8">…</svg></span>
      <div><div class="ovw-t"><span class="ovw-n"><Input></span><span class="sr-only">(current step)</span></div><p><one sentence></p></div></li>
    <li class="ovw-arrow" aria-hidden="true"><svg width="20" height="20" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg></li>
    <li class="ovw-step"><span class="ovw-ic" aria-hidden="true">…</span><div><div class="ovw-t"><span class="n">1</span><span class="ovw-n"><Step 1></span></div><p>…</p></div></li>
    …
  </ol>
  <p class="ovw-more"><a href="/about#how-h">More in About</a></p>
</section>
```
```css
.ovw-h{margin:0 0 .875rem;text-align:center;font-size:.75rem;font-weight:600;letter-spacing:.08em;text-transform:uppercase;color:var(--text-secondary)}
.ovw-steps{list-style:none;margin:0;padding:0;display:grid;gap:.5rem;justify-items:stretch}
@media (min-width:760px){.ovw-steps{grid-template-columns:minmax(0,1fr) auto minmax(0,1fr) auto minmax(0,1fr);align-items:stretch;gap:.5rem}}
.ovw-step{display:flex;gap:.75rem;align-items:flex-start;padding:1rem;border-radius:.75rem;background:var(--card);border:1px solid var(--surface-border);
  -webkit-backdrop-filter:blur(4px);backdrop-filter:blur(4px);min-width:0}
.ovw-step p{margin:.2rem 0 0;font-size:.8125rem;line-height:1.5;color:var(--text-secondary)}
.ovw-ic{flex:none;display:grid;place-items:center;width:2.5rem;height:2.5rem;border-radius:.625rem;background:var(--primary-50);color:var(--primary-600);border:1px solid var(--primary-100)}  /* dark: color --primary-300 */
.ovw-t{display:flex;align-items:center;flex-wrap:wrap;gap:.45rem}
.ovw-t .n{display:inline-grid;place-items:center;width:1.25rem;height:1.25rem;border-radius:9999px;background:var(--primary-600);color:#fff;font-size:.6875rem;font-weight:600;flex:none}
.ovw-n{font-size:.9375rem;font-weight:600;color:var(--text-primary)}
.ovw-step.here{background:var(--surface);border-color:var(--primary-300);box-shadow:0 0 0 3px var(--primary-100)}
.ovw-step.here .ovw-ic{background:var(--primary-600);color:#fff;border-color:var(--primary-600)}
.ovw-arrow{display:grid;place-items:center;color:var(--text-tertiary)}
.ovw-arrow svg{transform:rotate(90deg)}
@media (min-width:760px){.ovw-arrow svg{transform:none}}
.ovw-more{margin:.875rem 0 0;text-align:center;font-size:.8125rem}
```

The grid template has one column per step and one `auto` column per arrow; adjust it to the step count. Icons are outline SVGs at stroke width 1.8 in Heroicons style, drawn inline.

## 9. Diagrams

A side-by-side "baseline vs. ours" figure is two `.panel`s in a `.vs-grid`, each an inline SVG (`viewBox="0 0 320 170"`, `class="dia"`, `role="img"`, an `aria-label` that tells the whole picture). Shapes take classes, never hard-coded colours, so dark mode works:

```css
.dia{width:100%;height:auto;display:block}
.dia text{font-family:var(--sans);font-size:12px;fill:var(--text-secondary)}
.dia .strong{fill:var(--text-primary);font-weight:600}
.dia .box{fill:var(--surface);stroke:var(--surface-border)}      /* neutral node */
.dia .boxp{fill:var(--primary-50);stroke:var(--primary-200)}     /* the system or the baseline engine */
.dia .boxa{fill:var(--accent-50);stroke:var(--accent-500)}       /* the many targets, the novelty */
.dia .ln{stroke:var(--primary-300);stroke-width:1.5;fill:none}
.dia .lna{stroke:var(--accent-500);stroke-width:1.5;fill:none}  /* fan-out curves: "M164 83 C180 83 180 22 200 22" */
.dia .dim{fill:var(--text-tertiary)}
.dia .r3{fill:var(--primary-300)}.dia .r2{fill:var(--primary-200)}  /* result-list stripes, 6px high, rx 3 */
```

Nodes are rounded rects (`rx` 8-18), labels centred with `text-anchor="middle"`. Keep text at 12px and at least 8px inside a box; check at 360 px width that labels stay readable.

## 10. Code blocks

Dark slate on every theme. A copy button sits in a reserved top band so it never covers a long line on a phone.

```html
<div class="codebox"><pre class="code" id="c-ep"><span class="c"># comment</span>
<span class="k">curl</span> <span class="s">'https://<host>/api/v1/…'</span></pre><button class="copy" type="button" data-copy="c-ep">Copy</button></div>
```
```css
.code{position:relative;background:var(--code-bg);color:var(--code-fg);border-radius:.5rem;padding:1rem;font-size:.75rem;
  line-height:1.6;overflow-x:auto;margin:0;white-space:pre}
.code .k{color:#8bafc9}.code .s{color:#9ee2c8}.code .c{color:#7f8ea3}   /* keyword / string / comment */
.copy{position:absolute;top:.5rem;right:.5rem;font:inherit;font-family:var(--sans);font-size:.6875rem;padding:.2rem .5rem;border-radius:.375rem;
  background:rgba(255,255,255,.08);color:#cbd5e1;border:1px solid rgba(255,255,255,.15);cursor:pointer}
.copy:hover{background:rgba(255,255,255,.16)}
.codebox{position:relative;min-width:0}
.codebox .code{padding-top:2.25rem}
.codebox .copy{top:.45rem;right:.5rem;z-index:1}
.ic{font-family:var(--mono);font-size:.8125em;background:var(--surface-tertiary);border:1px solid var(--surface-border);border-radius:.3rem;padding:.05rem .3rem;overflow-wrap:anywhere}
```

Copy behaviour (in `site.js`): `[data-copy]` names the id whose `textContent` is copied; the button label turns to "Copied" for 1.5 s; with `data-status="<id>"` the message goes to that `aria-live` element instead (1.8 s). Use `navigator.clipboard.writeText` only when `window.isSecureContext`, else show "Copy failed".

## 11. API-page parts

Dark hero with a two-layer wave at the bottom; the header sits inside it in white.

```html
<section class="dev-hero top">
  <header class="hdr">…logo in white variant…</header>
  <span class="badge"><i aria-hidden="true"></i><Protocols> · no account, no token</span>
  <h1><Capability> for your agent</h1>
  <p><Two sentences: what the API offers and how to call it.></p>
  <div class="flex flex-wrap justify-center gap-3 mt-7"><a class="hbtn solid" href="#first">Primary path</a><a class="hbtn" href="#second">Secondary path</a></div>
  <svg class="dev-wave" viewBox="0 0 1440 120" preserveAspectRatio="none" aria-hidden="true">
    <path class="a" d="M0,60 C240,120 480,0 720,60 C960,120 1200,0 1440,60 L1440,120 L0,120 Z"/>
    <path class="b" d="M0,80 C360,20 720,110 1080,50 C1260,25 1360,60 1440,80 L1440,120 L0,120 Z"/></svg>
</section>
```
```css
.dev-hero{position:relative;color:#fff;background:linear-gradient(180deg,#233f5e 0%,#2c4f76 40%,#355f8e 100%);padding:3.5rem 1rem 6.5rem;text-align:center;overflow:hidden}
.dev-hero.top{padding-top:6rem}
.dev-hero .hdr{position:absolute;top:0;left:0;right:0;text-align:left}
.dev-hero .logo,.dev-hero .nav a{color:#fff}
.dev-hero .logo b{color:#b9cde3!important}
.dev-hero .nav a{opacity:.85}.dev-hero .nav a[aria-current="page"]{opacity:1}
.dev-hero .nav summary{color:#fff}
.dev-hero .menu a{color:var(--text-secondary);opacity:1}
.dev-hero h1{font-size:2.25rem;font-weight:800;letter-spacing:-.03em;margin:1.25rem 0 .75rem;line-height:1.1}
@media (min-width:768px){.dev-hero h1{font-size:3rem}}
.dev-hero p{max-width:40rem;margin:0 auto;color:rgba(255,255,255,.82);line-height:1.6}
.badge{display:inline-flex;align-items:center;gap:.45rem;padding:.3rem .75rem;border-radius:9999px;background:rgba(255,255,255,.1);border:1px solid rgba(255,255,255,.2);font-size:.75rem}
.badge i{width:.45rem;height:.45rem;border-radius:9999px;background:#4ade80;display:inline-block}
.hbtn{display:inline-flex;align-items:center;gap:.4rem;padding:.55rem 1.1rem;border-radius:9999px;border:1px solid rgba(255,255,255,.55);color:#fff;font-size:.875rem;font-weight:500}
.hbtn:hover{background:rgba(255,255,255,.1);text-decoration:none}
.hbtn.solid{background:#fff;color:#233f5e;border-color:#fff}
.hbtn.solid:hover{background:#f0f5fa}
.dev-wave{position:absolute;left:0;right:0;bottom:-1px;width:100%;height:80px}
.dev-wave .a{fill:#fff;opacity:.08}.dev-wave .b{fill:var(--surface)}
```

Sections below the hero alternate `plain` and `alt` backgrounds; the first one has no top border.

```html
<section class="sx plain nobd" id="first"><div class="max-w-[1280px] mx-auto px-4 md:px-8">
  <h2>…</h2><p class="lead">…</p><div class="grid2">…</div></div></section>
<section class="sx alt" id="tools">…</section>
```
```css
.sx{padding:3rem 0}
.sx.alt{background:var(--surface-secondary);border-top:1px solid var(--surface-border)}
.sx.plain{background:var(--surface);border-top:1px solid var(--surface-border)}
.sx.nobd{border-top:0}
.sx h2{font-size:1.5rem;font-weight:700;color:var(--primary-800);margin:0 0 .4rem}
.sx .lead{color:var(--text-secondary);margin:0 0 1.5rem;max-width:44rem;line-height:1.65}
.sx h3{font-size:.9375rem;font-weight:600;margin:1.5rem 0 .5rem}
.sx h3.mt-0{margin-top:0}
.grid2{display:grid;gap:1.25rem}
@media (min-width:900px){.grid2{grid-template-columns:1fr 1fr}}
.grid2>*{min-width:0}
/* a tool / function card: signature in mono as h3 */
.tool{background:var(--surface);border:1px solid var(--surface-border);border-radius:.75rem;padding:1.25rem}
.tool h3{margin:0 0 .5rem;font-family:var(--mono);font-size:.8125rem;color:var(--primary-700);overflow-wrap:anywhere}
.tool p{font-size:.875rem;color:var(--text-secondary);margin:.4rem 0;line-height:1.6}
.chips{display:flex;flex-wrap:wrap;gap:.35rem}   /* a row of .ic codes, e.g. all status values */
.chips code{font-size:.75rem}
/* endpoint line: <div class="ep"><span class="verb">GET</span><code>/api/v1/x?q=&amp;k=</code></div> */
.ep{display:flex;gap:.5rem;align-items:baseline;flex-wrap:wrap;margin:1.25rem 0 .4rem}
.verb{font-family:var(--mono);font-size:.6875rem;font-weight:600;padding:.1rem .45rem;border-radius:.3rem;background:var(--primary-50);color:var(--primary-700);border:1px solid var(--primary-200)}
.ep code{font-size:.8125rem;overflow-wrap:anywhere}
/* table inside <div class="tw"> for horizontal scroll on phones */
table.t{width:100%;border-collapse:collapse;font-size:.875rem;background:var(--surface);border:1px solid var(--surface-border);border-radius:.75rem;overflow:hidden}
table.t th,table.t td{text-align:left;padding:.6rem .9rem;border-bottom:1px solid var(--surface-border);vertical-align:top}
table.t th{font-weight:600;font-size:.75rem;color:var(--text-tertiary);text-transform:uppercase;letter-spacing:.04em;background:var(--surface-secondary)}
table.t tr:last-child td{border-bottom:0}
table.t td:first-child{white-space:nowrap}
.tw{overflow-x:auto;border-radius:.75rem}
/* warning box with Heroicons v2 exclamation-triangle (stroke-width 1.6) */
.warn{display:flex;gap:.75rem;padding:1rem 1.1rem;border-radius:.75rem;background:var(--amber-50);border:1px solid var(--amber-200);color:var(--text-primary);font-size:.875rem;line-height:1.6;margin-top:1.5rem}
.warn svg{flex:none;color:var(--amber-700);margin-top:.15rem}
```

## 12. Status badges, skeletons, message box

Used by the live demo ([live-demo.md](live-demo.md)), useful anywhere a state is shown.

```css
.st{display:inline-flex;align-items:center;gap:.35rem;font-size:.75rem;font-weight:500;padding:.15rem .55rem;border-radius:9999px;border:1px solid;white-space:nowrap}
.st-wait{color:var(--text-tertiary);border-color:var(--surface-border);background:var(--surface-secondary)}
.st-run{color:var(--primary-700);border-color:var(--primary-200);background:var(--primary-50)}
.st-ok{color:var(--green-700);border-color:var(--green-200);background:var(--green-50)}
.st-empty{color:var(--amber-700);border-color:var(--amber-200);background:var(--amber-50)}
.st-fail{color:var(--red-700);border-color:var(--red-200);background:var(--red-50)}
.spin{width:12px;height:12px;border-radius:50%;border:2px solid currentColor;border-right-color:transparent;animation:spin .8s linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}
.sk{height:.7rem;border-radius:.25rem;background:linear-gradient(90deg,var(--surface-tertiary) 25%,var(--surface-border) 37%,var(--surface-tertiary) 63%);
  background-size:400% 100%;animation:shimmer 1.4s ease infinite}
@keyframes shimmer{0%{background-position:100% 50%}100%{background-position:0 50%}}
.sk45{width:45%}.sk48{width:48%}.sk54{width:54%}.sk58{width:58%}.sk60{width:60%}.sk70{width:70%}.sk80{width:80%}.sk85{width:85%}.sk90{width:90%}
.msg-box{margin:0 0 .875rem;padding:.75rem 1rem;border-radius:.75rem;font-size:.875rem;line-height:1.55;background:var(--amber-50);border:1px solid var(--amber-200);color:var(--text-primary)}
.msg-box.err{background:var(--red-50);border-color:var(--red-200)}
```

The spinner is `<span class="spin" aria-hidden="true"></span>` inside an `.st-run` badge.
