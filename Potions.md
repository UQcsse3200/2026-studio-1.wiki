# Potions

## Overview

Potions are consumable items the player picks up as loot and drinks for a temporary or instant effect. Sprint 2 extended the Sprint 1 consumable system (see [Loot Generation - Consumable Items](Loot-Generation#consumable-items)) rather than replacing it:

- two new potions, **Regeneration** and **Resistance**, bringing the total to five
- a deliberate **stacking rule**, replacing accidental multiplication of same-stat potions
- every potion has **its own sprite** (previously the Damage potion drew `Poison.png` and the Speed potion drew `Strength.png`)
- a fix so buff potions actually work in the running game: the player was missing the component that applies them

Task: Potions and Loot Spawning (#90), part of feature #87. Delivered in PR #144, with loot placement improved in PR #174.

**Sprint 4:** the Speed and Resistance potions now take effect in game (PR [#463](https://github.com/UQcsse3200/2026-studio-1/pull/463)). Before this they were used up when drunk but changed nothing, because nothing read their multipliers. The Strength potion now also boosts arrows and thrown daggers. See [Integration](#integration).

## Using a potion

1. **Pick it up** by walking into it. Potions on the ground float gently up and down so they read as collectable.
2. **Drink it** by pressing the number key (**1 to 5**) for the inventory slot it is in. The key selects that slot and uses the item in it.
3. One potion is removed from the stack **only if it had an effect**. A health potion at full health, or a weaker potion while a stronger one of the same kind is active, stays in the inventory instead of being wasted.

## Potion Types

Values are for a tier 1 potion, loaded from `configs/consumables.json`.

| Potion | `ConsumableType` | Sprite | Effect | Tier 1 value | Duration | Working in game now? |
|---|---|---|---|---|---|---|
| Health Potion | `HEALTH_POTION` | `health_potion.png` | Restores health straight away | +25 health | Instant | Yes |
| Regeneration Potion | `REGENERATION` | `regeneration_potion.png` | Restores health once per second | +5 health per second (30 total) | 6 s | Yes |
| Damage Potion (Strength) | `DAMAGE_BUFF` | `strength_potion.png` | Multiplies the player's damage | x1.5 | 10 s | Yes |
| Speed Potion | `SPEED_BUFF` | `speed_potion.png` | Multiplies movement speed | x1.5 | 10 s | Yes |
| Resistance Potion | `RESISTANCE` | `resistance_potion.png` | Multiplies the damage the player takes | x0.7 (30% less damage) | 10 s | Yes |

Health is always capped at the player's maximum health, for both the Health and Regeneration potions.

### Health Potion
Instantly restores health, up to the player's maximum. Used at full health it has no effect, so it stays in the inventory.

### Regeneration Potion
Restores health gradually instead of all at once: one tick every second for the potion's duration. Ticks are timed from the game clock rather than by counting frames, so a slow frame applies every tick it skipped instead of losing them. It can be drunk at full health, because the healing arrives over several seconds and is still useful going into a fight.

### Damage / Strength Potion
Multiplies the player's damage while active: sword and axe hits, bow arrows, thrown daggers, and hits that use base attack (unarmed, or close range with a bow or dagger). The multiplier is read from `PlayerBuffComponent.getDamageMultiplier()`.

### Speed Potion
Multiplies movement speed while active. When the buff starts or expires, `PlayerBuffComponent` adds or removes a speed modifier on `PlayerActions` (`addSpeedModifier` / `removeSpeedModifier`), using itself as the key. `PlayerActions` multiplies all of its speed modifiers together, so the potion works alongside enemy slows, freezes and the Speed+ upgrade without overwriting them. A buff restored from a save goes through the same path, so the speed comes back too.

### Resistance Potion
Multiplies incoming damage by a value below 1, so the player takes less damage. For resistance, a **lower** multiplier is the stronger potion.

`CombatStatsComponent.hit()` multiplies each hit by `PlayerBuffComponent.getIncomingDamageMultiplier()`:

- It is applied **after** both shield checks, so a hit the shield blocks stays fully blocked.
- A reduced hit still deals **at least 1 damage**, so even the strongest potion (x0.2) softens hits rather than making the player immune.
- Entities without a `PlayerBuffComponent` (enemies, for example) take the same damage as before.

For example, a tier 1 Resistance potion turns a 10 damage hit into 7.

## Tiers

Higher-tier potions are generated from the same config values by `ConsumableGenerator`:

- **Healing** (Health, Regeneration) multiplies by the tier.
- **Multipliers** grow by their distance from 1.0: `1 + (configured - 1) x tier`. A 1.5x buff becomes 2.0x at tier 2, and a 0.7x resistance becomes 0.4x at tier 2.
- **Resistance is floored at 0.2**, so no tier can make the player immune to damage.
- Potions above tier 1 get the tier in their name (for example `Health Potion (Tier 2)`). The inventory stacks items by name, so a weak potion never merges with a strong one.

| Potion | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| Health | +25 | +50 | +75 |
| Regeneration (per second) | +5 | +10 | +15 |
| Damage / Strength | x1.5 | x2.0 | x2.5 |
| Speed | x1.5 | x2.0 | x2.5 |
| Resistance | x0.7 | x0.4 | x0.2 (floor) |

## Buff Behaviour

Timed stat potions (Damage, Speed, Resistance) are tracked by `PlayerBuffComponent`. Regeneration is not a stat multiplier, so it has its own component, `PlayerRegenComponent`, which follows the same rules.

### Stacking rule

**At most one buff is active per stat, and the strongest one wins.**

| Situation | Result |
|---|---|
| Drink the same potion again | Its timer restarts; it does not add a second buff |
| Drink a stronger potion of the same kind | It replaces the weaker one |
| Drink a weaker potion while a stronger one is active | Rejected, and the potion stays in the inventory |
| Drink potions of different kinds | They are independent and all apply together |

In Sprint 1, two potions of the same stat multiplied together (two 1.5x Speed potions gave 2.25x), which produced values the game was never balanced for. That behaviour was removed deliberately.

### Expiry

Each buff stores the time it ends. `update()` removes any buff whose end time has passed and recalculates the stats as "unbuffed value x the active buff on that stat". Starting and ending a buff use that same rule, so a buff never has to work out how to undo itself.

The player's unbuffed attack is read at the moment a damage buff starts, not once when the game starts. That way an attack value changed by something else (an upgrade, for example) is not overwritten when the potion wears off.

### Events

Other systems, such as a future buff timer UI, can listen for:

| Event | Triggered by | Carries |
|---|---|---|
| `buffApplied` / `buffExpired` | `PlayerBuffComponent` | the `ActiveBuff` (stat, magnitude, duration, remaining time) |
| `regenStarted` / `regenExpired` | `PlayerRegenComponent` | heal per tick / nothing |
| `itemConsumed` | `ConsumableUseComponent` | the `ConsumableItem` that was used |

## How it works

```mermaid
flowchart TD
    A[Player presses 1-5] --> B["useItem event with the slot number"]
    B --> C[ConsumableUseComponent reads that inventory slot]
    C --> D{Is it a potion?}
    D -- no --> X[Nothing happens]
    D -- yes --> E[The potion's effect is applied]
    E --> F{Did the effect do anything?}
    F -- yes --> G[One potion is removed and itemConsumed is triggered]
    F -- no --> H[The potion stays in the inventory]
    E -.-> I["HealEffect: heals now"]
    E -.-> J["RegenerationEffect: starts PlayerRegenComponent"]
    E -.-> K["BuffEffect: applies a buff in PlayerBuffComponent"]
```

| Class | Responsibility |
|---|---|
| `ConsumableItem` | A potion in the inventory: its type, its effect and its sprite |
| `ConsumableEffect` | What a potion does. Implemented by `HealEffect`, `BuffEffect` and `RegenerationEffect` |
| `ConsumableGenerator` | Builds a potion of a given type and tier from `configs/consumables.json` |
| `ConsumableUseComponent` | On the player. Uses the potion in a slot, and holds the player's maximum health |
| `PlayerBuffComponent` | On the player. Tracks timed stat buffs, applies the stacking rule and expires them |
| `PlayerRegenComponent` | On the player. Heals once per second while a regeneration potion is active |
| `BuffStat` | The stats a buff can change: `DAMAGE`, `SPEED`, `RESISTANCE` |
| `ActiveBuff` | A read-only record of one running buff, for UI or inspection |

`PlayerFactory` adds `ConsumableUseComponent`, `PlayerBuffComponent` and `PlayerRegenComponent` to the player. Without them a potion has nothing to apply itself to and silently does nothing. That was the reason the buff potions did not work at the start of Sprint 2.

## Integration

The potion components expose simple values for other systems to read, so potions never need to edit classes owned by other teams.

| Value | Read from | Should be used by | Status |
|---|---|---|---|
| Damage multiplier | `PlayerBuffComponent.getDamageMultiplier()` | Weapon damage | **Working.** Sword and axe hits (`PlayerActions`) and arrows and thrown daggers (`WeaponAttackComponent`) multiply the weapon's damage by it. Unarmed hits, and close-range hits with a bow or dagger in hand, use `CombatStatsComponent.baseAttack`, which the buff still scales through a bridge in `PlayerBuffComponent.recalculateStats()`. |
| Speed multiplier | `PlayerBuffComponent.getSpeedMultiplier()` | Player movement | **Working** (Sprint 4, #463). Passed to `PlayerActions` as a speed modifier when the buff starts, removed when it expires. |
| Incoming damage multiplier | `PlayerBuffComponent.getIncomingDamageMultiplier()` | `CombatStatsComponent.hit()` | **Working** (Sprint 4, #463). Applied after the shields, with a minimum of 1 damage. |
| Maximum health | `ConsumableUseComponent.maxHealthOf(entity)` | Anything that heals | Used by both healing potions. `CombatStatsComponent` has no maximum health field. |

Once those base-attack hits also multiply by `getDamageMultiplier()`, the `setBaseAttack` bridge in `PlayerBuffComponent.recalculateStats()` can be deleted.

## Rendering

Each potion has its own 32x32 sprite in `images/potions/`:

| Potion | File |
|---|---|
| Health | `health_potion.png` |
| Damage / Strength | `strength_potion.png` |
| Speed | `speed_potion.png` |
| Regeneration | `regeneration_potion.png` |
| Resistance | `resistance_potion.png` |

The sprite path lives on the `ConsumableType` itself, so nothing else hardcodes it. Potions on the ground are created by `LootFactory` and drawn with `BobbingTextureRenderComponent`. The sprites must be listed in the texture arrays of `LevelGameArea` and `ForestGameArea` so they are loaded before the level starts.

Where potions appear in a level is covered on [Loot Generation Sprint 2](Loot-Generation-Sprint-2#loot-generation).

## Adding a new potion

1. Add a value to `ConsumableType` with its sprite path, and put the sprite in `images/potions/`.
2. Add a `ConsumableConfig` field to `ConsumableConfigs` (and its `get()` switch), and the values to `configs/consumables.json`.
3. Add a case to `ConsumableGenerator.generateConsumable()`.
4. If it does something new, write a class implementing `ConsumableEffect`. If it changes a stat, add a `BuffStat` value and a getter on `PlayerBuffComponent` instead.
5. List the sprite in the texture arrays of `LevelGameArea` and `ForestGameArea`.

The loot table and the integration test both loop over every `ConsumableType`, so a half-added potion fails the tests rather than silently never appearing.

## Testing

Run with `cd source && ./gradlew :core:test`.

| Test class | Covers |
|---|---|
| `PlayerBuffComponentTest` | Buffs applying and expiring, the stacking rule, resistance comparing the other way round, the unbuffed attack being read when a buff starts, buff events. Sprint 4 added: the speed modifier being added, replaced and removed on `PlayerActions`, Resistance reducing a hit (10 to 7) and stopping on expiry, a 1 damage hit never dropping to 0, and a shield-blocked hit staying blocked |
| `PlayerRegenComponentTest` | One tick per second, stopping when the duration ends, the maximum health cap, stronger and weaker regeneration, ticks skipped by a slow frame |
| `ConsumableGeneratorTest` | Tier scaling for every potion, including the resistance floor |
| `ConsumableEffectIntegrationTest` | Every potion type drunk by a player-shaped entity, so a potion with nothing to apply itself to fails here instead of silently in game |
| `PlayerFactoryTest` | The real player has every component potions need |
| `ConsumableItemTest`, `HealEffectTest`, `BuffEffectTest`, `ConsumableUseComponentTest` | Item data, the health effect, the buff effect, and using an item from the inventory |

## Known limitations

- Active buff timers are not shown on screen yet. The events and `getActiveBuffs()` are in place for a UI to use.
