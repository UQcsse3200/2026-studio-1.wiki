# Base Enemies
Basic enemies are skeleton warriors.
Enemies will be made with modularity in mind, meaning swappable and equippable weapons

### Base Enemy Movement:
Using the Platform Base NPC Factory, NPCs built with the purpose of existing and interacting in a platforming environment can be created.
This is largely thanks to the _PlatformWanderTask_, which extends off WanderTask to replicate its behavior in a horizontally based game environment.
Using dual raycasts downwards, the ground can be detected by the entity using the task and reset its wandering starting point from the ground instead of the air. It also waits to be grounded before attempting to move, and attempts to stay on the ground while it's on a platform.
The Platform Wander Task, and by extension the Platform Base NPC, are built around the use of the Physics Engine's gravity, and therefore will have unintended effects in environments without it.

#### UML Diagrams:
AI Task UML Class Diagram:
<p align="center">
<img src="https://github.com/UQcsse3200/2026-studio-1/blob/enemies/assets/wiki/Enemies/AITaskUMLDiagram.png" width="800">
</p>
Task Component UML Class Diagram:
<p align="center">
<img src="https://github.com/UQcsse3200/2026-studio-1/blob/enemies/assets/wiki/Enemies/ComponentTaskUMLDiagram.png" width="800">
</p>

#### Tests:
JUnit tests have mock components and services to ensure that gravity has an effect on the NPC and is working as intended.
JUnit also tests PlatformWanderTask for the wanderStart event is still sent just as if it were its superclass.
Otherwise manual testing must be done for more active functionality:
* `>debug on` for enemy collision boxes, wander start position (small magenta box) and floor raycasts (dual while lines downwards).
* Check NPC properly falls to the ground without strange movement.
* Ensure NPC is not moving in any direction other than down while in the air.
* Wander start position should be on the ground, and if airborne, attached to the NPC.

### More Enemy Types

**Minotaur**

A melee charger. Idles/patrols within its aggro radius; once the player is noticed, it charges toward them with a speed boost, then lands a damage-boosted melee hit while the charge is active.

- Attack type: Melee (`MeleeAttackComponent`)
- New mechanic: `ChargeComponent`/`ChargeTask` — a temporary speed **and** damage multiplier (both configured `> 1.0`) applied while charging; the damage multiplier applies to the next attack that resolves, not a separate hit of its own. Attack-type-agnostic, shared with Centaur.
- Weapon: Generated `WeaponItem` (sword), same pattern as the Skeleton — supplies damage only; range/knockback/cooldown/windup are the Minotaur's own config values.
- Sprite: Elthen's Pixel Art Minotaur Sprites (name-your-own-price, itch.io). 

![Minotaur Sprite](https://img.itch.zone/aW1nLzE2NjE3ODAuZ2lm/original/oqX6ZH.gif)

Real animation states: Idle, Move, Taunt, Attack1-4, Damage1-2, Death.
- Loot: Stocked at spawn via `InventoryComponent`, dropped via `ItemDropComponent` on death — see [Loot Generation](Loot-Generation-Sprint-2).

**Centaur**

A ranged charger — the mobile, hit-and-run counterpart to the stationary Ranged Skeleton.

- Attack type: Ranged (`RangedAttackComponent`)
- New mechanic: Reuses `ChargeComponent`/`ChargeTask` from Minotaur — same shared mechanic, not duplicated.
- Weapon: Generated `WeaponItem` (bow).
- Sprite: [Elthen's Pixel Art Centaur Sprites](https://elthen.itch.io/2d-pixel-art-centaur-sprites). 

![Centaur Sprite](https://img.itch.zone/aW1nLzUzODIyOTMuZ2lm/original/1eh4D7.gif)

Real animation states: idle, movement, attack, charge, damage, kick, death. 

- Distinguishing behaviour vs. Ranged Skeleton: lands a damage-boosted shot while charging, rather than dealing flat damage at range indefinitely.

**Cyclops (mini-boss)**

A tougher, dual-attack mini-boss built entirely from existing components — no new classes.

- Attack type: Both melee ("rock-throw") and ranged ("laser-eyes"), attached to the same entity simultaneously. `MeleeAttackTask`'s priority naturally wins at close range; `RangedAttackTask`'s priority takes over at distance — the same range-based arbitration `RangedAttackTask` already uses against `ChaseTask` for the Ranged Skeleton, no new arbitration logic needed.

- Sprite also from ethen.itch.io for the same "define-your-price, itch.io

![Cyclops Sprite](https://img.itch.zone/aW1nLzE4MDE0ODEuZ2lm/original/yinVpZ.gif)

- Stats: Health/base attack set noticeably higher than the regular roster, to read as a mini-boss.
- Weapons: Two separate `WeaponItem`s (one per attack type), since rock-throw and laser-eyes can deal different damage from each other.
- Loot: Drops both weapons on death.

### Planned — Sprint 3

**Medusa (mini-boss)**

A ranged mini-boss whose gaze attack briefly freezes the player on a successful hit.

- Attack type: Ranged (`RangedAttackComponent`) — the "gaze" is purely the visual/animation, mechanically identical to any other ranged shot.
- New mechanic: `MedusaComponent` listens for the ranged-hit event and fires a `"freeze"` event on the target. `PlayerActions` handles the freeze directly — blocks player input (walk/attack/dash/etc.) for a configured duration, using the same timer/listener pattern already used for sliding/dead. Repeated hits refresh the freeze duration rather than stacking it.
- Stats: Mini-boss tier, same treatment as Cyclops.

**Cerberus**

A fast, aggressive melee "guard dog," expressing its three-headed theme through stats rather than new mechanics.

- Attack type: Melee only — composition-only, no new classes, same principle as Cyclops.
- Distinguishing stats: Noticeably shorter melee cooldown (attacks more frequently) and a larger aggro radius than any other melee enemy.

### To be considered and planned

- pegasus
- hydra
- poseidon
- zeus

# Entity animations

Entity animations are handled using an `AnimationController` which directly extends from a `Component`. As of now there are the following `AnimationController` classes:- 

* [SkeletonAnimationController](SkeletonAnimationController)

# Entity Attack Types and Effects

Enemies have two types of attacks and an attachable special effect which is handled using `OnHitEffectComponent` which directly extends from a `Component`. The following are the attack classes and OnHitEffectComponent are:

* [Melee-Attacks](https://github.com/UQcsse3200/2026-studio-1/wiki/Melee-Attacks)
* [Range-Attack](https://github.com/UQcsse3200/2026-studio-1/wiki/Range-Attack))
* [On-Hit-Effect-Component](https://github.com/UQcsse3200/2026-studio-1/wiki/On-Hit-Effect-Component)
* [Charge-Action](https://github.com/UQcsse3200/2026-studio-1/wiki/Charge-Component-and-Task)

The following are the special Effect classes that add additional damage to the attacks above:

* [Status-Effects](https://github.com/UQcsse3200/2026-studio-1/wiki/Status-Effects)

The [MeleeAttackTask](Melee-Attack-Task) creates an AI task to detect when the enemy is within the reasonable range to attack it's target.

# Enemy Inventories and Deaths
Enemies are given an `InventoryComponent` to store the items and amount of gold that they will drop on their death. On their deaths, any weapons, consumables, or currency in the enemy's inventory will be dropped for the player to be able to pick up.

<!-- FLAG: unresolved — this section and its EnemyDeathComponentTest entry may be stale depending on what commit f89e188 actually changed (EnemyDisposalComponent was deleted). Left untouched pending confirmation of the current EnemyDeathComponent design. -->

## Testing
### `InventoryComponentTest`
Tests were created to ensure that removing gold gets declined if it would result in a negative net gold balance

### `ItemDropComponentTest`
Tests were created to ensure the following:
- Calling `dropGold()` on an entity with a positive gold balance should spawn a new gold coin entity with that balance
- Calling `dropGold()` fails if the entity has zero gold

### `CombatStatsComponentTests`
Tests were created to ensure the following:
- When an entity gets its health set to zero, the death event should be called
- The death event should not get called if the entity's health gets set to a positive value

### `EnemyDeathComponentTest`
Tests were created to ensure the following:
- If an enemy dies, it should drop loot
- An enemy's death event triggers the disposal of that enemy
- An enemy's death event still triggers the disposal of that enemy if it does not have an `ItemDropComponent`

# Spawning Enemies with the Terminal

To spawn enemies with the terminal, the `spawn` command must be used.
The spawn command spawns an enemy of the type given in the first argument after the `spawn` keyword.
All enemies spawned with this method will be spawned at the player's current position.

Example use:
- Press `F1` to enable the terminal.
- Type "spawn skeleton" making the terminal display `>spawn skeleton`.
- Press `Enter` and the skeleton should spawn at exactly the players position.

Spawn type arguments are determined by the current map, with the core group of enemies being:
- 'skeleton' or 'enemy-skeleton-hoplite'
- 'rangedskeleton' or 'ranged-skeleton'
- 'cyclops'
- 'minotaur'
- 'centaur' or 'enemy-centaur'
- And even 'npc:traveler' would work as their entity is spawned in the same manner, but the terminal does not allow `:` characters.