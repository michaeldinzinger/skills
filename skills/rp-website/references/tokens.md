# Tokens, fonts, base styles

The default theme: the ourrs.eu light palette plus a derived dark theme. Copy this block to the top of the site's one stylesheet (`site.css`). Every colour in a component goes through a token, so a project can re-theme by changing `:root` only.

## Contents

1. Fonts (`@font-face`)
2. Tokens, light and dark
3. Scales: type, spacing, radius, shadow, breakpoints, motion
4. Base rules and waves background
5. Utility classes

## 1. Fonts

Inter 300/400/500, latin subset, woff2, self-hosted from `/static/fonts/`. Source: the npm package `@fontsource/inter` (version 5.3.2 was used), files `files/inter-latin-{300,400,500}-normal.woff2`. Ship its licence as `static/fonts/OFL.txt` (SIL OFL 1.1). Weights 600-800 are synthesised by the browser from 500; that is intended and keeps the download at three files.

```css
@font-face{font-family:Inter;font-style:normal;font-display:swap;font-weight:300;
  src:url(fonts/inter-latin-300-normal.woff2) format("woff2");
  unicode-range:U+0000-00FF,U+0131,U+0152-0153,U+02BB-02BC,U+02C6,U+02DA,U+02DC,U+0304,U+0308,U+0329,U+2000-206F,U+20AC,U+2122,U+2191,U+2193,U+2212,U+2215,U+FEFF,U+FFFD}
@font-face{font-family:Inter;font-style:normal;font-display:swap;font-weight:400;
  src:url(fonts/inter-latin-400-normal.woff2) format("woff2");
  unicode-range:U+0000-00FF,U+0131,U+0152-0153,U+02BB-02BC,U+02C6,U+02DA,U+02DC,U+0304,U+0308,U+0329,U+2000-206F,U+20AC,U+2122,U+2191,U+2193,U+2212,U+2215,U+FEFF,U+FFFD}
@font-face{font-family:Inter;font-style:normal;font-display:swap;font-weight:500;
  src:url(fonts/inter-latin-500-normal.woff2) format("woff2");
  unicode-range:U+0000-00FF,U+0131,U+0152-0153,U+02BB-02BC,U+02C6,U+02DA,U+02DC,U+0304,U+0308,U+0329,U+2000-206F,U+20AC,U+2122,U+2191,U+2193,U+2212,U+2215,U+FEFF,U+FFFD}
```

In `<head>`, preload the regular weight only:

```html
<link rel="preload" href="/static/fonts/inter-latin-400-normal.woff2" as="font" type="font/woff2" crossorigin>
```

Mono text (code, agent view) uses the system mono stack, no web font.

## 2. Tokens

Light values are the ourrs.eu palette. Dark values keep the hue of the primary ramp and invert lightness. The dark theme applies under `prefers-color-scheme: dark` unless the page sets `data-theme="light"`, and always under `data-theme="dark"`; the block is written twice for that reason.

```css
:root{
  --primary-50:#f0f5fa;--primary-100:#dce6f1;--primary-200:#b9cde3;--primary-300:#8bafc9;--primary-400:#6593b3;
  --primary-500:#4a7a9e;--primary-600:#355f8e;--primary-700:#2c4f76;--primary-800:#233f5e;--primary-900:#1a2f47;
  --accent-50:#f4fbfd;--accent-100:#e0f1f6;--accent-200:#d0e8ef;--accent-500:#2d8a9e;--accent:#1a6b7e;--accent-700:#155a6a;
  --surface:#fff;--surface-secondary:#f8fafc;--surface-tertiary:#f1f5f9;--surface-border:#e2e8f0;
  --card:rgba(255,255,255,.7);
  --text-primary:#0f172a;--text-secondary:#475569;--text-tertiary:#94a3b8;--text-link:#355f8e;
  --text-title:#1a0dab;--text-body:#4d5156;--text-muted:#70757a;--text-url:#006621;
  --wave-1:#f4f8fe;--wave-2:#edf4fd;--wave-3:#e6f0fa;
  --green-50:#f0fdf4;--green-200:#bbf7d0;--green-700:#15803d;
  --red-50:#fef2f2;--red-200:#fecaca;--red-700:#b91c1c;
  --amber-50:#fffbeb;--amber-200:#fde68a;--amber-700:#b45309;
  --btn:#355f8e;--btn-hover:#2c4f76;
  --code-bg:#0f172a;--code-fg:#e2e8f0;
  --switch-bg:#232323;--switch-thumb:#fff;--switch-on:#232323;
  --mono:ui-monospace,SFMono-Regular,Menlo,Consolas,"Liberation Mono",monospace;
  --sans:Inter,ui-sans-serif,system-ui,-apple-system,sans-serif;
  color-scheme:light;
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){
    --primary-50:#14243a;--primary-100:#1a2f47;--primary-200:#2c4f76;--primary-800:#b9cde3;--primary-700:#8bafc9;
    --accent-50:#0f2a31;--accent-100:#123540;
    --surface:#0d1724;--surface-secondary:#111d2c;--surface-tertiary:#172536;--surface-border:#243549;
    --card:rgba(17,29,44,.72);
    --text-primary:#e6edf5;--text-secondary:#a9b7c8;--text-tertiary:#6f8197;--text-link:#8bafc9;
    --text-title:#9cbcf0;--text-body:#b9c4d1;--text-muted:#8a98a9;--text-url:#6cc495;
    --wave-1:#0f1a28;--wave-2:#122032;--wave-3:#15263b;
    --green-50:#0e2a1a;--green-200:#1d5434;--green-700:#7ad8a0;
    --red-50:#2e1416;--red-200:#5c2429;--red-700:#f2a1a1;
    --amber-50:#2d2210;--amber-200:#5b4419;--amber-700:#f2c26b;
    --btn:#4a7a9e;--btn-hover:#6593b3;
    --code-bg:#08111c;--code-fg:#d4deea;
    --switch-bg:#e6edf5;--switch-thumb:#0d1724;--switch-on:#e6edf5;
    color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  /* copy every declaration of the media block above, unchanged; an empty rule breaks ?theme=dark */
}
```

Token roles:

| Token | Use |
|---|---|
| `--primary-600` | brand blue: logo, step numbers, big numbers, hi bars, favicon |
| `--primary-50/100/200` | tinted backgrounds, active chips, soft rings |
| `--primary-800` | API-page section headings; hero gradient start |
| `--accent` / `--accent-100` / `--accent-500` | teal highlight: template placeholders, the "many" side of a diagram |
| `--surface`, `-secondary`, `-tertiary`, `-border` | page, alternate sections and footers of cards, tracks and inline code, all hairlines |
| `--card` | translucent card over the waves (70 % white) |
| `--text-primary/secondary/tertiary` | headings and values / body / captions, sources, labels |
| `--text-title`, `--text-url`, `--text-body` | classic search-result look: blue title, green URL, grey snippet. Use them only for result lists |
| green / amber / red | status: ok / empty or warning / failed |
| `--code-bg`, `--code-fg` | dark slate code blocks, also on the light theme |
| `--switch-*` | the human/agent switch (dark pill on light pages, light pill on dark pages) |

Elements that hard-code `--primary-600` as text colour switch to `--primary-300` in dark mode (logo wordmark part, `.big`, overview icons); write that override in both dark selectors.

## 3. Scales

**Type** (Inter, body line-height 1.5, `-webkit-font-smoothing:antialiased`):

| Role | Size / weight / extra |
|---|---|
| Home h1 | 1.875rem (3xl), 2.25rem (4xl) from 768 px; 700; letter-spacing -0.025em |
| About h1 | 1.875rem; 700; -0.025em |
| API hero h1 | 2.25rem, 3rem from 768 px; 800; -0.03em; line-height 1.1 |
| About section h2 | 1.25rem; 600 |
| API section h2 | 1.5rem; 700; colour `--primary-800` |
| Card h2 | 1.125rem; 600 |
| h3 in cards | 0.9375rem; 600 |
| Lede under h1 | 1rem; `--text-secondary`; line-height 1.625 |
| Section prose | inherits 1rem; `--text-secondary`; line-height 1.7 |
| Small prose in cards | 0.8125-0.875rem |
| Captions, sources (`.src`) | 0.75rem; `--text-tertiary`; line-height 1.6 |
| Uppercase kicker | 0.75rem; 600; letter-spacing .08em; uppercase; `--text-secondary` |
| Big number (`.big`) | 3rem; 800; -0.03em; line-height 1; `--primary-600` |
| Stat value | 1.5rem; 700; -0.02em; tabular numbers |
| Code | 0.75rem mono, line-height 1.6 |
| Agent view | 13px mono, line-height 1.5 |

Numbers in tables, tiles, legends and bars use `font-variant-numeric:tabular-nums`.

**Spacing**: the Tailwind 0.25rem scale. Content columns: `max-w-3xl` (48rem) for a centred hero, `max-w-4xl` (56rem) for the About page, `max-w-5xl` (64rem) for demo results, 1280px for API sections. Side padding `px-4` (1rem) on phones, `md:px-8` (2rem) from 768 px. About sections are separated by 3.5rem; API sections have 3rem vertical padding.

**Radius**: pill `9999px` (search bar, chips, pills, badges, switch, buttons in heroes); `1rem` notice; `.75rem` cards, panels, tables, lanes; `.625rem` icon tiles; `.5rem` buttons and code blocks; `.3rem` inline code and verb tags; 6px tooltip.

**Shadow**: soft and tinted with primary-600. Search bar `0 6px 16px #355f8e0f, 0 2px 4px #355f8e0a`, plus focus ring `0 0 0 3px #355f8e1a`. Dropdown `0 4px 12px rgba(0,0,0,.05)`. Notice `0 1px 2px rgba(0,0,0,.05)`. Switch `inset 0 1px 0 rgba(255,255,255,.08), 0 8px 24px rgba(15,23,42,.22)`. Cards have no shadow; a border and a 4px backdrop blur instead.

**Breakpoints**: 640, 768, 1024 px (Tailwind defaults), plus component breakpoints 600 (bar rows stack), 760 (overview steps go horizontal) and 900 px (two-column grids). Design at 360 px first.

**Motion**: restrained. Waves drift 24 s; the search bar lifts 1px on hover and glows while typing; skeletons shimmer 1.4 s; new items `nudge-in` (.28 s, 4px rise); switch thumb .3 s `cubic-bezier(.32,.72,0,1)`. No page transitions. All of it stops under `prefers-reduced-motion: reduce`.

## 4. Base rules and waves

```css
*,*::before,*::after{box-sizing:border-box}
html{-webkit-text-size-adjust:100%}
body{margin:0;font-family:var(--sans);color:var(--text-primary);background:var(--surface);
  -webkit-font-smoothing:antialiased;line-height:1.5;overflow-x:hidden}
a{color:var(--text-link);text-decoration:none}
a:hover{text-decoration:underline}
code,pre,kbd{font-family:var(--mono)}
:focus-visible{outline:2px solid var(--primary-500);outline-offset:2px}
[hidden]{display:none!important}
.c-sec{color:var(--text-secondary)}.c-ter{color:var(--text-tertiary)}.c-pri{color:var(--text-primary)}.c-link{color:var(--text-link)}
.bd-t{border-top:1px solid var(--surface-border)}

/* waves: fixed background behind every human page */
.waves{position:fixed;inset:0;z-index:-1;pointer-events:none;overflow:hidden}
.waves svg{position:absolute;inset:0;width:100%;height:100%;display:block}
.waves .w1{fill:var(--wave-1)}.waves .w2{fill:var(--wave-2)}.waves .w3{fill:var(--wave-3)}
.waves g{animation:wave-drift 24s ease-in-out infinite alternate}
@keyframes wave-drift{from{transform:translateX(-1.5%)}to{transform:translateX(1.5%)}}
@keyframes nudge-in{from{opacity:0;transform:translateY(4px)}to{opacity:1;transform:none}}
.nudge{animation:nudge-in .28s ease both}
@media (prefers-reduced-motion:reduce){
  .waves g,.sbw.is-typing,.sk,.nudge,.vs nav,.vs .thumb,.vs .handle::after,#agent-md .ev{animation:none!important;transition:none!important}}
```

Waves markup, first child of `<body>`:

```html
<div class="waves" aria-hidden="true"><svg viewBox="0 0 1440 900" preserveAspectRatio="xMidYMid slice"><g><path class="w1" d="M-80 250 C 220 160 420 330 720 260 C 1020 190 1220 300 1520 230 L1520 900 L-80 900 Z"/><path class="w2" d="M-80 470 C 260 390 460 560 780 480 C 1080 405 1260 520 1520 450 L1520 900 L-80 900 Z"/><path class="w3" d="M-80 690 C 240 620 520 770 820 700 C 1100 635 1280 730 1520 670 L1520 900 L-80 900 Z"/></g></svg></div>
```

## 5. Utility classes

The pages use a small set of Tailwind-named utilities. Write them by hand in `utilities.css` (or generate once with the UnoCSS CLI, `npx --yes @unocss/cli@66.0.0 "templates/*.html" static/site.js --no-preflights -o static/utilities.css`, then commit the output and delete false positives that are really your own class names). No runtime CSS engine, no CDN. The set that covers every page:

```css
.sr-only{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap;border-width:0}
.grid{display:grid}.flex{display:flex}.flex-col{flex-direction:column}.flex-wrap{flex-wrap:wrap}
.items-center{align-items:center}.justify-center{justify-content:center}.justify-between{justify-content:space-between}
.gap-2{gap:.5rem}.gap-3{gap:.75rem}.gap-4{gap:1rem}.gap-5{gap:1.25rem}.gap-7{gap:1.75rem}
.m-0{margin:0}.mx-auto{margin-left:auto;margin-right:auto}
.mt-0{margin-top:0}.mt-1{margin-top:.25rem}.mt-2{margin-top:.5rem}.mt-3{margin-top:.75rem}.mt-4{margin-top:1rem}.mt-5{margin-top:1.25rem}.mt-6{margin-top:1.5rem}.mt-7{margin-top:1.75rem}
.mb-0{margin-bottom:0}.mb-1{margin-bottom:.25rem}.mb-3{margin-bottom:.75rem}.mb-5{margin-bottom:1.25rem}.mb-10{margin-bottom:2.5rem}
.px-4{padding-left:1rem;padding-right:1rem}.pt-5{padding-top:1.25rem}.pt-6{padding-top:1.5rem}.pt-10{padding-top:2.5rem}
.pb-8{padding-bottom:2rem}.pb-10{padding-bottom:2.5rem}.pb-16{padding-bottom:4rem}
.max-w-3xl{max-width:48rem}.max-w-4xl{max-width:56rem}.max-w-5xl{max-width:64rem}.max-w-\[1280px\]{max-width:1280px}
.min-w-0{min-width:0}.w-full{width:100%}.text-center{text-align:center}
.text-xs{font-size:.75rem;line-height:1rem}.text-sm{font-size:.875rem;line-height:1.25rem}.text-base{font-size:1rem;line-height:1.5rem}
.text-lg{font-size:1.125rem;line-height:1.75rem}.text-3xl{font-size:1.875rem;line-height:2.25rem}
.font-medium{font-weight:500}.font-semibold{font-weight:600}.font-bold{font-weight:700}
.leading-relaxed{line-height:1.625}.tracking-tight{letter-spacing:-.025em}
@media (min-width:768px){.md\:px-8{padding-left:2rem;padding-right:2rem}.md\:pt-16{padding-top:4rem}
  .md\:text-4xl{font-size:2.25rem;line-height:2.5rem}.md\:grid-cols-\[auto_1fr\]{grid-template-columns:auto 1fr}}
```
