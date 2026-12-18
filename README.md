# Grasshopper Lens API — GitHub Pages source

This branch is the published static export of the Grasshopper Lens API
(Standard tier). It contains only precomputed answer files generated
from the Lens API service (`make_static_export.py`); it is not a
working branch — do not merge it into other branches.

- API version: 0.0.2
- Serves: Lens v2.1.8, dataset data_v158, data through 2026-12-16

Paths mirror the service contract: `index.json` (health + meta),
`api/v1/meta.json`, `api/v1/tickers.json`,
`api/v1/levels/<SYM>.json`.
