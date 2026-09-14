## Overview
The Save/Load system persists the player's permanent progression — unlocked perks, max health, position, and saved items — across death, restart, and quitting. Session state (current health, enemies) is not saved and resets each run.

## What Gets Saved
- Unlocked perks
- Max health
- Player position
- Items (including weapons and consumables/potions)

## What Does NOT Get Saved
- Current health (resets to max on load)
- Enemies killed/alive state

## How It Works
1. **Save** — Triggered manually via the pause menu. Current health, gold, position, and inventory items are collected from the player and written to a local save file.
2. **Load** — Triggered on game start and via the Main Menu's Load button. The save file is read and applied to the player entity:
   - **Health and gold** are applied directly.
   - **Position** is validated against the current map's actual bounds before being applied — an invalid or out-of-range saved position is rejected, and the player falls back to the level's default spawn point instead.
   - **Items** are reconstructed based on their type. Weapons and consumables (potions) are rebuilt as fully working items, not just placeholders — a loaded potion is genuinely usable, not just visually present in the inventory.
   - If no save file exists (first launch), the game starts with default values.

## Key Classes & Methods

**`SaveService`** (`com.csse3200.game.files`)
- `SaveService.save(GameSaveData data)` — writes the given save data to disk
- `SaveService.load()` — reads and returns a `GameSaveData` from disk, or an empty one if no save exists

**`LoadService`** (`com.csse3200.game.files`)
- `LoadService.load(Entity player, float mapWidth, float mapHeight)` — reads the save file and applies it to the given player. `mapWidth`/`mapHeight` validate the saved position against the current map's actual bounds.

**`GameSaveData`** — the data container written to/read from disk
- `int health`
- `int gold`
- `List<SavedItem> items`
- `float posX`, `float posY`

**`SavedItem`** — a simplified, serializable snapshot of one inventory item
- `int slot`, `String name`, `String itemType`, `int quantity`, `int maxQuantity`
- `String weaponType`, `Integer damage` — set only if the item was a weapon
- `String consumableType` — set only if the item was a consumable (potion)

## Where It's Triggered
- **Save** — `PauseMenuActions.save()`, wired to the "Save" option in the pause menu
- **Load on game start** — `MainGameScreen`'s constructor, when `loadsave` is `true`
- **Load on death** — `DeathScreenDisplay.onRetry()` uses `RESTART_GAME` (no load) for "Try Again"; loading only happens via the Main Menu's "Load" button (`MainMenuActions.onLoad()`, which uses `MAIN_GAME`)

## Known Limitations
- **World loot is not tracked.** Items already collected can reappear and be picked up again after a reload, since the level's loot spawning has no awareness of what a save file already contains. This can result in duplicate items in the inventory.
- **Consumable tier is not preserved.** A saved potion above tier 1 will be restored as a tier 1 potion on load, since tier is not currently exposed on the consumable item itself.