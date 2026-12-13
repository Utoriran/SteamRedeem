# SteamRedeem

A Windows desktop app built with **Electron** and **electron-builder** for checking Steam ownership via PICS, discovering free Steam games (`maxprice=free`), and redeeming free items through a Wii-inspired channel interface.

> **Disclaimer:** This is an unofficial utility and is not affiliated with or endorsed by Valve Corporation or Nintendo.

## Download

Head to the **[Releases](../../releases)** section on the right sidebar and grab the latest Windows installer or portable `.exe`.

## What It Does

- **Steam Login & Persistent Sessions:** Signs into Steam and saves session tokens and claim history under `%APPDATA%\SteamRedeem`.
- **PICS Ownership Checks:** Verifies what you already own so you don't waste time or hits on titles already in your library.
- **Free Game Discovery & Claiming:** Searches free Steam titles (`maxprice=free`) and redeems eligible items automatically.
- **Granular Run Controls:** Configure **Dry Run** mode, set a **Max per run** cap, and feed in manual app/package IDs.
- **Wii-Style Desktop UI:** Built with a channel-style layout, synthesized Web Audio sound effects, smooth dark-mode transitions, and an expandable/collapsible live log.

## Where Data Is Stored

All persistent app and user data is kept in `%APPDATA%\SteamRedeem` rather than inside the program folder:

- `claimed.json` — Record of claimed items
- `.steam-refresh-token` & session data — Saved Steam login state
- `.env` & `error.log` — Optional config and diagnostic logs

## Project Layout

- `src/main.js` — Electron main process, local server, and Steam/claiming logic
- `renderer/index.html` — Frontend UI, audio cues, and client controls
- `package.json` — Dependencies and `electron-builder` Windows packaging config
- `build/icon.ico` — Custom Windows application icon
