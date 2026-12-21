# Grasshopper Lens API

A read-only JSON API over the published Grasshopper Lens dataset.
The API computes nothing: the Lens engine already computed every
level, band and MA flag and saved one JSON file per ticker in
`data/`; the API serves those files.

- **API version:** 0.1.0 (its own version line)
- **Serves:** Lens v2.2.4, dataset `data_v160`
- **Data through:** 2026-12-18 (the Dec 18, 2026 close)
- **New in 0.1.0 — the Premium tier (preview), and Standard gets
  its paperwork:** Premium is a **tier inside GLA on this same
  version counter** (David's decision, Dec 21, 2026), not a
  separate product. It lives on its own base address — a
  Cloudflare Worker, because a Worker cannot sit in front of
  GitHub Pages — and it *computes* answers per query behind a
  hand-issued API key (SHA-256-hashed at rest, never accepted in
  a query string; preview limits 60/minute and 5,000/day per
  key). Five endpoints, all carrying `"tier": "premium"` and a
  `"label": "preview"`: **P1** a cross-ticker screener over all
  100 tickers' levels/bands/storms; **P2** nearest levels from
  any price (not just the close); **P3** a per-ticker diff
  between two retained datasets; **P4** the Lens Trade-Rec
  Engine's signals feed — every response carries the paper
  book's running grade for the engine sleeves in a
  `trackRecord` block (as of the Dec 18, 2026 run: 2 pending /
  0 resolved in the 10-ticker book, 40 pending / 0 resolved in
  the 100-ticker book — disclosed, never dressed up; the source
  is a deterministic rules engine and is labeled exactly that,
  `"source": "lens-trade-rec-engine"`, not a model); **P5**
  full-universe bulk exports (levels/storms, JSON + CSV) as one
  keyed call. Premium sells new capability, never the same data
  behind a new lock: Standard is **not** retro-gated — it stays
  public and keyless. Standard's own additions in this release:
  an **OpenAPI 3 spec** at `/api/v1/openapi.json` describing
  both tiers; **CSV exports** (`catalogue.csv` and per-ticker
  `levels/<SYM>.csv`); an additive **`?view=compact`** on the
  service's levels endpoint (numeric fields instead of display
  strings; the default answer is byte-unchanged); a **universe
  changelog** at `/api/v1/changelog` (per-ticker new / retired /
  newly-broken / re-rated counts between the previous and
  current datasets); and **tier documentation** on the landing
  page. The Worker's code, D1 schema, key tooling and deploy
  runbook live in `worker/`; the publish-time Premium artifacts
  (compact index, signals payload, bulk exports) are built by
  `build_premium.py` into `premium-artifacts/` — the R2 sync
  source, deliberately NOT part of the public static tree.
  Verified: `smoke_test.py` 59/59 (incl. the v0.0.7 tree-hash
  pin and 916-file service↔static parity), the Worker harness
  32/32 with P1/P2/P3 recomputed independently from the raw
  dataset files, and `regression_gate.py` against the published
  v0.0.9 tree (906 files byte-identical; 11 version-stamp-only;
  103 additive). Deploy state: the Standard half publishes with
  this repo as usual; the Worker awaits a free Cloudflare
  account (human step — see `worker/README.md`). See
  `V010_BUILD.md`.
- **New in 0.0.9 — Strange's fix pass (fixes/testing only):**
  every finding from the v0.0.7 developer pass is answered —
  the storm sentences now name the TOTAL mass the category
  actually grades; the try-it panel clears its raw JSON on a
  new run and on error; the always-JSON promise is scoped to
  the Python service (static addresses are exact and
  case-sensitive, and an unmatched one returns the host's HTML
  404); the catalogue's nearest picks are labelled above/below
  with each level's own role shown; the glossary defines
  Forming storms, mass, and the per-level history fields; an
  unknown storms symbol answers explicitly and an emptied
  symbol field no longer defaults to SPY; prices render at two
  decimals on the page (raw JSON numbers unchanged); and
  `build_catalogue.py` now asserts the catalogue stormCounts
  sum equals the storm-file total at build time (the reported
  528 could not be reproduced — every v0.0.8 source sums to
  527 — so the off-by-one class is guarded, not papered over).
  Data, counts and endpoint bytes are unchanged; verified by
  `smoke_test.py`, 49/49. See `V009_BUILD.md`.
- **New in 0.0.8 — older Lens releases, exactly as published
  (feature):** every retained Lens dataset — `data_v152` through
  `data_v160` — is now served under its OWN Lens release and
  data-through labels, so a customer can call a past release's
  data exactly as that release published it. The service takes a
  selector, `?dataset=data_vNNN`, on `/api/v1/meta` and
  `/api/v1/levels/<SYM>` (an unknown dataset answers a JSON 400,
  never silent current data), plus a versions index at
  `GET /api/v1/versions`; the static export mirrors it as
  `api/v1/versions.json` and `api/v1/history/<dataset>/…` paths.
  Each dataset is labeled with the Lens release that published
  it, from the Lens release records (see `build_history.py`):
  data_v152 = v2.1.0 (through 2026-12-10), v153 = v2.1.1,
  v154 = v2.1.3, v155 = v2.1.4, v156 = v2.1.5, v158 = v2.1.8
  (the v156 data re-rated on SCALE_MAX 100, same Dec 16 close),
  v159 = v2.1.9, v160 = v2.2.2's fold-in, served under its
  current label v2.2.4. Releases do NOT map 1:1 to datasets —
  v2.1.2 rode data_v153, v2.1.6/v2.1.7 rode data_v156, v2.2.0/
  v2.2.1 rode data_v159, v2.2.3/v2.2.4 ride data_v160 — so
  history is by published dataset; there is no `data_v157`.
  Honesty rule: a versioned answer carries only the surfaces
  that dataset genuinely has — levels/bands for the oldest,
  MA flags from data_v158, "MA meets level" events for
  data_v159 (genuinely computed by Lens at that close: 524
  across 95 tickers) and the current dataset, storms only for
  the current dataset. Nothing is back-filled. Default routes
  are byte-identical to the v0.0.7 export (tree-hash verified
  in `smoke_test.py`, 46/46, with service↔static parity on all
  914 endpoint files). See `V008_BUILD.md`.
- **New in 0.0.7 — the contract fix (fixes/testing only):** the
  Python service answered any non-`GET` request with
  `BaseHTTPRequestHandler`'s bare HTML **501**, breaking the
  always-JSON contract. Every method now routes through
  `handle()`, so `POST`/`PUT`/`DELETE`/`PATCH` (and `HEAD`/
  `OPTIONS`) answer **405** with the JSON error body
  `{"error": "read-only API: GET only"}` — the body `handle()` always
  had, previously unreachable over HTTP. GET behaviour, data and
  counts are unchanged; verified by `smoke_test.py` (25/25,
  including service-vs-static byte parity on all 105 endpoint
  files). See `V007_BUILD.md`.
- **Ratings:** the v2.1.9 scale — `rating` is an integer and
  `ratingRaw` reads `"x/100"` (SCALE_MAX = 100 since Lens v2.1.8).
- **New in 0.0.6 — the experience release:** three parts.
  (1) *Data catch-up:* the served dataset is now Lens v2.2.4 /
  `data_v160` (through the Dec 18, 2026 close) — the `data/` files
  are byte-for-byte the `data_v160` engine output (32,653 levels,
  7,124 bands, 1,193 MA flags across 100 tickers), and the "MA meets
  level" events were rebuilt the same way as v0.0.5 (`data_v160`
  flags diffed against `data_v159` flag identity keys): **483 events
  across 95 tickers** (372 level / 107 band / 4 storm edge),
  cross-checked event-for-event against Lens's own published
  `ma_meets_level_v160.json` — identical.
  (2) *Storms surface:* Lens v2.2.4's enriched storm payload —
  **527 storms across all 100 tickers** (421 Volatility / 64 Forming
  / 24 Support / 18 Resistance) — served per ticker (`storms` /
  `stormCount` in the levels answer), all at once
  (`GET /api/v1/storms`), and summarised in meta. Storms are built by
  `build_storms.py`, which lifts the published per-ticker storm
  lists out of `data_v160/addendum_v160_enriched.json` **verbatim**
  into `storms/<sym>_storms.json` — kind, span, mass per side, band
  and level counts, category, exactly as Lens published them; the
  API recomputes nothing.
  (3) *Experience pass:* the docs/front page is now a working front
  end — a persistent version/data-through header strip, a searchable
  ticker catalogue (backed by the new `GET /api/v1/catalogue`
  summary: close, nearest support/resistance, counts per ticker,
  built by `build_catalogue.py`), a try-it panel that runs every
  endpoint against the site's own JSON and renders the answer
  readably (levels and bands as tables, storms listed, events as
  sentences; raw JSON one tap away), a human-readable per-ticker
  view, and copy buttons on every snippet. The quickstart, worked
  examples (regenerated from the served data itself), glossary and
  freshness honesty are kept; the page stays fully static.

## Two forms, one contract

### 1. Python service (local / dev form)

Standard-library Python only, no frameworks:

```
python3 -m service.app        # from this folder; PORT env var overrides the port (default 8791)
```

| Path | Answer |
|---|---|
| `GET /healthz` | `{"status": "ok", "version": "0.1.0"}` |
| `GET /api/v1/meta` | product, apiVersion, lensRelease, dataThrough, plus an `events` summary (type, date, count, tickers) and a `storms` summary (label, date, count, tickers) |
| `GET /api/v1/tickers` | `{"tickers": [...]}` — 100 symbols |
| `GET /api/v1/catalogue` | `{lensRelease, dataThrough, count, catalogue}` — per-ticker summary: close, nearest support/resistance, level/storm/event counts (new in 0.0.6) |
| `GET /api/v1/levels/<SYM>` | `{ticker, lensRelease, dataThrough, count, levels, bands, maFlags, eventCount, events, stormCount, storms}`; optional `?tf=daily|weekly|monthly` filters levels by timeframe; `?view=compact` returns numeric fields instead of display strings (new in 0.1.0, additive — the default answer is byte-unchanged); unknown ticker → 404 |
| `GET /api/v1/openapi.json` | the OpenAPI 3 spec for both tiers (new in 0.1.0), built by `build_openapi.py` |
| `GET /api/v1/changelog` | `{from, to, levels, tickersChanged, perTicker, storms}` — per-ticker counts of new / retired / newly-broken / re-rated levels between the previous retained dataset and the current one (new in 0.1.0); storms counts are stated only where a dataset genuinely carries the storms surface |
| `GET /api/v1/versions` | `{product, apiVersion, current, note, versions}` — the versions index (new in 0.0.8): every retained dataset with its own lensRelease, dataThrough, SPY close, surfaces and notes |
| `GET /api/v1/meta?dataset=<DS>` | the meta answer for a retained older dataset (new in 0.0.8): that dataset's own lensRelease / dataThrough / surfaces, with events/storms blocks only where the dataset genuinely carries them; unknown dataset → 400 |
| `GET /api/v1/levels/<SYM>?dataset=<DS>` | one ticker exactly as dataset `<DS>` published it (new in 0.0.8): `{ticker, dataset, lensRelease, dataThrough, referenceClose, surfaces, count, levels, bands, maFlags}` plus `events` / `storms` only where that dataset has them; `?tf=` still applies; unknown dataset → 400, unknown ticker → 404 |
| `GET /api/v1/events` | `{type, label, lensRelease, dataThrough, date, count, tickers, events}` — every "MA meets level" event, grouped by ticker (only tickers with events appear) |
| `GET /api/v1/storms` | `{label, lensRelease, dataThrough, date, count, tickers, storms}` — every storm, grouped by ticker, verbatim from the Lens v2.2.4 enriched payload (new in 0.0.6) |

### 2. Static export (hosting form)

`static/` mirrors the same contract as plain files, for edge
hosting that never sleeps (GitHub Pages target; Cloudflare Pages
alternative). It is generated from the service itself
(`python3 make_static_export.py`), so the bytes are the service's
own answers and the two forms cannot drift.

| Service path | Static file |
|---|---|
| — (landing page, static only) | `static/index.html` |
| `GET /healthz` + `/api/v1/meta` | `static/index.json` |
| `GET /api/v1/meta` | `static/api/v1/meta.json` |
| `GET /api/v1/tickers` | `static/api/v1/tickers.json` |
| `GET /api/v1/catalogue` | `static/api/v1/catalogue.json` |
| `GET /api/v1/levels/<SYM>` | `static/api/v1/levels/<SYM>.json` |
| `GET /api/v1/events` | `static/api/v1/events.json` |
| `GET /api/v1/storms` | `static/api/v1/storms.json` |
| `GET /api/v1/versions` | `static/api/v1/versions.json` |
| `GET /api/v1/meta?dataset=<DS>` | `static/api/v1/history/<DS>/meta.json` |
| `GET /api/v1/levels/<SYM>?dataset=<DS>` | `static/api/v1/history/<DS>/levels/<SYM>.json` |
| `GET /api/v1/openapi.json` | `static/api/v1/openapi.json` |
| `GET /api/v1/changelog` | `static/api/v1/changelog.json` |
| — (CSV twin of the catalogue) | `static/api/v1/catalogue.csv` |
| — (CSV twin of one ticker's levels) | `static/api/v1/levels/<SYM>.csv` |

**The Premium tier is a third form** (new in 0.1.0): a
Cloudflare Worker on its own base URL serving the key-gated
computed endpoints (`/api/v1/premium/screen`, `/nearest`,
`/diff`, `/signals`, `/signals/<SYM>`, `/export/…`). Its code
and deploy runbook live in `worker/`; its data comes from an R2
mirror of this export plus the publish-time artifacts in
`premium-artifacts/`. It is a sibling doorway, not a proxy: it
cannot break this static site, and this site cannot break it.

**`?tf=` cannot be static.** A file server cannot run queries, so
the static per-ticker file always carries every timeframe; clients
filter client-side on each level's `tf` field. **The `?dataset=`
selector cannot be static either** — each retained dataset gets
its own `history/<dataset>/` folder instead (new in 0.0.8).
Everything else — counts, ratings, bands, maFlags, events,
storms — is identical between the forms (verified at the v0.0.6
staging build: 100 ticker files, 32,653 levels total, 483 events
across 95 tickers, 527 storms across 100 tickers, service bytes
equal to static bytes on every endpoint including all 100
per-ticker files; re-verified at the v0.0.7 build by
`smoke_test.py` — parity 105/105 endpoint files, plus the
combined `index.json`; re-verified at the v0.0.8 build —
46/46 checks, parity on all 914 endpoint files including the
808 history files, and the 104 unversioned default files
byte-identical to the v0.0.7 export by tree hash).

## Publish state (Dec 21, 2026)

**Built, awaiting David's publish tap: API v0.1.0** (Dec 21,
2026) — the Premium tier release; see the "New in 0.1.0" entry
above and `V010_BUILD.md`. The Standard half is committed in
the publish tree ready to push (Pages serves it on push, as
usual). The Premium Worker is built and locally verified but
NOT deployed: it needs a free Cloudflare account (a human
step) — exact remaining steps in `worker/README.md`. Until
both halves ship, the live site continues to serve v0.0.9.

**Published: API v0.0.9** (Dec 19, 2026, on David's release
call) — Strange's fix pass; see the "New in 0.0.9" entry above
and `V009_BUILD.md`. Prior: **API v0.0.8** (published Dec 19,
2026) — the older-Lens feature release: the
`?dataset=` selector and `/api/v1/versions` index on the service,
the `history/<dataset>/` tree on the static export, every
retained dataset (data_v152–data_v160) served under its own Lens
release and data-through labels, events only where Lens
genuinely computed them (data_v159 + current), storms only for
the current dataset. Verified by `smoke_test.py` (46/46:
versioned labels and SPY closes for the older datasets, JSON
400s for unknown datasets, default files byte-identical to the
v0.0.7 export, service↔static parity on all 914 endpoint
files). The live site still serves v0.0.7. See `V008_BUILD.md`.

**Live: API v0.0.7** (published Dec 19, 2026, on David's tap) —
the fixes/testing release: non-`GET` methods now answer a JSON
405 instead of the bare HTML 501 (see "New in 0.0.7" above and
`V007_BUILD.md`). Data, counts and GET behaviour are identical to
v0.0.6; the static export was regenerated from the bumped service
and `smoke_test.py` passes 25/25 (JSON 405s on POST/PUT/DELETE/
PATCH/HEAD/OPTIONS, GET routes unchanged, byte parity 105/105).
The release also carries the page-polish fixes found by the
real-browser pass over the v0.0.6 page: grammatical event
sentences in the try-it panel, singular/plural catalogue counts,
de-duplicated MA flags in the levels table, and an endpoints
table that wraps at phone width.

**Live: API v0.0.6** (published Dec 19, 2026, on David's tap) —
the experience release: data catch-up to Lens v2.2.4 / `data_v160`
(through the Dec 18, 2026 close), the storms surface (527 storms
across 100 tickers, served verbatim from the v2.2.4 enriched
addendum), the new `/api/v1/catalogue` summary, and the docs-page
experience pass (persistent header strip, searchable catalogue,
try-it panel with readable renderings, human per-ticker view, copy
buttons). Staged verification Dec 19, 2026, against the locally
running service: healthz/meta report 0.0.6 / 2.2.4 / 2026-12-18;
events total 483 across 95 tickers and match Lens's own
`ma_meets_level_v160.json` event-for-event (kind split 372 level /
107 band / 4 storm edge); storms total 527 across 100 tickers and
match the enriched addendum object-for-object; all 100 `data/`
files byte-identical to the `data_v160` source (32,653 levels,
7,124 bands, 1,193 MA flags); service response bytes equal static
export bytes on meta, tickers, catalogue, events, storms and all
100 per-ticker files; `?tf=` filter and unknown-ticker 404 intact;
the landing page's own scripts were exercised headlessly against
the staged export (catalogue search, every try-it endpoint, the
SPY and BRK.B ticker views — 14/14 checks pass). Published as
commit `cc91ddf` on `main` of `david-chern/grasshopper-lens-api`
and commit `f9365d1` on the `gh-pages` branch of
`david-chern/otb-trade-desk`, and cold-verified live (meta reports
0.0.6 / 2.2.4 / 2026-12-18, 483 events, 527 storms).

**Live: API v0.0.5** (published Dec 18, 2026, on David's tap) —
the "MA meets level" events surface (Lens v2.2.1, 524 events
across 95 tickers, `data_v159` through 2026-12-17) plus the
landing-page developer-experience pass. Published as commit
`6046247` on `main` of `david-chern/grasshopper-lens-api` and
commit `baa449c` on the `gh-pages` branch of
`david-chern/otb-trade-desk`.

**Live: API v0.0.4** (published Dec 18, 2026, on David's tap) —
the data sync to Lens v2.1.9 (`data_v159`, data through
2026-12-17). Staged verification Dec 18, 2026: meta/index/healthz
consistent at 0.0.4 / 2.1.9 / 2026-12-17; ticker catalogue 100
symbols identical to the `data_v159` source set; all 100
per-ticker files field-for-field identical to the `data_v159`
source (levels, bands, maFlags — 32,600 levels total); service
bytes equal static bytes on the sampled tickers. Published as
commit `8277c5d` on `main` of `david-chern/grasshopper-lens-api`
and commit `c37afc5` on the `gh-pages` branch of
`david-chern/otb-trade-desk`. Post-push cold fetch of the live
site confirmed `index.json` and `api/v1/meta.json` serving
0.0.4 / 2.1.9 / 2026-12-17, and the live SPY levels file
byte-identical to the staged copy (226 levels, 41 bands,
2 maFlags).

**Live:** https://david-chern.github.io/grasshopper-lens-api/ —
GitHub Pages serving the export from the `main` branch of the
public repo `david-chern/grasshopper-lens-api` (the export is the
only thing in that repo). The same export also sits on the
`gh-pages` branch of `david-chern/otb-trade-desk`. API v0.0.3
added the root `index.html` landing page; v0.0.2 served the data
paths only, so the bare root URL returned Pages' "Site not found"
404.

## Direction — Dec 18, 2026 (David, voice call): the API user experience is a first-class requirement

David: "Make sure that on Portal in general, like for the API user, it's a good experience and everything looks good… make it professional and smooth and good for the user." David is not an experienced API user himself; the bar is that a first-time user can succeed without help. Consequences for GLA v0.0.5 and the Portal surfaces that present the API:
- The landing/docs page gets a real developer-experience pass in v0.0.5: plain-language quickstart, copy-paste examples (curl + browser), a field glossary (what a level, band, MA flag, and alert event are, in plain words), honest data-through labeling, and visible version stamps.
- Portal's own API presentation gets the same polish standard under the v0.5.0 UI cleanup (the interactive console remains in the post-v0.5.1 playgrounds pass, per David's Dec 18 decision).
- Peter walks David through the finished API experience visibly when it ships, step by step, per his standing preference for new builds.

## Deliverable — Dec 18, 2026 (David, voice call): GLA v0.0.5 launch video

David directed: when GLA v0.0.5 ships, build "a really, really good video" for it — a walkthrough that teaches the API (helpful for David himself and for any first-time user). Per the standing Portal video standard (Peter's delegated call, Dec 18, 2026): real product screens for the product subject (the live docs page, real example calls and their real JSON answers), scripted narration, captions + transcript, posted to the Portal video library when ready. The video ships with/just after the v0.0.5 publish, not before the API it shows is live.
- Quality bar (David, same call): "only once the release comes out, that way you could have real footage… make it really good. Interactive 2026, not like a 2015 or 2000 type video." So: shot from the LIVE v0.0.5 after publish (no staging footage), modern production — tight pacing, animated callouts, chapter markers matched to the quickstart steps, captions + transcript, and the docs page cross-links each step to the video chapter so the guide and video work together interactively.
