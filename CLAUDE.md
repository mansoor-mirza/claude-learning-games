# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the games

Open any HTML file directly in a browser — no build step, no server required:

```bash
open shooter.html
open tictactoe.html
```

## Git workflow

**Commit and push after every meaningful unit of work** — a feature added, a bug fixed, a refactor completed. Never leave work uncommitted at the end of a task. The goal is that the GitHub history always reflects a working, recoverable state.

```bash
git add <file>
git commit -m "short imperative summary

- bullet detail if needed

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>"
git push
```

Remote: `https://github.com/mansoor-mirza/claude-learning-games`

Commit message rules:
- First line: short imperative phrase (e.g. `Add shield power-up to shooter`, not `Added` or `Adding`)
- Add bullet details only when the summary alone would be ambiguous
- Always include the `Co-Authored-By` trailer

## Project structure

All games are self-contained single HTML files — CSS, JS, and markup in one file, no external dependencies, no build tooling.

## shooter.html architecture

The file is divided into 12 clearly labelled sections in this order:

| Section | Contents |
|---------|----------|
| 1 | Constants: `CANVAS_W/H`, `TILE=4`, color palette `C{}` |
| 2 | Level configs: `LEVELS[]` array — enemy types, counts, spawn rate, speed multiplier per sector |
| 3 | Sprite data: pixel-grid arrays + palette objects for player (`PF`/`PP`) and each enemy type (`GF`/`GP`, `RF`/`RP`, `TF`/`TP`) |
| 4 | Helpers: `drawSprite`, `circlesHit`, `inRect`, `edgeSpawn`, `txt`, `rf`/`ri` |
| 5 | Input: live `keys{}` map + `mouse{}` object, all event listeners |
| 6 | Game state vars: `state`, `player`, `bullets`, `enemies`, `particles`, `lvlIdx` |
| 7 | Entity factories: `mkPlayer`, `mkEnemy`, `mkBullet`, `mkParticle` |
| 8 | Update functions: `updPlayer`, `updEnemies`, `updBullets`, `updParticles`, `doSpawn`, `doCollisions`, `doCleanup`, `checkLevel` |
| 9 | Gameplay renderers: `drawBg`, `drawBullets`, `drawEnemies`, `drawPlayer`, `drawParticles`, `drawHUD` |
| 10 | Screen renderers: `drawMenu`, `drawLevelComplete`, `drawGameOver`, `drawBtn` |
| 11 | State management: `startGame`, `initLevel`, `nextLevel`, `goMenu`, `saveHS`/`getHS` |
| 12 | Game loop: `update(dt)` → `render()` → `requestAnimationFrame` |

**Sprite system:** All sprites are 2D arrays of integer keys mapped to CSS color strings via a palette object. `drawSprite(grid, palette, x, y)` renders each non-zero key as a `TILE×TILE` (4×4 px) filled rectangle — no image files. Player body and gun arm are drawn separately so the arm can rotate independently toward the mouse.

**Game states:** `'MENU'` → `'PLAYING'` → `'LEVEL_COMPLETE'` → `'PLAYING'` (repeat), or `'GAME_OVER'` from `'PLAYING'`. The `loop()` function switches on `state` each frame.

**Physics:** Time-based movement (`position += velocity * dt`). `dt` is clamped to 50 ms to prevent tunnelling on tab-resume. Collision is circle-vs-circle using squared distance.

**UI buttons** are drawn on canvas (not DOM elements). Each `drawBtn()` call writes its bounding rect into a shared `btnXxx` object; `handleClick()` hit-tests those rects on `mousedown`.

**High score** is persisted to `localStorage` under key `'sectorZeroHS'`.

## Adding a new enemy type

1. Add palette + frame grid(s) in Section 3
2. Register it in `SPRITES`, `PALETTES`, `GW`, `GH`, `RADIUS`, `HP_MAX`, `SPEEDS`, `SCORES`, `E_COLOR`
3. Add any special movement logic in `updEnemies` (Section 8)
4. Add the type string to the relevant `LEVELS` entries (Section 2)

## Adding a new level

Add an entry to `LEVELS[]` in Section 2. Set `isFinal: true` on the last entry only.
