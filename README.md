# Beachhead Defense

A playable "beach landing defense" game in the spirit of the classic *Beach Head* / 抢滩登陆 games. You man a fixed shore cannon at the bottom of the screen and hold the beach against landing craft, paratroopers, and enemy infantry.

Everything ships in a **single, self-contained `index.html`** — HTML5 Canvas 2D, vanilla JavaScript, no build step, no external libraries, fonts, images, or network requests.

## Run it

Just open the file:

```
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

Or, if your browser restricts local files, serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

On a phone, open the file in a mobile browser (or the same local server). Touch controls are enabled automatically.

## Controls

| Input | Action |
| --- | --- |
| Mouse / drag | Aim the cannon |
| Left click / **Space** (hold) | Fire |
| **R** | Reload |
| **P** / **Esc** | Pause / resume |
| **M** | Mute / unmute synthesized sound |
| **Enter** | Start / restart (on menus) |

On touch screens: **drag to aim, hold to fire**. The reticle also shows reload progress.

## Gameplay

- **Boats** spawn at the horizon and sail toward the beach. Sink them for score and to prevent the troops they carry from landing. Boats that reach the shoreline unload their infantry before slipping away.
- **Planes** cross the sky and drop **paratroopers**. Shoot paratroopers in the air for extra value, or intercept them after they land.
- **Infantry** (from boats or parachutes) advances across the sand. When they get within range of your emplacement they open fire and chip away at your hull.
- **Waves** get larger, faster, and tougher. Clear every hostile to finish the wave: you get a score bonus, repairs, and a reserve-ammo resupply, followed by a short intermission.
- **Cannon**: 12-round magazine with a finite reserve. Reload manually with `R`; it auto-reloads when the magazine runs dry. Shells explode on impact and damage everything in the blast radius, so splash shots can clear groups.
- **Health**: the turret has 100 hull points. Lose it all and the run ends; press **Enter** or click **REDEPLOY** to start over. Best score is stored in `localStorage`.
- **Juice**: muzzle flash, recoil, shell tracers, water/land explosions, debris, smoke, floating score text, screen shake, damage vignette, and a full WebAudio-synthesized sound set (no audio files).

## HUD

- **HULL INTEGRITY** — health bar and numeric value (turns red and pulses when low).
- **WAVE** — current wave, with **SCORE** underneath.
- **CANNON** — rounds in the magazine / reserve rounds, reload progress, and reload prompt.
- **SFX / PAUSE** — quick toggles in the bottom-right.

## Tunable parameters

Open `index.html` and find the `CONFIG` object near the top of the script (search for `const CONFIG`). Everything below is a one-line edit.

| Group | Key | Default | Effect |
| --- | --- | --- | --- |
| `player` | `maxHealth` | `100` | Turret hull points |
| | `healPerWave` | `10` | Repairs awarded on wave clear |
| `weapon` | `magSize` | `12` | Rounds per magazine |
| | `startReserve` / `maxReserve` | `72` / `168` | Starting and maximum reserve ammo |
| | `reservePerWave` | `24` | Reserve ammo awarded per wave |
| | `fireCooldown` | `0.20` | Seconds between shots |
| | `reloadTime` | `1.15` | Reload duration in seconds |
| | `shellSpeed` | `1700` | Projectile speed (px/s) |
| | `splashRadius` | `54` | Explosion radius (px) |
| | `damageCenter` / `damageEdge` | `2` / `1` | Blast damage at the core / rim |
| `boat` | `hp`, `speed`, `radius` | `4`, `60`, `34` | Boat durability, approach speed, hitbox |
| | `troopsBase` / `troopsMax` | `3` / `7` | Infantry carried (scales with wave) |
| | `deployInterval` | `0.55` | Seconds between troops on beaching |
| | `score` | `60` | Points per boat destroyed |
| `plane` | `hp`, `speed`, `radius` | `3`, `150`, `26` | Plane durability, fly-by speed, hitbox |
| | `dropsBase` / `dropsMax` | `2` / `5` | Paratroopers dropped per pass |
| | `dropInterval` | `0.95` | Seconds between drops |
| | `score` | `120` | Points per plane destroyed |
| `para` | `hp`, `radius`, `fallSpeed` | `2`, `14`, `92` | Paratrooper durability, hitbox, descent speed |
| | `score` | `35` | Points for an air kill |
| `soldier` | `hp`, `speed`, `radius` | `2`, `34`, `13` | Infantry durability, walk speed, hitbox |
| | `range` | `86` | Distance at which they stop and shoot |
| | `attackInterval`, `damage` | `1.6`, `4` | Fire rate and hull damage |
| | `score` | `20` | Points per infantryman |
| `waves` | `intermission` | `3.2` | Seconds between waves |
| | `bonusBase` | `80` | Wave bonus = `bonusBase × wave` |
| | `boatsBase` / `boatsPerWave` | `2` / `1` | Boats per wave (2 + wave) |
| | `planeFromWave`, `planesBase`, `planesEvery` | `2`, `1`, `3` | When and how often planes appear |
| | `boatIntervalBase` / `Decay` / `Min` | `2.6` / `0.14` / `0.9` | Boat spawn cadence |
| | `planeIntervalBase` / `Decay` / `Min` | `6.5` / `0.35` / `2.6` | Plane spawn cadence |
| | `speedPerWave` / `hpPerWave` | `0.06` / `0.10` | Per-wave speed and durability scaling |
| `layout` | `horizonRatio`, `shoreRatio` | `0.15`, `0.60` | Sky/sea/sand split |
| `limits` | `maxParticles`, `maxEnemies` | `650`, `55` | Performance guards |

Other useful knobs: `CONFIG.layout.turretLiftRatio` (how high the emplacement sits), `CONFIG.weapon.shake` (explosion screen shake), and the `view.turret.scale` calculation in `resize()`.

## Architecture

The file is organized as small, clearly separated modules inside one `<script>`:

| Module | Responsibility |
| --- | --- |
| `CONFIG` | All gameplay/layout tuning constants |
| Utils | `clamp`, `rand`, `lerp`, segment–circle collision |
| `view` + `resize()` | Canvas sizing, DPR handling, responsive layout, cached gradients |
| `Input` | Pointer/mouse and keyboard state, touch support |
| `Sfx` | WebAudio synthesis (oscillators + generated noise buffer) |
| `game` | Global run state (health, ammo, score, wave, entity arrays) |
| FX helpers | Particles, explosions, muzzle flash, tracers, floating score text |
| Entities | `Boat`, `Plane`, `Paratrooper`, `Soldier`, `Shell` classes |
| Spawner | `computeWave`, `startWave`, `updateSpawner`, wave-clear logic |
| Combat | Firing, reloading, blast resolution, kill scoring, player damage |
| `render()` | Background, depth-sorted entities, effects, turret, reticle, vignette |
| UI | Start/pause/game-over overlays, HUD sync, banner messages |
| Loop | `requestAnimationFrame` with clamped delta time |

Game states: `menu → playing → paused / gameover`, with `wave` and `intermission` phases inside `playing`.

## Notes

- Rendering targets `devicePixelRatio` capped at 2; the canvas fills the viewport and adapts to resize/orientation changes.
- Audio starts on the first user gesture (browser autoplay policy) and is fully synthesized at runtime.
- The game pauses automatically when the tab becomes hidden.
- Best score is the only persisted data (a single `localStorage` key).
- Verified in headless Chromium: start → fire → hit/kill → reload → wave clear → next wave → pause/resume → game over → restart → mobile tap input, with no console/page errors.

## Files

```
.
├── index.html   # the entire game (markup + CSS + JS)
└── README.md    # this file
```
