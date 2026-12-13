# SteamRedeem

A Windows desktop app built with **Electron** and **electron-builder** for checking Steam ownership via PICS, finding free Steam games (`maxprice=free`), and redeeming free items.

## Features
- **Steam Login & Saved Session:** Logs into Steam and stores session data and claim history in `%APPDATA%\SteamRedeem`.
- **Ownership & Free Game Checks:** Checks owned items via PICS, skips already-owned/claimed titles, and searches free Steam games.
- **Run Controls:** Supports dry runs, **Max per run** limits, and manual IDs.
- **Wii-Style Interface:** Features a channel-style UI, sound effects, dark mode cross-fade, and an expandable live log.

## Downloads
Grab the latest Windows installer or portable `.exe` from the **Releases** section on the right side of this page.

## Data Storage
App data such as `claimed.json`, session files, and logs are stored in `%APPDATA%\SteamRedeem`.
