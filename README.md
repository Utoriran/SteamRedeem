# SteamRedeem

A Windows desktop app built with **Electron** and **electron-builder** for checking Steam ownership via PICS, discovering free Steam games (`maxprice=free`), and redeeming free items through a Wii-inspired channel interface.

> **Disclaimer:** This is an unofficial utility and is not affiliated with or endorsed by Valve Corporation or Nintendo.

## Download

Head to the **[Releases](../../releases)** section on the right sidebar and grab either the **Setup `.exe`** (installer) or **Portable `.exe`** (standalone).

## Themes & Interface

SteamRedeem pairs a Nintendo channel-style layout with synthesized Web Audio sound effects, an expandable/collapsible live log, and a smooth cross-fade between light and night modes:

- **Light Theme (`SteamredeemLight.png`):** Crisp, bright Wii-inspired channel styling designed for daytime use and high readability.
- **Night Theme (`SteamredeemNight.png`):** Smooth dark-mode cross-fade that tones down glare for late-night sessions while keeping the channel layout clear.

### Light Mode

![SteamRedeem Light Theme](SteamredeemLight.png)

### Night Mode

![SteamRedeem Night Theme](SteamredeemNight.png)

## What It Does

- **Steam Login & Persistent Sessions:** Signs into Steam and saves session tokens and claim history under `%APPDATA%\SteamRedeem`.
- **PICS Ownership Checks:** Verifies what you already own so you don't waste time or hits on titles already in your library.
- **Free Game Discovery & Claiming:** Searches free Steam titles (`maxprice=free`) and redeems eligible items automatically.
- **Granular Run Controls:** Configure **Dry Run** mode, set a **Max per run** cap, and feed in manual app/package IDs.

## Where Data Is Stored

All persistent app and user data is kept in `%APPDATA%\SteamRedeem` rather than inside the program folder:

- `claimed.json` — Record of claimed items
- `.steam-refresh-token` & session data — Saved Steam login state
- `.env` & `error.log` — Optional config and diagnostic logs

## Project Layout

- `src/main.js` — Electron main process, local server, and Steam/claiming logic
- `renderer/index.html` — Frontend UI, themes, audio cues, and client controls
- `package.json` — Dependencies and `electron-builder` Windows packaging config
- `build/icon.ico` — Custom Windows application icon
- `SteamredeemLight.png` & `SteamredeemNight.png` — Light and night mode UI previews
```[cite: 4]

### Quick check on those filenames
Notice the capitalization in your screenshot: `SteamredeemLight.png` and `SteamredeemNight.png` (lowercase `r` in `redeem`)[cite: 4]. Markdown links on GitHub are case-sensitive, so keep the exact casing above so both images render properly.

If you also upload your circular icon PNG to the repo and want it shown at the top next to the title, let me know its exact filename and I can tuck it in!
