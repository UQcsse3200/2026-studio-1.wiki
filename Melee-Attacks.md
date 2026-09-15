# Melee Attacks

# Overview

Enemies (and potentially the player) can perform melee attacks against nearby entities. A melee attack checks the distance between the attacker and a target, applies damage via the target's `CombatStatsComponent` if the target is in range and the attack is off cooldown, and can optionally apply knockback. This mirrors the pattern used by [Status Effects](https://github.com/UQcsse3200/2026-studio-1/wiki/Status-Effects), where a single configurable component drives a family of related behaviours (e.g. the skeleton warrior's basic melee attack), and other components can react to the outcome via the event system rather than being coupled directly into the attack logic.

# Melee Attack Component

`MeleeAttackComponent` extends `Component` directly. It is responsible for:

- Listening for a `"meleeAttack"` event targeting this entity.
- Checking whether the attack is currently on cooldown.
- Calculating the distance between this entity and the target entity (rather than relying on hitbox overlap, since enemy hitbox sizes vary significantly between types).
- Applying damage to the target's `CombatStatsComponent` if the target is within `range` and the attack is not on cooldown.
- Applying `knockback` force to the target on a successful hit.
- Resetting the internal cooldown timer after a successful attack.
- Firing a `"meleeAttackHit"` event after a successful hit so other components can react without `MeleeAttackComponent` needing to know about them.

Providing a `range` or `knockback` value less than `0` is invalid. Providing a `cooldown` value less than or equal to `0` is invalid. Values are validated through setters called from the constructor.

## Usages

This can be used for:

- Base melee enemies (e.g. the skeleton warrior's basic attack, `range` small, `cooldown > 0`, `knockback ≥ 0`)
- Heavier enemies with a slower, harder-hitting swing (`cooldown` larger, `knockback` larger)
- Enemies with negligible knockback (`knockback = 0`) that simply damage the target on hit

## Example

(providing `range = 1.5f`, `cooldown = 1.0f`, and `knockback = 2.0f`) creates a melee attack that can hit targets within 1.5 units, can only be used once per second, and pushes the target back with a force of 2.0 on a successful hit.

# Cooldown

The component tracks elapsed time since the last successful attack (`timeSinceLastAttack`) and advances it each `update()` using the registered `GameTime` source. An attack attempt is ignored while `timeSinceLastAttack` is less than the configured `cooldown`. The configured `cooldown` (how long the attack takes to recharge) and the current timer state (how much of that time has elapsed) are distinct — components that read the component's state should be careful which one they are inspecting.

# Range

Range is enforced using an explicit distance calculation between the attacker's and target's positions, evaluated at the moment of the attack attempt. This is used instead of relying on hitbox/collider size because enemy hitbox dimensions differ significantly across enemy types, which would make hitbox-based range detection inconsistent between, for example, a skeleton warrior and a larger enemy such as a giant.

# Events

## `meleeAttack`

Triggered on the attacking entity (typically by an AI task, e.g. a melee attack task, once a target is within striking distance) to request that `MeleeAttackComponent` attempt an attack against a given target entity. `attemptAttack(Entity target)` is invoked in response.

## `meleeAttackHit`

Fired by `MeleeAttackComponent` after a successful attack (target was in range, attack was off cooldown, and damage was applied). This allows other components to react to a successful melee hit without being coupled into `MeleeAttackComponent` itself — for example, a `PoisonOnHitComponent` or `StoneOnHitComponent` attached to the same entity could subscribe to `meleeAttackHit` to apply an additional [status effect](https://github.com/UQcsse3200/2026-studio-1/wiki/Status-Effects) to the target on top of the base melee damage.

# Configuration

Melee attack stats are configured through composition rather than inheritance. An entity config (e.g. `SkeletonConfig extends BaseEntityConfig`) can declare a nullable `MeleeAttackConfig melee` field alongside sibling blocks such as `RangedAttackConfig` and `SpecialAttackConfig`. An enemy that should not perform melee attacks simply leaves this field `null`; an enemy that should, provides a `MeleeAttackConfig` with the desired `range`, `cooldown`, and `knockback` values, which are used to construct the entity's `MeleeAttackComponent` at spawn time.

# Weapon-Sourced Damage (Sprint 2 bug fix)

The component previously computed `weapon.getDamage()` in the constructor but never actually applied it during `attemptAttack()` — melee attacks always used a different damage source. This is now fixed: `resolveAttack()` reads `weapon.getDamage()` at resolution time.

# Charge Multiplier Hook (Sprint 2)

If the entity has a `ChargeComponent` attached, its damage multiplier is applied on top of the weapon's base damage:

```
public class MeleeAttackComponent extends Component implements CombatBehaviour {
}
```

`getDamageMultiplier()` is safe to call unconditionally — it returns `1.0f` (no change) whenever the entity isn't charging, so entities without `ChargeComponent` (the player, Skeleton, Cyclops) are entirely unaffected.

# Who Uses This

Skeleton, Minotaur, Cyclops, Cerberus, and the player all use `MeleeAttackComponent`. Minotaur has a `ChargeComponent` attached and hits this hook directly. Centaur also has a `ChargeComponent` (see [Enemies](Enemies)), but resolves its attacks through `RangedAttackComponent`, not this one — its charge multiplier is applied on the ranged-resolution path instead, documented separately.