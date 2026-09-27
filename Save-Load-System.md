## Overview
The Save/Load system persists the player's permanent progression, including unlocked perks, max health, position, current room/level, inventory items, collected loot state, and defeated enemies, across death, restart, and quitting. Session state such as current health still resets on load.

## What Gets Saved
- Unlocked perks (persisted separately and permanently, independent of this system)
- Max health, gold
- Player position
- Current room/level
- Items (including weapons and consumables/potions)
- Which loot spawn points have already been collected, per room
- Which enemies have already been killed, per room

## How It Works
1. **Save**, triggered manually via the pause menu. Current health, gold, position, current room, inventory items, collected loot IDs, and killed enemy IDs are collected and written to a local save file.
2. **Load**, triggered on game start and via the Main Menu's Load button. The save file is read, and before the level is built, the collected loot and killed enemy lists are restored so the correct room spawns only what should still be there. The player then loads into the correct saved room, using that room's own saved loot seed for a reproducible layout:
   - **Health and gold** are applied directly.
   - **Position** is validated against the actual bounds of the room being restored into, not just the first room. An invalid or out of range saved position is rejected, and the player falls back to that room's default spawn point instead.
   - **Items** are reconstructed based on their type. Weapons and consumables (potions) are rebuilt as fully working items, not just placeholders, so a loaded potion is genuinely usable.
   - **Loot** already collected in a room does not respawn there, while anything not yet collected still spawns normally.
   - **Enemies** already killed in a room do not respawn there, while anything not yet killed still spawns normally.
   - If no save file exists (first launch), the game starts fresh with default values.
3. **Start/Restart** always begins a genuinely fresh game, clearing any in memory loot and enemy tracking so a new run spawns everything from scratch.

## Key Classes & Methods

**`SaveService`** (`com.csse3200.game.files`)
- `SaveService.save(GameSaveData data)`, writes the given save data to disk
- `SaveService.load()`, reads and returns a `GameSaveData` from disk, or an empty one if no save exists

**`LoadService`** (`com.csse3200.game.files`)
- `LoadService.load(Entity player, float mapWidth, float mapHeight)`, reads the save file and applies it to the given player, validating the saved position against the room actually being restored into

**`GameSaveData`**, the data container written to/read from disk
- `int health`, `int gold`
- `List<SavedItem> items`
- `float posX`, `float posY`
- `String level`, the saved room to restore into
- `Map<String, Long> lootSeedsByRoom`, one reproducible loot seed per visited room
- `List<String> collectedLootIds`, `List<String> killedEnemyIds`

**`SavedItem`**, a simplified, serializable snapshot of one inventory item
- `int slot`, `String name`, `String itemType`, `int quantity`, `int maxQuantity`
- `String weaponType`, `Integer damage`, set only if the item was a weapon
- `String consumableType`, set only if the item was a consumable (potion)

**Loot persistence** (`com.csse3200.game.components.loot`)
- `LootId.of(roomName, position)`, a stable id per loot spawn point
- `LootRegistry`, tracks collected loot ids for the current session, loadable from and exportable to save data
- `PersistentLootIdComponent`, attached to each loot entity, marks its id collected when the entity is disposed

**Enemy persistence** (`com.csse3200.game.entities.spawn`)
- `EnemyId.of(roomName, position)`, a stable id per enemy spawn point
- `EnemyRegistry`, tracks killed enemy ids for the current session, loadable from and exportable to save data
- `PersistentEnemyIdComponent`, attached to each enemy entity, marks its id killed when the entity is disposed

## Where It's Triggered
- **Save**, `PauseMenuActions.save()`, wired to the "Save" option in the pause menu
- **Load on game start**, `MainGameScreen`'s constructor, when `loadsave` is `true`, which determines the correct room to restore into before building the level
- **Load on death**, `DeathScreenDisplay.onRetry()` uses `RESTART_GAME` (no load) for "Try Again", always a genuine fresh restart
- **Main Menu**, exiting to the Main Menu no longer writes to the save file. Only the explicit Save action does