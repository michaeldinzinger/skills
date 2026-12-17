# Live demo stream

Use when the project has a system that runs in seconds on user input and shows partial results as it goes: several sources answering in turn, a pipeline with visible stages, a model producing items one by one. A demo that answers in under a second, or a fixed set of examples, needs no stream: render the result into the page.

The pattern: the home page holds a form; the first submit swaps a "how it works" overview for numbered result steps; a server endpoint streams NDJSON events; the page reads them with `fetch()` and fills one card (lane) per item as its event arrives. A shared link `/?q=…` runs the demo on load.

## Contents

1. Protocol: NDJSON events
2. Server endpoint
3. Page markup and states
4. Client: reader, rendering, errors, stop
5. Agent view of the stream
6. Safety rules for third-party text

## 1. Protocol

One JSON object per line (`application/x-ndjson`), field `event` names the kind. A run with k items:

```
{"event":"selected","query":"…","k":3,"elapsed_ms":412,"results":[{…item 1…},{…},{…}]}
{"event":"item_started","rank":1,"url":"…"}
{"event":"item_started","rank":2,"url":"…"}
{"event":"item_done","rank":2,"status":"ok","elapsed_ms":1830,…}
{"event":"item_failed","rank":1,"status":"timeout","elapsed_ms":20000,…}
…
{"event":"done","items":3,"ok":2,"failed":1,"elapsed_ms":20412}
```

Rules: the first event lists all items (so the page can draw every lane at once); per item one `_started`, then one `_done` or `_failed`, in finishing order; `done` closes the run. Every event carries `rank` (1-based) so the page finds its lane. Rename `item` to the project's noun (`site`, `stage`, `model`). If the server cut the request down (budget, quota), put it in the first event, e.g. `"budget":{"requested_k":5,"remaining":2}`, and show it in the message box.

Why NDJSON and `fetch()` and not Server-Sent Events: `EventSource` reconnects by itself after a network drop and so repeats the whole run, which may hit third-party systems twice. A `fetch` reader never retries. NDJSON also works with `curl -N` and `jq` without any framing. Say this on the API page.

## 2. Server endpoint

Starlette (FastAPI is the same) with an asyncio queue; items run concurrently and events go out as they finish:

```python
from starlette.responses import StreamingResponse

def line(event: dict) -> bytes:
    return (json.dumps(event, ensure_ascii=False) + "\n").encode()

async def stream(request):
    q, k = parse_and_check(request)                   # 400 on bad input, 429 + Retry-After when over budget
    items = select(q, k)
    async def run_item(rank, item, queue):
        queue.put_nowait({"event": "item_started", "rank": rank, "url": item.url})
        t0 = time.monotonic()
        try:
            res = await anyio.to_thread.run_sync(work, item, q)   # blocking work off the event loop
            ok = res["status"] == "ok"
        except Exception as exc:
            res, ok = {"status": "error", "error": type(exc).__name__}, False
        queue.put_nowait({"event": "item_done" if ok else "item_failed", "rank": rank,
                          "elapsed_ms": ms_since(t0), **res})
    async def events():
        queue = asyncio.Queue()
        yield line({"event": "selected", "query": q, "k": k, "results": items})
        tasks = [asyncio.ensure_future(run_item(i, it, queue)) for i, it in enumerate(items, 1)]
        finished = ok = 0
        try:
            while finished < len(tasks):
                ev = await queue.get()
                if ev["event"] != "item_started":
                    finished += 1; ok += ev["event"] == "item_done"
                yield line(ev)
            yield line({"event": "done", "items": len(items), "ok": ok, "failed": len(items) - ok})
        finally:
            for t in tasks: t.cancel()               # client went away: stop the work
    return StreamingResponse(events(), media_type="application/x-ndjson",
                             headers={"cache-control": "no-store", "x-accel-buffering": "no"})
```

`x-accel-buffering: no` stops nginx-style proxies from holding the stream back. Give every item a hard deadline. Check budgets before the first event; once the stream has started, a refusal can only be a `_failed` event.

## 3. Page markup and states

```html
<main class="human-only" id="app" data-state="idle">
  <section class="hero …">…form #qform with input #q, chips…</section>
  <section class="ovw …" id="ovw">…how-it-works overview (components.md section 8)…</section>
  <div class="results">
    <section class="max-w-5xl mx-auto px-4 pb-8" aria-labelledby="s1h">
      <div class="step-h"><span class="n">1</span><h2 id="s1h"><First step></h2><span class="sub" id="s1sub">waiting for input</span></div>
      <div class="sel" id="sel" aria-live="polite"></div>
    </section>
    <section class="max-w-5xl mx-auto px-4 pb-16" aria-labelledby="s2h">
      <div class="step-h"><span class="n">2</span><h2 id="s2h"><Second step></h2><span class="sub"><one-line rule, e.g. "one card per source, never merged"></span></div>
      <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
        <div class="tally" id="tally" aria-live="polite"></div>
        <div class="replay"><span id="clock"></span><span>live from <code class="ic">/api/v1/stream</code></span><button type="button" id="stop" hidden>Stop</button></div>
      </div>
      <p class="msg-box" id="msg" role="status" hidden></p>
      <div class="lanes" id="lanes"></div>
    </section>
  </div>
</main>
```

```css
[data-state="idle"] .results,[data-state="run"] .ovw{display:none}
[data-state="run"] .results{animation:nudge-in .35s ease both}
@keyframes nudge-in{from{opacity:0;transform:translateY(4px)}to{opacity:1;transform:none}}
.nudge{animation:nudge-in .28s ease both}

.step-h{display:flex;align-items:baseline;gap:.6rem;flex-wrap:wrap;margin:0 0 .75rem}
.step-h .n{display:inline-grid;place-items:center;width:1.5rem;height:1.5rem;border-radius:9999px;background:var(--primary-600);color:#fff;font-size:.75rem;font-weight:600;flex:none;align-self:center}
.step-h h2{font-size:1.125rem;font-weight:600;margin:0;color:var(--text-primary)}
.step-h .sub{font-size:.8125rem;color:var(--text-tertiary)}

/* ranked list (step 1) */
.sel{background:var(--surface);border:1px solid var(--surface-border);border-radius:.75rem;overflow:hidden}
.row{display:grid;grid-template-columns:1.75rem minmax(0,1fr) auto;gap:.25rem .75rem;padding:.875rem 1rem;border-bottom:1px solid var(--surface-border);transition:background .15s}
.row:last-child{border-bottom:0}
.row:hover{background:var(--surface-secondary)}
.row .rk{font-size:.8125rem;font-weight:600;color:var(--text-tertiary);padding-top:.05rem}
.row .t{font-size:.875rem;font-weight:500;color:var(--text-title);line-height:1.375;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.row .d{font-size:.75rem;color:var(--text-url);overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.row .desc{grid-column:2/4;font-size:.8125rem;color:var(--text-body);line-height:1.6;margin:.15rem 0 .2rem;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden}
.row .meta{grid-column:2/4;display:flex;flex-wrap:wrap;gap:.35rem;align-items:center;min-width:0}
.row .sc{font-size:.75rem;color:var(--text-tertiary);font-variant-numeric:tabular-nums;text-align:right}
.row .empty{grid-column:1/4;font-size:.875rem;color:var(--text-secondary);margin:0}

/* one lane per item (step 2) */
.lanes{display:grid;gap:.875rem}
@media (min-width:900px){.lanes{grid-template-columns:1fr 1fr}}
.lane{background:var(--surface);border:1px solid var(--surface-border);border-radius:.75rem;display:flex;flex-direction:column;min-width:0}
.lane-h{display:flex;align-items:center;justify-content:space-between;gap:.5rem;padding:.75rem 1rem .25rem}
.lane-h b{font-size:.875rem;font-weight:600;min-width:0;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.lane-h b span{color:var(--text-tertiary);font-weight:500;margin-right:.35rem}
.sent{padding:0 1rem;font-family:var(--mono);font-size:.6875rem;color:var(--text-tertiary);overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.lane-b{padding:.6rem 1rem .75rem;flex:1;min-width:0}
.lane-b ul{list-style:none;margin:0;padding:0}
.lane-b li{padding:.3rem 0;border-top:1px dashed var(--surface-border);min-width:0}
.lane-b li:first-child{border-top:0}
.lane-b li a{display:block;font-size:.875rem;font-weight:500;color:var(--text-title);overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.lane-b li .u{display:block;font-size:.75rem;color:var(--text-url);overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.lane-b .msg{font-size:.8125rem;color:var(--text-secondary);margin:0;line-height:1.55}
.lane-f{display:flex;justify-content:space-between;gap:.75rem;flex-wrap:wrap;padding:.55rem 1rem;border-top:1px solid var(--surface-border);font-size:.75rem;color:var(--text-tertiary);background:var(--surface-secondary);border-radius:0 0 .75rem .75rem}
.tally{display:flex;flex-wrap:wrap;gap:.4rem;margin:0}
.replay{display:flex;align-items:center;gap:.5rem;flex-wrap:wrap;font-size:.75rem;color:var(--text-tertiary)}
.replay button{font:inherit;color:var(--text-link);background:none;border:0;padding:0;cursor:pointer;text-decoration:underline;text-underline-offset:3px}
```

Status badges (`.st-*`), skeletons (`.sk`, `.sk45`…) and `.msg-box` are in [components.md](components.md) section 12. Add `.sk,.nudge` to the reduced-motion rule.

A lane has four parts: header (rank + short name + status badge), `.sent` (what was sent, in mono, e.g. the request URL), body (skeleton lines while waiting, then the result list or a plain-language message), footer (timing on the left, a link to check the item yourself on the right).

## 4. Client

```js
function readLines(resp, signal, onEvent) {
  var reader = resp.body.getReader(), decoder = new TextDecoder(), buf = "";
  function handle(line) {
    if (!line.trim()) return;
    streamLine(line);                                   // agent-view mirror, section 5
    var ev; try { ev = JSON.parse(line); } catch (e) { return; }
    onEvent(ev);
  }
  function pump() {
    return reader.read().then(function (r) {
      if (r.done) { handle(buf); return; }
      buf += decoder.decode(r.value, { stream: true });
      var parts = buf.split("\n"); buf = parts.pop(); parts.forEach(handle);
      if (!signal.aborted) return pump();
    });
  }
  return pump();
}
```

The run:

1. Read and trim the input; empty → focus the input and stop.
2. `app.setAttribute("data-state", "run")`; reset: abort a running request, clear lanes, tally, message, stream mirror; fill `#sel` with three skeleton rows.
3. `history.replaceState(null, "", "/?" + params)` (keep `view=agent` if on), then `updateSwitchLinks()`. The URL is now a shareable link.
4. Start an `AbortController`, show `#stop`, tick `#clock` every 100 ms as seconds with one decimal (`(ms/1000).toFixed(1) + " s"`).
5. `fetch("/api/v1/stream?" + params, {signal, headers: {Accept: "application/x-ndjson"}, credentials: "omit"})`.
6. Not `resp.ok`: read the JSON error body and show one sentence in the message box (`.err`). 429: "Too many requests. Try again in about N minutes." from `Retry-After` (hours above 3600 s). 503: "<The data> is still loading. Try again in a few seconds." Other: "The demo could not start: <error>."
7. On events: `selected` draws the ranked rows and one empty `<article class="lane" data-rank="n">` per item, all in state "queued"; `_started` → "running" (spinner badge); `_done`/`_failed` → final lane; `done` → a closing pill in the tally ("done · 3 items · 20.4 s"). Re-render only the lane that changed and replay `.nudge` on it (`el.classList.remove("nudge"); void el.offsetWidth; el.classList.add("nudge")`).
8. Tally after every event: one badge per non-zero count (ok, empty, running, queued, failed).
9. Abort (Stop button) → message "Stopped. Work already sent may still finish on the server." Network break → "The connection broke off. Results above are what arrived." (`.err`). Always stop the clock at the end.
10. On load: if the URL has `q`, put it in the input, restore the chip values that exist in their `<select>`, and run once.

Each failure status gets one plain sentence that says what happened and what the user can do (`timeout` → "The source did not answer within the 20 s deadline. Try it later, or open it directly."). Keep these sentences in one object keyed by status.

## 5. Agent view of the stream

In the agent view the home page shows the twin, then the raw stream lines as they arrive, so an agent developer sees exactly what the endpoint sends.

```html
<div id="agent-page"><pre id="agent-md">…</pre><pre id="agent-stream" aria-live="polite"></pre></div>
```
```css
#agent-stream{margin:0;font:inherit;white-space:pre-wrap;overflow-wrap:anywhere}
#agent-stream .ev{display:block;margin-bottom:.35rem}
#agent-stream .ev.wait{color:var(--text-tertiary)}
```
```js
function streamLine(text, cls) {
  var stream = document.getElementById("agent-stream");
  if (!stream) return;
  var line = document.createElement("span");
  line.className = "ev" + (cls ? " " + cls : "");
  line.textContent = text;
  stream.appendChild(line);
}
// before the fetch: streamLine("# GET /api/v1/stream?" + params, "wait");
// on an HTTP error: streamLine(JSON.stringify({http_status: resp.status, body: body}));
```

The form sits in the human view, but the script runs in both: a shared link `/?q=…&view=agent` runs on load and fills the mirror, and a run started in the human view shows up when the user switches.

## 6. Safety rules for third-party text

Results often contain text and links from systems the project does not control. In the page:

- Insert third-party text only escaped (`esc()` replaces `& < > " '`) or via `textContent`.
- Make a link clickable only when `new URL(u, location.href).protocol` is `http:` or `https:`; else show it as text.
- Every outbound link: `rel="noopener nofollow noreferrer"`.
- Never put third-party text into `title`, `href` or `class` unescaped.

```js
function esc(s) {
  return String(s == null ? "" : s).replace(/&/g, "&amp;").replace(/</g, "&lt;")
    .replace(/>/g, "&gt;").replace(/"/g, "&quot;").replace(/'/g, "&#39;");
}
function safeHref(u) {
  try { var url = new URL(u, location.href); return url.protocol === "http:" || url.protocol === "https:" ? url.href : ""; }
  catch (e) { return ""; }
}
```
