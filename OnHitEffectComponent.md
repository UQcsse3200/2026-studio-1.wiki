# On Hit Effect Component

# Overview

Some enemies should have a chance to apply a bonus effect — poison, stun, or similar — when they successfully land a hit, on top of the base damage already dealt. `OnHitEffectComponent` provides this: it subscribes to one or more configured attack events (e.g. `meleeAttack` and/or a future `rangedAttackHit`), rolls a probability on each hit, and on success applies a health-over-time (or instant) effect to the target. This mirrors the pattern used by [[Status Effects](https://github.com/UQcsse3200/2026-studio-1/wiki/Status-Effects)](https://github.com/UQcsse3200/2026-studio-1/wiki/Status-Effects) and [[Melee Attacks](https://github.com/UQcsse3200/2026-studio-1/wiki/Melee-Attack)](https://github.com/UQcsse3200/2026-studio-1/wiki/Melee-Attack) — a single configurable component reacting to an event, decoupled from the component that fired it.

# On Hit Effect Component

```
public OnHitEffectComponent(List<String> hitEventNames, float triggerChance, int effectDuration, int effectHealthChange) {}
```

`OnHitEffectComponent` extends `Component` directly. It is responsible for:

- Listening for every event name in `hitEventNames` on the owning entity.
- Rolling a random value against `triggerChance` on each configured event.
- On success, applying `effectHealthChange` to the target's `CombatStatsComponent` — instantly if `effectDuration` is `0`, or gradually over `effectDuration` ticks otherwise.
- Tracking any in-progress over-time effect itself and advancing it each `update()`, applying the exact remaining amount on the final tick so the total is precise even when `effectHealthChange` doesn't divide evenly across ticks.

Providing a `null` or empty `hitEventNames` list is invalid. Providing a `triggerChance` outside `(0, 1]` is invalid. Providing an `effectDuration` less than `0` is invalid.

## Usages

This can be used for:

- A base enemy's guaranteed-ish poison-on-hit, e.g. `triggerChance = 0.3f` over a handful of ticks
- A rarer bonus effect, e.g. `triggerChance = 0.1f`, on the same or a different enemy
- Enemies that should apply the same bonus effect on both melee and ranged hits, via a single instance configured with both event names

## Example

```
new OnHitEffectComponent(List.of("meleeAttack"), 0.3f, 5, -10)
```

(providing `hitEventNames = ["meleeAttack"]`, `triggerChance = 0.3f`, `effectDuration = 5`, and `effectHealthChange = -10`) creates an on-hit effect with a 30% chance per hit to apply -10 health to the target, spread across 5 ticks.

# Design Note

`OnHitEffectComponent` does not attach a `HealthEffectComponent` to the target — `Entity.addComponent()` rejects additions made after `Entity.create()`, and a hit target has always already been created. Health changes are instead applied directly via `CombatStatsComponent.addHealth(int)`, with the per-tick math mirroring `HealthEffectComponent`'s own approach. A consequence worth knowing: because the component lives on the attacker rather than the target, an in-progress effect only keeps ticking while the attacker's own `update()` runs — if the attacker is removed mid-effect, the target will not receive the remaining ticks.

An entity can only carry one component of a given class, so an enemy needing two distinct on-hit effects (e.g. a common poison and a rare stun) cannot currently express that with two `OnHitEffectComponent` instances on the same entity.

# Events

## Configured hit events (`hitEventNames`)

`OnHitEffectComponent` does not fire an event of its own — it only listens. Any event listed in `hitEventNames` (e.g. `meleeAttack`, fired by [[MeleeAttackComponent](https://github.com/UQcsse3200/2026-studio-1/wiki/Melee-Attack)](https://github.com/UQcsse3200/2026-studio-1/wiki/Melee-Attack) after a successful hit) triggers `onAttackHit(Entity target)`.

# Configuration

Not currently constructed from an entity config field the way `MeleeAttackComponent` is — attached directly at spawn time with the desired `hitEventNames`/`triggerChance`/`effectDuration`/`effectHealthChange` values. Could be extended to a config-driven approach (e.g. an `OnHitEffectConfig` composition block, following the same nullable-composition pattern as `MeleeAttackConfig`) if per-enemy tuning via config becomes necessary.