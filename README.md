# 🎱 Marble Rush

A physics-driven 3D marble racing sim that runs in a single HTML file. Pick your marbles, run an 8-race season, manage a garage economy, bet against your friends — no install, no build step, no server.

![Marble Rush](screenshot.png)

## Features

- **Physics races** — rigid-body simulation on generated courses with ramps, lifts, dash pads and pit stops.
- **8-race seasons** — points, standings, tiebreakers and season prizes, or a quick one-off race.
- **Broadcast view** — live standings, per-marble cameras, playback speed and a course elevation rail.
- **Cosmetics** — skins with rarity tiers, legacy outfits and cases to open.
- **Casino** — local hot-seat betting, 10× / 5× / 2× on 1st / 2nd / 3rd.
- **News & champions** — storylines that take effect next race, plus an individual and team hall of fame.
- **Saves** — auto-save to `localStorage`, with JSON export and import.

## Run it

Open **`game.html`** in a browser. That's it — no npm, no bundler, no network requests; three.js and cannon.js are bundled inside the file. Needs a WebGL-capable browser; desktop and mobile both work.

## How to play

1. Pick your marbles — Cherry, Azure, Sunny, Mint, Violet, Mango, Candy, Frost, Snow and Coal — and rename any of them.
2. Choose **Season** for the full championship or **Single race** for a one-off.
3. Watch the race. Click a racer for its camera, and cycle playback speed to hurry it along.
4. Spend winnings in the Garage or stake them at the Casino.
5. After 8 races, the title is decided.

| Key | Action |
|---|---|
| `Space` | Pause / resume |
| `Esc` | Close dialog |
| `Home` / `End` | Jump to start / end of the course |
| `Enter` | Confirm |

## Tech

three.js for rendering and cannon.js for physics, both MIT and bundled inline; Web Audio for sound; hand-written HTML/CSS; `localStorage` for saves. Everything lives in `game.html`.

## License

MIT. Bundled code keeps its own MIT license: three.js © 2010–2023 Three.js Authors, cannon.js © Stefan Hedman (schteppe).
