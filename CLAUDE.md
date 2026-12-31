# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running

Vanilla JavaScript + HTML5 Canvas Tetris. There is no `package.json`, build step, linter or test suite, and no external dependencies. Keep it that way unless asked otherwise.

```powershell
start index.html               # open directly in the browser
python -m http.server 8000     # or serve locally at http://localhost:8000
node --check game.js           # syntax check only
```

Verify behaviour changes by playing the game in a browser.

## Language

The README, `<html lang="es">` and overlay/button text are in Spanish (`PAUSA`, `Puntuación`, `Reiniciar`). The side-panel labels (`SCORE`, `LINES`, `LEVEL`, `NEXT`, `CONTROLS`) and `GAME OVER` are in English. Code identifiers and comments are in English.

## Architecture

All game logic is in `game.js`, a single classic script (not a module) loaded at the end of `<body>`. It keeps its state in module-level `let` variables, which `init()` resets for both first load and restart.

- **One number encodes piece type and colour.** `PIECES` and `COLORS` are parallel arrays indexed 1–7, and the non-zero cells of each shape matrix hold that same index. `board` cells store it too (`0` = empty). Adding or reordering a piece means updating both arrays and the `7` in `randomPiece()`.
- **All movement goes through `collide(shape, x, y)`:** moves, rotation with wall kicks (`tryRotate`), gravity, ghost projection and game-over detection in `spawn()`.
- **Lock sequence:** `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. It is reached from gravity in `loop()`, `softDrop()` and `hardDrop()`, and `spawn()` may call `endGame()` from any of them.
- **Loop control:** `loop()` is a `requestAnimationFrame` loop that accumulates time against `dropInterval`. Pause and game over stop it with `cancelAnimationFrame(animId)`. A cancel issued from *inside* a `loop()` frame has no lasting effect, because `loop()` schedules the next frame after it returns from `lockPiece()`.
- **HUD updates are manual.** The DOM changes only when `updateHUD()` is called, and the canvas is redrawn by `draw()` each frame. The next-piece preview is redrawn only in `spawn()`.
- **Overlay:** pause and game over share `#overlay`, including the restart button, and are toggled with the `hidden` class.

## Coupled values

- The `#board` canvas size in `index.html` must equal `COLS × BLOCK` by `ROWS × BLOCK`.
- `drawNext()` uses its own block size (30) and assumes a 4×4 grid, matching the 120×120 `#next-canvas`.
- The initial `dropInterval` (1000) is set in `init()` and repeated in the level speed formula in `clearLines()`.
- Controls are listed in three places: the `keydown` handler, the side panel in `index.html` and the README table.
