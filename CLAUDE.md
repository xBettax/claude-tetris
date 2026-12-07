# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris on HTML5 Canvas: `index.html`, `style.css`, `game.js` (all game logic). No dependencies, `package.json`, build step, linter or tests. Do not introduce tooling unless asked.

## Running

```powershell
start index.html                 # open directly
python -m http.server 8000       # or `npx serve .`, then http://localhost:8000
```

Verify changes manually in the browser.

## Architecture (`game.js`)

- Classic script (not a module) loaded at the end of `<body>`; grabs DOM elements by id at top level and calls `init()` immediately.
- All state lives in top-level `let` globals. `init()` is both startup and restart, so any new state must be reset there.
- One integer 1–7 identifies a piece type everywhere: index into `PIECES` and `COLORS` (index 0 is `null`), the non-zero values inside each shape matrix, and the value stored in `board[r][c]` (0 = empty). Adding a piece means updating both arrays and the hardcoded `7` in `randomPiece()`.
- Piece lifecycle: `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. `spawn()` detects game over when the new piece collides on arrival. Gravity (`loop`), soft drop and hard drop all go through `lockPiece()`.
- Loop control: `loop()` accumulates time against `dropInterval` and re-schedules itself unconditionally at its end. `cancelAnimationFrame(animId)` in `endGame()`/`togglePause()` only cancels a *pending* frame, so it does not stop the loop when called from within `loop()` (e.g. game over triggered by gravity).
- Input is a single `keydown` listener that mutates `current` directly; rendering happens on the next frame. The HUD is not redrawn per frame: call `updateHUD()` after changing `score`, `lines` or `level`.

## Coupled values

- `<canvas id="board">` width/height in `index.html` must equal `COLS × BLOCK` and `ROWS × BLOCK`.
- `drawNext()` has its own cell size (`NB = 30`) and assumes a 4×4 area matching the 120×120 `#next-canvas`.
- Initial drop speed is set in `init()`; the per-level speed formula is separate, in `clearLines()`.

## Conventions

- README and in-game overlay messages are in Spanish; HUD labels are in English.
- `README.md` documents controls, scoring, speed formula and tunable constants; update it when changing any of them.
