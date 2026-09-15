# Melee Attacks

# Overview

Enemies and the player can perform melee attacks against nearby entities. 

A melee attack checks the distance between the attacker and a target, and — if the target is in range and the attack is off cooldown — begins a windup, after which damage is applied via the target's `CombatStatsComponent` and knockback can optionally be applied. 

This mirrors the pattern used by [Status Effects](https://github.com/UQcsse3200/2026-studio-1/wiki/Status-Effects), where a single configurable component drives a family of related behaviours, and other components can react to the outcome via the event system rather than being coupled directly into the attack logic.

# Melee Attack Component

```
public MeleeAttackComponent(float range, float cooldown, float knockback, WeaponItem weapon) {}
```

`MeleeAttackComponent` extends `Component` directly. It is responsible for:

- Listening for a `"meleeAttack"` event targeting this entity.
- Checking whether the attack is currently on cooldown, and whether the target is within `range`, using an explicit distance calculation (not hitbox overlap, since hitbox sizes vary significantly between enemy types).
- Starting a windup once both checks pass, rather than applying damage immediately.
- After the windup elapses, re-validating the target is still alive and in range, then applying weapon damage (with any active charge multiplier) and knockback.
- Firing `"meleeAttackWindup"` when the windup begins, and `"meleeAttackHit"` after a successful hit, so other components can react without `MeleeAttackComponent` needing to know about them.

Constructing this component throws if: `range` or `knockback` is negative; `cooldown` is zero or negative; `weapon` is `null`; `weapon` is a `BOW` (melee cannot use a ranged weapon); or the weapon's windup duration is negative or `>=` cooldown.

## Usages

This can be used for:

- Base melee enemies (e.g. the skeleton warrior's basic attack, `range` small, `cooldown > 0`, `knockback ≥ 0`)
- Heavier enemies with a slower, harder-hitting swing (`cooldown` larger, `knockback` larger)
- Enemies with negligible knockback (`knockback = 0`) that simply damage the target on hit

## Example

```
new MeleeAttackComponent(1.5f, 1.0f, 2.0f, weapon)
```

(providing `range = 1.5f`, `cooldown = 1.0f`, `knockback = 2.0f`, and a `weapon`) creates a melee attack that can hit targets within 1.5 units, can only be used once per second, pushes the target back with a force of 2.0 on a successful hit, and deals the weapon's damage once its windup elapses.

# Attack Flow: Windup and Resolution

Unlike a single-step attack, this component splits an attack into two phases:

1. **`attemptAttack(target)`** — validates cooldown and range only. If both pass, records `target` as `pendingTarget`, starts a windup timer (sourced from the weapon's windup duration), resets the cooldown timer, and fires `"meleeAttackWindup"`.
2. **`resolveAttack()`** — called automatically from `update()` once the windup timer elapses. Re-validates the pending target is still alive (health `> 0`) and still within range — it may have died or moved away during the windup. If either check fails, this is a no-op ("a whiff") and no damage is dealt. Otherwise, applies weapon damage (multiplied by any active charge bonus), fires `"meleeAttackHit"`, and applies knockback if configured.

This means a triggered attack is not guaranteed to land just because it was attempted — the target must still be valid when the windup finishes.

# Cooldown

The component tracks elapsed time since the last attempt (`timeSinceLastAttack`) and advances it each `update()` using the registered `GameTime` source. The cooldown timer resets when an attack is **attempted** (windup begins), not when it resolves. An attack attempt is ignored while `timeSinceLastAttack` is less than the configured `cooldown`.

# Range

Range is enforced using an explicit distance calculation between the attacker's and target's positions, checked twice: once at attempt time, and again at resolution time (since the target may have moved during the windup).

# Events

## `meleeAttack`

Triggered on the attacking entity (typically by [Melee Attack Task](Melee-Attack-Task) once a target is within striking distance) to request that `MeleeAttackComponent` attempt an attack. `attemptAttack(Entity target)` is invoked in response.

## `meleeAttackWindup`

Fired by `MeleeAttackComponent` when an attack attempt passes its cooldown/range checks and a windup begins. Useful for triggering wind-up animations independently of whether the attack ultimately lands.

## `meleeAttackHit`

Fired by `MeleeAttackComponent` after the windup elapses and damage is successfully applied. Allows other components to react to a successful melee hit without being coupled into `MeleeAttackComponent` itself — for example, a status-effect component could subscribe to apply an additional [status effect](https://github.com/UQcsse3200/2026-studio-1/wiki/Status-Effects) on top of the base melee damage.

# Configuration

Melee attack stats are configured through composition rather than inheritance. An entity config (e.g. `SkeletonConfig extends BaseEntityConfig`) can declare a nullable `MeleeAttackConfig melee` field with `range`, `cooldown`, and `knockback`. Windup duration is **not** part of `MeleeAttackConfig` — it is sourced from the equipped `WeaponItem` (`weapon.getWindupDuration()`), since windup is a property of the weapon's animation, not the wielder.

# Weapon-Sourced Damage

The component previously computed `weapon.getDamage()` in the constructor but never actually applied it during the attack — melee attacks always used a different damage source. This is now fixed: `resolveAttack()` reads `weapon.getDamage()` at resolution time.

# Charge Multiplier Hook

If the entity has a [ChargeComponent](Charge-Component-and-Task) attached, its damage multiplier is applied on top of the weapon's base damage at resolution time. `getDamageMultiplier()` is safe to call unconditionally — it returns `1.0f` (no change) whenever the entity isn't charging, so entities without `ChargeComponent` (the player, Skeleton, Cyclops) are entirely unaffected.

# Who Uses This

Skeleton, Minotaur, Cyclops, and the player all use `MeleeAttackComponent`. Only Minotaur has a `ChargeComponent` attached on the melee path — see [Charge](Charge-Component-and-Task) for the mechanic itself.

---

# Melee Attack System — Testing Plan

## `MeleeAttackComponent` Tests

Extensive testing was done to ensure `MeleeAttackComponent` was working correctly.

### Setup

To set up these tests, an attacker entity (carrying the `MeleeAttackComponent` under test and a position) and a target entity (carrying a `CombatStatsComponent` and a position) were created, with `GameTime` mocked and registered via `ServiceLocator.registerTimeSource(...)` so cooldown advancement could be controlled precisely across `update()` calls, following the same pattern used by `ChaseTaskTest`.

### Constructor Validation Tests

Tests were used to ensure the following situations were working:

- A negative `range` value is rejected
- A negative `knockback` value is rejected
- A `cooldown` value of zero or below is rejected
- Valid `range`, `cooldown`, and `knockback` values construct the component successfully

### Range Tests

Tests were used to ensure the following situations were working:

- A target outside the configured range does not take damage
- A target exactly on the range boundary is handled consistently (in or out, per the documented convention)
- A target within range takes damage on a successful attack
- Range is calculated from actual entity distance, not from hitbox/collider overlap

### Cooldown Tests

Tests were used to ensure the following situations were working:

- An attack attempt while still on cooldown does not apply damage
- An attack attempt after the cooldown has fully elapsed applies damage
- The cooldown timer resets after a successful attack
- Repeated attack attempts during cooldown do not reset or otherwise corrupt the timer

### Attack Outcome Tests

Tests were used to ensure the following situations were working:

- A successful attack reduces the target's health via `CombatStatsComponent`
- A successful attack applies the configured `knockback` to the target
- A successful attack fires the `"meleeAttackHit"` event with the correct target
- An attack against a target with no `CombatStatsComponent` (or a disabled target) does not throw and does not apply damage

### Event Wiring Tests

Tests were used to ensure the following situations were working:

- Triggering `"meleeAttack"` with a valid target invokes `attemptAttack(Entity)`
- The component correctly resolves its own `CombatStatsComponent`/dependencies during `create()`

### Dispose Tests

Tests were used to ensure the following situations were working:

- Calling `dispose()` removes the component's event subscriptions
- A disposed component's entity no longer responds to further `"meleeAttack"` events