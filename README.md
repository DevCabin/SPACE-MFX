# SPACE-MFX: Space Mining Strategy Game

## Title screen

The title opens on a black sky with a non-repeating field of stars. The green logo animation and keyboard start are unchanged.

## Latest update: v1.2.4

- Restarting the current round keeps your ship role, mission, difficulty, pilot name, and level.
- Enemy waves queued by a previous run are canceled when restarting or leaving it.
- The browser tab shows a new green mining ship and blue power gem.
- See [the developer guide](developers.md) for the run setup and timer lifecycle.

### ✅ Latest Fixes (v1.2.1)
- **Name Entry Before Level 1**: Player must now enter their name (max 12 chars, required) in a new `nameEntry` phase before gameplay begins — no more broken mid-game modal
- **Leaderboard Auto-Save on Game Over**: Scores are saved automatically on both victory **and** game over using the pre-entered name; leaderboard displays immediately after death so the player sees their name
- **Removed Broken Name Modal**: Deleted the `promptPlayerName()` overlay that pre-filled "Anonymous" (truncated to "anonymo" by a `maxLength=7` bug) and fought the canvas for keyboard focus
- **Added developers.md**: Internal onboarding guide for new contributors


## Overview
SPACE-MFX is an immersive browser-based space strategy game where players explore, mine, and battle across a dynamic cosmic environment. Manage resources, upgrade your ship, and complete challenging missions in this action-packed space adventure.

### ✅ Latest Fixes (v1.1.0)
- **Enemy Resource Dropping Fixed**: First enemy now properly drops massive resources (50 materials + 20 gems) in every new game
- **Player Spawn Position Fixed**: Player now spawns in the center of the map instead of bottom-right corner
- **Keyboard-Only Interface**: Title screen changed from "Click anywhere to start" to "Press any key to start" with full keyboard support
- **Leaderboard Input System Enhanced**: Completely overhauled text input system for reliable name entry with proper focus management
- **All core gameplay mechanics verified**: Resource collection, enemy combat, and progression systems working perfectly

### ✅ Previous Restoration (v1.0.0)
- **Original styling completely restored**: Dark theme with green accents and proper monospace fonts
- **Meter display functionality restored**: Energy and Hull bars with original colors and styling
- **All visual elements verified**: Ship level indicators, warnings, menus, and HUD elements
- **Zero compilation errors**: All TypeScript issues resolved
- **Vercel deployment ready**: Fully tested and functional

## 🚀 Game Features
- **Role Selection**: Choose from 3 distinct ship classes with unique stats
- **Mission Selection**: Pick your objective from 3 different victory conditions
- **Resource Mining**: Destroy asteroids to collect materials and power gems
- **Planetary Conquest**: Claim planets and build bases for territorial control
- **Combat System**: Defend against AI enemies with weapons and bombs
- **Space Monster Encounters**: Face terrifying boss-level creatures from cosmic eggs
- **Upgrade System**: Enhance ship capabilities and planetary defenses
- **Bot Companions**: Purchase AI helpers for defense and resource collection
- **Emergency Lightning Weapon**: Devastating area-of-effect melee weapon with spectacular visual effects

## 🛠️ Tech Stack
- **Frontend**: TypeScript, Vite
- **Rendering**: HTML5 Canvas
- **Deployment**: Vercel
- **Scores**: browser storage; a future Vercel API template is included

## 🚀 Deployment
This game is perfectly suited for Vercel deployment:

1. **Static Frontend**: The main game compiles to static files (HTML, CSS, JS)
2. **Leaderboard**: Scores are saved in the current browser
3. **No Server Requirements**: Doesn't need a persistent server or complex backend

### Deployment Steps
```bash
# Install dependencies
npm ci

# Build for production
npm run build

# Deploy to Vercel
vercel
```

## 🎮 Development
```bash
# Install dependencies
npm ci

# Start development server
npm run dev
```

## 📁 Project Structure
```
src/
├── Game.ts                 # Main game controller
├── main.ts                 # Entry point
├── style.css               # Game styling
├── data/                   # Game data definitions
├── systems/                # Modular game systems
├── types/                  # TypeScript interfaces
└── utils/                  # Utility functions
```

## 🔧 Game Systems
- **AudioSystem**: Sound generation
- **CameraSystem**: View management
- **CollisionSystem**: Physics detection
- **EnemySystem**: AI behavior
- **GameStateSystem**: Mission tracking
- **PlanetSystem**: Territory control
- **RenderSystem**: Graphics rendering
- **ResourceSystem**: Collection mechanics
- **ShipSystem**: Player movement
- **UpgradeSystem**: Progression mechanics
- **WeaponSystem**: Combat mechanics
- **WorldGenerator**: Procedural generation

## Leaderboard

Scores are saved in this browser. The `api/leaderboard.ts` endpoint is a template and does not persist or share scores across devices.

## 📝 License
MIT
