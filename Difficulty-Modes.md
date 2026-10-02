## Overview
Before a run starts, the player picks **Easy**, **Normal** or **Hard**. The choice changes how tough every enemy the map spawns is: its health, how hard it hits, how often it attacks, and how much gold it drops. The player's own stats are the same in every mode. The one player-side difference is a reward on Hard: Regen on Kill heals more.

## Using it
- From the main menu, press **Start** to open the Difficulty Select screen.
- Use **Up/Down** (or the mouse) to highlight a mode, **Enter/Space** to confirm, and **Esc** or **Back** to return to the main menu.
- The choice lasts for the rest of the session. **Try Again** after dying keeps the same difficulty. To change it, return to the main menu and press Start again.

## Difficulty values
Each mode is a set of multipliers. The enemy multipliers are applied to an enemy's own starting stats when it spawns.

| Multiplier | Easy | Normal | Hard |
|---|---|---|---|
| Enemy health | ×0.65 | ×1.0 | ×1.4 |
| Enemy damage | ×0.6 | ×1.0 | ×1.5 |
| Enemy attack cooldown | ×1.25 (slower) | ×1.0 | ×0.8 (faster) |
| Gold dropped | ×1.0 | ×1.0 | ×1.5 |
| Regen on Kill heal | ×1.0 | ×1.0 | ×1.5 (5 → 8, 10 → 15 per kill) |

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

- **`Difficulty`**: an enum holding each mode's multipliers (four for enemies, one for Regen on Kill). It is read-only, so tuning one mode can't change another.
- **`DifficultyService`**: remembers the current choice (default `NORMAL`). It is a plain static holder rather than a `ServiceLocator` service, because `ServiceLocator.clear()` runs on every screen change and would reset the choice between the menu and the game.
- **`DifficultyScaler`**: applies the current multipliers to one enemy. It is called from `EntitySpawnRegistry.create()`, the single point every map enemy is built through, so no enemy factory needs to know difficulty exists. Only entities that can attack (melee, ranged or touch) are scaled, so friendly NPCs built through the registry, such as the Traveler, are left unchanged.
- **Regen on Kill**: `UpgradesDisplay` reads the current difficulty when Regen on Kill heals, and multiplies the heal by `regenHealMultiplier`.
- **Selection screen**: `DifficultySelectScreen` with its display, input and actions components. Confirming a mode calls `DifficultyService.setCurrent(...)` before the game screen loads, so the level's enemies are built with that difficulty.

Melee enemies need one extra step. Before every swing, `MeleeAttackComponent` reads its weapon's damage and overwrites the attacker's attack stat, which would throw away a value scaled at spawn. So the scaler also sets a `damageMultiplier` on the melee component, and that multiplier is applied to the weapon damage on every swing. Enemies with no weapon already take their damage from the attack stat scaled at spawn, so the multiplier is skipped for them to avoid scaling twice. Ranged arrows and touch attacks also read the attack stat directly and need nothing extra.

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
    -float regenHealMultiplier
    +getEnemyHealthMultiplier() float
    +getEnemyDamageMultiplier() float
    +getAttackCooldownMultiplier() float
    +getGoldMultiplier() float
    +getRegenHealMultiplier() float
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
  class UpgradesDisplay {
    -onEnemyKilled() void
  }
  class DifficultySelectScreen {
    +render(float) void
    +dispose() void
    -createUI() void
  }
  class DifficultySelectDisplay {
    ~int selectedIndex
    +create() void
    -addActors() void
    -confirmSelection() void
  }
  class DifficultySelectInputComponent {
    +keyDown(int) boolean
  }
  class DifficultySelectActions {
    +create() void
    -startGame(String) void
    -onBack() void
  }

  DifficultyService --> Difficulty : current choice
  DifficultySelectActions ..> DifficultyService : setCurrent()
  EntitySpawnRegistry ..> DifficultyScaler : apply(entity)
  DifficultyScaler ..> DifficultyService : getCurrent()
  DifficultyScaler ..> CombatStatsComponent : health, attack
  DifficultyScaler ..> MeleeAttackComponent : cooldown, damage multiplier
  DifficultyScaler ..> RangedAttackComponent : cooldown
  DifficultyScaler ..> InventoryComponent : gold
  UpgradesDisplay ..> DifficultyService : regen heal multiplier
  DifficultySelectScreen *-- DifficultySelectDisplay
  DifficultySelectScreen *-- DifficultySelectInputComponent
  DifficultySelectScreen *-- DifficultySelectActions
```

## Design decisions
- **One set of multipliers for every enemy.** Each enemy keeps its own base stats and is scaled by the same factor, so a tougher enemy stays proportionally tougher in every mode.
- **The player's stats are not scaled.** Higher enemy damage already cuts how many hits the player survives (10 skeleton hits on Normal, 7 on Hard). Lowering player health as well would compound with that, and the heart display, which assumes 100 health, would also need reworking.
- **Multipliers are checked against real numbers.** Every enemy drops 3 gold, so a small multiplier disappears in rounding. Hard's original ×1.15 gave 3.45, which rounds to 3, the same as Normal. Hard now uses ×1.5 so the extra gold is visible (5 gold).
- **Hard's reward is extra healing, not just extra gold.** Counted per sword hit, Hard's extra gold only pays for the extra hits it takes, since Normal and Hard both pay 1 coin per hit. So it doesn't reward the extra risk of bigger enemy hits. Instead, Regen on Kill heals 50% more on Hard, which directly offsets that risk.