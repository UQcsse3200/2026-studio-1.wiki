## Overview
The Save/Load system lets a player stop and come back to the same game. A save records the player's stats, inventory, pets, active upgrades and potion effects, the selected difficulty, the current level and position, and the state of the world (collected loot, killed enemies and items lying on the ground). Loading rebuilds the saved level and puts all of that back.

There is one save slot. It is written when the player chooses Save in the pause menu, and automatically each time the player enters a new level.

## What Gets Saved

**Player**
- Health, stamina and gold
- Position, and the level the player is in
- The selected hotbar slot

**Inventory**
- Every item in its exact slot, with its quantity and sell price
- Weapons keep their type and tier
- Consumables (potions and upgrade stones) keep their type, tier and full stack size

**Pets**
- Which pets the player owns
- Which pet is active

**Upgrades and temporary effects**
- Every active upgrade, with its tier and the time or kills it has left
- Remaining shield hits from the Shield Durability upgrade
- Active potion buffs (damage, speed, resistance), with their strength and time left
- Regeneration in progress, with its heal per tick and time left

**World**
- The selected difficulty mode
- Which loot spawn points have already been collected, per level
- Which enemies have already been killed, per level
- One loot seed per visited level, so loot appears in the same places
- Items lying on the ground that were dropped during play (enemy drops, items the player dropped, death loot), with their positions


## How It Works

### Saving
1. The player opens the pause menu and chooses **Save**, or walks through a door into a new level.
2. `PauseMenuActions.createSaveData(player)` reads the current state from the player's components, the loot and enemy registries, the upgrade list and the entity service, and builds a `GameSaveData` object.
3. `SaveService.save(data)` writes it to disk as JSON.
4. A manual Save then unpauses the game and returns to the Main Menu. An automatic checkpoint does not interrupt play.

### Loading
1. The player chooses **Load** on the Main Menu, which creates `MainGameScreen` with `loadsave` set to `true`.
2. `SaveService.hasSave()` checks whether a save file exists. If it does not, the game starts fresh on Normal difficulty.
3. Before the level is built, `MainGameScreen` restores the things that decide what the level contains:
   - the collected loot and killed enemy lists, so only what should still be there is spawned
   - the loot seeds, so loot is placed where it was
   - the difficulty, so enemies are scaled correctly as they spawn
   - the saved level, so the correct map is loaded
4. The level and a new player are created.
5. `LoadService.load(...)` applies the rest of the save to the player, in this order:
   1. **Health**
   2. **Stamina**
   3. **Inventory.** Starting items are cleared, then each saved item is rebuilt and put back in its saved slot. Weapons and consumables are rebuilt as fully working items. The selected slot is restored last.
   4. **Position.** Checked against the bounds of the level being loaded. An out of range position is ignored and the player stays at the level's spawn point.
   5. **Pets.** Owned pets are restored and the active pet is created.
   6. **Upgrades.** Each saved upgrade is matched to its `UpgradeNode` by id and restored with its tier and remaining time or kills. Restoring fires the upgrade's own tier changed callback, which applies its effect to the new player. Remaining shield hits are then set.
   7. **Potion buffs and regeneration.** Each is applied again for the time it had left.
   8. **Dropped loot.** Each saved ground item is created again at its saved position. Positions outside the level are skipped.

The order matters in two places. Upgrades are restored before potion buffs because both can change the player's base attack, and this order lets them stack and expire correctly. Everything that depends on health is restored after health.

### Starting and restarting
- **Start** and **Restart** always begin a fresh game. Collected loot, killed enemies and perks are cleared, and loot is placed with new seeds.
- The difficulty chosen on the difficulty screen is kept for a new game, and Restart keeps the difficulty being played.
- Neither one deletes the save file. The existing save is replaced the next time the game saves, which happens on entering the next level.

### Older save files
New fields have been added to the save file over time. A save made before a field existed simply loads that field with its default value (no upgrades, no buffs, no dropped loot, hotbar slot 1), so older saves still load.

## Save File
- **Location:** `DECO2800Game/save.json` in the user's home directory
- **Format:** JSON, written and read with the project's `FileLoader` using `Location.EXTERNAL`

Example (shortened):

```json
{
  "health": 45,
  "stamina": 80.0,
  "gold": 60,
  "activeSlot": 2,
  "posX": 14.2,
  "posY": 6.0,
  "level": "maps/level1-greek.json",
  "difficulty": "HARD",
  "items": [
    { "slot": 1, "name": "Sword", "itemType": "WEAPON", "quantity": 1, "maxQuantity": 1,
      "sellPrice": 20, "weaponType": "SWORD", "damage": 20, "weaponTier": 2 },
    { "slot": 3, "name": "Health Potion", "itemType": "CONSUMABLE", "quantity": 6,
      "maxQuantity": 9, "sellPrice": 10, "consumableType": "HEALTH_POTION" }
  ],
  "ownedPetNames": ["Bird"],
  "activePetName": "Bird",
  "upgrades": [
    { "id": "player_speed", "tier": 2, "remainingSeconds": 14.0, "remainingKills": 0 }
  ],
  "shieldHits": 0,
  "buffs": [
    { "stat": "DAMAGE", "magnitude": 1.5, "remainingSeconds": 18.0 }
  ],
  "regenHealPerTick": 0,
  "regenRemainingSeconds": 0.0,
  "droppedLoot": [
    { "x": 9.5, "y": 4.0,
      "item": { "slot": 0, "name": "Gold Coin", "itemType": "CURRENCY", "quantity": 5, "maxQuantity": 99 } }
  ],
  "collectedLootIds": ["Level 1 - Out of the Underworld:12,7"],
  "killedEnemyIds": ["Level 1 - Out of the Underworld:20,5"],
  "lootSeedsByRoom": { "maps/level1-greek.json": 1234 }
}
```

## Key Classes & Methods

**`SaveService`** (`com.csse3200.game.files`)
- `save(GameSaveData data)`, writes the save data to disk
- `load()`, reads and returns a `GameSaveData` from disk, or an empty one if the file cannot be read
- `hasSave()`, returns whether a save file exists

**`LoadService`** (`com.csse3200.game.files`)
- `load(Entity player, float mapWidth, float mapHeight, List<UpgradeNode> upgrades)`, checks that a save exists, reads it, and passes it to `apply`
- `apply(Entity player, GameSaveData data, float mapWidth, float mapHeight, List<UpgradeNode> upgrades)`, restores the given data onto the player. It is separate from `load` so the restore logic can be unit tested without a save file on disk.

**`PauseMenuActions`** (`com.csse3200.game.pausemenu`)
- `createSaveData(Entity player)`, builds a `GameSaveData` from the current game state
- `saveCheckpoint()`, saves without leaving the game. Used when entering a new level.
- The pause menu's Save option saves and then returns to the Main Menu

**`GameSaveData`**, the data container written to and read from disk

| Field | Type | Meaning |
| :- | :- | :- |
| `health`, `gold` | `int` | Player health and gold |
| `stamina` | `float` | Player stamina |
| `items` | `List<SavedItem>` | Inventory contents |
| `activeSlot` | `int` | Selected hotbar slot |
| `posX`, `posY` | `float` | Player position |
| `level` | `String` | Map path of the level to load |
| `difficulty` | `String` | `EASY`, `NORMAL` or `HARD` |
| `lootSeedsByRoom` | `Map<String, Long>` | One loot seed per visited level |
| `collectedLootIds` | `List<String>` | Level loot already collected |
| `killedEnemyIds` | `List<String>` | Enemies already killed |
| `ownedPetNames` | `List<String>` | Pets the player owns |
| `activePetName` | `String` | The active pet, or null |
| `upgrades` | `List<SavedUpgrade>` | Active upgrades |
| `shieldHits` | `Integer` | Remaining shield hits, or null in older saves |
| `buffs` | `List<SavedBuff>` | Active potion buffs |
| `regenHealPerTick` | `int` | Heal per tick of an active regeneration, or 0 |
| `regenRemainingSeconds` | `float` | Time left on that regeneration |
| `droppedLoot` | `List<SavedLoot>` | Items lying on the ground |

**`SavedItem`**, a snapshot of one item
- `int slot`, `String name`, `String itemType`, `int quantity`, `int maxQuantity`
- `Integer sellPrice`, null in older saves
- `String weaponType`, `Integer damage`, `Integer weaponTier`, set only for weapons
- `String consumableType`, set only for consumables

**`SavedUpgrade`**, a snapshot of one active upgrade
- `String id`, `int tier`, `float remainingSeconds`, `int remainingKills`

**`SavedBuff`**, a snapshot of one active potion buff
- `String stat`, `float magnitude`, `float remainingSeconds`

**`SavedLoot`**, a snapshot of one item on the ground
- `SavedItem item`, `float x`, `float y`

**Loot persistence** (`com.csse3200.game.components.loot`)
- `LootId.of(roomName, position)`, a stable id per loot spawn point
- `LootRegistry`, tracks collected loot ids for the current session, loadable from and exportable to save data
- `PersistentLootIdComponent`, attached to each loot entity placed by the level. Marks its id collected when the entity is disposed.
- `LootPickupComponent.getItem()` and `isCollected()`, used to find and save loot that was dropped during play. Dropped loot has no `PersistentLootIdComponent`, which is how it is told apart from level loot.

**Enemy persistence** (`com.csse3200.game.entities.spawn`)
- `EnemyId.of(roomName, position)`, a stable id per enemy spawn point
- `EnemyRegistry`, tracks killed enemy ids for the current session, loadable from and exportable to save data
- `PersistentEnemyIdComponent`, attached to each enemy. Marks its id killed when the enemy's `death` event fires, so an enemy that is only removed because the player left the level is not counted as killed.

**Methods added to other systems so they can be saved and restored**
- `InventoryComponent.setItem(slot, item)`, places an item directly into a slot
- `UpgradeNode.getRemainingSeconds()`, `getRemainingKills()` and `restore(tier, seconds, kills)`
- `PlayerRegenComponent.getRemainingSeconds()`
- `ShopComponent.restorePurchasedPets(names)` and `PetManagerComponent.getActivePetName()`

Potion buffs need no extra methods. They are read with `PlayerBuffComponent.getActiveBuffs()` and restored with `applyBuff(...)`.

## UML Diagrams

### Class Diagram

```mermaid
classDiagram
    class PauseMenuActions {
        +createSaveData(Entity) GameSaveData
        +saveCheckpoint() void
        -save() void
    }
    class SaveService {
        +save(GameSaveData) void
        +load() GameSaveData
        +hasSave() boolean
    }
    class LoadService {
        +load(Entity, float, float, List) void
        +apply(Entity, GameSaveData, float, float, List) void
    }
    class MainGameScreen {
        +MainGameScreen(GdxGame, boolean)
    }
    class GameSaveData {
        +int health
        +float stamina
        +int gold
        +int activeSlot
        +String level
        +String difficulty
        +List items
        +List upgrades
        +List buffs
        +List droppedLoot
    }
    class SavedItem
    class SavedUpgrade
    class SavedBuff
    class SavedLoot
    class LootRegistry
    class EnemyRegistry
    class UpgradeNode {
        +restore(int, float, int) boolean
    }

    PauseMenuActions ..> GameSaveData : builds
    PauseMenuActions ..> SaveService : saves with
    PauseMenuActions ..> LootRegistry : exports
    PauseMenuActions ..> EnemyRegistry : exports
    MainGameScreen ..> SaveService : reads level and world state
    MainGameScreen ..> LoadService : restores player
    LoadService ..> SaveService : reads with
    LoadService ..> UpgradeNode : restores
    SaveService ..> GameSaveData : reads and writes
    GameSaveData ..> SavedItem : contains
    GameSaveData ..> SavedUpgrade : contains
    GameSaveData ..> SavedBuff : contains
    GameSaveData ..> SavedLoot : contains
    SavedLoot ..> SavedItem : contains
```

### Sequence Diagram: Saving

```mermaid
sequenceDiagram
    actor Player
    participant PauseMenu as PauseMenuDisplay
    participant Actions as PauseMenuActions
    participant Save as SaveService
    participant File as save.json

    Player->>PauseMenu: choose Save
    PauseMenu->>Actions: saveClicked event
    Actions->>Actions: createSaveData(player)
    Actions->>Save: save(data)
    Save->>File: write JSON
    Actions->>Actions: unpause, then exit to Main Menu
```

### Sequence Diagram: Loading

```mermaid
sequenceDiagram
    actor Player
    participant Menu as Main Menu
    participant Screen as MainGameScreen
    participant Save as SaveService
    participant Area as LevelGameArea
    participant Load as LoadService

    Player->>Menu: choose Load
    Menu->>Screen: new MainGameScreen(game, true)
    Screen->>Save: hasSave()
    Screen->>Save: load()
    Screen->>Screen: restore registries, loot seeds, difficulty, level
    Screen->>Area: create saved level and new player
    Screen->>Load: load(player, mapWidth, mapHeight, upgrades)
    Load->>Save: load()
    Load->>Load: apply(player, data, ...)
```

## Where It's Triggered
- **Save**, `PauseMenuActions.save()`, wired to the Save option in the pause menu. It saves, unpauses, then returns to the Main Menu.
- **Checkpoint save**, `PauseMenuActions.saveCheckpoint()`, called by `MainGameScreen.transitionTo(...)` each time the player enters a new level.
- **Load**, the Main Menu's Load button creates `MainGameScreen` with `loadsave` set to `true`. The screen restores world state before building the level, then calls `LoadService.load(...)` for the player.
- **Start and Restart**, create `MainGameScreen` with `loadsave` set to `false`. Nothing is read from the save file.
- **Death**, "Try Again" on the death screen lets the player pick a perk and then revives them in the current level. It does not read or write the save file.
- **Main Menu**, leaving to the Main Menu from the pause menu does not write to the save file. Only Save and the level checkpoint do.

## Testing

Unit tests live in `source/core/src/test/com/csse3200/game/`.

| Test class | What it covers |
| :- | :- |
| `files/LoadServiceTest` | Restoring stats, position, inventory slots, selected slot, weapon tier, sell price, potion stacks, upgrades, shield hits, buffs, regeneration and dropped loot, plus invalid data and older saves |
| `pausemenu/PauseMenuActionsTest` | Everything written by `createSaveData`, and a full save then load round trip onto a new player |
| `upgrades/UpgradeNodeRestoreTest` | `UpgradeNode.restore`, including rejected values and normal expiry afterwards |

Run them from the `source` folder:

```
./gradlew :core:test --tests "*LoadServiceTest" --tests "*PauseMenuActionsTest" --tests "*UpgradeNodeRestoreTest"
```

These tests call `LoadService.apply(...)` with data they build themselves, so they never read or write a real save file.

Pets, the save file on disk and the `MainGameScreen` wiring need the running game and are checked manually: save from the pause menu, close the game completely, reopen it and choose Load.

## Adding a New System to Save/Load
1. Add a field to `GameSaveData`. Give it a sensible default so older saves still load.
2. In `PauseMenuActions.createSaveData`, read the value from the system and store it in the field.
3. In `LoadService`, add a private `loadXxx(...)` method that puts the value back, and call it from `apply`. Place it after anything it depends on.
4. If the value must be known before the level is built (as with difficulty and the registries), restore it in the `MainGameScreen` constructor instead.
5. Prefer calling the system's existing public methods. If a new method is needed, add one that only reads or restores state, and tell the owning team.
6. Add tests to `LoadServiceTest` and `PauseMenuActionsTest`.

## Known Limitations
- **Shields are not saved.** A shield that was picked up and not used is lost on load, and it does not reappear in the level because its pickup is already recorded as collected.
- **Quests are not saved.**
- **Perks and tortoises are not tied to the save file.** Starting a new game resets them, even if an older save is loaded afterwards.
- **Killed friendly NPCs come back** on load.