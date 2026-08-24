# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A classic Tetris implementation in vanilla JavaScript, HTML5 Canvas, and CSS — no dependencies, no build step, no package.json. The entire game logic lives in a single file, `game.js` (~300 lines).

## Running the game

There is no build/lint/test tooling. Just serve or open the files directly:

```bash
open index.html                # macOS, opens directly in browser
python3 -m http.server 8000    # or any static server, then visit localhost:8000
```

To verify a change works, open `index.html` in a browser and play — there are no automated tests.

## Architecture

Three files cooperate, each with a single responsibility:

- **`index.html`** — DOM structure: `<canvas id="board">` (300×600, the 10×20 grid at `BLOCK`=30px/cell), a `<canvas id="next-canvas">` for the next-piece preview, the HUD (score/lines/level), and a shared overlay used for both PAUSE and GAME OVER states.
- **`style.css`** — dark/retro arcade visual theme only.
- **`game.js`** — all game logic, state, and rendering. No modules/classes; flat top-level functions operating on module-level `let` state (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropAccum`, `dropInterval`, `animId`).

### Key mechanics in `game.js`

- **Board model**: `board` is a `ROWS × COLS` matrix; each cell is `0` (empty) or a piece color index (1–8).
- **Pieces**: defined as square matrices in `PIECES`. Rotation (`rotateCW`) transposes + reverses rows — there is no per-piece rotation state table (no SRS), just a generic matrix rotation.
- **Collision** (`collide`): checks board bounds and cell occupancy for a shape at a given offset.
- **Wall kicks** (`tryRotate`): after rotating, tries offsets `[0, -1, 1, -2, 2]` columns until one doesn't collide, else the rotation is discarded.
- **Game loop** (`loop`): driven by `requestAnimationFrame`; accumulates `dt` into `dropAccum` and advances the piece one row once `dropInterval` is exceeded, otherwise calls `lockPiece()`.
- **Line clearing** (`clearLines`): scans bottom-up, splices full rows out and unshifts empty rows at the top; re-checks the same row index after a splice (`r++` inside the loop).
- **Scoring**: `LINE_SCORES = [0, 100, 300, 500, 800]` multiplied by `level`; hard drop adds 2 points/row dropped, soft drop adds 1 point/row.
- **Level/speed**: level = `floor(lines / 10) + 1`; `dropInterval = max(100, 1000 - (level - 1) * 90)` ms.
- **Ghost piece** (`ghostY`): projects `current` straight down until collision, drawn via `drawBlock(..., alpha=0.2)`.

### Tunable constants (top of `game.js`)

`COLS`, `ROWS`, `BLOCK`, `COLORS`, `LINE_SCORES`, `dropInterval` (initial value in `init()`). If `COLS`/`ROWS`/`BLOCK` change, update the `<canvas id="board">` `width`/`height` in `index.html` to match (`COLS × BLOCK` and `ROWS × BLOCK`).

### Controls

`←`/`→` move, `↑`/`X` rotate CW, `↓` soft drop, `Space` hard drop, `P` pause/resume — all wired in the single `keydown` listener at the bottom of `game.js`.
