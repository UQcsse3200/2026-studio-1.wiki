# Story, Revival , Defense and Loot Generation Sprint 3

## Overview

Sprint 3's main feature is Weapon Scaling and Upgrades. On the loot side, this meant three things:

1. **Weapon rarity comes from the tier system.** The loot table now reads each tier's weight from `WeaponTier`, so new weapon types and tiers appear in loot automatically.
2. **Upgrade Stones.** A new loot item that triggers the weapon upgrade, so the upgrade progression can actually be used in game.
3. **Death loot for Hero Revival.** When the hero dies, everything they carried is dropped where they died, so the next hero can go back for it.

For how loot is placed in a level (ground tiles, seeds, the starter row), see [Loot Generation Sprint 2](Loot-Generation-Sprint-2). That part is unchanged.

## Weapon Rarity From the Tier System

In Sprint 2, `LootTable` kept its own copy of the tier weights (`{60, 30, 10}`). Changing the weights in `WeaponTier` had no effect on loot.

Now `LootTable.createDefault()` builds the weapon entries straight from the tier system:

- It loops over every `WeaponType` and every `WeaponTier`.
- Each entry's weight is `WeaponTier.getLootWeight()` (currently 60, 30 and 10), so a tier 3 weapon is about one in ten weapon drops.
- A new weapon type added to `WeaponType`, or a new tier added to `WeaponTier`, shows up in the loot table with no change to `LootTable`.

Potions keep their own tier weights (`POTION_TIER_WEIGHTS`, also 60/30/10). Their strength is scaled by `ConsumableGenerator`, not by weapon tiers, so adding a weapon tier should not also create a new potion tier.

The standard table now holds:

| Entry | Tiers | Weight |
|---|---|---|
| Each potion (5 types) | 1, 2, 3 | 60 / 30 / 10 |
| Each weapon (sword, bow, dagger) | every `WeaponTier` | `WeaponTier.getLootWeight()` |
| Upgrade Stone | 1 only | 40 |
| Shield | none | 10 |

Rolls are still seeded, so the same seed gives the same loot.

## Upgrade Stones

Weapon upgrades are worked out by `WeaponUpgrader` (see the weapon tiers work in [#214](https://github.com/UQcsse3200/2026-studio-1/issues/214)), but nothing in the game called it. The Upgrade Stone is the in-game trigger.

### How the player uses it

1. Upgrade Stones drop from the loot table. They are rarer than any single potion (weight 40, compared with 100 for each potion type across its tiers). One also appears in the starter loot row, which spawns one of every consumable.
2. The player holds the weapon they want to upgrade, then presses the stone's number key.
3. The weapon goes up one tier, and the player is holding the upgraded weapon straight away. The weapon HUD and in-hand sprite update automatically.

Examples:

- **Bow:** tier 1 fires 1 arrow, tier 2 fires 5, tier 3 fires 10.
- **Sword:** each tier has more damage, reach and knockback.
- **Dagger:** a dagger turns into a sword on its first upgrade (tier 1 dagger, then tier 2 sword, then tier 3 sword).

A stone used on the tier 1 bow: the HUD shows a tier 2 bow, and one shot fires 5 arrows in a spread.

![Tier 2 bow firing five arrows](images/loot-sprint-3/upgrade-stone-bow-tier2.png)

A stone used on 20 tier 1 daggers: they become 20 tier 2 swords, split into two stacks of 10 because a sword stack holds 10.

![Daggers upgraded into two stacks of tier 2 swords](images/loot-sprint-3/upgrade-stone-dagger-to-sword.png)

### Rules

- **One stone upgrades the whole stack.** 20 tier 1 daggers become 20 tier 2 swords, not one sword.
- **The stone is never wasted.** Like a health potion at full health, the stone stays in the inventory if:
  - the weapon is already at its highest tier,
  - no weapon has been held yet, or the held weapon has since been dropped or thrown,
  - there is not enough room for the upgraded stack. For example, 20 daggers fit in one slot, but 20 swords need two because a sword stack holds 10.

### How it works

The stone is a consumable, so pickup, stacking, dropping on death and saving all work the same way as potions.

```mermaid
flowchart TD
    A[Player holds a weapon] --> B[ConsumableUseComponent remembers that slot]
    B --> C[Player presses the stone's number key]
    C --> D[The stone's slot is selected, then useItem fires]
    D --> E[WeaponUpgradeEffect looks up the remembered weapon slot]
    E --> F{Weapon there, not max tier, enough room?}
    F -- no --> G[Stone is kept]
    F -- yes --> H[WeaponUpgrader upgrades each weapon in the stack]
    H --> I[Upgraded weapons go back into the inventory and are selected]
    I --> J[Stone is used up, weaponUpgraded event fires]
```

**Why the stone needs to remember the weapon:** pressing a number key both selects that slot and uses the item in it. By the time the stone is used, the stone's own slot is selected. `ConsumableUseComponent` listens for `activeSlotChanged` and remembers the last slot that held a weapon, and that is the weapon the stone upgrades.

**Why weapons are added one at a time:** when the inventory splits a large quantity across several slots, it builds the extra stacks as plain items rather than weapons. Upgrading and adding each weapon separately keeps every stack a real `WeaponItem`.

| Class | Responsibility |
|---|---|
| `WeaponUpgradeEffect` | The stone's effect: upgrades the held weapon stack with `WeaponUpgrader` and puts it back in the inventory |
| `ConsumableUseComponent` | Uses consumables, and now remembers the last weapon slot the player selected |
| `ConsumableType.UPGRADE_STONE` | The stone's type and sprite. `isPotion()` separates it from the potions |
| `LootTable` | Adds the stone once at tier 1 with weight 40 |

## Death Loot (Hero Revival)

Hero Revival is a core loop in Sprint 3: the hero dies, their loot drops at the death spot, a new hero spawns, and the player can travel back to collect the old hero's loot.

The death drop is done by `DeathLootDropComponent` on the player (merged in [#263](https://github.com/UQcsse3200/2026-studio-1/pull/263)):

- On the `death` event, every inventory slot, all gold and any held shield are dropped as loot at the death spot, and the inventory is emptied so nothing is duplicated.
- The drop happens only once, even though `death` can fire several times for one death (`CombatStatsComponent` fires it on every hit at zero health, and `DeathStateComponent` fires it again).
- The drop waits until after the current physics step. Death can be triggered from inside a Box2D collision callback, such as an enemy's touch attack, and the physics world is locked during that callback, so creating loot bodies there would fail.
- On **Try Again**, the dead hero is removed and a brand-new hero is created in the same room, so it starts with a fresh inventory, not the old one. Because the room is kept, the dropped loot stays where the hero died. Dropped loot never despawns.

The new hero walking back to the previous hero's loot, still lying where they died:

![Dropped loot at the death spot](images/loot-sprint-3/death-loot-pile.png)

The loot-side design for this was worked out in [#258](https://github.com/UQcsse3200/2026-studio-1/pull/258), which was closed once #263 delivered the same behaviour.

## Testing

- `LootTableTest`: weapon drops follow the `WeaponTier` weights (within 5%), every weapon type can be found at every tier, every rolled weapon has the damage, attack speed, knockback and range its tier defines, higher tiers are rarer, the same seed rolls the same loot, and the Upgrade Stone drops only at tier 1 and less often than a tier 1 health potion.
- `WeaponUpgradeEffectTest` (13 tests), using the same select-then-use flow as the keyboard:
  - the held weapon goes up one tier, the stone is used up, and the weapon is selected again
  - the bow gets more arrows
  - the weapon selected before the stone is the one upgraded
  - every weapon in a stack is upgraded, and daggers turning into swords split into two real weapon stacks
  - the stone is kept at max tier, when no weapon was held, when the held weapon is gone, and when there is no room
  - the `weaponUpgraded` event fires
- `ConsumableEffectIntegrationTest`: every potion still affects the player. The stone is skipped there because it acts on a weapon.
- `DeathLootDropComponentTest`: inventory and gold drop on death, repeated death events drop only once, and missing components do not throw.
- **In-game playtest** on `main` after the Upgrade Stone merged: the tier 2 bow fires 5 arrows, 20 daggers become 20 tier 2 swords, dying drops every stack and all gold at the death spot, and the revived hero (with a fresh starter kit) walks back and collects them.

## Known Limitations

- **Gold over 99 is cut down on death.** `ItemDropComponent.dropGold()` builds the gold pile with a maximum stack of 99, so a hero who dies with more than 99 gold loses the rest. The player starts with 50 gold, so this is reachable. Fix: use the gold amount as the pile's maximum stack size.
- **Death loot piles share one spot.** Each stack is dropped at the same position beside the hero, so the piles overlap.
- **Death loot is not tied to its room.** Dropped loot is registered directly with the entity service rather than with the room. If the player leaves the room before collecting it, it is not cleaned up with the room, so it can appear at the same coordinates in the next room.
- **The Upgrade Stone sprite is a placeholder** (a 32x32 purple gem with a gold arrow).








## Weapon Tiers, Scaling and Upgrades

Sprint 3 expanded the existing weapon tier system so that upgrades provide meaningful changes to weapon statistics and behaviour. The work focused on Tier 1–3 progression, stat scaling, projectile-count scaling, weapon transformations and upgrade progression.

### Tier-Based Weapon Scaling

Weapon tier information is centralised through `WeaponTier`, `WeaponStats` and `WeaponItem`The tier system was designed to support weapon properties including damage, attack speed, range, knockback, projectile count and weapon form.

Keeping these values within the tier/stat system allows combat, loot, inventory and rendering systems to use the same weapon information without duplicating tier-specific values.

### Bow Projectile Scaling

Projectile count was added as a tier-dependent weapon statistic. The bow progression is:

| **Bow Tier** | **Projectile Count** |
| ------------ | -------------------: |
| Tier 1       | 1                    |
| Tier 2       | 5                    |
| Tier 3       | 10                   |

`getProjectileCount()` exposes the value through the weapon statistics/item system so that the combat implementation can retrieve the projectile count associated with the current weapon tier.

This makes bow upgrades mechanically different rather than only increasing damage.

### Weapon Upgrade Progression

`WeaponUpgrader` handles progression between weapon tiers:

**Tier 1 → Tier 2 → Tier 3**

When a weapon is upgraded, its new tier determines the statistics and behaviour used by the other weapon systems.

The upgrade system also supports weapon-form transformations. The dagger progression follows:

**Tier 1 Dagger → Tier 2 Sword → Tier 3 Sword**

The Upgrade Stone described above provides the in-game trigger for this progression, while `WeaponUpgrader` contains the underlying weapon upgrade logic.

### Bug Fixes and Balancing

#### Dagger Tier Scaling

Corrected dagger tier-scaling behaviour and supported the dagger-to-sword upgrade progression within the Tier 1–3 weapon system

#### Weapon HUD Update

Tier-related weapon HUD behaviour was updated so that changes to the equipped weapon and its tier are correctly reflected to the player after weapon progression and upgrades.

### System Integration

The tier and upgrade system is shared across the Sprint 3 weapon features:

- **Combat:** reads tier-dependent weapon statistics and projectile counts.
- **Loot:** uses weapon tier information for weapon generation and rarity.
- **Upgrade Stones:** trigger progression through `WeaponUpgrader`.
- **Inventory/HUD:** reflects the upgraded weapon and current tier.
- **Rendering:** uses weapon tier information to provide visual feedback for upgraded weapons.

### UML - Weapon Tier and Upgrade System

```mermaid
classDiagram
    class WeaponStats {
        <<interface>>
        +getProjectileCount()
    }

    class WeaponTier {
        <<enumeration>>
        TIER_1
        TIER_2
        TIER_3
    }

    class WeaponItem {
        -WeaponStats weaponStats
        +getProjectileCount()
    }

    class WeaponUpgrader {
        +upgradeWeapon()
    }

    WeaponTier ..|> WeaponStats : provides tier stats
    WeaponItem --> WeaponStats : uses
    WeaponUpgrader --> WeaponItem : upgrades
```

### Upgrade Flow

```mermaid
flowchart LR
    A[Weapon Item] --> B[Current Tier]
    B --> C{Maximum Tier?}
    C -->|No| D[WeaponUpgrader]
    D --> E[Next Tier]
    E --> F[Updated Weapon Stats]
    F --> G[Combat]
    F --> H[Inventory / HUD]
    F --> I[Rendering]
    C -->|Yes| J[Keep Current Tier]
```

### Testing

Testing covered:

- Tier 1, Tier 2 and Tier 3 weapon progression.
- Tier-dependent weapon statistics.
- Weapon upgrade progression.
- Bow projectile scaling from **1 → 5 → 10**.
- Dagger tier progression and dagger-to-sword upgrades.
- Maximum-tier upgrade behaviour.
- Weapon HUD updates after tier changes.
- Compatibility and integration testing with combat, loot, inventory and rendering.
- Regression testing after Sprint 3 integration.

Relevant automated tests include `WeaponTierTest`, `WeaponItemTest` and `WeaponUpgraderTest`.

The resulting system allows higher-tier weapons to differ through statistics, projectile count and weapon form while keeping tier and upgrade information centralised for use across the game's weapon systems.
