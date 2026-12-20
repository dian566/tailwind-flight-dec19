# TAILWIND — every ring flips the wind

[![make.fun](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/dian566/tailwind-flight-dec19/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/dian566/tailwind-flight-dec19/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

A mail plane, 8 sky-rings over a sunset valley, and one broken rule of
flying: **every ring you thread flips the wind 180°** — and the wind gets
stronger each time, 24 kt up to 50 kt. The tailwind that was pushing you
home becomes the headwind shoving you sideways off the line, and the fuel
gauge does not care.

Thread all 8 rings on 90 seconds of fuel (a missed ring resets ahead and
costs 6 seconds), then put her down slow and centered on the home strip.

Wind by ring: start →EAST 24 kt, then ←22, →26, ←30, →34, ←38, →42,
←46, and the landing approach in a →50 kt crosswind. Aim upwind of every
ring — it flips the moment you pass.

## Play

Open `game/index.html` in a desktop browser — one static file, no build,
no network. Or serve the repo root with `node serve.ts`.

- **Arrows / WASD** — pitch and roll
- **Mouse** — steer toward the pointer
- **Shift / Ctrl** — throttle up / down
- **Space** — boost (burns fuel 2.6×)
- **P** pause · **M** mute · **R** restart · **Enter** start

Chase view with the aircraft in frame, lit cockpit instruments, the next
target ring and the runway ahead, and altitude / speed / heading / fuel /
wind on the HUD. Sound is synthesized WebAudio (engine, ring chime, wind
flip, landing fanfare) — no audio assets.

V2 polish: swept shaded wings with a ground shadow, a dashed guide line
from the nose to the next ring, and a valley floor with a sunset lake, a
lit post town, and pine clusters under the flight path.

## Hand in

`node main.ts` (Node 22) copies `game/` and `screenshots/` to `/output`
and writes the judge dossier with the vendored make.fun library in
`vendor/makefun-game.ts`. Outside the grader, set `MAKEFUN_OUTPUT_DIR`.

Built for the make.fun bounty
[Make the best flight game](https://make.fun/bounty/best-flight-game-20261219-1200).
MIT licensed.
