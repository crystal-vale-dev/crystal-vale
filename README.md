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
