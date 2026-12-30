# Tutorial — Gulugu configuration guide

`gulugu` is a single-file HTML5 canvas game. Open `index.html` directly in any browser (no web server needed).

Everything you can tweak lives inside `index.html`. Below is a map of the most important spots, with approximate line numbers.

## 1. How many lives the player starts with

Look at the **START button click handler** (around line 598). There you reset the game state:

```js
startBtn.addEventListener('click', () => {
  state.score = 0;
  state.lives = 3;   // <-- change this (default 3)
  state.level = 1;
  ...
});
```

Change `state.lives = 3;` to whatever you want (e.g. `5` for an easier kid-friendly start).

The current lives are also shown in the HUD (`LIVES <span id="livesVal">`).

## 2. Player ship

The player object is defined near line 148:

```js
const player = {
  x: W * 0.5, y: H - 58,
  w: 46, h: 36,
  speed: 6,            // <-- movement speed (pixels per frame)
  invuln: 0,
  shootTimer: 0,
  color: '#00d2ff',
  captured: false,
  ...
};
```

- `speed: 6` — how fast the ship moves left/right/up/down.
- `color: '#00d2ff'` — ship color (cyan by default).
- `w` / `h` — ship width/height.

Shooting cooldown is `player.shootTimer = 14;` inside `updatePlayer()` (around line 269). Lower = faster firing.

## 3. Enemy difficulty

Enemy ship types are defined in `ENEMY_TYPES` near line 177:

```js
const ENEMY_TYPES = [
  { w: 30, h: 24, color: '#ff00ff', hp: 1, score: 50, shootChance: 0.00025, name: 'Scout' },
  { w: 42, h: 32, color: '#ffd200', hp: 1, score: 100, shootChance: 0.00035, name: 'Bee' },
  { w: 56, h: 40, color: '#ff4444', hp: 2, score: 180, shootChance: 0.0005, name: 'Commander' }
];
```

- `shootChance` — probability per frame that an enemy fires. Lower = enemies shoot less often (easier).
- `hp` — how many hits to destroy (2 = Commander takes two shots).
- `score` — points awarded when destroyed.

### Formation speed (how fast aliens move side-to-side)

Inside `updateEnemies()` around line 302:

```js
const effLvl = state.level === 3 ? 2 : state.level;
if (anyFormation) {
  const moveSpeed = 0.7 + effLvl * 0.12;
  ...
}
```

- `0.7 + effLvl * 0.12` — base formation speed. Reduce `0.7` to slow everything down.

### Enemy bullet speed

Inside `updateEnemies()` around line 321:

```js
speed: 3 + effLvl * 0.2,
```

Lower this number to make enemy bullets slower (easier to dodge).

### How often enemies dive at the player

Around line 325:

```js
if (state.level > 1 && Math.random() < 0.00025) startDive(e);
```

- Level 1 never dives. From level 2 onward, `0.00025` is the per-frame dive chance. Increase to make them dive more, decrease to almost never.

## 4. Level scaling / level 3 cap

Level 3 intentionally uses level 2 stats so it stays easy for kids:

```js
const effLvl = state.level === 3 ? 2 : state.level;
```

If you want level 3 to be harder, change `? 2 :` to `? 3 :` or remove the special case entirely.

Rows and columns per level are set in `createLevel()` around line 225:

```js
const rows = 4 + Math.min(state.level - 1, 4);
const cols = 8;
```

- `rows` — number of enemy rows (4 to 8, growing with level).
- `cols` — number of columns (8).

## 5. Player bullets

Inside `updatePlayer()` around line 267:

```js
playerBullets.push({ x: player.x + off, y: player.y - player.h / 2, w: 6, h: 16, speed: 9 });
```

- `speed: 9` — how fast your shots travel upward.
- Color is drawn as `#00ff9d` (green) in `draw()`.

## 6. Screen size

At the top of the file:

```html
<canvas id="game" width="800" height="600"></canvas>
```

Change `width` and `height` to make the play area bigger or smaller. The code reads `W = canvas.width; H = canvas.height;` automatically.

## 7. Colors / visuals

- Background: CSS `radial-gradient` on `#game` (top of `<style>`).
- Starfield: `stars` array near line 166 (count, speed, size, alpha).
- Player color: `#00d2ff` (cyan).
- Enemy bullet color: `#ff4444` (red).
- Player bullet color: `#00ff9d` (green).
- Explosion particles are created in `spawnParticles()` using the enemy's color.

## 8. Controls (hard-coded)

- Arrows / WASD: move
- SPACE (or ArrowUp): shoot
- On smartphones/tablets: on-screen touch buttons (left / right / shoot) appear automatically on touch-capable devices; the viewport is locked to prevent zoom/scroll while playing.
- Tilt control: tap the purple "TILT" button to enable tilting your device left/right to move. The button shows "TILT ON" when active. On iOS you'll be asked to grant motion permission. Hold your device level when enabling — that position becomes "center." Tilt left/right to steer. Tap "TILT" again to disable and return to touch buttons.
- Tilt works via `deviceorientation` (gyroscope) with `devicemotion` (accelerometer) fallback for devices that don't expose orientation. A status hint appears when tilt is active, and if no motion data arrives within ~1.5s it reports "No motion sensor data on this device."
- These are read from the `keys` object in `updatePlayer()` (lines 258-273).

## 9. Sound

All sounds are generated procedurally with the Web Audio API — no external audio files needed:

- **Shoot**: peep when you fire
- **Enemy hit**: short burst when you destroy an alien
- **Player death**: lower buzz + noise when your ship is hit
- **Level clear**: ascending arpeggio when you wipe out the swarm
- **Capture / free**: descending / ascending tone when your ship is captured or freed

Tap the **🔊/🔇** button on the touch overlay to mute/unmute. Audio starts on first click (browser autoplay policy).

## 10. Resetting / restarting

All game state lives in the `state` object (line 133):

```js
const state = {
  score: 0,
  lives: 3,
  level: 1,
  started: false,
  gameOver: false,
  levelClearTimer: 0,
  shake: 0
};
```

If you want to change starting score, level, etc., edit here or in the start-button handler.

## Quick "make it easier for a small child" checklist

| What | Where | Suggested value |
|------|-------|-----------------|
| More lives | start-btn handler, `state.lives = 3` | `5` or `6` |
| Slower aliens | `updateEnemies`, `moveSpeed = 0.7 + ...` | reduce `0.7` to `0.4` |
| Enemies shoot less | `ENEMY_TYPES[].shootChance` | halve the values |
| Slower enemy bullets | `updateEnemies`, `speed: 3 + ...` | reduce `3` to `2` |
| Faster player fire | `updatePlayer`, `shootTimer = 14` | reduce to `8` |
| Slower player | `player.speed: 6` | reduce to `4` |

## File layout

```
gulugu/
  index.html   <- everything (HTML + CSS + JavaScript in one file)
  SESSION.md   <- work log
  tutorial.md  <- this file
```

Edit `index.html`, save, and refresh the browser to see changes. No build step or server required.
