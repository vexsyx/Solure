# Solure data

`fish-data.json` contains the fish catalog. `routes/` contains the default fishing paths. `solure-data.json` contains the live defaults used by Solure: fishing paths, shop paths, credits, and icon metadata.

Solure checks this data at **00:00 UTC** each day and checks missed refreshes on startup. Valid updates apply to the open app. Custom paths are kept, and an already-running path finishes with the steps it started with. Invalid or unavailable updates keep the last valid cache and retry after five minutes.

Shared item, gear, Biome Selector, biome, aura, merchant, rank, asset, and event catalogs are fetched from OysterDetector. The send-all configuration comes from MetaDetector. Those catalogs are not duplicated in this repository; `catalog-sources.json` lists their sources. Offline fallback snapshots belong in the private app bundle, not this public data folder.

Edit default fishing paths in `routes/`. Their files are fetched at each daily refresh; `route_files` in `solure-data.json` lists which defaults to load. `shop-routes.json`, `credits.json`, and `lucide-icons.json` are fetched separately too. Paths use the same format as the app's route exporter.

## Merchants

`merchant-stock-data.json` lists Mari and Jester purchases. `jester-exchange-data.json` lists exchange values, text/corner colors and the shared exchange order. See [merchants.md](merchants.md) for editing instructions. NPC arrival metadata remains in OysterDetector's `merchant-data.json`.

## Emergency feature controls

`remotes.json` can disable app features for clients that support it. Clients check at startup and every minute, and retain the last valid controls while offline. See [remotes.md](remotes.md) for the switches and examples.
