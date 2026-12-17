---
name: rp-website
description: Design guide for building a research project's public website in one consistent look (ourrs.eu colours, Inter, soft waves) with plain HTML/CSS/JS and no build step, optionally with a live demo stream, an API page, and a human/agent view with markdown twins and llms.txt. Use when the user asks for a project website, landing page, demo page, About or API page for a research project, paper, dataset or tool, or wants an existing project site restyled, extended or made agent-readable.
---

# Research-project website

A research-project site is a small public site that explains one project, shows its main result, and lets people (and agents) use it. This guide gives one look and a set of patterns. The look is fixed; the patterns are optional and each one has a **use when** condition. Build only what the project has: a page or feature without real content behind it is worse than no page.

Stack: plain HTML templates, one CSS file plus a small utility sheet, one JS file, no framework, no bundler, no build step. Serve it from the project's Python server (Starlette/FastAPI, see [serving.md](references/serving.md)) or as static files.

## 1. Interview first

Ask these before writing any file, in one short round (skip what the repo already answers; read its README, paper draft and result files first):

1. **Project**: name (and how to split it for the two-tone wordmark), one-sentence promise, who runs it (unit, institution), links to paper, data, code and their licences.
2. **Audience**: researchers, practitioners, website operators, agent developers? Which one is primary?
3. **Headline result**: the one number (with CI and sample) and the one comparison the site should lead with. Which result files hold them?
4. **Demo**: is there something people can run? What goes in, what comes out, how long does it take, does it call third-party systems?
5. **Interfaces**: API, MCP server, CLI, library, dataset download? Which of the optional patterns below fit?
6. **Legal and hosting**: public base URL, who is the responsible person and postal address for the legal line, any rate limits or terms.

Done when: you can fill the table in section 3 with yes/no for every pattern, and you know the file that each number on the site comes from.

## 2. The look

All exact values are in [tokens.md](references/tokens.md) (tokens, fonts, scales, base rules, waves, utilities); all markup and CSS of the components is in [components.md](references/components.md). Read both before the first template. The look in short:

- **Colours**: the ourrs.eu palette. Primary is a calm steel blue (`--primary-600 #355f8e`, used for the logo accent, buttons, step numbers, highlighted bars), accent is a teal (`--accent-500 #2d8a9e`; the lighter `#6dc5b8` appears in gradients and on dark heroes), used sparingly for the one novel thing: a placeholder, a fan-out line, the logo core. Text is near-black (`#0f172a`) on white surfaces. Amber, green and red only for status. A dark theme is derived from the same tokens and follows `prefers-color-scheme`; `?theme=light|dark` forces one.
- **Type**: Inter 300/400/500, self-hosted woff2. Headings bold with tight tracking (`tracking-tight`, `-.03em` on big ones); body 1rem/1.5; small print .75-.8125rem in tertiary grey; numbers with `tabular-nums`; mono only for code, URLs sent, and the agent view.
- **Background**: three soft wave paths fixed behind the content, very light blue on light, deep blue on dark, hidden in the agent view.
- **Layout**: centred columns. Home hero `max-w-3xl`, demo results `max-w-5xl`, About `max-w-4xl`, API sections `max-w-[1280px]`; side padding `px-4`, `md:px-8`. Grids collapse to one column on phones (breakpoints 640, 768, 900, 1024 px).
- **Surfaces**: cards with `.75rem` radius, 1px border, translucent white and a 4px backdrop blur; code blocks dark slate on both themes; pills and chips fully rounded.
- **Components**: header with two-tone wordmark and small SVG mark, phone menu as `<details>`; pill input with a gradient ring on hover/focus; buttons, chips, pills, tags; stat tiles; big number with meter and CI band; horizontal bar charts in pure CSS + SVG; step cards; side-by-side diagrams; code box with copy button; dark API hero with wave; alternating sections; tables; warning box; status badges, skeletons, message box; one-paragraph footer; legal line.

Charts are bars, meters and tiles drawn in HTML/SVG with token colours, never a chart library and never an image. The project's own method is the one dark-blue bar (`.hi`); every bar block has an `aria-label` listing all values and a `.src` caption saying what was measured on what sample.

## 3. Pages and patterns

Page order and section content are in [pages.md](references/pages.md). Pick patterns with this table:

| Pattern | Use when | Reference |
|---|---|---|
| Home with hero | always | pages.md §2 |
| About with headline result, numbers, how it works, limits, links, legal line | always | pages.md §3 |
| "How it works" overview on Home | the project has 2-4 user-visible steps | components.md §8 |
| Big number with meter and CI | there is one headline share or score in [0, 1] with a CI | components.md §6 |
| Bar charts | 3-8 comparable numbers (methods, datasets, a funnel) | components.md §7 |
| Side-by-side diagram | the idea is best shown as baseline vs. ours | components.md §9 |
| "For operators / participants" section | the project touches other people's sites, data or users | pages.md §3 |
| Live demo stream | users can run the system and it takes seconds with partial results | [live-demo.md](references/live-demo.md) |
| API page with dark hero | others call an API, MCP server, CLI or library | pages.md §4 |
| Markdown twins + `llms.txt` | always cheap; do it for every site with more than a landing page | [agent-mode.md](references/agent-mode.md) §1-3 |
| Human/Agent switch | the project has an interface agents use, or agent-readability is part of the pitch | agent-mode.md §4-6 |
| BibTeX box | there is a citable paper or preprint | pages.md §3 |

A one-page project (paper + data, no demo, no API) is Home with the About sections below the hero, plus `llms.txt` and one twin.

## 4. Build order

1. **Static assets**: fetch Inter 300/400/500 latin woff2 from the npm package `@fontsource/inter` (version 5.3.2) into `static/fonts/` with its `OFL.txt`; write `site.css` (tokens, base rules, components in use), `utilities.css`, `site.js`, `favicon.svg`.
2. **Layout template** (components.md §1): head, waves, `$body`, `$agent`, footer, switch.
3. **Pages** in the order Home, About, API. Fill every number from the project's result files through the server code, never by hand.
4. **Twins and `llms.txt`** from the same data as the pages.
5. **Server**: routes, negotiation, security headers, cache headers, `robots.txt` (serving.md).
6. **Demo stream** last, once the static pages stand.

## 5. Privacy and security defaults

The site keeps three promises, and the footer states them: no cookies, no tracking, no availability guarantee. Concretely (details in [serving.md](references/serving.md)):

- Everything from the site's own origin: fonts self-hosted, no CDN, no analytics, no embeds, no third-party images.
- Strict CSP `default-src 'self'; script-src 'self'; img-src 'self'; frame-ancestors 'none'; base-uri 'none'`, plus `referrer-policy: no-referrer`, `x-content-type-options: nosniff`, `x-frame-options: DENY`. So: no inline scripts or event handlers, no `style=""` attributes (widths through SVG attributes or classes).
- `Set-Cookie` stripped; fetches with `credentials: "omit"`; shareable state lives in the URL.
- No IP addresses or query texts in logs.
- Third-party text only escaped; only `http(s)` links clickable; outbound links `rel="noopener nofollow noreferrer"`.
- `robots.txt` disallows query URLs and API routes.

## 6. Accessibility

- Contrast: body text on surfaces meets WCAG AA with the given tokens; check any new colour pair (4.5:1 for text, 3:1 for large text and UI borders). Status colours always come with a word, never colour alone.
- Focus: visible outline (`2px solid var(--primary-500)`, offset 2px) on links, buttons, chips; the pill input shows its focus ring.
- Structure: one h1 per page, sections with `aria-labelledby`, `aria-current="page"` in nav and switch, `aria-live="polite"` on regions the demo fills, `role="status"` on the message box, `.sr-only` labels for icon-only controls and inputs.
- Figures: `role="img"` with an `aria-label` that says the whole result; decorative SVG `aria-hidden="true"`.
- Motion: every animation and transition (waves, switch, pulse, skeletons, nudges) off under `prefers-reduced-motion: reduce`.
- Phone width: no horizontal page scroll at 360 px; tables in `.tw` scroll inside themselves; long URLs and code break (`overflow-wrap:anywhere`) or scroll in their box; the switch never covers content (footer bottom padding 6rem).

## 7. Final checklist

Go through every item before calling the site done; fix, then recheck.

- [ ] **Public text only**: no internal file paths, source-file names, "generated from …" notes, TODOs, internal codenames, decision or ticket IDs, branch names, or draft remarks on any page, twin or `llms.txt` (grep the rendered output, not only the templates).
- [ ] **Numbers traced**: every number on the site is read from the project's result files at render time, matches the paper, and its caption names the sample; rounding is consistent between HTML and twin.
- [ ] **Links checked**: every internal link resolves (200), every external link opens, paper/data/code links carry their licences, `llms.txt` links point to twins.
- [ ] **Agent parts** (if on): `curl -H 'Accept: text/markdown'` on each page returns its twin; `Link` and `Vary` headers present; `?view=agent` renders server-side; the switch works without reload.
- [ ] **Headers**: CSP and the other security headers on every response; no `Set-Cookie`; browser console shows no CSP violation and no request to another origin.
- [ ] **Mobile**: checked at 360 px and 768 px in light and dark: no horizontal scroll, menu opens, bars and tables readable.
- [ ] **Accessibility**: keyboard-only pass through each page; reduced motion stops all animation; figures have labels.
- [ ] **Legal line and footer**: real responsible person and address from the owner, nothing invented; footer promises match what the server does.
- [ ] **Demo** (if on): a shared `/?q=` link runs on load; Stop works; 429 and 503 show a plain sentence; a failing item shows why and how to check it.
