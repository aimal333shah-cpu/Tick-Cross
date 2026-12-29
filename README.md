# Tick & Cross — Windows Offline Game

This repository contains a self-contained offline Tick & Cross desktop game and its Windows installer configuration.

## Features
- Play against the computer (minimax opponent)
- Two-player local mode
- Win/draw score tracking
- New round and reset controls
- Sound effects with mute toggle

## Build locally
1. Install Node.js 22 or newer.
2. Run `npm install`.
3. Run `npm run dist`.
4. Find the Windows installer in `release/`.

The game itself runs locally and does not require an internet connection, account, or API key.

Successful GitHub Actions builds publish the Windows `.exe` installer under Releases.
