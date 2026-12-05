<div align="center">
  <img src="assets/solure.png" width="112" height="112" alt="Solure logo" />
  <h1>Solure</h1>
  <p>Fishing automation and biome, aura, and merchant detection for Sol’s RNG.</p>

  [![Release](https://img.shields.io/github/v/release/vexsyx/Solure?style=flat-square&color=258bca&label=Latest)](https://github.com/vexsyx/Solure/releases/latest)
  [![Downloads](https://img.shields.io/github/downloads/vexsyx/Solure/total?style=flat-square&color=258bca)](https://github.com/vexsyx/Solure/releases)
  ![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-258bca?style=flat-square)

  **[Website](https://solure.vexsys.site) · [Downloads](https://github.com/vexsyx/Solure/releases) · [Support](https://discord.gg/solsniper)**
</div>

## What’s included

| | Features |
| :-- | :-- |
| Fishing | Reeling, selling, daily shop purchases, reconnect, and session statistics. |
| Routes | Keyboard route recording, editing, testing, importing, and exporting. |
| Detection | Roblox-log biome, aura, and merchant tracking, filters, and pings. |
| Biome rules | Use consumables and swap gear in selected biomes, with merchant conditions and timed repeats. |
| Notifications | Multiple Discord webhooks with separate fishing and detection destinations. |
| Recording | Biome-triggered or manual recordings, system audio, and optional microphone input. |
| Remote controls | Discord commands for your linked computers, Roblox-only snapshots, and optional authenticator protection. |

## Getting started

1. Download **Solure.exe** from a [release](https://github.com/vexsyx/Solure/releases). Component archives are downloaded by the app; you don’t need to extract them yourself.
2. Open Solure and review the agreements. On first launch, the loading screen downloads the OCR runtime and app assets. Updates download changed component versions automatically.
3. Open Sol’s RNG. Choose the fishing route and the modes you want on Overview. Review the camera-alignment guide before using a route.
4. Configure selling and other automation as needed. If you want notifications, add your Discord webhook under Webhooks and test it.
5. Press **Start Solure**, or use your configured start hotkey. You can enable fishing, detection, or both.

Requires **64-bit Windows 10/11**, Roblox, and an internet connection for initial setup and online features. You do not need Python or Tesseract. Text recognition uses a separately downloaded local PaddleOCR runtime.

## Biome rules

Add a rule, choose its biomes, and add actions in execution order. Custom items use the exact inventory name; Solure creates the exact Luau search automatically. Same-name Godly Potion variants also use their configured colors.

For example: use a Warp Potion once, then use Heavenly Potions in batches of 10 at your chosen interval while the biome lasts. Repeated actions enter the quantity once and click Use on a timer. A verified stock count limits the initial batch; if the remaining stock becomes smaller than that fixed batch, Solure advances to the next action.

> [!IMPORTANT]
> A one-time action placed below a continuous action waits until that action runs out of stock or cannot fill another batch. Put one-time actions first if you want them to run immediately.

Rules can be imported and exported individually or together. A rule stops when its biome ends or a configured merchant condition no longer permits it.

## Discord controls

Link Discord in the app, enable Remote Controls, and use **Add commands to Discord**. `/panel` lets you choose a linked computer and control it. `/security` configures optional authenticator protection. Your computer must have Solure open for commands that operate the app; fishing and detection can be stopped.

Server administrators can configure their own server’s notification settings. They cannot use those settings to issue remote commands to your computer.

## Settings and troubleshooting

- Settings, logs, diagnostics, and downloaded components are stored in `%APPDATA%\Solure`.
- OCR and asset packs are verified against the app’s pinned SHA-256 checksums before installation. Valid cached packs work without downloading again. Recognition runs locally.
- If a route, menu, or purchase fails, export the session log from **Logs** and include your app version and relevant diagnostics when asking for [support](https://discord.gg/solsniper).
- If the app pauses after physical input, use the input notice to resume or stop fishing. Its timer resumes fishing automatically if you don’t choose a button.

## Releases and license

Solure is **closed source**. This repository contains release downloads, documentation, and public assets. Use of the app is governed by its [EULA](EULA.txt) and [Privacy Policy](PRIVACY.md).

Component-only releases are marked as prereleases and contain the downloadable runtime packs, not an app update.

The OCR component uses [PaddleOCR-json](https://github.com/hiroi-sora/PaddleOCR-json) and [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR). Third-party notices accompany the component package. Default route credits and other contributors are listed in the app.

---

Made by [vex](https://vexsys.site). If you’d like to support development: [Ko-fi](https://ko-fi.com/vexsyx).

## Data and assets

Solure's [fish catalog](data/fish-data.json), [icons and artwork](assets), and [runtime icon pack](assets/lucide-icons.json) are hosted here. The app downloads and caches resources locally. Keep file names stable when updating an asset.

Shared biome, aura, merchant, gear, and item catalogs remain in [OysterDetector](https://github.com/vexsyx/OysterDetector). Solure does not move those files.

Fish catalog credit: [FishScope](https://github.com/cresqnt-sys/FishScope-Macro), with its [license](licenses/FishScope-data-LICENSE.txt). Lucide icons include their [license](assets/lucide-icons/LICENSE).
