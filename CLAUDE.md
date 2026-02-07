# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Ariya Game is a browser-based side-scrolling game optimized for massive LED displays (4640×1760px, 2.63:1 aspect ratio). This is a single-page application with no build system—just open `index.html` in a browser to run.

**Version**: 2.1 (BUILD 2026-02-04-1820)
**Branch**: v2 (active development branch)

## Running the Game

```bash
# Simply open in browser (no build required)
open index.html  # macOS
start index.html # Windows
xdg-open index.html # Linux

# Or use a local server (recommended for development)
python -m http.server 8000
# Then visit http://localhost:8000
```

**No dependencies to install** - all libraries loaded via CDN:
- Tailwind CSS v3 (UI styling)
- Matter.js v0.19.0 (physics engine)
- Tweakpane v3.1.10 (debug panel)

## Game Architecture

### State Machine

The game uses a complex state machine with 8 states defined in `GAME_STATES`:

1. **OPENING** - Title screen with leaderboard
2. **SETUP** - Design mode for opening screen (press Alt+S)
3. **COUNTDOWN** - 3-2-1 countdown before gameplay starts
4. **COUNTDOWN_SETUP** - Design mode for countdown screen
5. **PLAYING** - Active gameplay
6. **GAME_OVER** - Player died, determining which screen to show
7. **GAME_OVER_FAIL_SETUP** - Design mode for fail screen
8. **GAME_OVER_SUCCESS_SETUP** - Design mode for success screen
9. **DESIGN_MODE** - Design mode during gameplay (press D)

**Critical**: State transitions are managed in `setupInput()` and must preserve `previousGameState` for design mode toggle behavior.

### Core Game Loop

```
gameLoop() [line 3330]
  ├─ update(deltaTime) [line 1383]
  │   ├─ Countdown timer handling
  │   ├─ Player physics (gravity, jump, rotation)
  │   ├─ Spawn logic (obstacles, browsers, projectiles)
  │   ├─ Entity updates (obstacles, browsers, projectiles)
  │   ├─ Collision detection
  │   ├─ Progressive difficulty scaling
  │   └─ Score calculation
  └─ render() [line 2108]
      ├─ Background layers (static bg → clouds → landscape)
      ├─ Game entities (projectiles → browsers → obstacles → trail → player)
      ├─ UI overlays (score box, countdown, design mode indicators)
      └─ Reference image overlays (if showReferenceImage enabled)
```

**Delta-time based**: All physics uses `deltaTime` for frame-rate independent movement.

### Physics System

**Hybrid physics approach**:
- **Player**: Custom gravity system (`this.params.gravity`, `this.params.jumpForce`)
- **Balloons**: Matter.js rigid bodies (currently DISABLED in v2.1 - see line 1536)
- **Projectiles**: Custom ballistic arc with gravity and randomness
- **Obstacles**: Static collision boxes (AABB for rectangular poles)
- **Browsers**: Circle collision with bounce physics on collection

**Important**: Obstacle physics bodies are created on spawn and must be removed from Matter.js world when off-screen to prevent memory leaks (see `spawnObstacle()` line 1051).

### Spawning System

**Obstacle spawning** (line 1051):
- **Deterministic**: Based on `params.obstacleDistance` (not random)
- Uses `lastObstacleSpawnX` to track spacing
- Creates pairs: top pole (U_Pole_01-04) + bottom pole (B_Pole_01-04)
- Poles are horizontally offset by `params.obstacleOffset` for criss-cross pattern
- Pole selection based on gap height divided into 6 units

**Browser spawning** (line 1232):
- Random frequency based on `params.browserFrequency`
- Spawns with fade-in animation from "Empty Browser.png" to random "Browser_X.png"
- Bounce physics on player collision
- Awards 500 points

**Projectile spawning** (line 1279):
- Ball projectiles spawn at 4:1 ratio to helmet projectiles
- Uses ballistic physics with configurable gravity and arc randomness
- Collision awards points (20 or 100) with popup animation

### Asset Loading Strategy

**Critical paths** (all relative to `assets/`):
- Backgrounds: `Background - Leadboard.png`, `Background.png`
- Poles: `Regular Poles/B_Pole_01-04.png`, `Regular Poles/U_Pole_01-04.png`
- Browsers: `Aria Game - Websites/Empty Browser.png`, `Aria Game - Websites/Browser_1-6.png`
- Character: Sprite sheets in `BL_/` (23 frames) and `Sweep/` (30 frames)
- Projectiles: `ball1.png`, `Ball2.png`, `Helmet.png` (+ 5 color variants)
- Countdown: `CountDown_1.png`, `CountDown_2.png`, `CountDown_3.png`
- Score popups: `20_Points.png`, `100_Points.png`

**All images load asynchronously with fallback rendering** - game will run with colored shapes if images fail to load.

### Progressive Difficulty System

Enabled by default (`params.enableProgressiveDifficulty = true`):

```javascript
// Difficulty modes (params.difficultyMode)
'distance' - Reduces obstacle spacing over time
'speed' - Increases game speed over time
'both' - Combines both effects

// Key parameters
difficultyStartScore: 2000  // Score when scaling begins
difficultyRate: 2.0         // Growth rate (lower = slower)
```

Implemented in `update()` around line 1500. **Caution**: Changing difficulty during gameplay can cause sudden jumps in game speed.

## Debug Panel (Tweakpane)

Press **Alt+D** to toggle the debug panel with live parameter adjustment.

**Essential controls**:
- **Movement** folder: gameSpeed, gravity, jumpForce
- **Spawning** folder: obstacleFrequency, obstacleDistance, browserFrequency
- **Progressive Difficulty** folder: Enable/disable, mode selection, rate adjustment
- **UI Debug** folder: Toggle reference images, adjust leaderboard/UI positioning
- **Character** folder: playerSize, playerXPosition (collision hitbox)
- **Debug Overlays**: showPhysicsDebug, showBrowserCollision, showPoleCollision

**Design Mode Workflow**:
1. Press Alt+S from opening screen → enters SETUP mode
2. Adjust UI parameters in debug panel (leaderboard positioning, fonts, etc.)
3. Press Alt+S again → saves to localStorage, returns to OPENING

Same pattern for countdown and game over screens.

## Leaderboard System

**Storage**: Browser localStorage (`ariyaGameLeaderboard`)
- Top 10 scores with player names
- Persists across sessions
- Prompts for name if score qualifies

```javascript
// Clear leaderboard from console
localStorage.removeItem('ariyaGameLeaderboard');

// View raw data
JSON.parse(localStorage.getItem('ariyaGameLeaderboard'));
```

## Common Gotchas

### Asset Path Changes
If you move/rename assets, update paths in the constructor (lines 60-260). Missing images will log errors but won't crash the game.

### Collision Box Sizes
- Player collision: `this.player.radius` (controlled by `params.playerSize`)
- Browser collision: `params.browserSize * params.browserCollisionSize`
- Pole collision: Image width/height * `params.poleCollisionSize`

**Adjust collision accuracy** via `params.browserCollisionSize` and `params.poleCollisionSize` (0.0-1.0).

### State Machine Edge Cases
- Design mode toggle requires checking `previousGameState` to restore correct state
- Countdown state automatically transitions to PLAYING after 3 seconds
- Game over state determines success/fail screen based on `isHighScore()` check

### Matter.js Memory Management
When removing obstacles or balloons, **always remove physics bodies from the world**:
```javascript
Matter.World.remove(this.world, obstacle.physicsBody);
```
Failing to do this causes memory leaks during long gameplay sessions.

### Character Animation System
Two sprite sheets with different frame counts:
- BL_ sprites: 23 frames (idle/normal animation)
- Sweep sprites: 30 frames (sweep animation)

Animation logic in `drawPlayer()` cycles through frames based on `frameCount`. **Don't mix frame counts** when adding new sprite sheets.

## Key Files

- `index.html` - Canvas setup, UI overlays, CDN imports
- `game.js` - Single 3300+ line file containing entire game logic
- `assets/` - All images organized by type (backgrounds, poles, browsers, characters, projectiles)
- `SAVE_BACKGROUNDS.md` - Instructions for replacing background images
- `README.md` - User-facing documentation

## Performance Optimization

**Target**: 60 FPS at 4640×1760 resolution

- Delta-time capping prevents physics explosions on lag spikes (max 100ms)
- Off-screen entity culling for all spawned objects
- Canvas operations use `ctx.save()`/`ctx.restore()` to minimize state changes
- Reference images only rendered when `showReferenceImage = true`
- Physics engine runs at game loop framerate (not fixed timestep)

**Debug performance**: Enable `showPhysicsDebug` to visualize collision boxes and detect rendering bottlenecks.
