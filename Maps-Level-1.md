## Level 1: Out of the Underworld

<div align="center">
  <img width="397" height="678" alt="image" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-overview.png" />
</div>

### Regions

Level 1 is split into four vertical bands (rows counted from the top of the authored grid):

| Region | Rows | Architecture | Gravity |
|---|---|---|---|
| Exit tunnel | 0-5 | Worked stone stair, ascends right to left | 1.0 |
| The Underworld (cavern) | 6-31 | One open cavern, terraced cliffs, no rooms | 0.9 |
| Crust seam | 32-33 | Solid separator between the cavern and the catacombs | — |
| Catacombs | 34-63 | Compartmented maze of rooms, doorways, and ladder shafts | 1.0 |

The catacombs are a "normal" platformer maze (many small rooms connected by doorways and ladders).
The cavern above the crust seam is the opposite on purpose: one big open space with terraced
ledges, so the traversal feel changes noticeably once the player crosses the seam.

### Tile set

| Symbol | Tile | Type | Notes |
|---|---|---|---|
| `#` | Cavern rock | WALL | Base cave wall |
| `W` / `w` / `m` | Limestone wall / cracked / mossy | WALL | Catacomb wall variants |
| `_` / `%` | Ash floor / sulfur floor | FLOOR | Cavern floor variants |
| `F` / `M` | Limestone floor / marble floor | FLOOR | Catacomb floor variants |
| `-` / `=` | Basalt ledge / bone ledge | PLATFORM | Cavern terraces |
| `P` / `p` | Marble platform / wood platform | PLATFORM | Catacomb platforms |
| `~` | River Phlegethon | HAZARD | Lava river |
| `S` | River Styx | HAZARD | Water hazard |
| `X` | Bronze spikes | HAZARD | |
| `L` | Firepit | HAZARD | |
| `O` | Pit | HAZARD | Bottomless drop |
| `l` / `r` | Wood ladder / bronze ladder | LADDER | Climbable |
| `C` | Crust seam | WALL | Seals the cavern from the catacombs except at the lift |
| `G` | Bronze gate | WALL | Locked door, opened with the bronze key |

Level 1 has 68 legend symbols in total; the table above is the terrain-relevant subset. The rest
are decorative props and pickups.

<div align="center">
  <img width="140" alt="Limestone wall (W)" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-tile-wall-limestone.png" />
  <img width="140" alt="Cracked limestone wall (w)" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-tile-wall-cracked.png" />
  <img width="140" alt="Marble floor (M)" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-tile-floor-marble.png" />
  <img width="140" alt="Bone ledge platform (=)" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-tile-platform-bone-ledge.png" />
  <br/>
  <sub><code>W</code> limestone wall &nbsp;&bull;&nbsp; <code>w</code> cracked variant &nbsp;&bull;&nbsp; <code>M</code> marble floor &nbsp;&bull;&nbsp; <code>=</code> bone ledge</sub>
</div>

<div align="center">
  <img width="140" alt="River Styx hazard (S)" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-tile-hazard-river-styx.png" />
  <img width="140" alt="Bronze spikes hazard (X)" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-tile-hazard-spikes.png" />
  <img width="140" alt="Bronze ladder (r)" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-tile-ladder-bronze.png" />
  <img width="140" alt="Bronze gate (G)" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-tile-gate-bronze.png" />
  <br/>
  <sub><code>S</code> river Styx &nbsp;&bull;&nbsp; <code>X</code> bronze spikes &nbsp;&bull;&nbsp; <code>r</code> bronze ladder &nbsp;&bull;&nbsp; <code>G</code> locked bronze gate</sub>
</div>

### The lift

A lift connects the catacombs (y = 43) to the cavern (y = 30), running through the crust seam.
It's the only way across the seam other than the ladders inside each region.

<div align="center">
  <img width="140" alt="Lift car prop" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-tile-lift-car.png" />
  <br/>
  <sub>The lift car that rides between the catacombs and the cavern.</sub>
</div>

### Actors and items

| Sprite | Role |
|---|---|
| Hero (hoplite) | Player-facing sprite used on this map |
| Skeleton hoplite | Standard catacomb enemy |
| Cerberus | Guards the east switchback in the cavern |
| Shade | Cavern enemy |
| Bronze key | Unlocks the bronze gate (found in the vault) |
| Chest | Holds the bronze key |
| Xiphos (sword) | Starting pickup at the hero's stele |
| Bolt | High-terrace pickup near the exit tunnel |
| Hoplon (shield) | Optional treasury pickup |

<div align="center">
  <img width="160" alt="Hero hoplite" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-hero-hoplite.png" />
  <img width="160" alt="Skeleton hoplite enemy" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-enemy-skeleton-hoplite.png" />
  <img width="160" alt="Cerberus enemy" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-enemy-cerberus.png" />
  <br/>
  <sub>Hero (hoplite) &nbsp;&bull;&nbsp; skeleton hoplite, the standard catacomb enemy &nbsp;&bull;&nbsp; Cerberus, the cavern guardian</sub>
</div>

<div align="center">
  <img width="160" alt="Shade enemy" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-enemy-shade.png" />
  <img width="160" alt="Bronze key item" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-item-key.png" />
  <img width="160" alt="Vault chest item" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-item-chest.png" />
  <br/>
  <sub>Shade, a cavern enemy &nbsp;&bull;&nbsp; the bronze key &nbsp;&bull;&nbsp; the vault chest that holds it</sub>
</div>

### User flow (the intended route)

1. Spawn at the stele of the hero before you. Take their xiphos.
2. East through the spike run under a swinging blade, to a locked bronze gate.
3. Back west and up: the pit room, then the fire hall.
4. Down the east ladder into the vault. The chest holds the bronze key.
5. Unlock the gate, climb to the lift hall. Optional: the hoplon in the treasury.
6. Ride the lift up through the crust seam.
7. Surface on the bank of the Styx. The architecture changes to one open cavern with no rooms.
8. Climb the terraces and the bone bridge. Cerberus guards the east switchback.
9. Take the bolt from the high terrace.
10. Three bronze flights up the east wall into a worked-stone tunnel. Climb the stair west to the
    door. **Destination: Level 2.**

This is a soft lock-and-key structure: the bronze gate in step 2 can't be opened until the key is
found in step 4, which forces the player through the pit room and fire hall detour before they can
continue east.