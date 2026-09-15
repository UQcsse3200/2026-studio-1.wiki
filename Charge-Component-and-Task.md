# Charge

# Overview

A shared mechanic used by Minotaur and Centaur: a temporary burst of movement speed toward a target, paired with a short-lived damage multiplier applied to whichever attack (melee or ranged) resolves next. Split into two halves following the same component/task pattern used elsewhere on this wiki (see [Melee Attacks](Melee-Attacks) / [Melee Attack Task](Melee-Attack-Task)): `ChargeComponent` holds the charge state and applies its effects, `ChargeTask` decides when a charge should begin.

# ChargeComponent

`ChargeComponent` extends `Component` directly. It is attack-type-agnostic — neither `MeleeAttackComponent` nor a ranged equivalent needs to know charging exists beyond checking for this component and reading `getDamageMultiplier()`.

```
public ChargeComponent(float chargeDuration, float cooldown, float damageMultiplier, float speedMultiplier) {}
```

It is responsible for:

- Tracking whether a charge is currently active (`isCharging()`) and whether a new one may begin (`canCharge()`, true only once the cooldown has fully elapsed).
- Applying a movement speed multiplier to `PhysicsMovementComponent` for the duration of the charge, and resetting it back to `1.0f` when the charge ends.
- Exposing a damage multiplier via `getDamageMultiplier()`, safe to call unconditionally — it returns `1.0f` (no effect) whenever not currently charging, so callers never need to check `isCharging()` first.
- Advancing its own charge/cooldown timers each `update()`.

Providing `damageMultiplier` or `speedMultiplier` at or below `1.0` is invalid (both must have some actual effect). Providing a non-positive `chargeDuration` or a negative `cooldown` is invalid.

## Why a multiplier, not a separate hit

A design alternative — dealing charge damage directly on collision with the target — was considered and rejected: it risks double-dipping if the entity's normal attack also resolves around the same time as the collision. Applying a pure multiplier to whichever real attack resolves next guarantees exactly one damage-dealing event per charge, regardless of which attack type is paired with it.

## Starting a charge

```
startCharge(Vector2 targetPosition)
```

A no-op if `canCharge()` is false. Otherwise: sets the charge timer, sets the entity's movement target to `targetPosition`, applies the speed multiplier, and fires a `"chargeStart"` event. `targetPosition` is a one-time snapshot, not tracked continuously — the entity keeps moving toward this point even if the target later moves during the charge.

## Events

### `chargeStart`

Fired on the charging entity when `startCharge()` successfully begins a charge. No payload beyond the trigger itself.

# ChargeTask

`ChargeTask` extends `DefaultTask` and implements `PriorityTask`. It governs the aggro-and-charge decision for whichever entity it's attached to (Minotaur or Centaur) — it has no opinion on what attack follows a charge; that's decided by whichever attack component (`MeleeAttackComponent` or a ranged equivalent) is also attached to the same entity.

```
public ChargeTask(Entity target, ChargeComponent chargeComponent, float aggroRadius, int activePriority, int inactivePriority) {}
```

It is responsible for:

- Tracking a `target` entity and an `aggroRadius`.
- Computing priority from target liveness and distance only — `chargeComponent`'s cooldown state is deliberately never checked in `getPriority()`, mirroring the Sprint 1 fix already documented on [Melee Attack Task](Melee-Attack-Task): checking cooldown there would cause this task to repeatedly lose and regain priority to another task every tick the entity happens to be on cooldown.
- Starting a charge each `update()` when the target is alive, not already charging, and `chargeComponent.canCharge()` returns true.

## Difference from Melee Attack Task's pattern

Two things here don't follow `MeleeAttackTask`'s convention, worth knowing if you're comparing the two:

- **No constructor validation.** `MeleeAttackTask` throws on a `null` target or negative `attackRange`. `ChargeTask`'s constructor performs no such checks — a `null` target or negative `aggroRadius` is accepted silently (a `null` target is handled gracefully at call time via the liveness checks in `getPriority()`/`update()`, but a negative `aggroRadius` is not guarded against at all).
- **No active/inactive priority split.** `MeleeAttackTask` explicitly separates `getActivePriority()`/`getInactivePriority()` (even though, by its own doc comment, the two currently compute identically). `ChargeTask` skips that split entirely and computes priority directly from distance and liveness in a single method — functionally equivalent for a task with no hysteresis, but structurally different if you're looking for the same two-method pattern.

Also unlike `MeleeAttackTask`, `ChargeComponent` is passed into the constructor directly rather than resolved from the entity in `start()` — `ChargeTask` has no `start()` override at all.

## Range enforcement in `update()`

`update()` does not itself re-check `aggroRadius` — it only checks target liveness, `isCharging()`, and `canCharge()`. Range gating is left entirely to `getPriority()`; this task relies on `AITaskComponent` only calling `update()` while this task is the currently selected (highest-priority) task, the same assumption `MeleeAttackTask` makes.

# Who Uses This

Minotaur and Centaur both have a `ChargeComponent` paired with a `ChargeTask`. Minotaur resolves its charge-boosted attack through `MeleeAttackComponent` (see [Melee Attacks](Melee-Attacks)); Centaur resolves through a ranged attack path, documented separately.