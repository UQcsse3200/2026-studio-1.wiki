## Overview
Before a run starts, the player picks **Easy**, **Normal** or **Hard**. The choice changes how tough every enemy the map spawns is: its health, how hard it hits, how often it attacks, and how much gold it drops. The player's own character is the same in every mode.

## Using it
- From the main menu, press **Start** to open the Difficulty Select screen.
- Use **Up/Down** (or the mouse) to highlight a mode, **Enter/Space** to confirm, and **Esc** or **Back** to return to the main menu.
- The choice lasts for the rest of the session. **Try Again** after dying keeps the same difficulty. To change it, return to the main menu and press Start again.

## Difficulty values
Each mode is a set of multipliers applied to an enemy's own starting stats when it spawns.

| Multiplier | Easy | Normal | Hard |
|---|---|---|---|
| Enemy health | ×0.65 | ×1.0 | ×1.4 |
| Enemy damage | ×0.6 | ×1.0 | ×1.5 |
| Enemy attack cooldown | ×1.25 (slower) | ×1.0 | ×0.8 (faster) |
| Gold dropped | ×1.0 | ×1.0 | ×1.5 |

Results are rounded to whole numbers. For the enemies currently placed in the levels, with the starting sword:

| | Easy | Normal | Hard |
|---|---|---|---|
| Skeleton health (sword hits to kill) | 20 (2) | 30 (3) | 42 (5) |
| Skeleton hit on the player | 6 | 10 | 15 |
| Ranged skeleton health | 13 | 20 | 28 |
| Ranged skeleton arrow damage | 3 | 5 | 8 |
| Attack cooldown (both) | 6.25s | 5s | 4s |
| Gold per kill | 3 | 3 | 5 |

## How it works
The feature is three small classes in `com.csse3200.game.difficulty`, plus the selection screen.

- **`Difficulty`**: an enum holding each mode's four multipliers. It is read-only, so tuning one mode can't change another.
- **`DifficultyService`**: remembers the current choice (default `NORMAL`). It is a plain static holder rather than a `ServiceLocator` service, because `ServiceLocator.clear()` runs on every screen change and would reset the choice between the menu and the game.
- **`DifficultyScaler`**: applies the current multipliers to one enemy. It is called from `EntitySpawnRegistry.create()`, the single point every map enemy is built through, so no enemy factory needs to know difficulty exists.
- **Selection screen**: `DifficultySelectScreen` with its display, input and actions components. Confirming a mode calls `DifficultyService.setCurrent(...)` before the game screen loads, so the level's enemies are built with that difficulty.

Melee enemies need one extra step. Before every swing, `MeleeAttackComponent` reads its weapon's damage and overwrites the attacker's attack stat, which would throw away a value scaled at spawn. So the scaler also sets a `damageMultiplier` on the melee component, and that multiplier is applied to the weapon damage on every swing. Ranged arrows and touch attacks read the attack stat directly and need nothing extra.

```mermaid
classDiagram
  class Difficulty {
    <<enumeration>>
    EASY
    NORMAL
    HARD
    -float enemyHealthMultiplier
    -float enemyDamageMultiplier
    -float attackCooldownMultiplier
    -float goldMultiplier
    +getEnemyHealthMultiplier() float
    +getEnemyDamageMultiplier() float
    +getAttackCooldownMultiplier() float
    +getGoldMultiplier() float
  }
  class DifficultyService {
    -Difficulty current$
    +getCurrent() Difficulty$
    +setCurrent(Difficulty) void$
  }
  class DifficultyScaler {
    +apply(Entity) void$
    -scale(int, float, int) int$
  }
  class EntitySpawnRegistry {
    +create(String, Entity) Entity$
  }
  class MeleeAttackComponent {
    -float damageMultiplier
    +setDamageMultiplier(float) void
    +setCooldown(float) void
  }
  class RangedAttackComponent {
    +setCooldown(float) void
  }
  class CombatStatsComponent {
    +setHealth(int) void
    +setBaseAttack(int) void
  }
  class InventoryComponent {
    +setGold(int) void
  }
  class DifficultySelectScreen
  class DifficultySelectDisplay
  class DifficultySelectInputComponent
  class DifficultySelectActions {
    -startGame(String) void
  }

  DifficultyService --> Difficulty : current choice
  DifficultySelectActions ..> DifficultyService : setCurrent()
  EntitySpawnRegistry ..> DifficultyScaler : apply(entity)
  DifficultyScaler ..> DifficultyService : getCurrent()
  DifficultyScaler ..> CombatStatsComponent : health, attack
  DifficultyScaler ..> MeleeAttackComponent : cooldown, damage multiplier
  DifficultyScaler ..> RangedAttackComponent : cooldown
  DifficultyScaler ..> InventoryComponent : gold
  DifficultySelectScreen *-- DifficultySelectDisplay
  DifficultySelectScreen *-- DifficultySelectInputComponent
  DifficultySelectScreen *-- DifficultySelectActions
```

## Design decisions
- **One set of multipliers for every enemy.** Each enemy keeps its own base stats and is scaled by the same factor, so a tougher enemy stays proportionally tougher in every mode.
- **The player is not scaled.** Higher enemy damage already cuts how many hits the player survives (10 skeleton hits on Normal, 7 on Hard). Lowering player health as well would compound with that, and the heart display, which assumes 100 health, would also need reworking.
- **Multipliers are checked against real numbers.** Every enemy drops 3 gold, so a small multiplier disappears in rounding. Hard's original ×1.15 gave 3.45, which rounds to 3, the same as Normal. Hard now uses ×1.5 so the reward is visible (5 gold).