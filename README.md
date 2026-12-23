# Lantern Bay Kart Cup

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/Lethang03/kart-racer-game-makefun/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/Lethang03/kart-racer-game-makefun/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

A complete, original kart racer that runs from static files with
**zero network requests**. Sunset over Lantern Bay: 8 karts on a
lantern-lit harbour circuit — crests, hairpins, a chequered start arch,
a cheering grandstand — and you start **8th on the grid**. Three laps
later, somebody crosses the line first. Make it you.

- **7 rival drivers** (Mira, Otto, Suki, Bram, Noa, Felix, Pico) with
  racing lines, banana-dodging, item use and mild rubber-banding.
- **Item boxes** (`?` rows across the road): ▲ Turbo Flame boost,
  ◉ Pearl Shield, ☾ Banana Peel to drop behind you, ★ Lantern Star.
  Trailing racers get luckier rolls; leaders get defence.
- **Drift boost** — hold SHIFT while steering, release for flames.
  Cyan boost pads, off-track slowdown, spin-outs, shield saves.
- **Full race HUD** — lap counter, big position, live standings strip,
  minimap with all 8 karts, item slot, speedometer, best lap,
  countdown lights and a complete results table.

## Play

Open `game/index.html` in a desktop browser (Chrome recommended).
The frame is designed wide (1280×480) and scales to your window.

- **Keyboard** — ↑/W accelerate, ↓/S brake, ←→/A D steer,
  **SHIFT**+steer drift (release = boost), **SPACE** use item,
  **P**/Esc pause, **H** help, **M** sound, **R** restart,
  **Enter** start
- **Mouse** — click to start the race and to use the held item

Every pixel is drawn procedurally on canvas and every sound —
engine, countdown, pickups, boosts, finish fanfare — is generated
with WebAudio. There are no assets and no network requests.

## Layout

- `main.ts` — make.fun entrypoint (Node 22+): deterministically writes
  `game/`, `screenshots/` and `dossier.json` to the output directory
  (`MAKEFUN_OUTPUT_DIR`, else `/output`, else `./output`).
- `game/index.html` — the whole game: track, karts, items, AI, HUD
  and sound in one static file.
- `screenshots/` — four real renders at 1280×480 (cover race frame,
  starting grid, item pickup, results).
