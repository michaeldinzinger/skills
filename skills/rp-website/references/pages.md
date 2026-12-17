# Pages

The page set, what each page holds and in which order, and when a page or section fits. Components are in [components.md](components.md). Words in `<…>` are placeholders; lines marked *Example* show how the reference project filled a slot and are not to be copied.

## Contents

1. Page set and URL plan
2. Home
3. About
4. API / developer page
5. Small extras: 404, robots.txt, favicon

## 1. Page set and URL plan

| Page | Path | Use when |
|---|---|---|
| Home | `/` | Always. Holds the hero and, if there is one, the demo. |
| About | `/about` | Always. Method, numbers, links to paper, data and code, legal line. |
| API | `/api` | The project has an API, MCP server, CLI or library that others call. |
| Data | `/data` | The dataset is the main contribution and needs a card of its own (schema, splits, licence, download). Else a section on About. |
| Markdown twins | `/index.md`, `/about.md`, `/api.md` | The agent mode is on ([agent-mode.md](agent-mode.md)). |
| `llms.txt`, `robots.txt`, `favicon.svg` | root | Always. |

Three or four nav links at most. Paths are short nouns without `.html`. A project with only a paper and a dataset is often one page: Home with the About sections below the hero.

## 2. Home

Order:

1. Header (bar variant).
2. Hero: h1 of three to six words that says the promise, a one-sentence lede, the main control (pill input, button or example picker), optional chips for options. *Example: "Search the web through each site's own search" / input "Describe what you are looking for".*
3. `<noscript>` notice when the control needs JS, pointing to a way without it (API, data download).
4. "How it works" overview: three or four step cards with icons and arrows, the first one marked as the current step, and a "More in About" link. Shown until the first run.
5. Result steps of the demo ([live-demo.md](live-demo.md)), hidden until the first run.
6. Footer.

Without a live demo, replace 4-5 with: the headline result (big number or two stat tiles), then three cards linking Paper / Data / Code, then the overview.

## 3. About

One column, `max-w-4xl mx-auto px-4 md:px-8 pt-10 md:pt-16 pb-16`. Order:

1. h1 "About <Project>" (`text-3xl font-bold tracking-tight`) and a lede of two sentences (`c-sec mt-3 mb-10 text-base leading-relaxed`): the problem and the idea.
2. **Hero card**: an h2 that names the contrast (*Example: "One engine, or the sites' own search"*), a `.vs-grid` of two `.panel`s with diagrams (baseline vs. the project's approach), a `.src` caption, then the big-number row with meter and confidence interval for the headline result. Use when the project has one main comparison and one main number. Else start with the stat tiles.
3. **Key numbers**: `.stats` with three tiles (or `.stats2` with two). Each tile: one number, one sentence with the unit and the sample.
4. **How it works**: three `.steps` cards with a concrete example each.
5. **One section per main result** (h2 + two short paragraphs + a bar chart card with `.src` caption). Typical: the evaluation table as bars with CIs, a funnel on a log scale, an ablation. Two or three sections, not more; the rest lives in the paper.
6. **For operators / for participants** (id `bot` or similar): use when the project touches other people's systems or data, e.g. a crawler, a user study, scraped content. Say what is sent (User-Agent string, robots.txt product token), how often (rate per host, per day), what is stored, and how to opt out.
7. **Limits of this work**: two sentences on what the project does not do yet, then one line of links: `Paper: <a>arXiv:<id></a>. Data: <a>…</a> (<licence>). Code: <a>…</a> (<licence>).` Each link names its licence.
8. **How to cite**: a `.codebox` with BibTeX and a copy button. Use once there is a citable paper or preprint.
9. **Legal line** (`.legal`): responsible person, unit, institution, postal address. Many countries require an imprint for a public site; ask the owner which details to show and never invent them.

All numbers on this page come from the project's result files at render time (see the checklist in SKILL.md).

## 4. API / developer page

Use when other people or agents call something. Order:

1. **Dark hero** (`.dev-hero.top`) with the white header inside, a badge line naming the protocols and access terms (*Example: "MCP and REST · no account, no token"*), h1 "<Capability> for your agent" or similar, two sentences, two pill buttons to the main sections, the wave at the bottom.
2. **Sections** alternating `.sx.plain.nobd` (first), `.sx.alt`, `.sx.plain`, … each with h2, `.lead`, and a `.grid2` of text and code:
   - **Connect / endpoint**: the endpoint URL in a code box with copy; the one-line setup for common clients (e.g. `claude mcp add …`, a JSON config block); a `.warn` box if something often goes wrong.
   - **Tools / functions**: one `.tool` card per function: signature in mono as h3, one-sentence purpose, parameters, what comes back, a `.chips` row of possible status values.
   - **REST / HTTP**: one `.ep` line per endpoint (`.verb` + path with query), a sentence, a `curl` example, an example response. Streams get the event list and the "why NDJSON" note ([live-demo.md](live-demo.md) section 1). Error codes in a `table.t`: 400 bad input, 404 unknown id, 429 budget with `Retry-After`, 503 not ready.
   - **Limits and politeness**: a `table.t` inside `.tw` with every limit (rates, budgets, deadlines, max sizes), rendered from the running configuration, with the note "Values of the running configuration."
3. Footer.

In the agent view, the dark hero hides (it is `human-only`), so render a plain header with class `agent-only` for that page.

## 5. Small extras

- **404**: the layout with h1 "Page not found", one sentence, links to Home and About. Status 404.
- **robots.txt**: allow pages, disallow everything that triggers work or is a query result: `User-agent: *` / `Disallow: /api/` / `Disallow: /?q=` / plus any other tool endpoint (e.g. `/mcp`).
- **Health**: `/healthz` (process up) and `/readyz` (data loaded, else 503) if the site runs in a container; keep them out of the nav.
