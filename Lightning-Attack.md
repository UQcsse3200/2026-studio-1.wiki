# Lightning Attack

A ranged enemy attack that strikes the player from above. A bolt spawns in the sky above where the player is standing, falls straight down, and on contact freezes the player in place for a couple of seconds (and can optionally deal damage).

It reuses the existing projectile system (the same one as the skeleton ranger's arrow) and the player's `SpeedEffectComponent`, so there is very little lightning-specific code.

---

## Behaviour

| Property | Value |
| --- | --- |
| Spawn position | Directly above the target, at the target's x/y at the moment of firing |
| Movement | Straight down at a constant speed, no horizontal drift |
| Targeting | The target's position is sampled **once** at spawn, so a moving player can dodge it |
| Effect on hit | Freezes the player (speed multiplier `0`) for `freezeTicks` ticks |
| Damage | Configurable; currently `0`, so it is a pure freeze |
| Blocked by | Nothing. It strikes through platforms (see [Design decisions](#design-decisions)) |
| Despawn | On hit, or after travelling `skyOffset + 2` world units without hitting anything |
| Audio | Plays `sounds/zap.mp3` at the effects volume on hit |

### Current parameters

These are hard-coded in `RangedAttackComponent` where the bolt is spawned:

| Parameter | Value | Meaning |
| --- | --- | --- |
| `skyOffset` | `8f` | How far above the target the bolt spawns (world units) |
| `speed` | `12f` | Fall speed (world units per second) |
| `damage` | `0` | Damage dealt on hit |
| `freezeTicks` | `120` | Freeze duration in ticks (about 2 seconds at 60 fps) |
| `targetLayer` | `PhysicsLayer.PLAYER` | The physics layer the bolt hits |

---

## How it works

1. An enemy's `RangedAttackTask` is created with `ProjectileType.LIGHTNING`. While the target is within range, it triggers the `"rangedAttack"` event every frame with `(target, projectileType)`.
2. `RangedAttackComponent.attemptAttack` runs its cooldown, range and target checks. If they pass, it switches on the projectile type and calls `ArrowFactory.createLightning(...)`, then registers the bolt with the entity service.
3. The bolt falls under `ProjectileComponent`, which delegates movement to `VerticalMovementStrategy` (a constant downward velocity on a kinematic body).
4. When the bolt's hitbox overlaps the player, `ProjectileHitComponent` applies damage and fires `"projectileHit"` with the player as the payload, then fires `"projectileExpired"` to end the bolt's flight.
5. `LightningFreezeComponent` listens for `"projectileHit"`, plays the zap sound, and triggers `"applySpeedEffect"` on the player with `(freezeTicks, 0f)`.
6. The player's `SpeedEffectComponent` handles that event. It registers a `0` speed multiplier with `PlayerActions`, and removes it again once `freezeTicks` ticks have elapsed.
7. `ProjectileComponent` despawns the bolt (disables the entity and moves it off-map), deferred to the next frame (see [Gotchas](#gotchas)).

---

## Components

### `ArrowFactory.createLightning`

```java
public static Entity createLightning(
    Vector2 targetPosition,
    float skyOffset,
    float speed,
    int damage,
    int freezeTicks,
    short targetLayer)
```

Builds the bolt entity (not yet registered). Components on the bolt:

| Component | Role |
| --- | --- |
| `TextureRenderComponent` | Renders `images/enemies/lightning.png` |
| `PhysicsComponent` (kinematic) | Moves under its own velocity, unaffected by gravity, still takes part in collisions |
| `HitboxComponent` | The collider that detects the target |
| `CombatStatsComponent(1, damage)` | Carries the bolt's damage value so the standard `hit(...)` logic can be reused |
| `ProjectileHitComponent(targetLayer, NONE, 0f)` | Resolves the collision: damage, `"projectileHit"`, then `"projectileExpired"` |
| `LightningFreezeComponent(freezeTicks)` | Applies the freeze when the bolt hits |
| `ProjectileComponent(VerticalMovementStrategy, skyOffset + 2f)` | Lifecycle and range-based despawn |

The bolt is scaled to `0.3125 x 3.125` (the sprite's proportions) and positioned at `(target.x - width / 2, target.y + skyOffset)`, since an entity's position is its bottom-left corner.

### `VerticalMovementStrategy`

A `ProjectileMovementStrategy` that sets a constant velocity of `(0, -speed)` once in `start(...)`. `update(...)` is a no-op because the kinematic body keeps its velocity. Throws `IllegalArgumentException` for a non-positive speed.

### `LightningFreezeComponent`

Attached to the bolt. Listens for `"projectileHit"` and, on a hit, plays the zap sound and triggers `"applySpeedEffect"` on the target with `(freezeTicks, 0f)`. It does not need to know whether the target is actually a player. If the target has no `SpeedEffectComponent`, nothing happens.

### `SpeedEffectComponent` (on the player)

A permanent component on the player that listens for `"applySpeedEffect"`. Each application creates its own tracked effect with its own timer and its own key in `PlayerActions`, so:

- Multiple effects stack multiplicatively.
- Each one reverts independently when its own timer ends.
- A second lightning strike while frozen does not cancel or shorten the first.

A duration of `0` is permanent and never reverts. A multiplier of `0` pauses movement, below `1` slows, above `1` speeds up.

### `RangedAttackComponent` / `RangedAttackTask`

`RangedAttackTask` carries a `ProjectileType` and passes it along in the `"rangedAttack"` event. `RangedAttackComponent` chooses what to spawn based on it. Cooldown resets when a shot is **fired**, not when it lands, so a missed bolt does not cause the enemy to fire every frame.

---

## Using it on an enemy

Give the enemy a `RangedAttackComponent` as usual, and give its AI task `ProjectileType.LIGHTNING`:

```java
new RangedAttackTask(player, priority, range, ProjectileType.LIGHTNING)
```

The player entity must have `SpeedEffectComponent` (and `PlayerActions`) added at creation:

```java
.addComponent(new SpeedEffectComponent())
```

Entity components can only be added before the entity is created, which is why the effect components are permanent and event-driven rather than added on demand.

To spawn a bolt directly, without an enemy:

```java
Entity bolt =
    ArrowFactory.createLightning(
        player.getCenterPosition(), 8f, 12f, 0, 120, PhysicsLayer.PLAYER);
ServiceLocator.getEntityService().register(bolt);
```

---

## Gotchas

- **Event argument types matter.** `EventHandler` casts listeners blindly. `"applySpeedEffect"` expects an `int` and a `float`, so pass `0f`, not `0`. A mismatch throws a `ClassCastException`. The same applies to `"rangedAttack"`, which always takes `(Entity, ProjectileType)`; any other listener on that event with a different shape will crash every trigger.
- **The hitbox must not be on `PhysicsLayer.NONE`.** A category of `0` means Box2D never creates a contact with the bolt, so it passes through the player with no hit and no despawn.
- **The despawn is deferred.** Collision callbacks run inside Box2D's physics step, where the world is locked. Despawning moves the entity (`setPosition`), which calls `body.setTransform(...)` and crashes (`m_world->IsLocked() == false`) if done in the callback. `ProjectileComponent` therefore queues the event-driven despawn with `Gdx.app.postRunnable(...)`. Range-based despawn runs from `update()`, which is outside the step, so it stays immediate.
- **`projectileHit` only fires if the target has a `CombatStatsComponent`.** The player does, so this is fine, but it is why the freeze is tied to that event.
- **Multiplier `0` is not a full freeze.** It removes the walking force only. The player keeps existing momentum (which is only damped) and can still jump, because `PlayerActions.updateJump(...)` ignores the speed multiplier. A true freeze would also zero the body's velocity when a `0` modifier is added and skip jumping while `getEffectiveSpeedMultiplier()` is `0`.
- **Missing `SpeedEffectComponent` fails silently.** If the player was not built with it, the trigger finds no listener and the freeze never happens.

---

## Tests

- `SpeedEffectComponentTest`: validation, per-effect keys and timers, stacking, revert timing, cleanup on dispose
- `ProjectileComponentTest`: range and event-driven despawn (with a mocked `Gdx.app` so the deferred runnable can be captured and run)
- `RangedAttackComponentTest`: cooldown, range and firing, including the projectile-type argument
- `LightningFreezeComponentTest`: freeze on hit, unfreeze after the configured ticks, zap sound
- `ArrowFactoryLightningTest`: spawn position and scale

Several of these tests replace `Gdx.app` with a mock and must restore the real one in `@AfterEach`, otherwise later tests that rely on the headless application will silently stop running their `postRunnable` callbacks.
