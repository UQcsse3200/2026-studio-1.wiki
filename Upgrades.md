# Overview
Adds a purchasable, temporary upgrade system: 5 upgrades (Sword Damage,
Attack Speed, Shield Durability, Regen on Kill, Player Speed+) that the
player buys from the Shop's Upgrades tab using real gold. Every upgrade is
temporary and repurchasable — buying the same upgrade again while it's still
active advances its tier (a stronger effect and a longer expiry window),
and once it fully expires it resets and can be bought again from scratch.

This is a separate system from **Perks** (`com.csse3200.game.perks`), which
covers permanent, milestone-earned unlocks (e.g. "used dash 10 times"). The
two share similar names but different mechanics — Upgrades are bought and
temporary, Perks are earned and permanent.

# Core Workflow
* **Purchase:** Player opens the Shop, clicks the Upgrades tab, selects a
  card, and buys it from the detail panel — the only real way to purchase
  an upgrade in the finished game.
* **Tiering:** Buying an upgrade for the first time activates it at Tier 1.
  Buying the *same* upgrade again while it's still active advances it to
  the next tier, both strengthening the effect and extending how long it
  lasts.
* **Expiry:** Each upgrade expires one of two ways — a fixed duration
  (Defence/Movement upgrades) or a fixed number of kills while active
  (Action upgrades). Expiry freezes while the game is paused or the player
  is dead, and resumes from the exact same value once unpaused/alive.
* **Effect application:** Each upgrade applies a real gameplay effect the
  moment it activates or changes tier, and reverses that effect the moment
  it expires.

# Team Dependencies
* **Shop (Team 3):** Owns the Shop window, the card grid, and the real
  currency (`InventoryComponent`). Upgrades' data plugs into their existing
  catalog/purchase system rather than building a separate one.
* **Combat:** `CombatStatsComponent` fires an `"enemyKilled"` event on the
  attacker whenever something dies — this is what Regen on Kill listens
  for, and what expires the kill-count-based Action upgrades.
* **Pause Menu / Death Screen:** Upgrade timers read `PauseMenuComponent`
  and `DeathStateComponent` directly to freeze correctly.

# Behind The Scenes

## The tiered, temporary data model
Each upgrade is an `UpgradeNode` with a cost, a category (Action/Defence/
Movement), and one of two expiry types:

```
Buy once -> Tier 1, active for 5 kills.
Buy again before it expires -> Tier 2, active for 8 kills (not just 5 again).
Kills run out -> resets fully to Tier 0, buyable again from Tier 1.
```

TIME-based upgrades work the same way, but with seconds instead of kills —
and critically, each tier *adds* to whatever time is currently remaining,
rather than resetting to a flat total:

```
Buy with 4s left, +10s increment -> 14s remaining (not a flat "10" or "20").
```

## Applying real effects
Each `UpgradeNode` takes two callbacks — `setOnTierChanged()` and
`setOnExpired()` — registered once when the upgrade is defined, fired
automatically whenever `purchaseNextTier()` runs or the upgrade expires:

```
node.setOnTierChanged(() -> applySwordDamageEffect(node));
node.setOnExpired(this::removeSwordDamageEffect);
```

Most upgrades apply a *standing* effect this way — e.g. Sword Damage
recomputes the player's `baseAttack` from a stored baseline plus the
current tier's bonus, so stacking tiers replaces the bonus rather than
adding it twice.

**Regen on Kill is different** — it needs to react to *every* kill while
active, not apply once. Instead of a tier-changed callback, it registers a
listener on the player entity for the `"enemyKilled"` event fired by
`CombatStatsComponent`, and heals the player by a tier-scaling amount each
time it fires:

```
player.getEvents().addListener("enemyKilled", this::onEnemyKilled);
```

## Freezing timers on pause/death
Upgrade timers are ticked every frame, but the tick is skipped entirely —
not reset, just skipped — whenever the game is paused or the player is
dead:

```
if (!paused && !playerDead) {
  node.tickTime(delta);
}
```

Since the countdown value is never touched while frozen, it naturally
resumes from the exact same number once both conditions clear again — no
separate "resume" logic needed.

## Shop integration
`ShopDisplay` doesn't know anything about upgrade tiers or effects
directly — it calls `UpgradeNode.purchaseNextTier()` on a successful real
purchase (after deducting real gold via the Shop's existing
`buyUpgrade()`), and the effect callbacks handle the rest:

```
boolean purchased = shop.buyUpgrade(catalogSlot);
if (purchased) {
  node.purchaseNextTier();
}
```

The Upgrades tab's catalog is synced from the real `UpgradeNode` list on
setup, replacing a placeholder listing the Shop originally shipped with.

A note on the debug screen:
There's a separate, developer-only Upgrades screen (opened via the F1 debug terminal, upgrades command) for quickly inspecting tier/countdown state without navigating the Shop. It is deliberately view-only — it was originally purchasable using a mock currency, which meant it could be used to bypass the Shop's real economy entirely. That purchase path was removed; the Shop is now the only way to actually buy an upgrade.