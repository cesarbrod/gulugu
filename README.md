# Gulugu

<p align="center">
  <a href="tutorial.md"><img src="screenshot/gulugu.png" alt="Gulugu screenshot" width="600"/></a>
  <br/><br/>
  <a href="tutorial.md">Configuration guide</a> &nbsp;|&nbsp; <a href="LICENSE">GPL v3 or later</a>
</p>

A kid-friendly, Galaga-like arcade game in a single HTML file. Play it directly in any web browser — no web server, no install, no external assets.

**Play online:** https://brodtec.com/gulugu

## Running

1. Open the folder `gulugu/`.
2. Double-click `index.html` (or right-click → Open with → your browser).
3. Click **START MISSION** (or click the canvas) to begin.

That's it. The game runs entirely offline. On smartphones and tablets, touch controls appear automatically on touch-capable devices and the viewport is locked to prevent accidental zooming or scrolling. Tap the purple "TILT" button to enable tilt control (move by tilting your device left/right). Tap "🔊" to toggle sound.

## Controls

| Key | Action |
|-----|--------|
| ← → / A D | Move left / right |
| ↑ ↓ / W S | Move up / down |
| SPACE / ↑ | Shoot |

## Gameplay

- Destroy the alien swarm before they reach the bottom of the screen.
- Aliens fly in formation, shoot back, and occasionally dive at you.
- You start with 3 lives. Lose all lives → Game Over.
- Clear all enemies → Level Clear, next level is harder.

### Level 3 twist (capture mechanic)

On level 3, the purple ships in the top row can **capture** your ship on contact. You get a replacement ship and keep playing. Shoot the capturer alien to free your captured ship — you'll then control **two ships at once**, firing simultaneously.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The complete game (HTML + CSS + JavaScript, all in one file) |
| `tutorial.md` | Configuration guide — lives, speeds, enemy rates, colors, canvas size, etc. |
| `SESSION.md` | Work-in-progress log |
| `LICENSE` | GPL v3 or later |

## Basis

Inspired by the classic arcade Galaga and the reference implementation at https://github.com/frank-zago/xgalaga-sdl, reimagined for young kids as a single, zero-dependency web page.

## Customization

See **tutorial.md** for where to change lives, enemy speed, fire rates, ship colors, screen size, and more without touching game logic.

## License

This project is licensed under the **GPL v3 or later**. See the [LICENSE](LICENSE) file for details.
