Alien Invasion v2.0 - Sector Verdant-9 Defense

Upgraded 2D arcade shooter built with Python and **Pygame** (compatible with both `pygame` and `pygame-ce`).

## What's New in v2.0
- **White & Green Main Menu**: Clean main menu featuring **Play**, **Marketplace**, **Story**, **Settings**, **Quit**, checkpoint selector, and live animated hangar preview.
- **4-Directional Ship Movement**: Smooth movement left, right, forward (up), and backward (down) using **Arrow keys** or **WASD**, with normalized diagonal speed.
- **Coins & Scrap Metal Economy**:
  - Earn **Coins** by defeating aliens and Dreadnought Bosses.
  - Earn **+1 Scrap Metal** every **6 defeated aliens** (tracked by the **Scrap Meter** `X/6` progress bar right beside the Coin Meter).
  - Exchange **50 Coins -> 1 Scrap Metal** directly inside the Marketplace.
- **Marketplace (2 Differentiated Pages)**:
  1. **Upgrades with coins**: Buy account-wide stat upgrades (*Ammo Speed*, *Ammo Capacity* starting from 3, *Firepower*, *Coin Bounty*, *Extra Hull Life*) AND buy/equip **4 distinct starfighters** (*Vanguard Mk-I*, *Swift Viper*, *Iron Bastion*, *Nova Phantom*).
  2. **Upgrades with scraps**: Industrial **Forge Bench** where you spend Scrap Metal to permanently **Forge** upgrades (*Jet Engines*, *Wing Weapons*, *Armor Plating*, *Plasma Core*) onto your **current equipped ship**. Every forged module **visually attaches to your ship** in the live preview and during combat!
- **Level System & Bosses Every 5 Levels**: Dreadnought Bosses (*Emerald Overlord*, *Crimson Dreadnought*, *Void Titan*) appear on **Level 5, 10, 15, ...** with health bars, spread attacks, and bonus Coin/Scrap rewards.
- **Story Mode**: Built-in 3-chapter lore screen accessible from the Main Menu.
- **Original Synthesized Music & SFX + Settings**: Looping `menu`, `battle`, and `boss` soundtracks plus 9 sound effects stored in `assets/audio/` (automatically regenerated if missing). Control **Music** and **SFX** toggles and volume sliders in **Settings**.
- **Automatic Save System**: Coins, Scrap, owned ships, forged ship upgrades, high score, unlocked checkpoints, and audio settings save to `save_data.json`.

## How to Run
```bash
pip install -r requirements.txt
python alien_invasion.py
```

> **Note:** Works out of the box with **zero external images required** (ships, forged modules, aliens, and bosses are drawn procedurally). If you want to use your team's custom `alien.bmp`, place it at `images/alien.bmp` and Level 1-3 aliens will load it automatically.

## Controls
- **Arrow Keys / WASD**: Move Left, Right, Forward (Up), Backward (Down)
- **Spacebar**: Fire (main cannon + forged Wing Weapons if installed)
- **ESC / P**: Pause game (or go back in menus)
- **M**: Quick mute / unmute all audio
- **Q** (on Main Menu): Quit

## Project Structure
- `alien_invasion.py` - Main entry point and game state loop
- `settings.py` - Colors, upgrades catalog, ship specs, scrap forge modules, story text
- `game_stats.py` - Economy logic, per-ship forged upgrades, and `save_data.json` persistence
- `audio_manager.py` - Procedural WAV synthesizer & Pygame mixer controller
- `ship.py` - 4-way movement, 4 ship hulls, and visual forged hardware rendering
- `alien.py` - Fleet enemy sprite (supports optional `images/alien.bmp`)
- `boss.py` - Dreadnought Boss AI & plasma bullets every 5 levels
- `bullet.py` - Primary & wing-mounted player projectiles
- `effects.py` - Starfield background, floating popups (`+1 SCRAP!`), and particle bursts
- `button.py` - White & Green UI widgets, fonts, and vector icons
- `scoreboard.py` - In-game HUD, Ammo pips, Coin/Scrap meters, and Boss HP bar
- `menus.py` - Main Menu, Marketplace, Story, Settings, Pause, and Game Over screens
- `game_functions.py` - Input handling, wave spawning, collisions, and combat loop
- `GITHUB_TODO.md` - Step-by-step GitHub workflow & team checklist
