# Emergency feature controls

Edit `data/remotes.json` in `vexsyx/Solure` to temporarily disable features for clients running this implementation. Older app builds cannot read controls they did not ship with.

```json
{
  "schema_version": 1,
  "revision": "2026-12-07.2",
  "features": {
    "app": true,
    "automation.merchants.jester.exchanges": {
      "enabled": false,
      "reason": "Jester exchanges are disabled while an exchange bug is fixed."
    }
  }
}
```

The supplied file lists every supported switch. Set a value to `false`, or use an object with `enabled: false` and a reason shown to users. Set it back to `true` to lift the block. Missing keys default to enabled. This never enables a user's own toggle or starts a stopped mode.

A parent switch covers its children: `automation: false` disables all automation; `detection.npcs: false` disables NPC detection; `app: false` stops automation and detection while leaving the window open. Stop, shutdown, settings and the policy refresh remain available.

Disabling biome detection also blocks biome rules and Limbo Fishing so they cannot act on stale biome information. Disabling aura detection blocks Limbo Fishing. Disabling NPC detection blocks Auto Merchant; the Mari/Jester detection switches also block their respective merchant visits.

Clients check during startup and every 60 seconds in a background thread. Refresh Remote Data also requests a check. GitHub caching can affect when a published change is returned. The last valid file is kept in `%APPDATA%/Solure/remotes.json`; an unavailable or malformed response keeps the existing controls. With no previous valid response, features use their normal local settings. Re-enabling a mode does not automatically restart it.

Active input operations check the applicable switches before further presses. Fishing and detection mode disables cancel those modes; item/merchant/rule disables prevent further affected actions. Video recording is stopped if recording is disabled. User preferences are not rewritten.

Only known switch IDs, booleans and reasons are accepted. This file cannot supply executable code, commands, paths or replacement service URLs. It is fetched only from the fixed HTTPS Solure repository URL.

## Switch groups

- `fishing`: casting and reeling.
- `detection`: all detection; children select biomes, auras or NPCs and supported individual NPCs.
- `automation`: tools, biome rules, items, gear, merchants, daily shop, selling, Limbo Fishing, server joining, reconnect, loading, anti-AFK and aura-storage handling.
- `routes`: route playback, path recording/testing and camera alignment.
- `recording`: video recording.
- `rpc`: Discord Rich Presence and its arRPC startup.
- `remote_control`: remote game actions; `remote_control.snapshots` additionally controls Roblox snapshots. Stop requests remain available.
- `webhooks`: all webhook delivery, with fishing and detection children.
- `notifications`: desktop notifications.
- `telemetry`: community statistics uploads.

Bump `revision` when editing. Keep reasons short and describe the affected feature. Do not change IDs; add new switches in code before listing them here.
