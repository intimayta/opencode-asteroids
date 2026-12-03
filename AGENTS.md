# AGENTS.md - Asteroids (vanilla JS Canvas)

## Project Overview
Single-file Asteroids clone in `game.js` with `index.html` entry point. No build step, no dependencies, no tests.

## Run
```bash
# Option 1: Open index.html directly in browser
# Option 2: Local server
npx serve .
# then visit http://localhost:3000
```

## Structure
- `index.html` — canvas (800×600), loads `game.js`
- `game.js` — all game logic (Ship, Asteroid, Bullet, Particle, game loop)

## Key Implementation Details
- **Canvas size**: 800×600 (constants `W`, `H` in game.js)
- **Toroidal wrapping**: `wrap(v, max)` utility used for all entities
- **Game states**: `'playing' | 'dead' | 'gameover'`
- **Asteroid sizes**: 3 (large=50px, medium=30px, small=16px) — split on hit
- **No external deps** — pure ES6+ JS, single file

## Common Tasks
- **Modify gameplay**: Edit `game.js` directly (Ship physics, scoring, asteroid behavior)
- **Change canvas size**: Update `W`, `H` in game.js AND `width`/`height` in index.html canvas
- **Add features**: Extend classes in game.js (e.g., power-ups, new asteroid types)

## No Test/Lint/Typecheck
This project has no testing, linting, or typechecking configured.