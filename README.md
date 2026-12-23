# Neon Harbor Kart

[![make.fun competition](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![make.fun rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/linerloop/neon-harbor-kart/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![make.fun reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/linerloop/neon-harbor-kart/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

Entered in make.fun's [Make the best kart racer game](https://make.fun/bounty/best-kart-racer-game-20261222-1600) competition.

An original top-down kart racer that runs offline in a desktop browser from static
files. You race 7 AI rivals over 3 laps of a neon-lit harbor circuit: grab item
crates, drift through corners to charge a boost, dodge oil slicks, and be first
across the finish line.

![Title screen](screenshots/1-start.jpg)
![Mid-race](screenshots/2-play.jpg)
![Results](screenshots/3-end.jpg)

## How to play

Open `game/index.html` in a desktop browser (or serve the folder:
`node serve.ts`, then visit http://localhost:8080). No network requests, no
build step, no dependencies — the whole game is one HTML file with inline
CSS/JS and Canvas rendering.

| Action | Keys |
| --- | --- |
| Drive | Arrow keys or WASD |
| Drift | Hold Shift while steering; release for a boost |
| Use item | Space |
| Reset to track | R |
| Mute | M |
| Start / race again | Enter or click |

## Features

- **Full race loop**: title screen, starting grid, 3-2-1 countdown, lap
  counter, live standings, minimap, finish detection and a results table.
- **7 AI rivals** with distinct skill levels, racing-line following, corner
  braking, slick avoidance, item tactics and mild rubber-banding.
- **Item system**: ? crates grant a boost, a shield, a droppable oil slick or
  a homing spark orb; trailing racers draw stronger items, leaders draw
  defensive ones.
- **Drift boost**: hold a drift through a corner to charge sparks, release
  for a speed burst. Boost pads, off-road slowdown, skid marks and particles.
- **Hand-drawn Canvas art**: sunset harbor water, island circuit with kerbs,
  trees, glowing lamps, animated crates and gradient karts — all original,
  no external assets.
- **Synth sound effects** via WebAudio (optional, mutable).

## Technical notes

- Track is a closed Catmull-Rom spline sampled into ~900 points; progress,
  laps and places come from unwrapped arc-length along the centerline.
- Kart physics: speed/steering model with drift state, soft kart-vs-kart
  collision, spin-outs, shields and homing projectiles.
- Screenshot modes for reproducible renders: `?shot=start|play|end&seed=1`.
- `main.ts` (Node 22) hands the entry in: it copies `game/` and
  `screenshots/` to the output directory and writes `dossier.json` with the
  vendored `vendor/makefun-game.ts` library, unchanged from the kit.

## License

MIT — see `LICENSE`.
