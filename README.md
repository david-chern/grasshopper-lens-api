# Grasshopper Lens API

A read-only JSON API over the published Grasshopper Lens dataset.
The API computes nothing: the Lens engine already computed every
level, band and MA flag and saved one JSON file per ticker in
`data/`; the API serves those files.

- **API version:** 0.0.4 (its own version line)
- **Serves:** Lens v2.1.9, dataset `data_v159`
- **Data through:** 2026-12-17 (the Dec 17, 2026 close)
- **Ratings:** the v2.1.9 scale — `rating` is an integer and
  `ratingRaw` reads `"x/100"` (SCALE_MAX = 100 since Lens v2.1.8).

## Two forms, one contract

### 1. Python service (local / dev form)

Standard-library Python only, no frameworks:

```
python3 -m service.app        # from this folder; PORT env var overrides the port (default 8791)
```

| Path | Answer |
|---|---|
| `GET /healthz` | `{"status": "ok", "version": "0.0.4"}` |
| `GET /api/v1/meta` | product, apiVersion, lensRelease, dataThrough |
| `GET /api/v1/tickers` | `{"tickers": [...]}` — 100 symbols |
| `GET /api/v1/levels/<SYM>` | `{ticker, lensRelease, dataThrough, count, levels, bands, maFlags}`; optional `?tf=daily|weekly|monthly` filters levels by timeframe; unknown ticker → 404 |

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

**`?tf=` cannot be static.** A file server cannot run queries, so
the static per-ticker file always carries every timeframe; clients
filter client-side on each level's `tf` field. Everything else —
counts, ratings, bands, maFlags — is identical between the forms
(verified at build: 100 ticker files, 32,600 levels total, SPY
696.09 at rating 17 / `"17/100"`).

## Publish state (Dec 18, 2026)

**Live:** API v0.0.4 — published Dec 18, 2026, serving Lens
v2.1.9 data through the Dec 17, 2026 close (the data sync to
Lens v2.1.9, `data_v159`, data through 2026-12-17). Verified
Dec 18, 2026: meta/index/healthz consistent at 0.0.4 / 2.1.9 /
2026-12-17; ticker catalogue 100 symbols identical to the
`data_v159` source set; all 100 per-ticker files field-for-field
identical to the `data_v159` source (levels, bands, maFlags —
32,600 levels total); service bytes equal static bytes on the
sampled tickers; cold-verified live after the push.

**Live:** https://david-chern.github.io/grasshopper-lens-api/ —
GitHub Pages serving the export from the `main` branch of the
public repo `david-chern/grasshopper-lens-api` (the export is the
only thing in that repo). The same export also sits on the
`gh-pages` branch of `david-chern/otb-trade-desk`. API v0.0.3
added the root `index.html` landing page; v0.0.2 served the data
paths only, so the bare root URL returned Pages' "Site not found"
404. v0.0.3's data payloads were unchanged from v0.0.2 (Lens
v2.1.8, `data_v158`, data through 2026-12-16).
