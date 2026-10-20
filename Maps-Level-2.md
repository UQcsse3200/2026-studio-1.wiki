## Level 2: Climb Mount Olympus

Level 2 is an **80 × 180 tile** vertical climb (tile size `0.5` → 40 × 90 world units) loaded from `maps/level2.json`. Unlike Level 1, the scenery is **one composed painting** (`images/level2/level2-foreground.png`, 1280 × 2880). The map's tile layer has no textures: its symbols only define collision and gameplay zones that line up with the painting.

<div align="center">
  <img width="380" alt="Level 2 full map" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/level2-overview.png" />
  <img width="380" alt="Level 2 annotated" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/level2-overview-annotated.png" />
  <br/>
  <sub>Left: the painted mountain with spawns. Right: annotated with sub-levels, height bands, side-room doors, the storm-rain band and spawn markers.</sub>
</div>

### Sub-levels and lighting

| Sub-level | Bounds (tile y) | Ambient |
|---|---|---|
| Base | y 0–31 | `ambient_light` 0.75 |
| Skies | y 32–179 | `lightning_storm` 0.60 |

The map default is `ambient_light` 0.60. The player's torch radius drops to **2.0** here.

### Height bands

| Band | Tile y | Platforms |
|---|---|---|
| Foothills | 0–29 | Grass-capped soil blocks (`E` over `O`) |
| Quarry & rubble | 30–59 | Cut marble blocks (`Q`) and rubble slabs (`R`) |
| Cliff ledges | 60–91 | Granite shelves (`K`) hung on bronze pitons (`P`) |
| Cloud sea | 92–130 | Solid, thermal and fading clouds (`c`, `t`, `f`) |
| Storm belt | 131–163 | Solid and storm clouds (`c`, `m`); storm-rain overlay |
| Summit palace | 164–179 | Marble plateau with gold inlay and a colonnade; exit to Level 3 |

The whole right side of the map is a granite cliff face (`g`) with a staircase of `K` shelves. That staircase is where the side-room doors are.

<div align="center">
  <img width="760" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/bands/level2-band-summit-palace.png" />
  <img width="760" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/bands/level2-band-storm-belt.png" />
  <img width="760" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/bands/level2-band-cloud-sea.png" />
  <img width="760" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/bands/level2-band-cliff-ledges.png" />
  <img width="760" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/bands/level2-band-quarry-rubble.png" />
  <img width="760" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/bands/level2-band-foothills.png" />
  <br/>
  <sub>Bands from top to bottom: summit palace, storm belt, cloud sea, cliff ledges, quarry, foothills.</sub>
</div>

### Backdrop and weather

Four parallax layers, each with `spansMap: true` (stretched over the whole map height): `0-sky`, `1-far-sea`, `2-ranges`, `3-haze`. A `storm-rain-loop` overlay (drift −0.6, −3.9) is drawn in front of the tiles. It only shows while the camera is inside rows **128–160** (counted from the bottom) and fades in and out at the band edges.

<div align="center">
  <img width="760" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/level2-backdrop-layers.png" />
</div>

### Tile set (collision legend)

| Symbol | Name | Type | Used at y |
|---|---|---|---|
| `O` | Foothill soil | WALL | 0–28 |
| `E` | Foothill grass edge | WALL | 1–29 |
| `Q` | Quarry marble (cut) | WALL | 34–59 |
| `R` | Quarry rubble | WALL | 31–44 |
| `g` | Cliff granite | WALL | whole map (border and cliff) |
| `K` | Cliff shelf | PLATFORM | 0–162 |
| `P` | Cliff piton | DECORATIVE | 12–156 |
| `c` | Cloud (solid) | ONE_WAY_PLATFORM | 95–163 |
| `t` | Cloud (thermal) | ONE_WAY_PLATFORM | 92–116 |
| `f` | Cloud (fade) | ONE_WAY_PLATFORM | 113–119 |
| `m` | Cloud (storm) | ONE_WAY_PLATFORM | 131–155 |
| `d` | Cloud (drift) | ONE_WAY_PLATFORM | defined, not placed |
| `S` | Summit marble | WALL | 164–176 |
| `I` | Summit gold inlay | WALL | 165–177 |
| `V` | Summit pillar | DECORATIVE | 166–173 |
| `X` | Rockslide | HAZARD | one tile at (13, 45) |

> **One-way platforms:** the player can jump up through a cloud from below and land on top of it. All cloud variants currently share the same `ONE_WAY_PLATFORM` collision. Drift, fade, thermal and storm only look different (their art is animated); they don't move, fade or push the player yet.

<div align="center">
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/tiles/level2-tile-foothill-soil.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/tiles/level2-tile-foothill-grass-edge.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/tiles/level2-tile-quarry-marble-cut.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/tiles/level2-tile-quarry-rubble.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/tiles/level2-tile-cliff-granite.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/tiles/level2-tile-cliff-shelf.png" />
  <br/>
  <sub><code>O</code> soil · <code>E</code> grass edge · <code>Q</code> cut marble · <code>R</code> rubble · <code>g</code> granite · <code>K</code> shelf</sub>
</div>
<div align="center">
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/tiles/level2-tile-cliff-piton.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/tiles/level2-tile-summit-marble.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/tiles/level2-tile-summit-gold-inlay.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/tiles/level2-tile-rockslide.png" />
  <br/>
  <sub><code>P</code> piton · <code>S</code> summit marble · <code>I</code> gold inlay · <code>X</code> rockslide</sub>
</div>

**Cloud platforms as drawn in-game** (left, middle and right pieces; first animation frame):

<div align="center">
  <img width="240" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/tiles/level2-cloud-platform-solid.png" />
  <img width="240" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/tiles/level2-cloud-platform-thermal.png" />
  <img width="240" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/tiles/level2-cloud-platform-fade.png" />
  <br/>
  <img width="240" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/tiles/level2-cloud-platform-storm.png" />
  <img width="240" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/tiles/level2-cloud-platform-drift.png" />
  <br/>
  <sub><code>c</code> solid · <code>t</code> thermal (2 frames) · <code>f</code> fade (4 frames) · <code>m</code> storm (3 frames) · <code>d</code> drift</sub>
</div>

<div align="center">
  <img width="380" alt="Level 2 collision" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/level2-collision.png" />
  <br/>
  <sub>Collision view: grey = wall, blue = platform, cyan = one-way cloud, red = hazard.</sub>
</div>

<div align="center">
  <img width="760" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/level2-decor-sheet.png" />
  <br/>
  <sub>Level 2 props used in the painting and the side rooms (herm, olive tree, cypress, quarry crane, shrine, fallen pillar…)</sub>
</div>

### Enemies, NPCs and loot

| Marker | Entity | Count | HP / attack | Notes |
|---|---|---|---|---|
| `H` | Harpy | 37 | 30 / 6 | Flying melee; the most common enemy on the climb |
| `B` | Ranged harpy | 12 | 40 / 5 | Flying, aimed shots |
| `S` | Skeleton | 3 | 30 / 5 | |
| `R` | Ranged skeleton | 2 | 20 / 5 | |
| `M` | Minotaur | 2 | 55 / 5 | Charge attack |
| `G` | Medusa | 2 | 150 / 8 | Petrifying gaze (3 s) |
| `C` | Centaur | 2 | 40 / 7 | Ranged and charge attacks |
| `Y` | Cyclops | 1 | 70 / 10 | Melee, thrown rock, eye laser |
| `D` | Cerberus | 1 | 250 / 12 | On the cloud sea (32, 108) |
| `1` | Philosopher NPC | 1 | – | Foothills (23, 6) |
| `3` | Satyr NPC | 1 | – | Cliff ledge (50, 147); headbutts back if you hit it |
| `L` | Loot spawn | 6 | – | Placed spots; the first is a guaranteed shield |

Player spawn: (3, 2). Arriving from Level 1 puts the player at (2, 2).

<div align="center">
  <img height="100" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/sprites/level2-harpy.png" />
  <img height="100" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/sprites/level2-medusa.png" />
  <img height="100" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/sprites/level2-centaur.png" />
  <img height="100" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/sprites/level2-cyclops.png" />
  <img height="100" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/sprites/level2-minotaur.png" />
  <img height="100" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/sprites/level2-cerberus.png" />
  <img height="100" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/sprites/level2-npc-philosopher.png" />
  <img height="100" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/sprites/level2-npc-satyr.png" />
  <br/>
  <sub>Harpy · Medusa · Centaur · Cyclops · Minotaur · Cerberus · Philosopher · Satyr</sub>
</div>

### Olympus side rooms

Four bronze-gate doors sit on the cliff-face staircase at x = 38. Both doors in each room (BACK and EXIT) return the player to (35, same y), so **the rooms are optional for reaching Level 3**. Each one holds a mini-boss that is **required for the Glory ending**.

| Room | File | Door (L2) | Size | Lighting | Enemies | Loot | Mini-boss |
|---|---|---|---|---|---|---|---|
| Zeus's Thunder Hall | `olympus-thunder-hall.json` | (38, 3) | 56 × 26 | `lightning_storm` 0.6 | 2 S, 2 R, 2 ranged harpy, Medusa | 3 | Medusa |
| Centaur Pavilion | `olympus-centaur-pavilion.json` | (38, 27) | 64 × 22 | `ambient_light` 0.5 | 2 S, 2 R, 2 harpy, 2 Centaur | 2 | Centaur (second Centaur is the escort) |
| Cyclops Forge | `olympus-cyclops-forge.json` | (38, 39) | 40 × 20 | `lightning_storm` 0.6 | 3 S, 2 R, Cyclops | 2 | Cyclops |
| Zeus's Outer Guard | `olympus-outer-guard.json` | (38, 51) | 48 × 26 | `lightning_storm` 0.5 | 3 S, 3 R, 2 harpy, Medusa, Cyclops | 3 | Medusa (Cyclops escort) |

The rooms are built from real tiles: granite walls, marble ceiling, summit-marble floor, one-way cloud ledges, and fire-pit hazards in the Thunder Hall and the Forge.

<div align="center">
  <img width="380" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/rooms/level2-room-thunder-hall.png" />
  <img width="380" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/rooms/level2-room-centaur-pavilion.png" />
  <br/>
  <img width="300" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/rooms/level2-room-cyclops-forge.png" />
  <img width="360" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level2-images/rooms/level2-room-outer-guard.png" />
  <br/>
  <sub>Thunder Hall · Centaur Pavilion · Cyclops Forge · Outer Guard</sub>
</div>

### Transitions

| Id | Location | Destination |
|---|---|---|
| `thunder-hall-door` | (38, 3) | Thunder Hall |
| `centaur-pavilion-door` | (38, 27) | Centaur Pavilion |
| `cyclops-forge-door` | (38, 39) | Cyclops Forge |
| `outer-guard-door` | (38, 51) | Outer Guard |
| `mountain-summit-to-level-3` | (67, 166), 2 × 2 | `level3.json`, spawn (8, 3) |

### Intended progression

1. Arrive from Level 1 at the base of the foothills and meet the philosopher.
2. Climb the grass terraces. The Thunder Hall door is at the foot of the cliff.
3. Go up through the quarry blocks and rubble, past the Centaur Pavilion, Cyclops Forge and Outer Guard doors on the cliff staircase. Clear the rooms if you are going for Glory.
4. Climb the piton-hung granite shelves through the harpy flocks.
5. Cross the cloud sea on one-way clouds, past Cerberus and the Centaur.
6. Push through the storm belt in the rain. The satyr and Medusa wait on the last cliff ledge.
7. Step onto the summit plateau and enter the palace gate at (67, 166) to reach **Level 3**.

The challenge here is vertical platforming under constant attack from the air, not navigation: there is one main route, and the side rooms are optional detours.