# Loot Generation - Sprint 2

## Overview

Sprint 2 expanded the game's loot system by adding random loot spawning, new consumables, improved weapon functionality, weapon tiers and shield/blocking mechanics.

The work connects the existing item, inventory, combat and terrain systems so that loot can be generated and used directly in the game.

## Team Members

- Pranshu Shah - Potions / Consumables and Loot Spawning
- Srishti Gupta - Weapon Rendering and In-Hand Attachment
- Ruhan - Weapon Combat Functionality and Projectile Damage Routing
- Harshika - Weapon Tier System and Damage Scaling
- Karan - Shield and Blocking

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

### Weapon Combat
- Added projectile movement and collision handling.
- Weapon damage is routed through the equipped weapon rather than only using the player's base attack.
- Weapon combat integrates with the existing combat statistics and buff systems.

### Weapon Tiers
- Added tier-based weapon statistics and damage scaling.
- Higher tier weapons provide stronger statistics while remaining less common through loot weighting.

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
- Shield / Blocking (#100)

## Related Documentation

- [Potions](https://github.com/UQcsse3200/2026-studio-1/wiki/Potions)
- [Shields](https://github.com/UQcsse3200/2026-studio-1/wiki/Shields)