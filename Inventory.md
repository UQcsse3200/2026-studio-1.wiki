## Overview
The Inventory system stores, manages, and lets players interact with items in the game through a visual UI grid.

## Core Workflow
* **Storage & Management:** Stores items in an indexed collection for fast slot access. Automatically manages quantities, merges duplicate items into stacks up to a limit, and handles full-capacity checks.
* **World Interaction:** Allows the player to pick up items found in the world into the inventory, and drop stored items back onto the map.
* **UI Display:** Shows stored items and their quantities on an interactive grid, allowing the player to select slots and trigger actions.
* **Item Actions & Effects:** Triggers specific effects when an item is consumed or activated (e.g., restoring player health).

## Team Dependencies
* **Loot Generation:** Provides base item data (mock items used during initial development).
* **Health / Combat:** Receives usage events from consumable items for testing effects.

## Behind The Scenes:
### Storage & Management:
