# Loot Generation - Sprint 2

## Overview

Sprint 2 expanded the game's loot system by adding random loot spawning, new consumables, improved weapon functionality, weapon tiers and shield/blocking mechanics.

The work connects the existing item, inventory, combat and terrain systems so that loot can be generated and used directly in the game.

## Main Features

### Loot Generation
- Added weighted loot generation for weapons and consumables.
- Loot is spawned at the map's defined loot spawn points.
- Loot generation uses seeded randomisation so the same seed can reproduce the same results.
- Generated weapons have their tier applied before being spawned.
- Loot connects directly to the existing inventory system when collected.

### Potions and Consumables
- Added Regeneration and Resistance potions.
- Updated the existing Speed and Damage buffs to work with the weapon damage pipeline.
- Added potion sprites and connected each potion type to the correct image.
- Added timed effects and expiry behaviour.
- Added tests covering potion behaviour and expiry.

### Weapon Rendering
- Equipped weapons attach to the player's hand and follow player movement.
- Added facing-based weapon positioning.
- Added sword movement and swing animation.
- Added bow aiming and draw/release animation.
- Added weapon swapping so the rendered weapon updates with the active inventory slot.
- Added dagger rendering and throwing behaviour.

#### Weapon Rendering and In-Hand Attachment

The weapon rendering system was expanded to make equipped weapons visually connected to the player and responsive to the player's movement, facing direction and inventory selection. The changes focused on improving how weapons are displayed and handled during gameplay, while keeping the rendering system connected to the existing inventory and player systems.

**Sword Rendering and Movement**

- Added in-hand sword rendering so the equipped sword follows the player's position.
- Added different hand positioning depending on the direction the player is facing.
- Added sword swing animation during attacks.
- Added movement-based rotation and positioning to make the sword move naturally while the player is walking.
- Adjusted the sword's size and positioning to keep it aligned correctly with the player.

**Weapon Swapping**

- Connected the displayed weapon to the player's active inventory slot.
- When the active slot changes, the currently displayed weapon is removed and replaced with the newly selected weapon.
- Added support for switching between different weapon types during gameplay.
- Added weapon-specific positioning so each weapon is displayed correctly when equipped.

**Bow Rendering and Animation**

- Added in-hand bow rendering and positioning.
- Added aiming based on the player's input direction.
- Added bow rotation so the weapon follows the current aiming direction.
- Added a draw animation where the bow moves backwards while being charged.
- Added release behaviour to return the bow to its normal position after firing.
- Integrated the bow movement with the player's facing and movement behaviour.

**Dagger Rendering and Throwing**

- Added dagger as a supported weapon type within the rendering system.
- Added a dedicated dagger sprite and in-hand positioning.
- Added dagger throwing behaviour when the weapon is used.
- Added inventory updates when a dagger is thrown to ensure the remaining quantity is tracked correctly.
- Added movement and lifetime handling for thrown daggers.
- The thrown dagger is handled separately from the in-hand weapon once it leaves the player's position.

**Integration and Testing**

The weapon rendering changes were tested alongside the player movement and inventory systems to ensure that the displayed weapon remains consistent with the currently selected item. Testing covered weapon switching, player facing, movement, sword animation, bow aiming and draw/release behaviour, as well as dagger throwing.

### Weapon Combat
- Added projectile movement and collision handling.
- Weapon damage is routed through the equipped weapon rather than only using the player's base attack.
- Weapon combat integrates with the existing combat statistics and buff systems.

### Weapon Tier and Damage Scaling
- Added three weapon tiers: Tier 1, Tier 2 and Tier 3.
- Added tier-specific damage, attack speed, knockback and range values for swords and bows.
- Updated `WeaponItem` so tiered weapons use the statistics associated with their tier.
- Updated `WeaponItem.getDamage()` to return the damage associated with the weapon's tier.
- Updated `WeaponGenerator` to generate tiered swords and bows.
- Added a visual tier indicator to the weapon display.
- The weapon display shows the weapon name, type, tier and damage.
- Added unit tests for weapon tier statistics, damage scaling and tiered weapon generation.
- Added tests for the tier loot weights of 60, 30 and 10.
- Ran the game locally and verified the Tier 1 sword display shows Tier 1 and 10 damage.


### Shields and Blocking
- Added a shield component for blocking incoming damage.
- Shield behaviour includes activation and duration handling.
- Shield functionality integrates with the player's health and combat systems.

## Integration

The Sprint 2 features were tested together in the running game to verify that loot, inventory, weapons, combat, potions and shields work together.

## Related Tasks

- Potions and Loot Spawning (#90)
- Weapon Rendering and Bow Motion (#92)
- Weapon Combat Functionality (#123)
- Weapon Tier and Damage Scaling (#95)
- Shield / Blocking (#100)

## Related Documentation

- [Potions](https://github.com/UQcsse3200/2026-studio-1/wiki/Potions)
- [Shields](https://github.com/UQcsse3200/2026-studio-1/wiki/Shields)