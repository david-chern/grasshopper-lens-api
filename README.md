# Grasshopper Lens API

A read-only JSON API over the published Grasshopper Lens dataset.
The API computes nothing: the Lens engine already computed every
level, band and MA flag and saved one JSON file per ticker in
`data/`; the API serves those files.

- **API version:** 0.0.5 (its own version line)
- **Serves:** Lens v2.2.1, dataset `data_v159`
- **Data through:** 2026-12-17 (the Dec 17, 2026 close)
- **Ratings:** the v2.1.9 scale — `rating` is an integer and
  `ratingRaw` reads `"x/100"` (SCALE_MAX = 100 since Lens v2.1.8).
- **New in 0.0.5:** the "MA meets level" alert events Lens v2.2.0
  added — 524 events across 95 tickers from the Dec 17, 2026 close,
  served per ticker (`events` / `eventCount` in the levels answer),
  all at once (`GET /api/v1/events`), and summarised in meta. The
  underlying dataset is unchanged (`data_v159`, through 2026-12-17):
  the events surface is what is new, not the data. Events are built
  by `build_events.py` from the authoritative Lens datasets
  (`data_v159` flags diffed against `data_v158` flag identity keys,
  replicating the Lens page's own `maMeetsFor` computation) into
  `events/<sym>_events.json`; the `data/` files themselves stay
  byte-for-byte the Lens engine's output.

## Two forms, one contract

### 1. Python service (local / dev form)

Standard-library Python only, no frameworks:

```
python3 -m service.app        # from this folder; PORT env var overrides the port (default 8791)
```

| Path | Answer |
|---|---|
| `GET /healthz` | `{"status": "ok", "version": "0.0.5"}` |
| `GET /api/v1/meta` | product, apiVersion, lensRelease, dataThrough, plus an `events` summary (type, date, count, tickers) |
| `GET /api/v1/tickers` | `{"tickers": [...]}` — 100 symbols |
| `GET /api/v1/levels/<SYM>` | `{ticker, lensRelease, dataThrough, count, levels, bands, maFlags, eventCount, events}`; optional `?tf=daily|weekly|monthly` filters levels by timeframe; unknown ticker → 404 |
| `GET /api/v1/events` | `{type, label, lensRelease, dataThrough, date, count, tickers, events}` — every "MA meets level" event, grouped by ticker (only tickers with events appear) |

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
| `GET /api/v1/levels/<SYM>` | `static/api/v1/levels/<SYM>.json` |
| `GET /api/v1/events` | `static/api/v1/events.json` |

**`?tf=` cannot be static.** A file server cannot run queries, so
the static per-ticker file always carries every timeframe; clients
filter client-side on each level's `tf` field. Everything else —
counts, ratings, bands, maFlags, events — is identical between the
forms (verified at the v0.0.5 staging build: 100 ticker files,
32,600 levels total, 524 events across 95 tickers, service bytes
equal to static bytes on every endpoint including all 100
per-ticker files).

## Publish state (Dec 18, 2026)

**Staged, NOT published: API v0.0.5** (built Dec 18, 2026) —
the "MA meets level" events surface (Lens v2.2.1) plus the
landing-page developer-experience pass (plain-language quickstart,
copy-paste curl + browser examples, field glossary, visible version
stamps, honest data-through labeling). Dataset unchanged
(`data_v159`, through 2026-12-17). Staged verification Dec 18,
2026, against the locally running service: healthz/meta report
0.0.5 / 2.2.1 / 2026-12-17; events total 524 across 95 tickers
(per-ticker `eventCount` sums to 524; the events endpoint agrees);
service response bytes equal static export bytes on meta, tickers,
events and all 100 per-ticker files; all 100 tickers' levels, bands
and maFlags unchanged against the `data_v159` source (32,600 levels
total); `?tf=` filter and unknown-ticker 404 intact. The events
themselves were cross-checked three ways: the generator's diff
computation (524/95), the MA_PREV_FLAG_KEYS block embedded in the
Lens v2.2.1 page (matches the computed data_v158 key sets for all
100 tickers), and both JS and Python key-string semantics (both
524/95). Publish awaits David's separate decision; the live site
still serves v0.0.4.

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
