# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris implementation using HTML5 Canvas. No build system, no dependencies, no package.json — just `index.html`, `style.css`, and `game.js`.

## Running

Open `index.html` directly in a browser, or serve it statically:

```bash
python3 -m http.server 8000
# or: npx serve .
```

There is no build, lint, or test step/tooling in this repo.

## Architecture

All game logic lives in `game.js` (single file, no modules):

- **Board state**: `board` is a `ROWS × COLS` matrix; each cell is `0` (empty) or a piece color index (1–7).
- **Pieces**: `PIECES` defines the 7 tetrominoes as square matrices. `rotateCW` rotates via transpose + row-reverse.
- **Collision**: `collide(shape, ox, oy)` checks board bounds and overlap with locked cells.
- **Wall kicks**: `tryRotate` rotates and, on collision, tries horizontal offsets `[0, -1, 1, -2, 2]` before giving up.
- **Game loop**: `loop(ts)` runs via `requestAnimationFrame`, accumulates elapsed time in `dropAccum`, and advances the piece one row when `dropAccum >= dropInterval`.
- **Locking/scoring**: `lockPiece` → `merge` (writes piece into `board`) → `clearLines` (scans bottom-up, splices full rows, unshifts empty rows) → `spawn` (promotes `next` to `current`, generates a new `next`; if the new piece immediately collides, `endGame()` fires).
- **Scoring/leveling**: `LINE_SCORES = [0, 100, 300, 500, 800]` × `level`; hard drop = 2 pts/row, soft drop = 1 pt/row. Level increases every 10 lines; `dropInterval = max(100, 1000 - (level-1)*90)`.
- **Ghost piece**: `ghostY()` projects the current piece straight down to its landing row; drawn at `globalAlpha = 0.2`.
- **Rendering**: `draw()` clears and redraws grid + board + ghost + current piece every frame on the main `<canvas id="board">`; `drawNext()` renders the preview piece on the separate `<canvas id="next-canvas">`.

If you change `COLS`, `ROWS`, or `BLOCK`, update the `width`/`height` attributes on `<canvas id="board">` in `index.html` to match (`COLS × BLOCK`, `ROWS × BLOCK`).

## Controls

`←`/`→` move, `↑`/`X` rotate, `↓` soft drop, `Space` hard drop, `P` pause.
