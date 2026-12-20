# Starfall Slam Duel

[![Smoke check](https://github.com/Vietanh252531/starfall-slam-duel/actions/workflows/smoke.yml/badge.svg)](https://github.com/Vietanh252531/starfall-slam-duel/actions/workflows/smoke.yml)

A fast arcade basketball duel against rival shooters. Drag to aim, read the wind and moving hoop, release to throw, and reach the target score before your opponent.

**[Play in your browser](https://vietanh252531.github.io/starfall-slam-duel/)**

![Starfall Slam Duel key artwork](assets/keyart.webp)

## Features

- Eight rival opponents with different speed and accuracy
- Easy, Normal and Hard difficulty with different targets, timing, hoop movement and wind
- Multiple arenas, day/dusk variants, music and sound effects
- Daily Duel with seeded matchup and win streak
- Coins, unlockable visual balls, gallery and awards
- Match statistics for baskets, swishes, streaks and coins earned
- Tutorial with skip option and local progress saving

## Controls

- Drag with mouse or touch to aim
- Release to throw
- Watch the wind indicator and moving hoop before releasing
- Reach the target score before the rival or finish ahead when time expires

## Engineering highlights

- Canvas-based physics for throws, wind, rim/hoop interaction and scoring
- Rival AI with configurable reaction interval and aiming error
- Seeded daily matchup, progression, economy, awards and local persistence
- Optimized WebP artwork and MP3 audio for static browser delivery

## Project structure

```text
index.html      Game UI, physics, rival AI, progression and audio
assets/         Arenas, rivals, balls, music and sound effects
tests/          Repository smoke checks
```

## Run locally

```bash
python3 -m http.server 8000
```

Open http://localhost:8000. A local server is recommended because browsers restrict some asset loading from `file://` pages.

## Quality checks

```bash
node tests/smoke.mjs
```

The smoke check verifies the entry page, title and every local script/style/image reference used by `index.html`. GitHub Actions runs the same check on every push and pull request.

## Compatibility and performance

- Modern desktop and mobile browsers with WebGL/Web Audio support
- Keyboard/mouse and touch controls where listed above
- Static hosting only; no backend or account is required
- Progress/settings are stored locally in the browser when the game provides them
- For the smoothest experience, use hardware acceleration and close unused GPU-heavy tabs

## Repository notes

This is the clean standalone portfolio build. Private project files, credentials and customer data are not included. Third-party libraries retain their own licenses.

Copyright © 2026 Viet Anh / Merge Bakery Studio. All rights reserved.
