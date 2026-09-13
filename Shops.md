# Shop System

## Overview

The Shop System allows players to buy and sell items, purchase upgrades, and purchase pets during the game.

The Shop is accessed through the **Shop** button in the top-right corner of the screen.

## Features

The Shop contains three tabs:

* **Items** – Buy items or sell items from the player's inventory.
* **Upgrades** – Purchase available upgrades.
* **Pets** – Purchase available pets.

## Main Components

### ShopComponent

Handles the shop's underlying data and transactions, including:

* Item catalog
* Upgrade catalog
* Pet catalog
* Buying and selling

### ShopDisplay

Handles the Shop UI and player interaction, including:

* Opening and closing the Shop
* Category tabs
* Product cards
* Buy/Sell buttons
* Gold display
* Selected item details

## Buying and Selling

When a player selects a product, the detail panel displays its name and price.

The UI checks whether the player has enough gold before enabling the purchase button.

Transactions are handled by `ShopComponent`, while `ShopDisplay` refreshes the UI after the shop or inventory changes.

## Shop UI Flow

```text
Open Shop
    ↓
Select Category
    ↓
Select Product
    ↓
View Price
    ↓
Buy / Sell
    ↓
ShopComponent processes transaction
    ↓
UI refreshes
```

## Integration

The Shop requires both `ShopComponent` and `ShopDisplay` to be attached to the player entity.

The Shop also interacts with `InventoryComponent` to access the player's inventory and gold.

## Testing

The Shop was tested in-game to verify:

* Shop opens and closes correctly.
* Items, Upgrades, and Pets tabs work.
* Buy/Sell interactions work.
* Gold and inventory updates are reflected in the UI.
* Pet icons are displayed correctly.
