# Overview

The Pet Companion System allows the player to purchase companion pets from the in-game shop.

Currently, three pets are available:

- **Bird**
- **Bat**
- **Spirit**

All pets share the same companion behaviour but use different sprites and animations.

Only **one pet can be active at a time**. When the player purchases another pet, the current pet is removed and replaced by the newly purchased pet.

---

## Main Components

### `PetComponent`

Stores the relationship between the pet and its owner.

Each pet must have an owner, which is normally the player entity.

### `PetManagerComponent`

Attached to the player and manages the currently active pet.

Main responsibilities:

- Listen for the `petPurchased` event.
- Create the purchased pet.
- Keep track of the active pet.
- Remove the previous pet before activating a new one.
- Ensure only one pet entity is active at a time.

### `PetFactory`

Creates the pet entity and configures:

- `PetComponent`
- `PetMovementComponent`
- Physics and collider components
- Pet sprite and animations

The purchased pet name determines the animation prefix:

| Pet | Animation Prefix |
| --- | --- |
| Bird | `bird` |
| Bat | `bat` |
| Spirit | `spirit` |

For example, Bird uses:

`bird_left` and `bird_right`

Each pet owns its own `TextureAtlas` instance so replacing/disposal of one pet does not invalidate the texture of the next pet.

### `PetMovementComponent`

Controls the basic companion movement.

The pet:

- Follows the player.
- Stays slightly above and behind the player.
- Smoothly moves towards its target position.
- Teleports back to the player if it becomes too far away.
- Changes between left/right animations based on player movement.

The movement component accepts an animation prefix, allowing the same movement behaviour to be reused by all pet appearances.

---

## Shop Integration

Pets are registered in `ShopComponent`:

| Pet | Price |
| --- | ---: |
| Bird | 20 Gold |
| Bat | 30 Gold |
| Spirit | 40 Gold |

When a pet is successfully purchased, the shop triggers:

`petPurchased`

The purchased `ShopComponent.Pet` object is passed with the event.

The flow is:

`ShopComponent`
→ `petPurchased`
→ `PetManagerComponent`
→ `PetFactory`
→ new active pet

The Pets tab in `ShopDisplay` also uses the pet name to find the corresponding sprite from `pet.atlas`.

---

## Pet Assets

Pet sprites are stored in:

`core/assets/images/pet.png`

Animation regions are defined in:

`core/assets/images/pet.atlas`

Current animation names:

- `bird_left`
- `bird_right`
- `bat_left`
- `bat_right`
- `spirit_left`
- `spirit_right`

When adding another pet, its atlas animation names should follow the same naming convention:

`<pet_name>_left`

`<pet_name>_right`

---

## Important Behaviour

The game does **not** automatically spawn a pet when the player is created.

A pet becomes active only after it is purchased from the shop.

Example:

`No Pet`
→ Buy Bird
→ `Bird Active`
→ Buy Bat
→ `Bird Removed`
→ `Bat Active`

Purchased pets may remain recorded by the shop, but only one companion entity is displayed and active in the game world.

---

## Relevant Files

Pet system:

`components/pet/PetComponent.java`

`components/pet/PetManagerComponent.java`

`components/pet/PetMovementComponent.java`

`entities/factories/PetFactory.java`

Shop integration:

`components/player/ShopComponent.java`

`components/player/ShopDisplay.java`

Assets:

`core/assets/images/pet.atlas`

`core/assets/images/pet.png`

Tests:

`PetManagerComponentTest.java`

`PetMovementComponentTest.java`

`ShopComponentTest.java`

---

## Notes for Other Teams

When extending the pet system:

- Do not spawn pets directly from `LevelGameArea`.
- Use `PetManagerComponent` to manage the active pet.
- Do not create a second active pet without removing the existing one.
- Keep general pet behaviour independent from the pet's visual appearance.
- Use the pet name/animation prefix to select pet-specific animations.
- Avoid disposing shared texture resources when replacing pets.

Movement, targeting, or combat behaviour can be extended separately without changing the basic pet ownership and shop integration system.