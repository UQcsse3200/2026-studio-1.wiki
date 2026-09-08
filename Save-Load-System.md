## Overview
The Save/Load system persists the player's permanent progression - unlocked perks, max health, and saved items - across death, restart, and quitting. Session state (current health, position, enemies) is not saved and resets each run.

## What Gets Saved
- Unlocked perks
- Max health
- Items

## What Does NOT Get Saved
- Current health (resets to max on load)
- Player position (resets to level start)
- Enemies killed/alive state

## How It Works
1. **Save** — Triggered manually via the pause menu. Current perks, max health, and items are collected from the player and written to a local save file.
2. **Load** — Triggered on game start and on player death. The save file is read and applied to the player entity. If no save file exists (first launch), the game starts with default values.