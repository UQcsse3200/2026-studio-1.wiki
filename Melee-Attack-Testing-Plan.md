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

---

## `MeleeAttackTask` Tests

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

---

## `OnHitEffectComponent` Tests

Testing was done to ensure `OnHitEffectComponent` correctly reacts to a successful melee hit and applies its configured effect according to its trigger probability.

### Setup

To set up these tests, an owner entity (carrying the `OnHitEffectComponent` under test) and a target entity (carrying the effect-receiving component relevant to the `effectType` under test, e.g. `CombatStatsComponent`) were created. The `"meleeAttackHit"` event was triggered directly on the owner in each test, bypassing `MeleeAttackComponent` entirely, so only `OnHitEffectComponent`'s own logic was exercised.

### Constructor Validation Tests

Tests were used to ensure the following situations were working:

- A `triggerChance` outside the valid `0.0`–`1.0` range is rejected
- An unrecognised `effectType` is rejected or falls back to the documented default behaviour
- Valid `effectType`, `triggerChance`, and `magnitude` values construct the component successfully

### Trigger Probability Tests

Tests were used to ensure the following situations were working:

- A forced-success roll applies the configured effect to the target
- A forced-failure roll does not apply any effect to the target
- Poison-type effects are probability-gated the same as any other effect type (not guaranteed on every hit)

### Multiple Effects Tests

Tests were used to ensure the following situations were working:

- Two or more `OnHitEffectComponent` instances with different `effectType`s attached to the same owner react independently to a single `"meleeAttackHit"` event
- One effect triggering does not prevent or interfere with another effect's own roll

### Event Wiring Tests

Tests were used to ensure the following situations were working:

- `create()` correctly subscribes to `"meleeAttackHit"`
- `dispose()` correctly unsubscribes, so a disposed component no longer reacts to further hits

---

## Note on `RandomSource` design dependency

The Trigger Probability Tests above assume the component's implementation exposes an injectable/seedable source of randomness, so that "forced success" and "forced failure" can be tested deterministically rather than through repeated statistical runs. This is a design assumption flagged for confirmation against the actual implementation before these tests are written.