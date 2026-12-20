# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris implementation using HTML5 Canvas. No build process, no dependencies, no package.json — three files: `index.html`, `style.css`, `game.js`.

## Running / testing

No build/lint/test tooling exists. To run the game, open `index.html` directly or serve statically:

```bash
open index.html                # macOS, opens directly
python3 -m http.server 8000    # or: npx serve .
```

There are no automated tests. Verify changes by loading the page and playing manually (check piece movement, rotation/wall kicks, line clears, scoring, level speed-up, pause, game over/restart).

## Architecture (`game.js`, single file, ~300 lines)

- **Board model**: `ROWS × COLS` matrix; each cell is `0` (empty) or an index 1–7 identifying the piece color.
- **Pieces**: defined as square matrices; rotation is transpose + row-reverse (`rotateCW`).
- **Collision** (`collide`): checks piece cells against board bounds and locked cells.
- **Wall kicks** (`tryRotate`): on rotation collision, retries with ±1/±2 column offsets before giving up.
- **Game loop** (`loop`): `requestAnimationFrame`-driven; accumulates elapsed time and drops the piece one row when `dropInterval` is exceeded.
- **Line clearing** (`clearLines`): scans bottom-up, removes full rows, unshifts empty rows at top.
- **Scoring**: `LINE_SCORES = [0, 100, 300, 500, 800]` × current level; hard drop = 2 pts/cell, soft drop = 1 pt/row.
- **Leveling**: level increases every 10 lines; `dropInterval = max(100, 1000 - (level - 1) * 90)` ms.
- **Ghost piece** (`ghostY`): projects current piece straight down, drawn with `globalAlpha = 0.2`.
- **Inicio/stats**: `#start-screen` se muestra al cargar; el juego solo arranca (`startGame()` → `init()`) con «Jugar» o Enter, y `keydown` ignora todo salvo Enter antes de eso. `combo` cuenta bloqueos consecutivos con ≥1 línea (se reinicia sin línea o con bomba); `tetris-stats` `{bestCombo, maxLines}` se actualiza en `endGame()`. `tetris-records` solo se lee (`renderStartScreen`).

Flow: al cargar solo se muestra la pantalla de inicio; `startGame()` llama a `init()`, que builds the board, seeds `next`, calls `spawn()` (moves `next` → `current`, generates new `next`), starts the RAF loop. `spawn()` colliding immediately triggers `endGame()`.

## Tunable constants in `game.js`

`COLS`, `ROWS`, `BLOCK`, `COLORS`, `LINE_SCORES`, `dropInterval`. If `COLS`/`ROWS`/`BLOCK` change, update the `<canvas id="board">` `width`/`height` in `index.html` to match (`COLS × BLOCK`, `ROWS × BLOCK`).

## Repo conventions

- README and in-repo docs/comments are in Spanish.
