# Health Documentation

## Health UI

The player health system is displayed using a heart-based HUD.

- The player starts with **100 HP**.
- **10 hearts** are displayed at full health.
- Each full heart represents **10 HP**.
- A half heart represents **5 HP**.
- The exact health value is shown underneath the hearts as `Health = X`.
- Empty heart outlines remain visible when health is lost.

### Heart States

| Health State | Display |
|---|---|
| High Health | Green hearts |
| Medium Health | Yellow hearts |
| Low Health | Red hearts |
| Lost Health | Empty heart outline |
| Health ending in 5 | Half heart |

The health UI uses the existing `CombatStatsComponent` as the source of the player's health. The display updates whenever the `updateHealth` event is triggered.

---

## Health Sound Effects

Sound effects are used to give the player feedback when damage is taken.

- **Normal damage sound** is played when the player takes regular damage, such as from a normal ghost or hazard.
- **Crowned ghost damage sound** is played when the player takes the crowned ghost's stronger **25 HP** attack.

The sound assets are loaded using the existing `ResourceService` and are triggered when the player's health decreases.

### Sound Assets

| Damage Type | Sound |
|---|---|
| Normal damage | `player-hit.ogg` |
| Crowned ghost damage | `player-hit-crown.ogg` |