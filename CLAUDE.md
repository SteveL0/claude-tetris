# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS falling-block puzzle game on HTML5 Canvas: `index.html` + `style.css` + `game.js`. No dependencies, no `package.json`, no build step, no linter, no test suite. UI text and the README are in Spanish; keep user-facing strings in Spanish.

## Running

Open `index.html` directly, or serve the folder statically (preferred):

```bash
python -m http.server 8000   # then http://localhost:8000
```

There are no automated tests — verify changes by playing in the browser.

## Architecture (game.js)

All state lives in module-level `let` globals (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropInterval`, `dropAccum`, `animId`, ...). `init()` resets every one of them and is also the restart handler, so any new state must be reset there.

- **Board**: `ROWS × COLS` matrix; `0` = empty, `1–7` = color index into `COLORS`.
- **Pieces**: square matrices in `PIECES`, where each filled cell already holds the piece's own color index (piece type == cell value == `COLORS` index). Adding/changing a piece means keeping `PIECES` and `COLORS` aligned, and `randomPiece()` hardcodes `* 7`.
- **Movement pipeline**: every move/rotation is validated with `collide(shape, x, y)` before mutating `current`. Rotation (`tryRotate`) uses `rotateCW` plus simple horizontal kicks `[0, -1, 1, -2, 2]` (not SRS).
- **Locking**: `lockPiece()` → `merge()` → `clearLines()` (updates score/lines/level/`dropInterval`) → `spawn()`. Game over is detected in `spawn()` when the new piece collides immediately.
- **Loop**: `requestAnimationFrame`-driven `loop(ts)` accumulates `dt` into `dropAccum` and applies gravity when it exceeds `dropInterval`; it redraws the whole board every frame. Pause/game over stop the loop via `cancelAnimationFrame(animId)`; resuming resets `lastTime` and calls `loop` again.
- **Rendering**: `draw()` = grid → locked cells → ghost (`ghostY()`, alpha 0.2) → current piece. `drawNext()` renders only on spawn into a 4×4 grid of 30px cells on `#next-canvas`.
- **Scoring**: `LINE_SCORES[cleared] * level`; soft drop +1/row, hard drop +2/row. Level = `floor(lines/10)+1`; `dropInterval = max(100, 1000 - (level-1)*90)`.

## Coupling to watch

- Changing `COLS`, `ROWS`, or `BLOCK` requires updating the `<canvas id="board">` `width`/`height` in `index.html` (`COLS×BLOCK` × `ROWS×BLOCK`, currently 300×600).
- `game.js` grabs DOM elements by id at load time (`board`, `next-canvas`, `score`, `lines`, `level`, `overlay`, `overlay-title`, `overlay-score`, `restart-btn`); renaming ids in HTML breaks it.
- The same `#overlay` is reused for both PAUSA and GAME OVER, toggled via the `hidden` class. Note that `togglePause()` does not re-add `hidden` when resuming.
