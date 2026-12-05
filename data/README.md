# Solure data

`fish-data.json` contains the fish catalog. `routes/` contains the default fishing paths. `solure-data.json` contains the live defaults used by Solure: fishing paths, shop paths, credits, and icon metadata.

Solure checks this data at **00:00 UTC** each day and checks missed refreshes on startup. Valid updates apply to the open app. Custom paths are kept, and an already-running path finishes with the steps it started with. Invalid or unavailable updates keep the last valid cache and retry after five minutes.

The other catalogs are included as fallback snapshots. Their live sources remain in OysterDetector (and MetaDetector for send-all configuration); see `catalog-sources.json`. Updating these copies does not change their original repositories.

Edit default fishing paths in `routes/`. Their files are fetched at each daily refresh; `route_files` in `solure-data.json` lists which defaults to load. `shop-routes.json`, `credits.json`, and `lucide-icons.json` are fetched separately too. Paths use the same format as the app's route exporter.
