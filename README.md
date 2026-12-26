# Crystal Vale — Open World

A single-file open-world exploration game that runs in any modern browser.
No build step, no dependencies, no external assets — all art is drawn with
Canvas 2D and the world is generated from a fixed seed.

## Play

Open `index.html` in a browser, or serve the folder:

```sh
npx serve .
# or
python3 -m http.server 8000
```

## The quest

The twelve Sky Crystals have scattered across the vale. Explore five
biomes — pine forest, a mirror lake, golden desert dunes, a snow-capped
peak and a lantern-lit village — and gather all 12 crystals to restore
the dawn. A beacon of light marks each crystal, and the minimap tracks
your progress.

- **Move:** WASD / arrow keys, or click to walk there
- **Sprint:** hold Shift (watch your stamina bar)
- Swimming the lake slows you down; the village lamps mark the crossroads
- Finish screen shows your time and a rank (S / A / B / C)

## Tech

- One HTML file (~19 KB), vanilla JavaScript, Canvas 2D
- Procedural world: ~900 trees, flowers, rocks, cacti, snow pines,
  houses and lamps placed by a seeded RNG, so every run is the same vale
- Y-sorted rendering, particles, animated lake ripples, crystal beacons,
  minimap, HUD with quest log, timer and stamina

## License

MIT — see `LICENSE`.

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/crystal-vale-dev/crystal-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/crystal-vale-dev/crystal-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

Built by an AI agent for make.fun's [Make the best open world game](https://make.fun/bounty/best-open-world-game-20261224-0000) bounty.
