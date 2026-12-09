# EVE zKill Overlay

**Keep zKillboard one hotkey away while you fly.** A sleek, always-on-top overlay for EVE Online: look up pilots, scan Local, browse zKillboard, and watch kills light up a live 3D map of New Eden, all without alt-tabbing.

<p align="center">
  <img src="screenshots/01-search-pilot.png" width="300" alt="Pilot search with threat card">
  <img src="screenshots/07-map-kill-card.png" width="430" alt="3D live kill map with kill card">
</p>

*(Screenshots use fictional demo data.)*

## ⬇️ Download

### [Download EVE zKill Overlay v0.1.0 for Windows (zip, ~154 MB)](https://github.com/rowezachariah15-ui/eve-zkill-overlay-download/releases/latest)

All versions are on the [Releases page](https://github.com/rowezachariah15-ui/eve-zkill-overlay-download/releases).

## Install (Windows, about 1 minute)

1. Download the **`.zip`** from the [latest release](https://github.com/rowezachariah15-ui/eve-zkill-overlay-download/releases/latest).
2. Right-click the zip → **Extract All…** → pick a folder (for example your Desktop).
3. Open the extracted folder and double-click **`EVE zKill Overlay.exe`**.

No installer, no login, no EVE account linking.

### "Windows protected your PC" (SmartScreen)

The app is **not code-signed** yet, so Windows SmartScreen may show a blue warning. This is normal for small indie tools:
click **More info**, then **Run anyway**.

## ⚠️ Set EVE to Fixed Window or borderless

Overlays **can't draw on top of true fullscreen** games. In EVE go to **Esc → Display & Graphics → Display Mode** and choose **Fixed Window** (or a borderless/windowed option).

## ⌨️ Hotkeys

| Keys | What it does |
|---|---|
| **Ctrl + Shift + Z** | Show / hide the overlay |
| **Ctrl + Shift + X** | Click-through on / off (mouse clicks pass through to the game) |

Both hotkeys are global (they work while EVE has focus) and can be changed in **Settings**.

## What it does

| Tab | Features |
|---|---|
| **Search** | Type an **exact** pilot, corporation, alliance, ship or solar system name to see recent kills and losses: ship, victim, final blow, ISK value (colour-coded by size), time ago and system. Click a kill to open the full killmail. |
| **Threat card** | For pilots, corps and alliances: kills, losses, ISK killed/lost, **danger** and **gang** ratio gauges, top ships, last active, and a threat badge. |
| **Local** | Copy the names from EVE's **Local** list, paste them in, and get a compact list sorted by danger with kills, top ship and last activity. Click a pilot to open their card. |
| **zKill Web** | The full zkillboard.com inside the overlay. |
| **3D Map** | A 3D star map of New Eden with orbit / zoom / pan, **search-to-fly-to-system**, region and system labels, and a **live kill feed**: new kills appear as glowing pulses at their system, sized and coloured by ISK value. Hover or click a pulse for the kill card. **Heat** mode shows where kills have happened over the last 15 min / 1 h / 24 h. |
| **Settings** | Opacity slider, hotkeys, open links in the overlay or your browser, and your own contact for the API user-agent (optional). |

<p align="center">
  <img src="screenshots/02-local-check.png" width="300" alt="Local scan">
  <img src="screenshots/05-map-heat.png" width="300" alt="Heat map">
</p>

**Tip:** put your own email or EVE character name in **Settings → Your contact** if you like. It's optional and only goes into the `User-Agent` header of requests to zKillboard/ESI so they know who is asking. Nothing else is sent.

## 🛡️ Is it safe? Is it allowed?

- It is a **separate window** that floats on top of the game. It does **not** read, inject into, hook or modify the EVE client, and it does not read your screen or game files.
- It only uses **public web APIs**: [zKillboard](https://zkillboard.com) (kill lists, stats and live feed) and CCP's **EVE ESI** (turning names into IDs and back). No EVE login or SSO is used.
- Separate helper apps that only use public APIs are within **CCP's third-party-tool policy**. Use at your own discretion.
- Requests are rate-limited and cached to be gentle on zKillboard and ESI.

## Credits and notices

- Kill data and live feed: [zKillboard](https://zkillboard.com). Please consider supporting them.
- Game data and images: CCP Games (ESI and the EVE image server).
- Star map positions, names, security and gates: CCP's **EVE Static Data Export (SDE)** via [Fuzzwork's dump](https://www.fuzzwork.co.uk/dump/). The SDE is provided under CCP's Developer License Agreement.
- Built with Electron and three.js (both MIT). Fonts: Rajdhani and Inter (SIL Open Font License).

**EVE Online, the EVE logo, EVE and all associated logos and designs are the intellectual property of CCP hf.** All artwork, screenshots, characters, vehicles, storylines, world facts or other recognizable features of the intellectual property relating to these trademarks are likewise the intellectual property of CCP hf.

**This project is not affiliated with or endorsed by CCP or zKillboard.**
