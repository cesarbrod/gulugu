# SESSION.md — Gulugu

## Project
Galaga-like arcade game for kids, single-file `index.html` (no web server).

## Files
- `index.html` — full game (canvas, input, enemies, particles, HUD, menus)

## Progress
- [x] Scaffold `index.html` with player, enemies, bullets, particles, stars
- [x] Formation movement with edge bounce + descent
- [x] Player movement (arrows/WASD), shooting (space)
- [x] Collisions, scoring, lives, levels, game-over / level-clear flow
- [x] Fix array-splice skip bugs (bullets, particles, enemies iterate backwards)
- [x] Kid difficulty tuning (slower fire, no dive on level 1, slower formation)
- [x] Level 3 = level 2 difficulty + purple top-row capture twist
- [x] Dual-ship powerup when shooting the capturer
- [x] Defensive: try/catch in loop + window.onerror -> visible #error banner
- [x] Canvas click also starts the game
- [x] FIXED BUG: `effLvl` declared inside `if (anyFormation)` but used outside → ReferenceError every frame → enemies never got x/y → never drew
- [x] Mobile support: touch controls visible on `any-pointer: coarse` (fixes tablets reporting pointer: fine), viewport lock, scroll/zoom prevention
- [x] FIXED: `pointer-events: none` on `#touchControls` blocked all touch input → removed; added `(hover: none)` to media query
- [x] Accelerometer / tilt control via DeviceOrientation API with iOS permission request and calibration
- [x] FIXED tilt: `touchTilt` click listener was missing (button did nothing); removed `touchstart preventDefault` that suppressed iOS clicks; removed broken handler wrapping; orientation-first with devicemotion fallback after 1.5s on Android

- [x] FIXED: `pointer-events: none` on `#touchControls` blocked all touch input → removed; added `(hover: none)` to media query
- [x] Accelerometer / tilt control via DeviceOrientation API with iOS permission request and calibration
- [x] Sound system (Web Audio API, procedural, no external files): shoot, enemy hit, player death, level clear, capture, free
- [x] Sound toggle button (🔊/🔇) on touch overlay
- [x] AudioContext initialized on first user interaction (browser autoplay policy)
- [x] FIXED sound bug: `gain.setValueAtTime` → `gain.gain.setValueAtTime` (GainNode vs AudioParam) — was throwing "gain.setValueAtTime is not a function"
- [x] Dramatic player explosion: 30 particles, shake 20, white screen flash


## Mechanics
- Capture: purple top-row (type 0) alien touches player → player.captured, held ship shown on capturer
- Free: shoot the capturer → player.doubleShip, two ships fire at once
- Level 3 uses level 2 stats; capture twist active on level 3

## Controls
- Arrows / WASD: move
- SPACE: shoot

## Notes
- Open `index.html` directly in a browser; no server required.
- All graphics drawn procedurally (no external assets).
