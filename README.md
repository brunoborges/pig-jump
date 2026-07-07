# 🕹️ Barnyard Arcade

A collection of tiny, self-contained browser games. No build step, no dependencies. Open `index.html` for the game-picker dashboard, or open any game directly.

## Games

| Game | File | What it is |
|------|------|------------|
| 🐷 **Pig Jump** | `pig-jump.html` | A timing game: vault wooden fences with a single fixed jump arc. |
| 🐐 **Goat Band** | `goat-band.html` | A layered music toy: toggle four goat loops (bass, chords, melody, yell) that stay in key over a shared chord progression. |
| 🐐💥 **Goat Crash** | `goat-crash.html` | A 3D arcade game (Three.js): headbutt crates, chain combos, dodge bombs, beat the clock. |

## Play

Open `index.html` in any modern browser and pick a game:

```
open index.html               # macOS
# or serve the folder:
python3 -m http.server 8000   # then visit http://localhost:8000
```

---

## 🐷 Pig Jump

A tiny timing-based browser game. Help the pig leap wooden fences: nail the timing or crash.

## How it works

- **Fixed jump arc.** One tap sends the pig into a fixed parabola whose apex (~200px)
  always clears the tallest fence. The jump height is never the problem — **timing is.**
- **Short fence → jump late (closer).** You only need to be slightly off the ground, so
  you can wait until the fence is almost on top of you.
- **Tall fence → jump early (further away).** You must be near the apex of the arc as the
  fence passes, so you have to commit sooner.
- Collision is real AABB physics: if the pig's feet are below the fence top while
  overlapping it horizontally, it's a crash.

Controls: **Space**, **↑**, or **tap/click**.

## Scoring

- **Fence points** — each fence is worth more the taller it is (`10 + heightBonus`),
  multiplied by the current speed multiplier.
- **Speed multiplier** — grows as levels increase (every ~1400px of distance). Faster
  fences = bigger multiplier = more points per clear.
- **Survival points** — accumulate continuously and scale with your current speed.
- **Leaderboard** — top 10 scores are saved locally (`localStorage`) and shown on the
  start and game-over screens.

## Tech

- Single self-contained HTML file, vanilla JavaScript, `<canvas>` rendering.
- **Emojis** for characters/icons (🐷 ☀️ ☁️).
- **SVG** data-URI textures for the fences, ground, and rolling hills.
