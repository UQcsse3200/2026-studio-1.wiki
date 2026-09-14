# Potions

## Overview

The potion system was expanded in Sprint 2 to support additional potion types, timed effects and integration with the weapon damage system.

The existing consumable system from Sprint 1 was extended rather than replaced.

## Potion Types

### Health Potion
Instantly restores the player's health, up to the player's maximum health.

### Regeneration Potion
Restores health gradually over time instead of healing all at once.

The regeneration effect:
- applies healing over its duration
- cannot increase health above the maximum
- stops when the effect expires

### Damage / Strength Potion
Increases the damage dealt by the player's equipped weapon while the effect is active.

The damage modifier is exposed through `PlayerBuffComponent` so that the weapon damage pipeline can use it.

### Speed Potion
Temporarily increases player movement speed.

### Resistance Potion
Reduces incoming damage while active.

The resistance value is exposed so that incoming damage handling can use the reduction alongside other defensive mechanics such as shields.

## Buff Behaviour

Potion effects are tracked by `PlayerBuffComponent`.

Effects:
- have a duration
- are recalculated when buffs change
- expire automatically
- can stack according to the defined potion stacking rules

Different potion statistics can stack, while using the same potion type refreshes its duration.

## Rendering

Each potion uses its own sprite from the `images/potions/` asset folder.

This prevents potion types from displaying the incorrect sprite.

## Integration

Potions are generated through `ConsumableGenerator` and are connected to the existing inventory and consumable-use system.

The damage potion also integrates with the weapon damage system so its modifier continues to work when weapon-specific damage is used.

## Testing

Tests cover:
- potion application
- timed expiry
- regeneration behaviour
- resistance behaviour
- damage modification
- buff recalculation
- potion stacking behaviour