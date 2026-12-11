# Privacy Policy: zKill Overlay for EVE Online

*Last updated: December 10, 2026*

**zKill Overlay for EVE Online** ("the app") is a free, fan-made Windows overlay that shows zKillboard and EVE ESI data next to the game. This page explains, in plain language, what the app does with information.

**Short version: the app has no accounts, no analytics, no advertising and no tracking. The developer does not run any server and never receives any data from you. Everything the app saves stays on your PC.**

## What the app saves on your PC

The app stores two small files in its own app-data folder on your computer:

- **Settings**: window size and position, transparency, your two hotkeys, which tab you last used, link preference, your militia (optional), the map frame-rate cap, and the optional "Your contact" text described below.
- **Cache**: recent lookup results (for example pilot names and their IDs, kill lists) so the app does not ask the same question twice.

This data never leaves your PC except as described in the next section. Removing the app (Settings → Apps → Installed apps → Uninstall) removes these files.

## What the app sends over the internet

The app connects to the following public services. It uses **no login or EVE Single Sign-On**, so it never sees your EVE account, password, characters or game data.

| Service | Address | What is sent | Why |
|---|---|---|---|
| zKillboard API | `zkillboard.com/api` | The ID of the pilot, corporation, alliance, ship, system or militia you looked up | Kill lists and statistics |
| zKillboard live feed (R2Z2) | `r2z2.zkillboard.com` | Nothing about you (it just reads the public feed) | Live kills on the 3D map |
| EVE ESI (CCP Games) | `esi.evetech.net` | The names you typed or pasted (for example pilot names from Local) and IDs derived from them | Turning names into IDs, pilot details and militia, Faction Warfare data |
| EVE image server (CCP Games) | `images.evetech.net` | The ID of the portrait, logo or ship picture being shown | Pictures |
| zKillboard website (only if you open the **zKill Web** tab) | `zkillboard.com` | Whatever you do on that website, like in any browser | Browse zKillboard inside the overlay |

Like any internet request, these services can see your **IP address** and the time of the request. Their own privacy policies apply to what they do with it.

### The optional "Your contact" setting

zKillboard and ESI ask tools to identify themselves. In **Settings → Your contact** you can type an email address or an EVE character name. This is **optional and empty by default**. If you fill it in, it is saved on your PC and sent in the `User-Agent` header of requests to zKillboard and ESI so the people who run those services can contact you if your tool causes a problem. If you leave it empty, nothing about you is added. Only enter something you are comfortable sharing with those services.

### The zKill Web tab

The **zKill Web** tab shows the real zkillboard.com website inside the overlay, locked to zkillboard.com. That website may store cookies in the app's own browser storage on your PC, exactly like a normal browser would, and it is run by zKillboard, not by the developer. You can ignore that tab entirely and the rest of the app works the same.

## What the app does NOT do

- It does **not** collect, sell or share personal information.
- It does **not** include analytics, crash reporting, advertising or tracking.
- It does **not** read, hook, inject into or modify the EVE client, your screen, your files or your clipboard (it only reads text you paste into it yourself).
- It does **not** require an account of any kind.
- It does **not** update itself; updates come through the Microsoft Store.

## Children

The app is a general-audience utility and does not knowingly collect any information from anyone, including children.

## Changes to this policy

If the app ever changes what it does with information, this page will be updated first and the "Last updated" date above will change.

## Not affiliated with CCP Games

EVE Online, the EVE logo and all associated logos and designs are the intellectual property of CCP hf. This app is an independent fan-made tool and is **not affiliated with, endorsed by or sponsored by CCP Games or zKillboard**.

## Contact

Questions about this policy: open an issue at <https://github.com/rowezachariah15-ui/eve-zkill-overlay-download/issues>.
