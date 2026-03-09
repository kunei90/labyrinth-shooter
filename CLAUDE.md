# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A single-file browser game: `game.html`. No build step, no dependencies, no package manager. Open directly in a browser to run.

```
open game.html
```

## Architecture

Everything lives in `game.html` — HTML shell, inline CSS, and all JavaScript in one `<script>` block. The sections in order:

1. **Constants** — tile size, canvas dimensions, speeds, radii, enemy type definitions
2. **Canvas setup** — main `ctx` + offscreen `lightCanvas`/`lightCtx` for the darkness overlay
3. **Audio system** — Web Audio API only (no external files). `ensureAudio()` creates the `AudioContext` on first user gesture. `startMusic()` starts looping drone oscillators + a melody sequencer. Individual `sfx*()` functions synthesize sound effects inline.
4. **State** — a single `state` object replaced on init/restart. Phases: `START | PLAYING | PAUSED | LEVEL_COMPLETE | DEAD`.
5. **Maze generation** — recursive DFS backtracking. Grid is `ROWS×COLS` (both must stay odd). Only odd-indexed cells are rooms; even-indexed positions are walls carved open. `makeStartEnd()` places START at top-left corner `(1,1)` and END randomly at one of the other three corners.
6. **Collision** — `resolveMovement(entity, dx, dy, grid, radius)`: split-axis, 6-probe. Shared by player and enemies.
7. **Enemy AI** — proximity chase when `dist < detectRange`. Shadow enemy tracks a `detecting` flag to fire its scream sound exactly once per detection event.
8. **Raycasting visibility** — `computeVisibilityPolygon()` casts `NUM_RAYS` (720) rays from the player, stepping `RAY_STEP` pixels until hitting a WALL. Returns a `Float32Array` of endpoints used to build the visibility polygon. This replaces the old circle — light wraps around open corridors and is blocked by walls.
9. **Lighting pass** — offscreen `lightCanvas` filled with near-opaque black, then `destination-out` composite punches out the visibility polygon (player) and circles (glowing enemies). Must reset to `source-over` after. HUD is drawn *after* the darkness overlay so it's always readable.
10. **Input** — keyboard (`state.keys` map) + mouse position tracked on `canvas`. ESC toggles PAUSED (also suspends/resumes `AudioContext`). R restarts when paused.
11. **Game loop** — `requestAnimationFrame`, `dt` capped at 50 ms. Updates only run when `phase === 'PLAYING'`; render always runs.

## Workflow

After any change is made and confirmed working by the user, commit and push immediately to keep the GitHub changelog active:

```
git add game.html
git commit -m "short description of the change"
git push
```

## Key constraints

- `COLS` and `ROWS` must remain **odd** — the DFS maze algorithm requires it.
- Always reset `lightCtx.globalCompositeOperation = 'source-over'` after the lighting pass — forgetting this breaks all subsequent rendering.
- `AudioContext` must be created inside a user-gesture handler (click or keydown) or the browser will block it.
- `dt` cap (50 ms) prevents physics explosion when the tab loses focus and then regains it.
