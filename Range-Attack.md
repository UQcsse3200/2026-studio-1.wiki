## Overview

An entity's ability to ranged attack needs something to decide when an attack should be attempted. `RangedAttackTask` is a `PriorityTask` that does this for an entity with a `RangedAttackComponent`: once a target comes within `range`, it triggers the `rangedAttack` event rather than attacking directly, keeping attack decision-making (this task) separate from attack execution and cooldown enforcement (`RangedAttackComponent`). It follows the same `DefaultTask`/`PriorityTask` structure as `MeleeAttackTask`, so it slots into `AITaskComponent`'s priority-based task selection the same way.

## Ranged Attack Task Component

```
public RangedAttackTask(Entity target, int priority, float range) {}
```

`RangedAttackTask` extends `DefaultTask` and implements `PriorityTask`. It is responsible for:

* Tracking a `target` entity and a `range`.
* Evaluating priority, returns `priority` if the target is within `range`, otherwise `-1`. Unlike `MeleeAttackTask`, there's no active/inactive split, since cooldown isn't checked here at all.
* Triggering `rangedAttackStart` once, in `start()`.
* Triggering `rangedAttack` with `target` as payload every frame in `update()` while the target stays in range, cooldown is left entirely to `RangedAttackComponent`.

## Usages

This can be used for:

* Any ranged-capable enemy that also has a `ChaseTask`, so it stops closing distance once in range and resumes chasing if the target moves back out.

## Example

```
aiComponent
    .addTask(new ChaseTask(target, 10, 8f, 12f))
    .addTask(new RangedAttackTask(target, 15, 6f));
```

(providing `target`, `priority = 15`, and `range = 6f`) creates a ranged attack task that becomes eligible once the target is within 6 units, and, being higher priority, takes over from the chase task at that range.

## Priority

Priority depends only on current range, checked fresh each call, cooldown plays no part in it, so there's nothing to guard against flickering between tasks the way melee had to.

## Events

`rangedAttackStart`
Triggered once when the task starts (target enters range). No listener currently attached anywhere.

`rangedAttack`
Triggered every frame the task is active, with `target` as payload. This **no longer resolves as an instant hit**. See [[Ranged Attacks](https://github.com/UQcsse3200/2026-studio-1/wiki/Ranged-Attacks)](https://github.com/UQcsse3200/2026-studio-1/wiki/Ranged-Attacks) for the current behaviour: if `RangedAttackComponent` is off cooldown and the target is in range, it fires a real arrow projectile instead of applying damage directly — the arrow flies independently, and its own `ProjectileHitComponent` resolves damage/knockback later, on actual (Box2D) contact. A miss (out of range, blocked by an obstacle, target moved) is possible now in a way it wasn't with the old instant-hit check, which is also why cooldown resets on firing rather than on a landed hit.

## Configuration

`RangedAttackTask` is registered directly on the entity's `AITaskComponent` in `NPCFactory.createRangedSkeleton()`, with `range` pulled from the same `RangedSkeletonConfig`/`RangedAttackConfig` object used to build the entity's `RangedAttackComponent`, keeping both in sync automatically.

Known limitation: no minimum range, so the entity doesn't back off if the target closes to point-blank distance, it just keeps firing.