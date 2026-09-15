# Melee Attack Task

# Overview

An entity's ability to melee attack (see [Melee Attacks](Melee-Attacks)) needs something to decide *when* an attack should be attempted. 

`MeleeAttackTask` is a `PriorityTask` that does this for an entity with a `MeleeAttackComponent`: once a target comes within striking distance, it triggers the `meleeAttack` event rather than attacking directly, keeping attack decision-making (this task) and attack execution (`MeleeAttackComponent`) separate. 

It follows the same `DefaultTask`/`PriorityTask` structure as `ChaseTask`, so it slots into `AITaskComponent`'s priority-based task selection alongside existing tasks without special casing.

# Melee Attack Task Component

```
public MeleeAttackTask(Entity target, int priority, float attackRange) {}
```

`MeleeAttackTask` extends `DefaultTask` and implements `PriorityTask`. It is responsible for:

- Tracking a `target` entity and an `attackRange`.
- Evaluating priority based only on whether the target is alive and within `attackRange` — split into `getActivePriority()`/`getInactivePriority()` depending on whether the task is currently active, mirroring `ChaseTask`.
- Resolving the owning entity's `MeleeAttackComponent` once, in `start()`.
- Checking cooldown readiness (via `MeleeAttackComponent.canAttack()`) and range each `update()`, and triggering `meleeAttack` with `target` as payload when both are satisfied.

Providing a `null` target is invalid. Providing an `attackRange` less than `0` is invalid.

## Usages

This can be used for:

- Any melee-capable enemy that also has a `ChaseTask` or similar movement task, so it naturally hands off between chasing and attacking as distance to the target changes
- Enemies where the attack should not fire on every eligible tick while on cooldown, but should resume automatically once ready

## Example

```
aiComponent
    .addTask(new ChaseTask(target, 10, 8f, 12f))
    .addTask(new MeleeAttackTask(target, 15, 2f));
```

(providing `target`, `priority = 15`, and `attackRange = 2f`) creates a melee attack task that becomes eligible once the target is within 2 units, and, being higher priority than the chase task, takes over from it automatically at that range.

# Priority

Cooldown readiness is deliberately **not** checked when computing priority — only target liveness and range are. Checking cooldown inside `getPriority()` was tried first and caused the task to repeatedly lose and regain priority to another task (e.g. `ChaseTask`) every tick the attacker happened to be on cooldown. Keeping cooldown out of the priority calculation means this task stays the active task through a cooldown window; `update()` simply does not fire the event again until `MeleeAttackComponent.canAttack()` reports true.

# Target Liveness

`Entity` has no queryable "is this disposed" flag in this engine, so target liveness is inferred from health instead — a target with no `CombatStatsComponent`, or with health at or below zero, is treated as no longer a valid target for either priority or attack purposes.

# Events

## `meleeAttack`

Triggered by this task on the owning entity, with `target` as payload, once the target is within `attackRange`, off cooldown, and still alive. See [Melee Attacks](Melee-Attacks) for how `MeleeAttackComponent` resolves this event.

# Configuration

`MeleeAttackTask` is not itself constructed from an entity config the way `MeleeAttackComponent` is — it is registered directly on an entity's `AITaskComponent` at spawn time (typically alongside a movement task such as `ChaseTask`), with `attackRange` chosen to be consistent with the entity's `MeleeAttackComponent.range`.

**Known limitation:** `attackRange` currently has a single threshold, unlike `ChaseTask`'s two-threshold hysteresis (`viewDistance` to start chasing, `maxChaseDistance` to give up). If positional jitter near the range boundary causes visible flicker in practice, a second threshold could be added the same way.

# `MeleeAttackTask` Tests

Testing was done to ensure `MeleeAttackTask` correctly decides when a melee attack should occur and triggers it via the event system rather than acting directly.

### Setup

To set up these tests, an owner entity (carrying a real `MeleeAttackComponent` and an `AITaskComponent`) and a target entity were created, with `GameTime` mocked and registered via `ServiceLocator` in the same way as `MeleeAttackComponentTest`, and a mocked listener attached to the owner's `"meleeAttack"` event so firing could be verified without relying on `MeleeAttackComponent`'s own internal state.

### Priority Tests

Tests were used to ensure the following situations were working:

- `getPriority()` returns an active priority when the target is within range and `MeleeAttackComponent` is off cooldown
- `getPriority()` returns an inactive priority when the target is out of range
- `getPriority()` returns an inactive priority while `MeleeAttackComponent` is on cooldown
- Priority behaves consistently at the exact range boundary

### Event-Triggering Tests

Tests were used to ensure the following situations were working:

- `update()` triggers the `"meleeAttack"` event (rather than calling `attemptAttack()` directly) when conditions are met
- `update()` does not repeatedly re-trigger `"meleeAttack"` on every frame while still on cooldown (no event spam)
- The event is triggered with the correct target entity

### Task Lifecycle Tests

Tests were used to ensure the following situations were working:

- `start()` correctly initialises task state
- `stop()` correctly halts the task and stops further attack attempts
- The task disposing/cleanup does not throw when the target has already been disposed mid-task

### Task Handoff Tests

Tests were used to ensure the following situations were working:

- Priority correctly hands off between `MeleeAttackTask` and `ChaseTask` as the target moves in and out of melee range
- No conflicting/overlapping behaviour occurs when both tasks are eligible on the same update
