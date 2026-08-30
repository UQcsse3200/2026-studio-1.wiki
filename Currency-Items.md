## Overview

The Currency Item introduces gold as an in-game currency and adds a visible Gold Coin entity to the game world. Gold is managed through `InventoryComponent`, while the coin itself is created using `GoldCoinFactory`.

## Implementation

* **`GoldCoinFactory`** creates the Gold Coin entity and attaches an `AnimationRenderComponent`.
* The coin uses `gold_coin.atlas` for a spinning animation .
* **`ForestGameArea`** loads the Gold Coin assets and spawns a coin at the center.
* **`InventoryComponent`** manages the player's gold balance.
* **`InventoryComponentTest`** tests the currency management functionality.

## Current Status

The Gold Coin is created and spawned in the game world, and the player's gold balance can be managed through the inventory system. The connection between collecting the physical coin and automatically adding gold to the inventory is being handled by another team.

